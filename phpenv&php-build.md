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