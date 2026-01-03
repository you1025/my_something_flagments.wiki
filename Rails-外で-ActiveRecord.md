Rails に依存せずに ActiveRecord を使ってみる。

# 環境

* MacOS: 15.7.2
* Ruby: 3.2.1

# 準備

## サンプル作成用ディレクトリを作成
```shell
$ mkdir sample
$ cd sample
```

## 必要なライブラリを揃える

Gemfile を生成
```shell
$ bundle init
```

Gemfile に下記を記載。

* activerecord(8.1.1)
* sqlite3(2.9.0)
* rake(13.3.1)

ライブラリのインストール先を `vendor/bundle` に指定してインストールを実施する。
```shell
$ bundle config set local path vendor/bundle
$ bundle install
```

インストールしたライブラリを確認する場合は下記を実行。
```shell
$ bundle exec gem list

*** LOCAL GEMS ***

activemodel (8.1.1)
activerecord (8.1.1)
activesupport (8.1.1)
base64 (0.3.0)
bigdecimal (4.0.1)
bundler (default: 2.4.6)
concurrent-ruby (1.3.6)
connection_pool (3.0.2)
drb (2.2.3)
i18n (1.14.8)
json (2.18.0)
logger (1.7.0)
minitest (6.0.1)
prism (1.7.0)
rake (13.3.1)
securerandom (0.4.1)
sqlite3 (2.9.0 x86_64-darwin)
timeout (0.6.0)
tzinfo (2.0.6)
uri (1.1.1)
```

# テーブル操作
DB(今回は Sqlite3)内のテーブルと接続しデータの入出力を行う。

ファイル構成(`sample`以下)は下記とする。

* Gemfile
* models.rb (後でモデルクラスを追加する)
* db/sample.sqlite3
* config/database.yml

## DB の準備

`users`テーブルを作成する。
```shell
$ mkdir db
$ cd db
$ sqlite3 sample.sqlite3

# 以下 sqlite 内
sqlite> create table users(id integer primary key autoincrement, name varchar(255), age integer);
sqlite> .quit

$ cd ..
```

## IRB で `users` テーブルへ接続

```shell
$ bundle exec irb
> require "active_record"
> ActiveRecord::Base.establish_connection(adapter: "sqlite3", database: "db/sample.sqlite3")

# 接続モデル(User)を定義
> class User < ActiveRecord::Base; end;

# データを追加
> User.create(name: "shimajiro", age: 47)
 => #<User:0x000000010d99adf0 id: 1, name: "shimajiro", age: 47>

# データを確認
> User.first
 => #<User:0x000000010dedf3d8 id: 1, name: "shimajiro", age: 47>

> quit
```

## DB を確認

Sqlite3 にデータが追加されている事を確認。
```shell
$ sqlite3 db/sample.sqlite3
sqlite> select * from users;
1|shimajiro|47
```

## Ruby ファイルでデータを確認

models.rb
```ruby
require "active_record"

# 接続の確立
ActiveRecord::Base.establish_connection(adapter: "sqlite3", database: "db/sample.sqlite3")

class User < ActiveRecord::Base
end

# 最初の 1 件を表示
pp User.first
```

DB に接続してデータを取得。
```shell
$ bundle exec ruby models.rb
#<User:0x0000000103ff2a90 id: 1, name: "shimajiro", age: 47>
```

## config ファイルに DB 設定を記載

`config/database.yml` ファイルを追加し、`models.rb` から当該 yaml ファイルを読み込む。

config/database.yml
```yaml
development:
  adapter: sqlite3
  database: db/sample.sqlite3
```

models.rb
```ruby
require "active_record"
require "yaml"

# 接続の確立
db_config = YAML::load_file("config/database.yml")
ActiveRecord::Base.establish_connection(db_config["development"])

class User < ActiveRecord::Base
end

# 最初の 1 件を表示
pp User.first
```

DB に接続してデータを取得。
```shell
$ bundle exec ruby models.rb
#<User:0x000000010f7e0fa8 id: 1, name: "shimajiro", age: 47>
```

# Migration

`sample` ディレクトリ直下に migration ファイルを追加して DB の新規作成と削除を簡単に実施できるようにする。

migrations.rb
```ruby
require "active_record"
require "yaml"

db_config = YAML::load_file("config/database.yml")
ActiveRecord::Base.establish_connection(db_config["development"])

class CreateUsers < ActiveRecord::Migration[8.1]
  def change
    create_table :users do |t|
      t.string :name
      t.integer :age
      t.timestamps
    end
  end
end
```

```shell
$ bundle exec irb
> require "./migrations.rb"

# テーブルの削除
> CreateUsers.migrate(:down)
==  CreateUsers: reverting ====================================================
-- drop_table(:users)
   -> 0.0118s
==  CreateUsers: reverted (0.0158s) ===========================================

# テーブルの作成
> CreateUsers.migrate(:up)
==  CreateUsers: migrating ====================================================
-- create_table(:users)
   -> 0.0010s
==  CreateUsers: migrated (0.0011s) ===========================================

> quit
```

# Rake

`sample` ディレクトリ直下に `rakefile` を作成する。

rakefile
```ruby
namespace :db do
  require "active_record"
  require "yaml"

  # 接続
  db_config = YAML::load_file("config/database.yml")
  ActiveRecord::Base.establish_connection(db_config["development"])

  namespace :migrate do
    require "./migrations.rb"

    task :up do
      CreateUsers.migrate(:up)
    end

    task :down do
      CreateUsers.migrate(:down)
    end
  end

  task :console do
    require "irb"
    require "./models.rb"

    ARGV.clear
    IRB.start
  end
end
```

rake を通してテーブルの作成・削除を行う。
```shell
# テーブル削除
$ bundle exec rake db:migrate:down
==  CreateUsers: reverting ====================================================
-- drop_table(:users)
   -> 0.0060s
==  CreateUsers: reverted (0.0109s) ===========================================

# テーブル作成
$ bundle exec rake db:migrate:up
==  CreateUsers: migrating ====================================================
-- create_table(:users)
   -> 0.0079s
==  CreateUsers: migrated (0.0079s) ===========================================
```

rake を通して DB 接続用の irb 実行を実施する。
```shell
$ bundle exec rake db:console

# データを確認
> User.all
 => []

# データを追加
> User.create(name: "hoge", age: 999)
 => #<User:0x000000011062d020 id: 1, name: "hoge", age: 999, created_at: "2026-01-03 11:50:50.390068000 +0000", updated_at: "2026-01-03 11:50:50.390068000 +0000">

# データの追加を確認
> User.all
 => [#<User:0x000000011113e888 id: 1, name: "hoge", age: 999, created_at: "2026-01-03 11:50:50.390068000 +0000", updated_at: "2026-01-03 11:50:50.390068000 +0000">]
```


# 参考

* [Ruby ActiveRecord (without Rails) Tutorial](https://www.devdungeon.com/content/ruby-activerecord-without-rails-tutorial)
* [Ruby Rake Tutorial](https://www.devdungeon.com/content/ruby-rake-tutorial)