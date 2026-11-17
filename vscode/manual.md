# 自分がよく使うアプリ
## Gemini

### 機能一覧＆ショートカット一覧
| **機能名** | それについての解説
|:---:| :---:|
| 文章作成 | メール、記事、企画書、提案書、SNSの投稿文などの下書き作成 |
| 画像生成・編集 | テキストの指示から画像を生成したり、アップロードした画像の編集・修正 |
| 音声会話（Gemini Live | 音声を使ってAIとリアルタイムに対話。スマホのカメラ映像を共有しながら目の前のものについて質問することも可能 |
|
| ** ショートカット|
| ショートカットのキー(例) | 出来ること |
| Alt+G,Option+G | チャットインターフェースに移動 |
| Ctrl+Alt+X,Command+Option+X | 選択コードをGemini Chatへ追加 |
| Alt+F,Option+F | コード変更を完了|
| Ctrl+Alt+X,Command+Option+X | ハイライト中のターミナル内容をGemini Chatへ追加 |
| ↑ / ↓ | 以前のチャットプロンプトを切り替え |
|

#### コードブロック
 ```
 python

 from google import genai

# クライアントの初期化（環境変数 GEMINI_API_KEY が自動で読み込まれます）
client = genai.Client()

# コンテンツの生成
response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="こんにちは！自己紹介をしてください。",
)

print(response.text)
```
``` 
Markdown

python
print("Hello, Gemini!")
```
```
SQL

-- ユーザーテーブルから、アクティブなユーザーの名前とメールアドレスを登録日の新しい順に取得する
SELECT 
    user_name, 
    email, 
    created_at
FROM 
    users
WHERE 
    status = 'active'
ORDER BY 
    created_at DESC
LIMIT 10;
```