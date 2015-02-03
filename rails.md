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

#### デフォルト値追加
generate後に以下のように追加する。
```ruby
class AddCradleToRouters < ActiveRecord::Migration
  def change
    add_column :routers, :cradle, :integer, default: 0
  end
end
```

### カラムの位置を指定
phoneカラムの隣に作成
```ruby
class AddMobilePhoneToUsers < ActiveRecord::Migration
  def change
    add_column :users, :mobile_phone, :string, after: :phone
  end
end
```