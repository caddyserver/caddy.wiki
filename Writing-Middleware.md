This page describes how to write middleware for Caddy, which adds to its capabilities when serving requests. You should know Go and be familiar with its [net/http](https://golang.org/pkg/net/http) package. It may help to have written at least a simple web app before or have a basic understanding of how middleware works in general.

Caddy's middleware packages are independent and can be used in any Go program. Keep that in mind when writing middleware: it doesn't have to be just for Caddy.

## The `middleware` Package

Caddy has defined [a few important types](http://godoc.org/github.com/mholt/caddy/middleware) in its middleware package. The two that you will need to implement are middleware.Handler and middleware.Middleware. Take a quick look at their documentation; it will help.

## Basic Handler

middleware.Handler is an interface exactly like http.Handler, except that the ServeHTTP method returns `(int, error)`. The int is the HTTP status code to respond with, and the error is an error that should be handled and/or logged. Read the godoc for more details about these return values. This method signature follows [a recommendation from the Go Blog](http://blog.golang.org/error-handling-and-go) for error handling related to middleware.

Handlers are usually a struct with at least one field, the next Handler in the chain:

```go
type MyHandler struct {
	Next middleware.Handler
}
```

It must also implement the middleware.Handler interface. We do this by adding a method called ServeHTTP and two one-liners called GetNext and SetNext. This example just passes the request to the next Handler in the chain:

```go
func (h *MyHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) (int, error) {
	return h.Next.ServeHTTP(w, r)
}
```

That's all there is to it. Put your middleware logic in the ServeHTTP method, and add any properties that your middleware may need to access to the struct type you defined your middleware to be.

Be careful of race conditions -- avoid state whenever possible and use the Go race detector!

## Return Values and Writing Responses

Oh yes, those pesky return values on `ServeHTTP()`. You read the documentation so you already know what they mean. But what does that imply for the behavior of your middleware?

Basically, return a status code only if you did NOT write to the response body. If you DO write to the response body, return a status code of 0. Return an error value if your middleware encountered an error that you want logged. It is common to return an error status and an error value together, so that the error handler up the chain can write the correct error page.

The returned status code is not logged directly; rather, it tells middleware higher up the chain what status code to use if/when the response body is written. Again, return a 0 status if you've already written a body!

The returned error value is used primarily for logging server-side. You should NOT handle errors (other than by returning) in your own middleware unless it is specifically designated as an error handler. Caddy already has special error handling middleware to do this for you.

It is common and correct, upon writing a successful (200 OK) response with a body, to `return 0, nil`. Sometimes, you may return an error status but no error value, for example, `return http.StatusNotFound, nil`. This tells other middleware that you want to write a 404 status code but there is no need to log an error. Conversely, you may also `return 0, err` if you already wrote an error message to the response but still want the error logged (useful when writing JSON APIs).


## Integrating with Caddy

Now that your general-purpose middleware handler is working, it's time to integrate it with Caddy. Caddy parses middleware configuration out of a configuration file, so Caddy provides a parse facility for you to easily set up your middleware based on what the user typed in the text file.

In your package, create a `Setup` function which will be used to set up your middleware. It must parse the Caddyfile and fill in values as needed. Caddy will use this when the server starts to chain in the handler, start any necessary services, and get everything running. For example:

```go
// Setup configures a new MyHandler middleware instance.
func Setup(c *setup.Controller) (middleware.Middleware, error) {
	for c.Next() {
		// do parsing
	}

	// Don't create your middleware struct in this function,
	// do it in the return value below.

	return func(next middleware.Handler) middleware.Handler {
		// This function will be called every time the server
		// is started. Create and return your middleware
		// struct here to ensure it gets the latest config.
		return &MyHandler{
			Next: next,
			// ...
		}
	}, nil
}
```

The Controller gives you access to the `*server.Config` and some really helpful parsing utilities to easily get values out of the Caddyfile.

Your middleware type should be able to support multiple invocations, usually called "rules" - for example, a Caddyfile like this:

```
rewrite /foo /bar
rewrite /bar /baz
```

creates just 1 struct but that struct holds 2 rules, for example, in a field like this: `Rules []Rule`.

Once that's all set up, you'll need to register your middleware so Caddy knows about it. You can look in the [caddy/directives.go](https://github.com/mholt/caddy/blob/master/caddy/directives.go) file to see the list of standard directives and think about where in the chain your middleware goes. The ordering is very important, so be sure to get it right! Follow the remaining steps in [Extending Caddy](https://github.com/mholt/caddy/wiki/Extending-Caddy) to learn how to test your middleware and make it available to others.