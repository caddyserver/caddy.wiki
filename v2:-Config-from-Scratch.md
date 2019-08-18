An empty config does nothing:

```json
{}
```

This is an empty HTTP server, which responds on port 80 to any host, but with an empty response:

```json
{
	"apps": {
		"http": {
			"servers": {
				"myserver": {
					"listen": [":80"]
				}
			}
		}
	}
}
```

This is a static file server out of the the `/var/www` directory:

```json
{
	"apps": {
		"http": {
			"servers": {
				"myserver": {
					"listen": [":80"],
					"routes": [
						{
							"handle": [{
								"handler": "file_server",
								"root": "/var/www"
							}]
						}
					]
				}
			}
		}
	}
}
```

And this is the same, but with automatic HTTPS (notice that we now serve on the HTTPS port; any port will do, as long as it's not the HTTP port):

```json
{
	"apps": {
		"http": {
			"servers": {
				"myserver": {
					"listen": [":443"],
					"routes": [
						{
							"match": [{"host": ["example.com"]}],
							"handle": [{
								"handler": "file_server",
								"root": "/var/www"
							}]
						}
					]
				}
			}
		}
	}
}
```

The reason this particular config gets automatic HTTPS is because the host matcher informs Caddy which hostnames to manage certificates for.


The following is a simple http reverse proxy, with automatic https disabled:
```json
{
	"apps": {
		"http": {
			"servers": {
				"example": {
					"listen": ["127.0.0.1:80"],
					"routes": [
						{
							"match":[{"host":["a.myhost.com"]}],
							"handle": [
								{
									"handler": "reverse_proxy",
									"upstreams": [
										{
											"host": "http://localhost:8080"
										}
									]
								}
							]
						},
						{
							"match":[{"host":["b.myhost.com"]}],
							"handle": [
								{
									"handler": "reverse_proxy",
									"upstreams": [
										{
											"host": "http://localhost:3000"
										}
									]
								}
							]
						}
					],
					"automatic_https":{
						"disable": true
					}
				}
			}
		}
	}
}
```
