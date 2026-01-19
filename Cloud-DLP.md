# 概要

Coud DLP は Google Cloud 上の API であり、機密データの検出・変換を行う事で機密情報を保護する。  
リクエストヘッダ・ボディを適宜設定し Cloud DLP の API に投げる事で指定した変換処理を実施済みの文字列を得る。  

## 機密データの検出

`機密データの検出` ではプラットフォーム側で定義された `infoType` を用いて機密データの検出を行う。  
例えば下記のような事前定義済みの `infoType` が存在する(全タイプの一覧は [公式ドキュメント](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference?hl=ja) 参照)。

* 氏名
* 電話番号
* 生年月日
* マイナンバー
* 口座番号
* 法人番号
* IP アドレス

上記以外にもユーザが自由に定義する `カスタム検出器` も作成可能(後に記載)。

## 機密データの変換

`機密データの変換` では各 `infoType` により検出済みのデータを変換する。  
ここでは下記の事例をサンプルに変換処理の例を記載する。

* 置換
* マスキング
* infoType 置換
* カスタム検出器
* GCS 上データの一括変換

# サンプルコード

## 前提条件

* `gcloud auth` にて認証が完了している
* `curl` コマンドが使用できる状態である

## 置換

下記条件にて機密データの検出および置換処理を行う。

* 変換前文字列: 「僕のメールアドレスは dlpsample@google.com で、電話番号は 0120-1234-5678 だよ！」
* infoType 及び変換処理
  * `EMAIL_ADDRESS`
    * 変換処理: 検出文字列を `〚メールアドレスだよ〛` に変換する
  * `PHONE_NUMBER`
    * 変換処理: 検出文字列を `〚電話番号だよ〛` に変換する

上記条件を満たすリクエストボディを作成して Cloud DLP API の `deidentify` を呼び出す。

```shell
curl -X POST \
-H "Authorization: Bearer $(gcloud auth print-access-token)" \
-H "x-goog-user-project: <ProjectId>" \
-H "Content-Type: application/json; charset=utf-8" \
-d '{
  "item": {
    "value": "僕のメールアドレスは dlpsample@google.com で、電話番号は 0120-1234-5678 だよ！"
  },
  "inspectConfig": {
    "infoTypes": [
      { "name": "EMAIL_ADDRESS" },
      { "name": "PHONE_NUMBER" }
    ]
  },
  "deidentifyConfig": {
    "infoTypeTransformations": {
      "transformations": [
        {
          "infoTypes": [
            { "name": "EMAIL_ADDRESS" }
          ],
          "primitiveTransformation": {
            "replaceConfig": {
              "newValue": {
                "stringValue": "〚メールアドレスだよ〛"
              }
            }
          }
        },
        {
          "infoTypes": [
            { "name": "PHONE_NUMBER" }
          ],
          "primitiveTransformation": {
            "replaceConfig": {
              "newValue": {
                "stringValue": "〚電話番号だよ〛"
              }
            }
          }
        }
      ]
    }
  }
}' \
"https://dlp.googleapis.com/v2/projects/<ProjectId>/content:deidentify"
```

実行結果として下記を得る。

```json
{
  "item": {
    "value": "僕のメールアドレスは 〚メールアドレスだよ〛 で、電話番号は 〚電話番号だよ〛 だよ！"
  },
  "overview": {
    …
  }
}
```

## マスキング

下記条件にて機密データの検出およびマスキング処理を行う。

* 変換前文字列: 「僕のメールアドレスは dlpsample@google.com で、電話番号は 0120-1234-5678 だよ！」
* infoType 及び変換処理
  * `EMAIL_ADDRESS`
    * 変換処理: 検出文字列を `*` に変換する
    * 対象外: ピリオド(`.`) 及び アットマーク(`@`)
  * `PHONE_NUMBER`
    * 変換処理: 検出文字列を `#` に変換する
    * 対象外: ハイフン(`-`)
    * 後半の 6 桁が対象

上記条件を満たすリクエストボディを作成して Cloud DLP API の `deidentify` を呼び出す。

```shell
curl -X POST \
-H "Authorization: Bearer $(gcloud auth print-access-token)" \
-H "x-goog-user-project: <ProjectId>" \
-H "Content-Type: application/json; charset=utf-8" \
-d '{
  "item": {
    "value": "僕のメールアドレスは dlpsample@google.com で、電話番号は 0120-1234-5678 だよ！"
  },
  "inspectConfig": {
    "infoTypes": [
      { "name": "EMAIL_ADDRESS" },
      { "name": "PHONE_NUMBER" }
    ]
  },
  "deidentifyConfig": {
    "infoTypeTransformations": {
      "transformations": [
        {
          "infoTypes": [
            { "name": "EMAIL_ADDRESS" }
          ],
          "primitiveTransformation": {
            "characterMaskConfig": {
              "maskingCharacter": "*",
              "charactersToIgnore": [
                { "charactersToSkip": ".@" }
              ]
            }
          }
        },
        {
          "infoTypes": [
            { "name": "PHONE_NUMBER" }
          ],
          "primitiveTransformation": {
            "characterMaskConfig": {
              "maskingCharacter": "#",
              "reverseOrder": true,
              "numberToMask": 4,
              "charactersToIgnore": [
                { "charactersToSkip": "-" }
              ]
            }
          }
        }
      ]
    }
  }
}' \
"https://dlp.googleapis.com/v2/projects/<ProjectId>/content:deidentify"
```

実行結果として下記を得る。

```json
{
  "item": {
    "value": "僕のメールアドレスは *********@******.*** で、電話番号は 0120-12##-#### だよ！"
  },
  "overview": {
    …
  }
}
```

## infoType 置換

リクエストボディの中で `primitiveTransformation ` に `replaceWithInfoTypeConfig` を指定すると、当該 infoType 名称へと変換が行われる。

* 変換前文字列: 「僕のメールアドレスは dlpsample@google.com で、電話番号は 0120-1234-5678 だよ！」
* infoType 及び変換処理
  * `EMAIL_ADDRESS`
    * 変換処理: 検出文字列を `[EMAIL_ADDRESS]` に**自動**変換する
  * `PHONE_NUMBER`
    * 変換処理: 検出文字列を `[PHONE_NUMBER]` に**自動**変換する

上記条件を満たすリクエストボディを作成して Cloud DLP API の `deidentify` を呼び出す。

```shell
curl -X POST \
-H "Authorization: Bearer $(gcloud auth print-access-token)" \
-H "x-goog-user-project: <ProjectId>" \
-H "Content-Type: application/json; charset=utf-8" \
-d '{
  "item": {
    "value": "僕のメールアドレスは dlpsample@google.com で、電話番号は 0120-1234-5678 だよ！"
  },
  "inspectConfig": {
    "infoTypes": [
      { "name": "EMAIL_ADDRESS" },
      { "name": "PHONE_NUMBER" }
    ]
  },
  "deidentifyConfig": {
    "infoTypeTransformations": {
      "transformations": [
        {
          "infoTypes": [
            { "name": "EMAIL_ADDRESS" },
            { "name": "PHONE_NUMBER" }
          ],
          "primitiveTransformation": {
            "replaceWithInfoTypeConfig": {}
          }
        }
      ]
    }
  }
}' \
"https://dlp.googleapis.com/v2/projects/<ProjectId>/content:deidentify"
```

実行結果として下記を得る。

```json
{
  "item": {
    "value": "僕のメールアドレスは [EMAIL_ADDRESS] で、電話番号は [PHONE_NUMBER] だよ！"
  },
  "overview": {
    …
  }
}
```

## カスタム検出器

下記条件にてカスタム検出器(正規表現)による機密データの検出およびマスキング処理を行う。  
カスタム検出器の詳細については [公式ドキュメント](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-custom-infotypes-regex?hl=ja) を参照。

* 変換前文字列: 「僕のメールアドレスは dlpsample@google.com で、電話番号は 0120-1234-5678 と 098-8765-4321 だよ！」
* infoType 及び変換処理
  * カスタム検出器: `CUSTOM_OKINAWA_PHONE`
    * 検出対象: 市外局番が 098 で始まる電話番号(0120 始まりは対象外)
    * 変換処理: 検出文字列を `#` に変換する
    * 対象外: ハイフン(`-`)
    * 後半の 4 桁が対象

上記条件を満たすリクエストボディを作成して Cloud DLP API の `deidentify` を呼び出す。

```shell
curl -X POST \
-H "Authorization: Bearer $(gcloud auth print-access-token)" \
-H "x-goog-user-project: <ProjectId>" \
-H "Content-Type: application/json; charset=utf-8" \
-d '{
  "item": {
    "value": "僕のメールアドレスは dlpsample@google.com で、電話番号は 0120-1234-5678 と 098-8765-4321 だよ！"
  },
  "inspectConfig": {
    "customInfoTypes": [
      {
        "infoType": {
          "name": "CUSTOM_INFOTYPE_PHONE_TOKYO"
        },
        "regex": {
          "pattern": "098-[0-9]{4}-[0-9]{4}"
        }
      }
    ]
  },
  "deidentifyConfig": {
    "infoTypeTransformations": {
      "transformations": [
        {
          "infoTypes": [
            { "name": "CUSTOM_OKINAWA_PHONE" }
          ],
          "primitiveTransformation": {
            "characterMaskConfig": {
              "maskingCharacter": "#",
              "reverseOrder": true,
              "numberToMask": 4,
              "charactersToIgnore": [
                { "charactersToSkip": "-" }
              ]
            }
          }
        }
      ]
    }
  }
}' \
"https://dlp.googleapis.com/v2/projects/<ProjectId>/content:deidentify"
```

実行結果として下記を得る。

```json
{
  "item": {
    "value": "僕のメールアドレスは dlpsample@google.com で、電話番号は 0120-1234-5678 と 098-8765-#### だよ！"
  },
  "overview": {
    …
  }
}
```

## GCS 上データの一括変換

GCS バケット上に格納されたデータを一括変換する。

* `gs://shima-input-bucket/himitsu.csv` の機密データを対象
* `gs://shima-output-bucket/` バケット内に変換処理済みのファイルを格納

```shell
curl -X POST \
-H "Authorization: Bearer $(gcloud auth print-access-token)" \
-H "x-goog-user-project: <ProjectId>" \
-H "Content-Type: application/json; charset=utf-8" \
-d '{
  "inspectJob": {
    "storageConfig": {
      "cloudStorageOptions": {
        "fileSet": {
          "url": "gs://shima-input-bucket/himitsu.csv"
        }
      }
    },
    "inspectConfig": {
      "infoTypes": [
        { "name": "PERSON_NAME" },
        { "name": "EMAIL_ADDRESS" },
        { "name": "PHONE_NUMBER" }
      ]
    },
    "actions": [
      {
        "deidentify": {
          "transformationConfig": {},
          "cloudStorageOutput": "gs://shima-output-bucket/",
          "fileTypesToTransform": [
            "CSV"
          ]
        }
      }
    ]
  }
}' \
"https://dlp.googleapis.com/v2/projects/<ProjectId>/dlpJobs"
```

# 参考

* [Cloud DLPの概要をまとめてみた。](https://zenn.dev/acompany/articles/ce79da67967368)
* [カスタム正規表現検出器の作成](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-custom-infotypes-regex?hl=ja)
