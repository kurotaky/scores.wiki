## Herokuコマンド

### インストール
ここからダウンロードしてインストールする
* https://toolbelt.heroku.com/

### publickeyの登録
`heroku keys:add ~/.ssh/id_rsa.pub`


### herokuにアプリ作成してリリースするまで
```
heroku create
git push heroku master
heroku run rake db:migrate
heroku open
```