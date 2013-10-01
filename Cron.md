## cron の設定

```bash
# .---------------- Minute (0 - 59)
# |  .------------- Hour   (0 - 23)
# |  |  .---------- Day of month (1 - 31)
# |  |  |  .------- Month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- Day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  *  command to be executed (Example: cd ~/current && bundle exec ruby your_cron.rb )
```

参考: http://info.sqale.jp/?eid=17