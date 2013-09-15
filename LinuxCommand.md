## パスの確認方法
```
echo $PATH
```
または
```
env | grep PATH
```

## rsync と scp
### rsync
カレントディレクトリの zip ファイルをリモートのディレクトリに rsync する
```
rsync -av ./mameblo.zip username@www.mameblo.com:/tmp/hoge
```


### scp
heteml に scp する場合
```
scp -r -P 2222 ./mameblo.zip username@ssh***.heteml.jp:/home/sites/heteml/users/u/s/e/username/web/
```

## DNS関連
### dig
`dig` コマンドでANSWER SECTION　を表示
```
dig +noall +answer mo-fu.org
```


## シンボリックリンクの作成
`kurotaky.github.io` へのリンクを `public` という名前で作成
```
ln -s ../kurotaky.github.io public
```