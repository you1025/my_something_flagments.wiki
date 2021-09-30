- [gspread document](https://docs.gspread.org/en/v4.0.1/)
- [スプレッドシートをいじる](https://github.com/you1025/python_GCP/blob/main/notebooks/02.スプレッドシートへのアクセス.ipynb)

# GCP 側の前準備

## API を有効にする

下記 2 つの API を有効化する

- Google Drive API
- Google Sheets API

## サービスアカウントを作成

サービスアカウントを作成して認証用の json ファイルを生成する  
めんどくさかったのでオーナー権限を付与したけどちゃんと分かったら後で追記

# スプレッドシートの準備

スプレッドシートを作成して ID を控えておく  
中身は適当に埋めておくこと