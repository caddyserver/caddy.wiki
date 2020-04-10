# This page is obsolete.

**Please see [caddyserver/dist](https://github.com/caddyserver/dist) for service and distribution resources.**

---

### systemd

**Please see [github.com/caddyserver/dist/blob/master/init/caddy.service](https://github.com/caddyserver/dist/blob/master/init/caddy.service) for the most recent complete *systemd unit file*.**

You will need __*systemd* version ≥229__.
For example: Ubuntu 16.04, CoreOS 1029.0.0, Debian stretch (9.0), Fedora 29, and later come with that version of *systemd*.

### FreeBSD rc.d

(Not officially supported)

Example for an init script on FreeBSD: https://gist.github.com/dprandzioch/f3a0bc4ebde3efd5c2a4

### Windows

(Not officially supported)

You can use [nssm.cc](https://nssm.cc/) in order to automatically launch, and restart if crashed Caddy.

1. First download both NSSM and Caddy then extract them to c:\myserver\
2. Then install Caddy as a service by entering the following commands in your Terminal:

`c:\myserver\nssm.exe install Caddy c:\myserver\caddy.exe`  
`c:\myserver\nssm.exe set Caddy AppDirectory C:\myserver\`  
`c:\myserver\nssm.exe set Caddy AppParameters -agree=true -log=C:\myserver\Caddylog.log`
Or whatever parameters you need to pass

### Caddy-service

(Not officially supported - v1 only)

You can download Caddy with caddy-service plugin already embedded on it.

1. [Download Caddy](https://caddyserver.com/download) with caddy-service (hook.service option).
2. Install and start Caddy as a service.

`caddy -service install [caddyOptions]`  
`caddy -service start`