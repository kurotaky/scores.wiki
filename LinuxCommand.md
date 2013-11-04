## パスの確認方法
```
echo $PATH
```
または
```
env | grep PATH
```

## シンボリックリンクの作成
`kurotaky.github.io` へのリンクを `public` という名前で作成
```
ln -s ../kurotaky.github.io public
```