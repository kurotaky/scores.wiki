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
rsync -av ./mameblo.zip root@www.mameblo.com:/tmp/hoge
```


### scp