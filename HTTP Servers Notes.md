# Ch.1 Servers
## L3: Project Setup
1.  **Created a GitHub Repository:** Set up a new repository on GitHub (`bootdev-chirpy`) to host and track your project.
    
2.  **Cloned the Repo in WSL:** Cloned the repository onto your local WSL environment and navigated into the project root directory (`~/devops/workspace/bootdev-chirpy`).
    
3.  **Initialized the Go Module:** Ran `go mod init github.com/ahmadawji/bootdev-chirpy` inside the project root to create the `go.mod` file.
    
4.  **Created and Ran `main.go`:** Added `main.go` with `package main` and a `main()` function printing `"Hello, World!"`, then built and ran the program.

## L4: Server
**Building a Basic Web Server in Go**

**Summary**

Go's `net/http` package has everything needed for a production web server. A server needs two things:

-   an _address_ to listen on, like `":3000"` (every network interface, port 3000) or `"localhost:3000"` (local connections only)
    
-   a _handler_ that receives every request
    

`http.ServeMux` is the standard router. It's a handler that looks at each request's path and passes it to the handler registered for that path. A new mux has no routes, so it answers every request with `404 page not found`.

`ListenAndServe` blocks for as long as the server runs. It only returns when something goes wrong, like the port already being in use, so it's common to wrap it in `log.Fatal`.

`http.ListenAndServe(addr, handler)` is a shortcut that builds an `http.Server` for you. Creating the `http.Server` struct yourself lets you set more options, like timeouts.

**Docs**

-   [Servers (net/http overview)](https://pkg.go.dev/net/http#hdr-Servers)
    
-   [http.Server](https://pkg.go.dev/net/http#Server)
    
-   [http.ServeMux](https://pkg.go.dev/net/http#ServeMux)
    

**Examples**

**A server with no routes yet:**

```go
func main() {
	mux := http.NewServeMux()
	log.Fatal(http.ListenAndServe(":3000", mux))
}
```

```sh
curl -i http://localhost:3000/anything
# HTTP/1.1 404 Not Found
# Content-Type: text/plain; charset=utf-8
# X-Content-Type-Options: nosniff
# Date: ...
# Content-Length: 19
#
# 404 page not found
```

**Running `go run .` while another program already uses the port:**

```text
<date> <time> listen tcp :3000: bind: address already in use
exit status 1
```
## L5: Fileservers

A **fileserver** is a simple web server that delivers static files, such as HTML, CSS, JavaScript, and images, from the host machine. The Go standard library provides everything needed to build one:

-   **`http.NewServeMux()`** creates a request router that maps URL paths to handlers.
    
-   **`mux.Handle(pattern, handler)`** registers a handler for a path. Here, `/` catches every request.
    
-   **`http.FileServer(http.Dir("."))`** is a ready-made handler that serves files from the current directory. `http.Dir` converts a filesystem path into the type `FileServer` expects.
    
-   **`http.Server`** runs the mux on a port, and `ListenAndServe()` starts it.
    

**Solution code**

`main.go`:

```go
package main

import (
	"log"
	"net/http"
)

func main() {
	const filepathRoot = "."
	const port = "8080"

	mux := http.NewServeMux()
	mux.Handle("/", http.FileServer(http.Dir(filepathRoot)))

	srv := &http.Server{
		Addr:    ":" + port,
		Handler: mux,
	}

	log.Printf("Serving files from %s on port: %s\n", filepathRoot, port)
	log.Fatal(srv.ListenAndServe())
}
```

`index.html`:

```html
<html>
  <body>
    <h1>Welcome to Chirpy</h1>
  </body>
</html>
```

**How it works**

1.  A request to `http://localhost:8080/` matches the `/` pattern and goes to the file server.
    
2.  The file server maps the URL path onto the directory `.`, so `/` resolves to `index.html`.
    
3.  The file is returned to the browser, which renders the heading.
    

The previous lesson's version created the mux and server but had no handlers. Adding `mux.Handle` is what makes it serve content.

For more detail, see the [Go net/http package docs](https://pkg.go.dev/net/http#FileServer).

## L7: Serving Images

-   **Direct File Mapping:** Go's `http.FileServer` serves files directly based on the directory structure of the underlying file system. The URL path maps directly to the file's path on disk.
    
-   **Index Redirection:** When requesting a directory path (like `/`), the fileserver automatically serves `index.html` from that directory and redirects direct requests for `/index.html` to `/`.
    
-   **Static Asset Serving:** To serve static assets like images, stylesheets, or scripts, you place them into a subdirectory matching the desired URL path (for example, putting `logo.png` inside an `assets/` folder makes it reachable at `/assets/logo.png`).
    
-   **MIME Types and 404s:** The Go standard library automatically handles setting appropriate `Content-Type` headers (such as `image/png`) based on file extensions, and returns a standard `404 Not Found` if a requested path does not exist on disk.

## L9: Custom Handlers
This lesson adds a readiness endpoint (`/healthz`) to the Chirpy server and moves the fileserver to `/app/` so the two don't conflict.

### Handlers are just an interface

`http.Handler` is an interface with one method:

```go
type Handler interface {
	ServeHTTP(ResponseWriter, *Request)
}
```

Any type with a `ServeHTTP(http.ResponseWriter, *http.Request)` method is a handler. That includes a regular struct:

```go
type healthHandler struct{}

func (h healthHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	w.WriteHeader(http.StatusOK)
	w.Write([]byte("OK"))
}

// mux.Handle("/healthz", healthHandler{})
```

The struct satisfies the interface because it has the right method. Go doesn't need an `implements` keyword. A struct like this is useful when the handler needs state, such as a hit counter or a database connection.

### The function handler

For simple cases, you can skip the struct. `mux.HandleFunc` accepts any plain function with the signature `func(http.ResponseWriter, *http.Request)`. It wraps that function in `http.HandlerFunc`, a function type that has a `ServeHTTP` method which just calls the function. So a plain function becomes a handler too.

### Complete solution

```go
package main

import (
	"log"
	"net/http"
)

func main() {
	const filepathRoot = "."
	const port = "8080"

	mux := http.NewServeMux()
	mux.Handle("/app/", http.StripPrefix("/app", http.FileServer(http.Dir(filepathRoot))))
	mux.HandleFunc("/healthz", handlerReadiness)

	srv := &http.Server{
		Addr:    ":" + port,
		Handler: mux,
	}

	log.Printf("Serving files from %s on port: %s\n", filepathRoot, port)
	log.Fatal(srv.ListenAndServe())
}

func handlerReadiness(w http.ResponseWriter, r *http.Request) {
	w.Header().Add("Content-Type", "text/plain; charset=utf-8")
	w.WriteHeader(http.StatusOK)
	w.Write([]byte(http.StatusText(http.StatusOK)))
}
```

The handler does three things, and the order matters:

1.  It sets the `Content-Type` header.
    
2.  It calls `WriteHeader` with the status code. Headers must be set before this call, because they are sent along with it.
    
3.  It writes the body with `Write`, which takes a `[]byte`.
    

### Why `http.StripPrefix` is needed

The fileserver maps the request path directly onto the filesystem. Suppose a request comes in for `/app/index.html`, and the fileserver serves directory `.`. Without stripping, it would look for `./app/index.html`. That file doesn't exist, because `index.html` sits at the root of the project, so you'd get a 404.

`http.StripPrefix("/app", ...)` removes `/app` from the path before the fileserver sees it. The fileserver then sees `/index.html` and serves `./index.html`. The same applies to `/app/assets`, which becomes `/assets`.

The `/app/` pattern has a trailing slash so the mux treats it as a subtree and matches everything beneath it. Moving the fileserver off `/` also stops it from catching every route, which is why `/healthz` can now be reached by its own handler.
