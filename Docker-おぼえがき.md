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

Docker で設定できるネットワークについて記載する。

## Network の種類(Driver)

- bridge
  - デフォルトのネットワーク。基本的にはこれ
  - 自前で bridge のネットワークを作成した場合はコンテナ名で通信が可能
- host
  - ホスト側のポートとコンテナ側のポートを 1:1 でまっすぐつなげる
  - ポートの入れ替えは不可(ex. 8080 -> 80)
  - 同一ポートに複数のコンテナが紐づく事はできない
- none
  - ネットワークなし指定

## Network の確認

### 一覧の確認

```
$ docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
b39c3921c388   bridge    bridge    local
cf98dfc5039b   host      host      local
083c6aad3553   none      null      local
```

### 詳細の確認

```
$ docker network inspect [ネットワーク名]
```

## Network の作成

`--driver` にはデフォルトで `bridge` が指定される。  
サブネットマスク(`--subnet`)や IP のレンジ(`--ip-range`)およびゲートウェイ(`--gateway`)なども指定可能。

```
$ docker network create [ネットワーク名]
```
## Network の削除

```
$ docker network rm [ネットワーク名]
```

## 新規 Container への Network 指定

`--network` オプションを指定する。

```
$ docker container run --network [ネットワーク名] [イメージ名]
```

## 既存 Container への Network の追加

複数のネットワークを持つコンテナも実現可能。

```
$ docker network connect [ネットワーク名] [コンテナ名]
```

## Container からの Network の削除

ネットワークの削除によりネットワークを持たないコンテナも実現可能。

```
$ docker network disconnect [ネットワーク名] [コンテナ名]
```

## コンテナ名によるアクセス

同一 `bridge` ネットワーク上のコンテナ同士はコンテナ名でアクセス可能となる。  
※デフォルトの `bridge` ネットワークの場合はコンテナ名は使えないが IP アドレスの指定でアクセスは可能

## Network 関連のサンプルコード

```
# ネットワークの作成
$ docker network create mynetwork

# ネットワークを確認
$ docker network ls
NETWORK ID     NAME        DRIVER    SCOPE
b39c3921c388   bridge      bridge    local
cf98dfc5039b   host        host      local
077f16b6b323   mynetwork   bridge    local <- これ
083c6aad3553   none        null      local

# ネットワークを指定してコンテナを作成
$ docker container run -dti --name web01 -p 8080:80 --network mynetwork httpd

# Containers に web01 の存在が確認できる
$ docker network inspect mynetwork
[
    {
        "Name": "mynetwork",
        "Id": "cfa6aba92b8f45d20916ecfff36737b4e4dbfa0bb5aff37635dee86f97bb6679",
        "Created": "2021-11-27T04:57:49.576032207Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "172.20.0.0/16",
                    "Gateway": "172.20.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {
            "8f4c38064a449d18382f4371bc8c8ff83bee55f992789caa37f0ac90428cd702": {
                "Name": "web01",
                "EndpointID": "35d119b6543afce0c32b4579bf853c9cd91bdb0803456bf1be04e0b0918aeb3f",
                "MacAddress": "02:42:ac:14:00:02",
                "IPv4Address": "172.20.0.2/16",
                "IPv6Address": ""
            }
        },
        "Options": {},
        "Labels": {}
    }
]

# ネットワーク(mynetwork)を指定して新たなコンテナを作成し web01 に ping を飛ばす
$ docker container run --rm --network mynetwork centos ping -c 5 web01
PING web01 (172.20.0.2) 56(84) bytes of data.
64 bytes from web01.mynetwork (172.20.0.2): icmp_seq=1 ttl=64 time=0.063 ms
64 bytes from web01.mynetwork (172.20.0.2): icmp_seq=2 ttl=64 time=0.112 ms
64 bytes from web01.mynetwork (172.20.0.2): icmp_seq=3 ttl=64 time=0.062 ms
64 bytes from web01.mynetwork (172.20.0.2): icmp_seq=4 ttl=64 time=0.059 ms
64 bytes from web01.mynetwork (172.20.0.2): icmp_seq=5 ttl=64 time=0.062 ms
--- web01 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4100ms
rtt min/avg/max/mdev = 0.059/0.071/0.112/0.022 ms

# ネットワーク mynetwork から web01 を削除
$ docker network disconnect mynetwork web01

# Containers から web01 が除去されている事を確認
$ docker network inspect mynetwork
[
    {
        "Name": "mynetwork",
        "Id": "cfa6aba92b8f45d20916ecfff36737b4e4dbfa0bb5aff37635dee86f97bb6679",
        "Created": "2021-11-27T04:57:49.576032207Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "172.20.0.0/16",
                    "Gateway": "172.20.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {},
        "Options": {},
        "Labels": {}
    }
]

# コンテナ名で ping を実施しても名前解決ができない
$ docker container run --rm --network mynetwork centos ping -c 5 web01
ping: web01: Name or service not known

# web01 には IP アドレスも存在しない
$ docker container inspect web01 --format {{.NetworkSettings.IPAddress}}

# おかたづけ
$ docker container stop web01
$ docker container rm web01
$ docker network rm mynetwork
```

***

# Docker Compose

複数コンテナをまとめて作成・起動する。

## インストール

[ドキュメント](https://docs.docker.com/compose/install/) を参考に実施。

### Linux

```
$ sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
```

## docker-compose.yml

ディレクトリを作成しその中に設定用の YAML ファイルを作成する。

```
$ mkdir ~/docker_compose_practice
$ cd docker_compose_practice
```

参考: [公式ドキュメント](https://docs.docker.com/compose/compose-file/)

```YAML
# docker-compose.yml
version: "3.8"

services:

  wordpress-db:
    image: mysql:5.7
    networks:
      - docker_compose_practice_net
    volumes:
      - type: volume
        source: docker_compose_practice_db_volume
        target: /var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: myrootpassword
      MYSQL_DATABASE: wordpressdb
      MYSQL_USER: wordpressuser
      MYSQL_PASSWORD: wordpresspass

  wordpress-app:
    depends_on:
      - wordpress-db
    image: wordpress
    networks:
      - docker_compose_practice_net
    volumes:
      - type: volume
        source: docker_compose_practice_app_volume
        target: /var/www/html
    ports:
      - 8080:80
    restart: always
    environment:
      WORDPRESS_DB_HOST: wordpress-db
      WORDPRESS_DB_NAME: wordpressdb
      WORDPRESS_DB_USER: wordpressuser
      WORDPRESS_DB_PASSWORD: wordpresspass

networks:
  docker_compose_practice_net:

volumes:
  docker_compose_practice_db_volume:
  docker_compose_practice_app_volume:
```

## 起動

デタッチモードで起動するための `-d` オプションを付けて起動する

```
$ docker-compose up -d
Creating network "docker_compose_practice_docker_compose_practice_net" with the default driver
Creating volume "docker_compose_practice_docker_compose_practice_db_volume" with default driver
Creating volume "docker_compose_practice_docker_compose_practice_app_volume" with default driver
Creating docker_compose_practice_wordpress-db_1 ... done
Creating docker_compose_practice_wordpress-app_1 ... done
```

## コンテナの確認

`docker-compose` でのコンテナの確認。

```
$ docker-compose ps
                 Name                                Command               State                  Ports
-----------------------------------------------------------------------------------------------------------------------
docker_compose_practice_wordpress-app_1   docker-entrypoint.sh apach ...   Up      0.0.0.0:8080->80/tcp,:::8080->80/tcp
docker_compose_practice_wordpress-db_1    docker-entrypoint.sh mysqld      Up      3306/tcp, 33060/tcp
```

従来の `docker` コマンドでも可能。

```
$ docker container ls
CONTAINER ID   IMAGE       COMMAND                  CREATED         STATUS         PORTS                                   NAMES
d8314ea0db8c   wordpress   "docker-entrypoint.s…"   4 minutes ago   Up 4 minutes   0.0.0.0:8080->80/tcp, :::8080->80/tcp   docker_compose_practice_wordpress-app_1
ca1c3aa1d52f   mysql:5.7   "docker-entrypoint.s…"   4 minutes ago   Up 4 minutes   3306/tcp, 33060/tcp                     docker_compose_practice_wordpress-db_1
```

### コンテナ名の命名規則

- `[ディレクトリ名]_[docker-compose.yml で指定したサービス名]_[1始まりの連番]`
  - ex. `docker_compose_practice`\_`wordpress-db`\_`1`

## Network の確認

```
$ docker network ls
NETWORK ID     NAME                                                  DRIVER    SCOPE
1394ce8fe88e   bridge                                                bridge    local
89d8ff2496f2   docker_compose_practice_docker_compose_practice_net   bridge    local
cf98dfc5039b   host                                                  host      local
083c6aad3553   none                                                  null      local
```

## Volume の確認

```
$ docker volume ls
DRIVER    VOLUME NAME
local     docker_compose_practice_docker_compose_practice_app_volume
local     docker_compose_practice_docker_compose_practice_db_volume
```

## Container の停止

コンテナの停止と削除が同時に行われる。

```
$ docker-compose down
Stopping docker_compose_practice_wordpress-app_1 ... done
Stopping docker_compose_practice_wordpress-db_1  ... done
Removing docker_compose_practice_wordpress-app_1 ... done
Removing docker_compose_practice_wordpress-db_1  ... done
Removing network docker_compose_practice_docker_compose_practice_net
```

上記のメッセージで Volume 　の削除が行われていない事に注意。  
再稼働する時にもデータが引き継がれる事を意図しており基本的に上記の挙動は妥当。

### Volume も同時に削除

メッセージの最後の 2 行で Volume も削除されている事が分かる。

```
$ docker-compose down --volumes
Stopping docker_compose_practice_wordpress-app_1 ... done
Stopping docker_compose_practice_wordpress-db_1  ... done
Removing docker_compose_practice_wordpress-app_1 ... done
Removing docker_compose_practice_wordpress-db_1  ... done
Removing network docker_compose_practice_docker_compose_practice_net
Removing volume docker_compose_practice_docker_compose_practice_db_volume
Removing volume docker_compose_practice_docker_compose_practice_app_volume
```

## 思うこと

`docker-compose` コマンドを用いて `docker` コマンドと同様の機能を満たせる(etc. `exec`)が、用途の切り分けのために `docker-compose` は環境の起動と終了のみを担当させるのが良いのではないかと思うよ。


***


# Dockerfile

自分でイメージを作成する時に使う。  
仕事で Cloud Run を使う時に必要になった。

## Dockerfile の作成

ディレクトリを作成しその中で作業を行う。

```
# 作業用ディレクトリへの移動
$ mkdir workdir
$ cd workdir
```

初期表示用のファイルを作成。

```
# index.html
<html>
<body>
  <p>Hello, Docker!</p>
</body>
</html>
```

Dockerfile を作成する。  
やっている事は Apache イメージを元に index.html をドキュメントルートへコピーするだけ。

```
# Dockerfile
FROM httpd
COPY ./index.html /usr/local/apache2/htdocs/
```

## イメージのビルド

カレントディレクトリの Dockerfile を元にイメージを生成。

```
$ docker image build -t myhttpd .
```

## ビルドしたイメージの確認

```
# イメージが作成されている事を確認
$ docker image ls
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
myhttpd      latest    034f028fd2f2   44 seconds ago   143MB

# 事前に作成した index.html が反映されている事を確認
$ docker container run -dti --name web -p 8080:80 myhttpd
$ curl localhost:8080
<html>
<body>
  <p>Hello, Docker!</p>
</body>
</html>
```