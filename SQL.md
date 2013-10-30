## Insert
### accounts の account_id を entries の account_id に insert

```sql
insert into entries(account_id) select account_id from accounts where type = 5;
```

## テーブルの情報をチェック
### show create table
```sql
show create table users\G
```

## Dump
### mysqldump
```sql
mysqldump -u username -p database_name users > users_`date +%Y%m%d-%H%M%S`.sql
```

### import
```sql
mysql -u root -p --default-character-set=euc-jp hogehoge_db < dump.sql
```

## 参考URL
### 外部キー制約
* http://dev.mysql.com/doc/refman/4.1/ja/innodb-foreign-key-constraints.html