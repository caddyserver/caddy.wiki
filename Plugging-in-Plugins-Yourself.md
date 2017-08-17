You can build Caddy from source and plug in plugins without having to use the build server. You just need [Go installed](https://golang.org/doc/install). Then get this repo by running:

```bash
$ go get github.com/mholt/caddy/caddy
```

It will be saved in a subfolder of `$GOPATH/src`. (Default GOPATH is `$HOME/go`).

Simply open `caddy/caddymain/run.go` and add an import at the top of the file, to the package of the plugin you're installing:

```go
	// This is where other plugins get plugged in (imported)
	_ "your/plugin/package/path/here"
```

For example, to plug in the http.git plugin:


```go
	_ "github.com/abiosoft/caddy-git"
```

Then on the command line in that same folder, run:

```bash
$ ./build.bash
```

This bash script preserves version information. But on Windows:

```bash
go build
```

will have to do. The custom binary will be saved in that folder as `caddy` which you can run.