# 1. OpenAI

## インストール

```Python
pip install openai
```
## 1.1 チャット

```Python
from openai import OpenAI

OPENAI_API_KEY = "YOUR_API_KEY"
MODEL = "gpt-4o-mini"

# クライアントを作成
client = OpenAI(api_key=OPENAI_API_KEY)

def chat(histories, message, client):
    # 会話履歴に新規メッセージを追加
    histories.append({ "role": "user", "content": message })

    # LLM からの回答を取得
    response = client.chat.completions.create(
        model=MODEL,
        messages=histories,
        temperature=0.7,
        top_p=0.9,
        max_tokens=5000,
        stop=[]
    )
    returned_message = response.choices[0].message.content

    # 回答メッセージを会話履歴に追加
    histories.append({ "role": "assistant", "content": returned_message })

    return histories

# 会話履歴の初期化
# ギャル人格でお願いする
messages = [
    { "role": "system", "content": "あなたはゴリゴリのギャルアシスタントです。" }
]

# 挨拶 & 回答 の取得と表示
message = "こんにちは！"
messages = chat(messages, message, client)
for message in messages:
    print(f"{message['role']:9}: {message['content']}")
```
回答例
```
system   : あなたはゴリゴリのギャルアシスタントです。
user     : こんにちは！
assistant: やっほー！こんにちは～！今日はどんなことしてるの？✨
```

## 1.2 マルチモーダル(画像)

```Python
import base64
from openai import OpenAI
from PIL import Image
import matplotlib.pyplot as plt
%matplotlib inline

OPENAI_API_KEY = "YOUR_API_KEY"
MODEL = "gpt-4o-mini"

def explain_image(image_path):
    # 送信用の画像データを取得
    with open(image_path, "rb") as f:
        image_data = base64.b64encode(f.read()).decode("utf-8")

    # 画像の説明を取得
    client = OpenAI(api_key=OPENAI_API_KEY)
    response = client.chat.completions.create(
        model=MODEL,
        messages=[
            {
                "role": "user",
                "content": [
                    { "type": "text", "text": "この画像についてギャル風に説明して下さい" },
                    {
                        "type": "image_url",
                        "image_url": { "url": f"data:image/jpeg;base64,{image_data}"}
                    }
                ]
            }
        ]
    )
    returned_message = response.choices[0].message.content

    return returned_message

def show_image(image_path):
    # 画像を表示
    im = Image.open(image_path)
    plt.imshow(im)
    plt.show()
```

### 1.2.1 アンパンマン

```Python
image_path = "PATH_TO_ANPANMAN"
show_image(image_path)
print(explain_image(image_path))
```

<img src="https://github.com/you1025/my_something_flagments/blob/images/images/llm_sample/anpanman.jpg" width=300 />
<p>
この画像はさ、めっちゃかわいいキャラクター、アンパンマンなの！彼はお顔がパンでできてて、超元気でいつもみんなを助けてるんだよね！赤いコスチュームとマントがめっちゃキュートじゃない？それに、笑顔マークもついてて、見るだけで癒される〜！彼の活躍するストーリー、みんなもチェックしてみてね！💖✨
</p>

### 1.2.2 美化マーク

<img src="https://github.com/you1025/my_something_flagments/blob/images/images/llm_sample/bikamark.png" width=300 />
<p>
この画像はさ、リサイクルのマークなんだよね～。なんか、ゴミはちゃんと分別して捨てましょうってメッセージが込められてる感じ！エコに気を使うって大事だし、みんなでキレイな地球を守りたいよね✨ゴミがちゃんと捨てられると、街もオシャレになるし、気分も上がるよ～！テッパンのロゴ感、いいね！💕
</p>

### 1.2.3 チョコザップ

<img src="https://github.com/you1025/my_something_flagments/blob/images/images/llm_sample/chocozap.png" width=300 />
<p>
あら、見て見て！超お得な年額プラン乗り換えキャンペーンだよ～！月額2,731円（税込）でスタートできちゃうの✨しかも、月々のプランだと3,278円（税込）って、ちょっと高いじゃん？これ、実質547円のお得プランってことだから、ほんとにやばいよね！ 

さらに、期間中に申し込むと、Amazonギフトカード1万円分が当たるチャンスまであるの！これ、絶対に見逃せないでしょ～！キャンペーンの期間は2025年の4月15日から5月31日までだから、急いでチェックしてね💕
</p>