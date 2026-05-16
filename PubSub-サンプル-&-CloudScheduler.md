# PubSub サンプル & CloudScheduler

1. `PubSub 設定`
2. `Cloud Scheduler による PubSub 発行`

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