## Bower
### インストール

```
brew install node
npm install -g bower
bower -v
```

### bower init で bower.json を作成
```
bower init
```
色々聞かれるのでこたえる

### bower install
bower install で bower_components以下にライブラリがインストールされる
jquery をインストールする場合
```
bower install jquery
```

`--save` オプションでbower.json に依存するライブラリが書き込まれる
```
bower install jquery --save
bower install vue --save
```

参考: http://arata.hatenadiary.com/entry/2014/04/24/230703