# GCP プロジェクトの設定

## OAuth 同意画面の作成

プロジェクトの左上のメニューから [API とサービス] > [OAuth 同意画面] を選択する。

### OAuth 同意画面

User Type を選択して「作成」を押下する。  
恐らく "外部" で良いと思う。

![OAuth 同意画面](https://github.com/you1025/my_code_samples/raw/images/images/OAuth%E5%90%8C%E6%84%8F%E7%94%BB%E9%9D%A2.png)

### ① OAuth 同意画面

下記の必須項目を入力してそれ以外は無視。

#### アプリ情報

「アプリ名」「ユーザーサポートメール」を適当に入力する。

![アプリ名&ユーザサポートメール](https://github.com/you1025/my_code_samples/raw/images/images/%E3%82%A2%E3%83%97%E3%83%AA%E6%83%85%E5%A0%B1.png)

#### デベロッパーの連絡先情報

「メールアドレス」を適当に入力する。  

![メールアドレス](https://github.com/you1025/my_code_samples/raw/images/images/%E9%80%A3%E7%B5%A1%E5%85%88.png)

「保存して次へ」を押下。

### ② スコープ

何も指定せず「保存して次へ」を押下。

### ③ テストユーザー

何も指定せず「保存して次へ」を押下。

### ④ 概要

入力した内容を確認して問題が無ければ終了。


## Cloud Functions

### 関数を作成

メニューから Cloud Functions を選択し、「関数を作成」をクリック。

#### 構成

「関数名」「リージョン」を適当に決める。  
「認証」で "認証が必要" を選択(デフォルト)すると認証なしで関数が実行されなくなるので安全。

![構成](https://github.com/you1025/my_code_samples/raw/images/images/%E6%A7%8B%E6%88%90.png)

「保存」を押下したら「次へ」ボタンがアクティブになるので「次へ」を押下する。

#### コード

「API を有効にする」ボタンが表示されている場合は押下して Cloud Build API を有効にする。

![Cloud Build API の有効化](https://github.com/you1025/my_code_samples/raw/images/images/%E3%82%B3%E3%83%BC%E3%83%891.png)

ランタイムは何でも良いが今回は Python3.9 を選択。

![Python 選択](https://github.com/you1025/my_code_samples/raw/images/images/%E3%82%B3%E3%83%BC%E3%83%892.png)

「デプロイ」を押下すると Cloud Functions のトップ画面に遷移するので当該関数のデプロイが完了するまで暫く待つ。  
下記のように緑色のアイコンが表示されたら完了。

![デプロイ完了](https://github.com/you1025/my_code_samples/raw/images/images/%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E5%AE%8C%E4%BA%86.png)


## 権限を追加

Cloud Functions のトップ画面で対象の関数を選択し、画面上部の「権限」を押下する。

![権限リンク](https://github.com/you1025/my_code_samples/raw/images/images/%E6%A8%A9%E9%99%90%E8%BF%BD%E5%8A%A0.png)

画面の右側に権限の設定画面が表示されるので「プリンシパルを追加」を押下する。

![プリンシパルを追加ボタン](https://github.com/you1025/my_code_samples/raw/images/images/%E6%A8%A9%E9%99%90%E7%94%BB%E9%9D%A2.png)

新しいプリンシパルを追加してロールに "Cloud Functions 起動元" を選択し、「保存」を押下する。

![プリンシパル追加](https://github.com/you1025/my_code_samples/raw/images/images/%E3%83%97%E3%83%AA%E3%83%B3%E3%82%B7%E3%83%91%E3%83%AB%E3%81%AE%E8%BF%BD%E5%8A%A0.png)

上記によりプリンシパルとして追加されたユーザにこの関数を起動する権限が付与された。  
恐らくドメインを指定すると組織内のユーザに権限が付与されるんじゃないかと思う。


# Google Spreadsheet の設定

## プロジェクトを紐付ける

## マニフェストファイルの編集

## 関数の呼び出し

---

# 参考

- [GASから認証付きのCloud Functionsを実行する](https://qiita.com/kyhei_0727/items/d6b1cb33ce90b99e8129)
- [雰囲気でOAuth2.0を使っているエンジニアがOAuth2.0を整理して、手を動かしながら学べる本](https://booth.pm/ja/items/1296585)