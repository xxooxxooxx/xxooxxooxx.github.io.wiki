### captcha
+ Install
```
apt install gsfonts imagemagick --no-install-recommends
```

+ ejabberd.yml
```
.
hosts:
  - "example.com"
captcha_cmd: "/opt/ejabberd-20.07/lib/ejabberd-20.07/priv/bin/captcha.sh"
.
listen:
  -
    port: 5666
    ip: "::"
    module: ejabberd_http
    tls: true
    request_handlers:
      .
      "/captcha": ejabberd_captcha
      .
.
```
