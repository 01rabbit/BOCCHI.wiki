## リモート接続の許可

server.iniが作られた場所によって異なる

``` shell
vim .faraday/config/server.ini 
```

``` shell
sudo vim /root/.faraday/config/server.ini
```

``` vim
[faraday_server]
port = 5985
(以下の行を)
bind_address = localhost
(以下に変更)
bind_address = 0.0.0.0
```
