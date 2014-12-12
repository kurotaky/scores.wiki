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
* [better_errors](https://github.com/charliesome/better_errors)

### マイグレーション
#### カラム追加
```
bin/rails g migration AddOrderNumberToContracts order_number:string 
```