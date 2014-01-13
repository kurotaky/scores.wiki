## Herokuコマンド

### インストール
ここからダウンロードしてインストールする
* https://toolbelt.heroku.com/

### publickeyの登録
```
heroku keys:add ~/.ssh/id_rsa.pub
``` 
### アプリ作成
```
heroku create
git push heroku master
heroku run rake db:migrate
heroku open
```