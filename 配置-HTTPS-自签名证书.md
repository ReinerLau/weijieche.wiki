生成 ssl.key 文件

```shell
openssl genrsa -out ssl.key 4096
```

生成 ssl.csr 文件

```shell
openssl req -new -key ssl.key -out ssl.csr
```

生成 ssl.crt 文件

```shell
openssl x509 -req -days 365 -in ssl.csr -signkey ssl.key -out ssl.crt
```

nginx 配置

```plaintext
server {
    listen 443 ssl;
    server_name  localhost;

    ssl_certificate /root/ssl/ssl.crt;
    ssl_certificate_key /root/ssl/ssl.key;
}
```

Dockfile 配置

```plaintext
FROM nginx

COPY dist /usr/share/nginx/html

COPY ssl.crt /root/ssl/ssl.crt
COPY ssl.key /root/ssl/ssl.key

COPY index.conf /etc/nginx/conf.d/default.conf
```
