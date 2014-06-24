## Insert
### accounts の account_id を entries の account_id に insert

```sql
insert into entries(account_id) select account_id from accounts where type = 5;
```

### 同じテーブルにinsertする
1,2,4,8...と増えていく
```sql
insert into t_table (name) select name from t_table;
```

## Drop
### 複数のカラムを削除
```sql
alter table schema_migrations drop migrated_at, drop fingerprint, drop name;
```
## テーブルの情報をチェック
### show create table
```sql
show create table users\G
```

## Dump
### mysqldump
```sql
mysqldump -u username -p database_name table_name > table_name_`date +%Y%m%d-%H%M%S`.sql
```

```sql
mysqldump --single-transaction db_name table_name > table_`date +%Y%m%d-%H%M%S`.sql
```

### import(トランザクションあり, ujis)
```sql
mysql -u root -p --single-transaction --default-character-set=ujis hogehoge_db < users_20131030-115626.sql
```

## Rename
```sql
rename table old_table to new_table
```

## 参考URL
### 外部キー制約
* http://dev.mysql.com/doc/refman/4.1/ja/innodb-foreign-key-constraints.html

## CSV Load
### select した結果をcsv ファイルに書き出す

```sql
select name from users where users_id = 9696 INTO OUTFILE "/tmp/users_20131106.csv";
```

#### カンマ区切り
```sql
-- カンマで値を区切る
select name from users where users_id = 9696 INTO OUTFILE "/tmp/users_20131106.csv" FIELDS TERMINATED BY ',';
```

### CSVファイルから指定したカラムにデータを読み込む
CSVファイル(カンマ区切り)
```
hogehoge-coupons,
fugafuga-coupons,
```

LOAD DATA INFILE(カンマ区切り)
```
load data infile '/tmp/hogehoge.csv'
into table coupons FIELDS TERMINATED BY ','
(coupon_code);
```

#### 参考
* http://d.hatena.ne.jp/kanonji/20110920/1316492030
* http://c-brains.jp/blog/wsg/10/06/16-101352.php

## index
### explain

```sql
explain select
```

### explain結果の見方
* http://nippondanji.blogspot.jp/2009/03/mysqlexplain.html