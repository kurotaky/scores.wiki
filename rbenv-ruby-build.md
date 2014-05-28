## ruby-build と rbenv で最新版のRubyをインストール
### Homebrewでruby-buildをupgrade
--HEADを指定しないと本家のformulaが上がっていないとインストールできない。(今回はRuby2.1.2が無かった)
```
brew upgrade --HEAD ruby-build
```

## Rubyをrbenvでインストール
```
rbenv install 2.1.2
```