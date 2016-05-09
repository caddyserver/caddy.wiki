### systemd

It is assumed that:

* system user/group "caddy" exists
* caddy binary is located at /opt/caddy/caddy
* if applicable, caddy binary can bind to low ports (e.g. `sudo setcap 'cap_net_bind_service=+ep' /opt/caddy/caddy`)
* caddy user has rights to execute /opt/caddy/caddy
* Caddyfile is located at /etc/caddy/Caddyfile
* caddy user has read rights to /etc/caddy/Caddyfile
* caddy user has write rights to /var/run/caddy/
* if applicable, caddy user has write rights to any log files generated as specified in the Caddyfile

```
vi /etc/systemd/system/caddy.service
```

```
[Unit]
Description=Caddy Web Server
Documentation=https://caddyserver.com/docs
After=network.target

[Service]
User=caddy
LimitNOFILE=4096
ExecStart=/opt/caddy/caddy -agree=true -conf=/etc/caddy/Caddyfile -pidfile=/var/run/caddy/caddy.pid -log=stderr
PIDFile=/var/run/caddy/caddy.pid
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```
chmod 644 /etc/systemd/system/caddy.service
systemctl enable caddy.service
systemctl start caddy.service
systemctl status caddy.service
```

### FreeBSD rc.d

Example for an init script on FreeBSD: https://gist.github.com/dprandzioch/f3a0bc4ebde3efd5c2a4