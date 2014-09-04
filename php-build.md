## phpenvとphp-buildで複数バージョンのPHPを使用する

### PHPのバージョンを確認
```
php-build --definitions
```

### PHPをビルドする
```
php-build 5.6.0 ~/.phpenv/versions/5.6.0
```

### バージョン確認
```
phpenv versions
```

### インストール
brewでいれた

```
brew install phpenv
brew install --HEAD php-build
```

### configure_optionを追加してビルド
--enable-intl オプションを追加したい場合

5.6.0の場合
```
vim /usr/local/Cellar/php-build/HEAD/share/php-build/definitions/5.6.0
```

以下の行を追加
```
configure_option "-enable-intl --with-icu-dir=$(brew --prefix icu4c)"
```