nginx経由で jenkins にアクセス出来るようにする。

```sh
sudo apt-get update
sudo apt-cache show nginx
sudo apt-get install nginx
sudo apt-get install nginx-doc

sudo ufw allow http
sudo ufw status

sudo vim /etc/nginx/sites-available/default
sudo vim /etc/default/jenkins

sudo service jenkins restart
sudo service nginx restart
```

```
        location /jenkins {
                proxy_pass http://www9116ue.sakura.ne.jp:8080;
        }
```nginx
