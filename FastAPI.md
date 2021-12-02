# インストール

- [conda-forge/packages/fastapi](https://anaconda.org/conda-forge/fastapi)
- [conda-forge/packages/uvicorn](https://anaconda.org/conda-forge/uvicorn)

# アプリケーションの実行

## main.app

下記を参考に GET メソッドを受け取る `main.py` を作成する。  
python の dict を返すようにすると JSON で結果が返却される。

```Python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/hello")
def hello():
    return { "message": "Hello, World!" }
```

## Uvicorn

`uvicorn` を起動する。  
`--reload` オプションを指定すると再起動なしでコードの変更が反映されるようになる。

カレントディレクトリに `main.py` が存在する場合は下記でよいが、
カレントディレクトリの `hoge` ディレクトリ配下に `main.py` が存在する場合は `hoge.main:app` を指定する必要がある事に注意。

```Shell
$ uvicorn main:app --reload
INFO:     Will watch for changes in these directories: ['/Users/shimajiro/prog/python/fastapi_sample']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [2414] using statreload
INFO:     Started server process [2416]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

## API の呼び出し

```Shell
$ curl -X GET localhost:8000/hello
{"message":"Hello, World!"}
```

# パラメータおよびデータの指定

## パスパラメータ

URL の一部をパラメータとして取得する。

```Python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/hello/{name}")
def hello(name: str):
    return { "message": f"Hello, {name}!" }
```

```Shell
$ curl localhost:8000/hello/shimajiro
{"message":"Hello, shimajiro!"}
```

### パラメータ未指定の場合

単純に存在しない URL を指定した事になる。

```Shell
$ curl localhost:8000/hello/
{"detail":"Not Found"}
```

## クエリパラメータ

パスパラメータでない引数は自動的にクエリパラメータとして解釈される。

```Python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/hello")
def hello(name: str):
    return { "message": f"Hello, {name}!" }
```

```Shell
$ curl "http://localhost:8000/hello?name=shimajiro"
{"message":"Hello, shimajiro!"}
```

### パラメータ未指定の場合

必須項目が未指定というエラーが返る。

```Shell
$ curl "http://localhost:8000/hello"
{"detail":[{"loc":["query","name"],"msg":"field required","type":"value_error.missing"}]}
```

### パラメータ未指定への対応

`typing::Optional` を用いて未指定を可能とする。  
未指定のままで良い場合は下記のようにデフォルト値として `None` を指定するが、これ以外の文字列を設定する事も可能。

```Python
# main.py
from fastapi import FastAPI
from typing import Optional

app = FastAPI()

@app.get("/hello")
def hello(name: Optional[str] = None):
    return { "message": f"Hello, {name}!" }
```

未指定の場合でもエラーにならず `None` が指定されている。  
文字列として `"Hello, None!"` と表記されているのは python の仕様で `f"{None}"` により `"None"` 文字列が生成される事による。

```Shell
$ curl "http://localhost:8000/hello"
{"message":"Hello, None!"}
```

## リクエストボディ

下記に記載するように `FastAPI::Body` と `Pydantic::BaseModel` を用いた 2 通りの方法が存在する。

`@app.post` により POST メソッドを指定している事に注意。

### FastAPI::Body

リクエストボディに特定の型を指定しない。

```Python
# main.py
from fastapi import FastAPI, Body

app = FastAPI()

@app.post("/send")
def receive(body: dict = Body(...)):
    return body["message"]
```

```Shell
$ curl -X POST -H "Content-Type: application/json" --data '{"message": "Hello, World!"}' localhost:8000/send
"Hello, World!"
```

#### データ未送信の場合

おこられる。

```Shell
$ curl -X POST -H "Content-Type: application/json" localhost:8000/send
{"detail":[{"loc":["body"],"msg":"field required","type":"value_error.missing"}]
```

### Pydantic::BaseModel

リクエストボディに特定の型を指定する。  
必須項目の指定や細かい指定が可能でこちらの方が高機能。

```Python
# main.app
from fastapi import FastAPI
from pydantic import BaseModel

class Data(BaseModel):
  message: str

app = FastAPI()

@app.post("/send")
def receive(data: Data):
    return data.message
```

```Shell
$ curl -X POST -H "Content-Type: application/json" --data '{"message": "Hello, World!"}' localhost:8000/send
"Hello, World!"
```

#### Field による制約の付与

`pydantic::Field` を用いてリクエストボディの項目ごとに制約を追加する事ができる。  
下記は `Data::message` 項目に最小文字数の制約を追加し、空文字の送付を弾いている。

```Python
from fastapi import FastAPI
from pydantic import BaseModel, Field

class Data(BaseModel):
  message: str = Field(min_length=1)

app = FastAPI()

@app.post("/send")
def receive(data: Data):
    return data.message
```

`message` に空文字を指定するとちゃんとエラーになる。

```Shell
$ curl -X POST -H "Content-Type: application/json" --data '{"message": ""}' localhost:8000/send
{"detail":[{"loc":["body","message"],"msg":"ensure this value has at least 1 characters","type":"value_error.any_str.min_length","ctx":{"limit_value":1}}]}
```

# バックグラウンド処理

# Cloud Run へのデプロイ