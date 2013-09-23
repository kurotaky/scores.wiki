## jenkins とか nginx の設定とか

### nginx 経由で jenkins にアクセス出来るようにする。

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

/etc/nginx/sites-available/default
```nginx
        location /jenkins {
                proxy_pass http://ci.example.com:8080;
        }
```

`--prefix=/jenkins` を JENKINS_ARGS に追加

/etc/default/jenkins
```sh
JENKINS_ARGS="--prefix=/jenkins --webroot=$JENKINS_RUN/war --httpPort=$HTTP_PORT"
```


#### 参考URL
* http://d.hatena.ne.jp/okinaka/20111116/1321445079
* http://www.kyamada.com/51
* https://sites.google.com/site/xpjugwestt/theme/play/setup-full