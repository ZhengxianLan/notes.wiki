Welcome to the notes wiki!
- apt代理
 vi /etc/apt/apt.conf.d/proxy.conf
```
Acquire::http::Proxy "http://127.0.0.1:8444";
Acquire::https::Proxy "http://127.0.0.1:8444";
```
- docker代理
vi /etc/default/docker