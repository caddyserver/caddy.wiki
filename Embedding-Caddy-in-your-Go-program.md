You can use Caddy as a library in your Go program. This is useful if your Go app needs more than just Go's basic static file server or reverse proxy. You can even take advantage of Caddy's graceful restart functionality when you need to reload your program.

You just need the [caddy](https://godoc.org/github.com/mholt/caddy/caddy) package. The godoc has instructions.

If you don't want to craft a raw Caddyfile string, you can use the [caddyfile](https://godoc.org/github.com/mholt/caddy/caddy/caddyfile) package to convert between that and a JSON representation of the tokens. It's lightly structured and very easy to manipulate with code, rather than dealing with parsing a raw string.

Here's a basic example:

```go
caddy.AppName = "Sprocket"
caddy.AppVersion = "1.2.3"

// Always load the Caddyfile with this function. It ensures
// the Caddyfile is properly loaded after restarts.
caddyfile, err := caddy.LoadCaddyfile(myLoader)
if err != nil {
	log.Fatal(err)
}

err = caddy.Start(caddyfile)
if err != nil {
	log.Fatal(err)
}

// Start() only blocks until the servers have started.
// Wait() blocks until the servers have stopped.
caddy.Wait()
```

You can also restart Caddy:

```go
// On Unix systems, this spawns a new process and kills the
// current one! That's how we get graceful reloads.
// To use same Caddyfile, just pass in nil.
err = caddy.Restart(newCaddyfile)
if err != nil {
	log.Fatal(err)
}
```


Or stop it:

```go
err = caddy.Stop()
if err != nil {
	log.Fatal(err)
}
```

Please be sure to refer to the godoc for the caddy package for up-to-date information. Good luck!