## rails コマンド
### デバッグ
```
# コントローラーでは
logger.debug(@users)

Rails.logger.debug(@users)
```

@usersをわかりやすく表示する
```
@users.inspect
```

#### 便利gem
* (better errors)[https://github.com/charliesome/better_errors]