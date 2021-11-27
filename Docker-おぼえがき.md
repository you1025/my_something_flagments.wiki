# 環境構築

## Amazon Linux 2

yum でインストールしようとすると `amazon-linux-extras` を使うように怒られる(2021.11.27 時点)。

```
$ sudo yum install docker
読み込んだプラグイン:extras_suggestions, langpacks, priorities, update-motd
パッケージ docker は利用できません。
エラー: 何もしません


docker is available in Amazon Linux Extra topic "docker"

To use, run
# sudo amazon-linux-extras install docker

Learn more at
https://aws.amazon.com/amazon-linux-2/faqs/#Amazon_Linux_Extras
```

`amazon-linux-extras` を使ってインストール。

```
$ sudo yum update

# インストール
$ sudo amazon-linux-extras install docker

# 起動
$ sudo systemctl start docker

# 自動起動設定
$ sudo systemctl enable docker

# ec2-user を docker グループに登録
# 再ログインが必要
$ sudo usermod -a -G docker ec2-user
```

***

# Docker Image の起動から終了&削除まで

## Docker Image の探索

[公式サイト](https://hub.docker.com/) で探す。  

### ex) apache

- サイト上部の検索欄に `apache` と入力
- 表示された一覧の最上位にある `httpd Official Image` と記載された矩形をクリックする
- 記載された情報を参考に色々やる
  - `$ docker pull httpd`  
  - `$ docker run -dit --name my-apache-app -p 8080:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd:2.4`

## Image の取得

公式サイトで得た情報を元に image を pull する。

`$ docker image pull httpd`

※`image` は省略可能

### Image の確認

`$ docker image ls`

## Container の作成

この段階では起動はしていない事に注意。

- --name: コンテナ名
- --p: publish の略。ポートの対応を指定する
  - 8080:80 = ホストの 8080 番をコンテナの 80 番に接続
- --v: volume の略。マウントを実行する
  - "$PWD":/usr/local/apache2/htdocs/ = ホスト側のカレントディレクトリをコンテナの /usr/local/apache2/htdocs にマウントする

`$ docker container create --name my-apache-app -p 8080:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd`

### mount オプションの使用

ボリュームを指定する `-v` オプションは `--mount` オプションを指定するのが良さげ。  
`-v` オプションの問題点としては下記が存在する。

- バインドマウントとボリュームマウントの区別が(ほぼ)つかない
  - バインドマウント: ホスト側のディレクトリをコンテナにマウントする
  - ボリュームマウント: Docker Engine 上に作成した領域((データ)ボリューム)をマウントする
- 存在しないボリュームを指定すると Docker Engine 上に新たなボリュームを作成する

`--mount` オプションを用いたバインドマウントの使用例を下記に記載する。

`$ docker container create --name my-apache-app -p 8080:80 --mount type=bind,src="$PWD",dst=/usr/local/apache2/htdocs/ httpd`

#### Data Volume の作成

`$ docker volume create [新規ボリューム名]`

#### Data Volume の確認

`$ docker volume ls`

#### Data Volume のマウント

`$ docker container run -dti --name my-apache-app -p 8080:80 --mount type=volume,src=[ボリューム名],dst=/usr/local/apache2/htdocs/ httpd`

#### Data Volume の削除

`$ docker volume rm [ボリューム名]`

### Container の確認

停止中のコンテナも含めて表示するために `--all` オプションが必要。

`$ docker container ls --all`

## Container の起動

上記で定義したコンテナ名(**my-apache-app**)を指定して起動する。

`$ docker container start my-apache-app`

※`container`は省略可能

### Container の確認

起動中のコンテナの一覧が表示される。

`$ docker container ls`

## Docker Container Run

上記で実施した下記 1.〜3. をまとめて実行する。

1. `$ docker image pull httpd`
2. `$ docker container create --name my-apache-app -p 8080:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd`
3. `$ docker container start my-apache-app`

`$ docker container run -dti --name my-apache-app -p 8080:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd`

* -d: デタッチ
* -t: 擬似端末(pserudo-tty)の割当
* -i: インタラクティブモード。標準入出力がコンテナに紐づく(らしい)

## Container の停止

コンテナ名(**my-apache-app**)を指定して停止する。

`$ docker container stop my-apache-app`

## Container の削除

コンテナ名(**my-apache-app**)を指定して削除する。

`$ docker container rm my-apache-app`

この段階ではまだ image は残っている事に注意。

## Image の削除

タグを指定して削除する。

`$ docker image rm httpd:latest`

タグが `latest` の場合は省略可能である事に注意。

`$ docker image rm httpd`

***

# コンテナへの操作

## シェルを起動する(≒ ログインする)

コンテナ内のコマンド `/bin/bash` を起動する。

```
$ docker container exec -it my-apache-app /bin/bash
root@b2630876371b:/usr/local/apache2#
```

## コンテナ内でコマンドを実行する

実際には `/bin/bash` の起動を指定しているだけなので任意のコマンドを実施した結果を取得する事も可能。

```
$ docker container exec my-apache-app ls
bin
build
cgi-bin
conf
error
htdocs
icons
include
logs
modules
```

***

# Network

## Network の種類

## Network の確認

### 一覧の確認

### 詳細の確認

## Network の作成

## Network の削除

## Container への Network の追加

## Container からの Network の削除

## コンテナ名によるアクセス