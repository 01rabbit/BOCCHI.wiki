## Mattermostの設定

1. 認証→利用登録より「オープンサーバーを有効にする」を有効にするに変更。これユーザーを追加できるようになる。  
   ![2023-10-25 21 09 54](https://github.com/01rabbit/BOCCHI/assets/16553787/3c5156d8-a31a-47ed-9d59-91f74cd8cf68)  
2. 「Botアカウントの作成を有効にする」を有効にする。Botアカウントの作成ができるようになる。  
   ![2023-10-25 22 22 31](https://github.com/01rabbit/BOCCHI/assets/16553787/a2060df6-2c3f-4a7f-a413-45baf432de0c)

### Botアカウントの設定

1. 統合機能より「Botアカウント」を選択  
   ![2023-10-25 22 22 55](https://github.com/01rabbit/BOCCHI/assets/16553787/90cf6d02-b8b6-4dec-ba9c-0a84085aab5a)
2. 右角の「Botアカウントを追加する」を選択  
   ![2023-10-25 22 23 02](https://github.com/01rabbit/BOCCHI/assets/16553787/ff41494c-5939-4b0a-89ad-49950f175cd3)
3. パラメータを設定しBotアカウントを追加。ここで表示されるトークンをコピーし「service.ini」ファイルに登録  
   ![2023-10-25 22 24 25](https://github.com/01rabbit/BOCCHI/assets/16553787/cb0d466d-f5bf-4826-8a4d-543658e7a624)

### Botとの通信がうまく行かない場合

「信頼されていない内部通信を許可する」の項目に「0.0.0.0」を入力
![2023-10-25 22 34 38](https://github.com/01rabbit/BOCCHI/assets/16553787/6d52a1e4-16d5-4287-9041-6e905c8c9a88)

## コマンドラインでのボットとの接続確認

- Botアクセストークン: `i3kjhoc6k3fzuqsdejquhr5bwr`
- Channel_ID: `5zeseysurpbudp114wgs7zsosa`

``` shell
curl -i -X POST -H 'Content-Type: application/json' -d '{"channel_id":"5zeseysurpbudp114wgs7zsosa", "message":"This is a message from a bot"}' -H 'Authorization: Bearer i3kjhoc6k3fzuqsdejquhr5bwr' http://127.0.0.1/api/v4/posts
```
