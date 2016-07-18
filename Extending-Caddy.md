**[Join the Caddy Community Forum](https://forum.caddyserver.com) to chat with other Caddy developers!**

Caddy can be extended with _plugins_.

Plugins are flexible ways to add missing functionality to Caddy. Plugins can:

- Implement an entire server type (HTTP, for instance)
- Customize how the Caddyfile is loaded
- Run functions when servers are started, restarted, or stopped (including background services / goroutines)
- Define new directives for the Caddyfile
- Wire up ACME DNS challenge solvers for your favorite DNS providers

Notice that Caddy's HTTP server is a _plugin_. Caddy's advanced TLS features are _plugins_. The different ways Caddy loads the Caddyfile are all _plugins_. And every single directive you type into the Caddyfile is a _plugin_.


## How to Write a Caddy Plugin

There are different types of plugins, but the process of creating and registering one is the same.

Start a new Go package with an init function. Then register your plugin. The registration function you use depends on the kind of plugin:

```go
import "github.com/mholt/caddy"

func init() {
	// register a "generic" plugin, like a directive/middleware
	caddy.RegisterPlugin("name", myPlugin)

	// register a plugin that can load the Caddyfile when Caddy starts
	caddy.RegisterCaddyfileLoader("name", myLoader)

	// register a plugin that implements an entire server type
	// for use with Caddy
	caddy.RegisterServerType("name", myServerType)
}
```

Every plugin must have a name, and, when applicable, the name must be unique for that server type.

To plug your plugin into Caddy, import it. This is usually done in [run.go](https://github.com/mholt/caddy/blob/master/caddy/caddymain/run.go):


```go
import _ "your/plugin/package/path/here"
```


### Specific Instructions

Learn how to write a specific kind of Caddy plugin.

- [A new directive for the Caddyfile](https://github.com/mholt/caddy/wiki/Writing-a-Plugin:-Directives)
- [A middleware for the HTTP server](https://github.com/mholt/caddy/wiki/Writing-a-Plugin:-HTTP-Middleware)
- [A different way to load the Caddyfile](https://github.com/mholt/caddy/wiki/Writing-a-Plugin:-Caddyfile-Loader)
- [An entire server type](https://github.com/mholt/caddy/wiki/Writing-a-Plugin:-Server-Type)
- [A DNS provider for ACME's DNS challenge](https://github.com/mholt/caddy/wiki/Writing-a-Plugin:-DNS-Provider)


**Don't forget: the best documentation is the [godoc](https://godoc.org/github.com/mholt/caddy) and the code itself!**


## Adding Your Plugin to the Caddy Web Site

[Follow these instructions](https://github.com/mholt/caddy/wiki/Publishing-a-Plugin-to-the-Download-Page) to add your plugin to the Caddy download page.