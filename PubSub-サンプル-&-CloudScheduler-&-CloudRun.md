## 概要

1. PubSub 設定
2. Cloud Scheduler による PubSub 発行
3. PubSub 経由での Cloud Run 呼び出し

## 1. PubSub による送受信

`トピック作成 → サブスクリプション作成 → メッセージ送受信` の流れを試す

### 1.1. 前提

* `gcloud` コマンドが適切に設定済み
* PubSub API が有効化済み
  * `$ gcloud services enable pubsub.googleapis.com`

### 1.2. トピックの作成

* トピック名: `shima-test-topic`

```shell
$ gcloud pubsub topics create shima-test-topic
# Created topic [projects/<PROJECT-ID>/topics/shima-test-topic].
```

#### 1.2.1. トピックの一覧を確認

```shell
$ gcloud pubsub topics list
# name: projects/<PROJECT-ID>/topics/shima-test-topic
```

### 1.3. サブスクリプションの作成

前段で作成したトピック(`shima-test-topic`)と紐づける

* サブスクリプション名: `shima-test-subscription`

```shell
$ gcloud pubsub subscriptions create shima-test-subscription --topic shima-test-topic
# Created subscription [projects/<PROJECT-ID>/subscriptions/shima-test-subscription].
```

#### 1.3.1. サブスクリプションの一覧を確認

```shell
$ gcloud pubsub subscriptions list

# ackDeadlineSeconds: 10
# expirationPolicy:
#   ttl: 2678400s
# messageRetentionDuration: 604800s
# name: projects/shimatest-307020/subscriptions/shima-test-subscription
# pushConfig: {}
# state: ACTIVE
# topic: projects/<PROJECT-ID>/topics/shima-test-topic
```

### 1.4. メッセージの送受信

#### 1.4.1. 送信

* 送信メッセージ: `Hello, Shimajiro`

```shell
$ gcloud pubsub topics publish shima-test-topic --message "Hello, Shimajiro"

# messageIds:
# - 'xxxx613090944xxxx'
```

#### 1.4.2. 受信

* `--auto-ack`: 受信と同時に受信確認(ACK)してキューから削除

```shell
$ gcloud pubsub subscriptions pull shima-test-subscription --auto-ack

# ┌──────────────────┬───────────────────┬──────────────┬────────────┬──────────────────┬────────────┐
# │       DATA       │     MESSAGE_ID    │ ORDERING_KEY │ ATTRIBUTES │ DELIVERY_ATTEMPT │ ACK_STATUS │
# ├──────────────────┼───────────────────┼──────────────┼────────────┼──────────────────┼────────────┤
# │ Hello, Shimajiro │ xxxx613090944xxxx │              │            │                  │ SUCCESS    │
# └──────────────────┴───────────────────┴──────────────┴────────────┴──────────────────┴────────────┘
```

## 2. Cloud Scheduler からのメッセージ送信

### 2.1. 前提

* `1. PubSub による送受信` を実施済み
* Cloud Scheduler API が有効化済み
  * `$ gcloud services enable cloudscheduler.googleapis.com`

### 2.2. サービスアカウントの作成

Cloud Scheduler が PubSub へ配信するためのサービスアカウントを作成

#### 2.2.1. 作成

* サービスアカウント名: `scheduler-pubsub-sa`

```shell
$ gcloud iam service-accounts create scheduler-pubsub-sa --display-name "Scheduler〜PubSub 用サービスアカウント"
# Created service account [scheduler-pubsub-sa].
```

#### 2.2.2. サービスアカウントの一覧を確認

```shell
$ gcloud iam service-accounts list

# DISPLAY NAME                        EMAIL                                                     DISABLED
# Scheduler〜PubSub 用サービスアカウント  scheduler-pubsub-sa@<PROJECT-ID>.iam.gserviceaccount.com  False
```

#### 2.2.3. 権限の付与

* PubSub メッセージの発行権限: `roles/pubsub.publisher`

```shell
$ gcloud projects add-iam-policy-binding <PROJECT-ID> \
--member "serviceAccount:scheduler-pubsub-sa@<PROJECT-ID>.iam.gserviceaccount.com" \
--role "roles/pubsub.publisher"

# - members:
#   - serviceAccount:scheduler-pubsub-sa@<PROJECT-ID>.iam.gserviceaccount.com
#   role: roles/pubsub.publisher
```

### 2.3. Cloud Scheduler ジョブの登録

毎日 6 時 0 分にメッセージを発行

* ジョブ名: `shima-test-scheduler-job`
* トピック名: `shima-test-topic`
* メッセージ: `Hello, Cloud Scheduler`

```shell
$ gcloud scheduler jobs create pubsub shima-test-scheduler-job \
--schedule "0 6 * * *" \
--topic shima-test-topic \
--message-body="Hello, Cloud Scheduler" \
--time-zone "Asia/Tokyo" \
--location asia-northeast1

# name: projects/<PROJECT-ID>/locations/asia-northeast1/jobs/shima-test-scheduler-job
# pubsubTarget:
#   data: SGVsbG8sIENsb3VkIFNjaGVkdWxlcg==
#   topicName: projects/<PROJECT-ID>/topics/shima-test-topic
# retryConfig:
#   maxBackoffDuration: 3600s
#   maxDoublings: 5
#   maxRetryDuration: 0s
#   minBackoffDuration: 5s
# schedule: 0 6 * * *
# scheduleTime: '2026-05-16T21:00:00Z'
# state: ENABLED
# status:
#   code: -1
# timeZone: Asia/Tokyo
# userUpdateTime: '2026-05-16T04:28:08.789304Z'
```

### 2.4. ジョブの手動実行

待つのがしんどいので手動で強制実行

```shell
$ gcloud scheduler jobs run shima-test-scheduler-job --location asia-northeast1
```

#### 2.4.1. 受信

```shell
$ gcloud pubsub subscriptions pull shima-test-subscription --auto-ack

# ┌────────────────────────┬───────────────────┬──────────────┬────────────┬──────────────────┬────────────┐
# │          DATA          │     MESSAGE_ID    │ ORDERING_KEY │ ATTRIBUTES │ DELIVERY_ATTEMPT │ ACK_STATUS │
# ├────────────────────────┼───────────────────┼──────────────┼────────────┼──────────────────┼────────────┤
# │ Hello, Cloud Scheduler │ xxxx941754171xxxx │              │            │                  │ SUCCESS    │
# └────────────────────────┴───────────────────┴──────────────┴────────────┴──────────────────┴────────────┘
```

## 3. Cloud Run の呼び出し

1. Cloud Run を呼び出すためのサービスアカウントを作成
2. メッセージ送信

### 3.1. 前提

* Cloud Run のサービスが URL `https://shimatest-<PROJECT-NO>.asia-northeast1.run.app` で動いている
  * 例) [Cloud Run での API 作成例](https://github.com/you1025/my_something_flagments/wiki/FastAPI-%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB#cloud-run-%E3%81%A7%E3%81%AE-api-%E4%BD%9C%E6%88%90%E4%BE%8B)

### 3.2. サービスアカウントの作成

Cloud Run を呼び出すためのサービスアカウントを作成

#### 3.2.1. 作成

```shell
$ gcloud iam service-accounts create cloud-run-invoker-sa --display-name "Cloud Run 起動用"
# Created service account [cloud-run-invoker-sa].
```

#### 3.2.2. サービスアカウントの一覧を確認

```shell
$ gcloud iam service-accounts list

# DISPLAY NAME                        EMAIL                                                          DISABLED
# Cloud Run 起動用                     cloud-run-invoker-sa@shimatest-307020.iam.gserviceaccount.com  False
# Scheduler〜PubSub 用サービスアカウント  scheduler-pubsub-sa@shimatest-307020.iam.gserviceaccount.com   False
```

#### 3.2.3. 権限の付与

Cloud Run の対象サービスを指定してサービスアカウント `cloud-run-invoker-sa` に権限 `roles/run.invoker` を付与する

* Cloud Run サービス名: `shimatest`

```shell
$ gcloud run services add-iam-policy-binding shimatest \
--member serviceAccount:cloud-run-invoker-sa@<PROJECT-ID>.iam.gserviceaccount.com \
--role roles/run.invoker

# Updated IAM policy for service [shimatest].
# bindings:
# - members:
#   - allUsers
#   - serviceAccount:cloud-run-invoker-sa@<PROJECT-ID>.iam.gserviceaccount.com
#   role: roles/run.invoker
# etag: BwZR6WJuMyk=
# version: 1
```

### 3.3. サブスクリプションの作成

呼び出し対象となるサービスのエンドポイントと、前段で作成したサービスアカウントを指定する

* サブスクリプション名: `shima-test-invoke-subscription`
* 対象トピック名: `shima-test-topic`

```shell
$ gcloud pubsub subscriptions create shima-test-invoke-subscription \
--topic shima-test-topic \
--push-endpoint <SERVICE-URL> \
--push-auth-service-account cloud-run-invoker-sa@<PROJECT-ID>.iam.gserviceaccount.com

# Created subscription [projects/shimatest-307020/subscriptions/shima-test-invoke-subscription].
```

### 3.4. ジョブの起動

```shell
$ gcloud scheduler jobs run shima-test-scheduler-job --location asia-northeast1
```

Cloud Run のログなどを確認し、サービスが起動される事を確認する

## 4. 参考

* [Cloud Schedulerを使用して、定期的にPub/Subトピックにメッセージを送信する仕組みを構築する](https://dev.classmethod.jp/articles/cloud-scheduler-pub-sub/)
* [Cloud Run で Pub/Sub を使用するチュートリアル](https://docs.cloud.google.com/run/docs/tutorials/pubsub?hl=ja)
* [Cloud Run での API 作成例](https://github.com/you1025/my_something_flagments/wiki/FastAPI-%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB#cloud-run-%E3%81%A7%E3%81%AE-api-%E4%BD%9C%E6%88%90%E4%BE%8B)