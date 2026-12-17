# Ch.1 Servers
## L3: Project Setup
1.  **Created a GitHub Repository:** Set up a new repository on GitHub (`bootdev-chirpy`) to host and track your project.
    
2.  **Cloned the Repo in WSL:** Cloned the repository onto your local WSL environment and navigated into the project root directory (`~/devops/workspace/bootdev-chirpy`).
    
3.  **Initialized the Go Module:** Ran `go mod init github.com/ahmadawji/bootdev-chirpy` inside the project root to create the `go.mod` file.
    
4.  **Created and Ran `main.go`:** Added `main.go` with `package main` and a `main()` function printing `"Hello, World!"`, then built and ran the program.

5. **Build and run the program:** `go build -o out && ./out`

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

### How `http.HandlerFunc` Works Under the Hood

In Go, functions are first-class types—meaning you can define a custom type based on a function signature and attach methods to it!

### How You Use It

1.  **Automatically via `mux.HandleFunc`:** When you write `mux.HandleFunc("/healthz", handlerReadiness)`, Go automatically casts your plain function `handlerReadiness` into `http.HandlerFunc(handlerReadiness)` and passes it to `mux.Handle`.
    
2.  **Manually via Type Conversion:** Anywhere a function expects an `http.Handler` (like middleware or `mux.Handle`), you can wrap a plain function yourself:
    
    Go
    
    ```go
    mux.Handle("/healthz", http.HandlerFunc(handlerReadiness))
    
    ```
    

_(Note: `http.HandlerFunc(...)` is a **type conversion**, not a function call—it simply wraps your function so it satisfies the `http.Handler` interface.)
    

### Why `http.StripPrefix` is needed

The fileserver maps the request path directly onto the filesystem. Suppose a request comes in for `/app/index.html`, and the fileserver serves directory `.`. Without stripping, it would look for `./app/index.html`. That file doesn't exist, because `index.html` sits at the root of the project, so you'd get a 404.

`http.StripPrefix("/app", ...)` removes `/app` from the path before the fileserver sees it. The fileserver then sees `/index.html` and serves `./index.html`. The same applies to `/app/assets`, which becomes `/assets`.

The `/app/` pattern has a trailing slash so the mux treats it as a subtree and matches everything beneath it. Moving the fileserver off `/` also stops it from catching every route, which is why `/healthz` can now be reached by its own handler.

# Ch.2 Routing
## Middleware
Middleware is a way to wrap a handler with additional functionality. It is a common pattern in web applications that allows us to write DRY code.

```go
func middlewareLog(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		log.Printf("%s %s", r.Method, r.URL.Path)
		next.ServeHTTP(w, r)
	})
}
```
Then, any handler that needs logging can be wrapped by this middleware function:

```go
mux.Handle("/app/", middlewareLog(handler))
```
## Statefule Handlers

**Why stateful handlers**

-   Handlers often need shared in-memory data, such as a request counter, a database connection, or API credentials.
    
-   The pattern is to put that data in a struct and attach your handlers to it as methods.
    

**The `apiConfig` struct**

-   It holds the shared state. Here that is `fileserverHits`.
    
-   Its type is `atomic.Int32`, so many goroutines can read and write it safely. Each HTTP request runs in its own goroutine, so a plain `int` would cause race conditions.
    
-   Use `.Add(1)` to increment, `.Load()` to read, and `.Store(0)` to reset.
    

**Middleware on a method**

-   `middlewareMetricsInc` takes a `http.Handler` and returns a new `http.Handler`.
    
-   Inside, it increments the counter and then calls `next.ServeHTTP(w, r)`.
    
-   It needs a pointer receiver (`*apiConfig`) so every request updates the same counter instead of a copy.
    

**Wrapping handlers**

-   You wrap the file server with the middleware at registration, for example `mux.Handle("/app/", apiCfg.middlewareMetricsInc(handler))`.
    
-   Only the wrapped route is counted. `/metrics` and `/reset` aren't wrapped, so they don't change the count.
    

**Metrics and reset handlers**

-   Both are methods on `*apiConfig`, which is how they reach the shared counter.
    
-   `/metrics` writes plain text in the `Hits: x` format. It's good practice to set the `Content-Type` header and a status code.
    
-   `/reset` sets the counter back to 0 and returns `200 OK`.
    

**Notes to remember**

-   Share one `apiConfig` instance, created once in `main`, across all handlers.
    
-   The state lives in memory, so it resets when the server restarts.
    
-   Use a pointer receiver whenever a method mutates the struct's state.

**Refer to this commit for the code changes made for this lesson: [# b918145](http://github.com/ahmadawji/bootdev-chirpy/commit/b9181458623c8f66e85fee24a161e905326d8e2a)**

## L3: Routing

-   **Method-Based Routing in Go 1.22+**: The standard library `http.ServeMux` supports matching routes by HTTP method directly in the pattern string using the format `"[METHOD ]/[PATH]"`.
    
-   **Restricting Methods**: Prefixing a route with a method (such as `"GET /healthz"` or `"POST /reset"`) ensures the handler only executes for that specific HTTP verb.
    
-   **Automatic 405 Responses**: If a client sends a request to a defined path using an unsupported method (e.g., sending a `POST` request to `"GET /healthz"`), `http.ServeMux` automatically responds with an HTTP status code `405 Method Not Allowed`.

# Ch3: Architecture
## L1: Monoliths and Decoupling
 **Summary: Monoliths and Decoupling**
-   **Monolith**: An application architecture where both front-end presentation logic and back-end data/business logic are withing the same single codebase and server.
    
-   **Decoupled Architecture**: Front-end and back-end logic live in separate codebases and can be hosted independently (such as static files on one domain and API services on another).
    
-   **Subpaths & Namespaces**: Even within a monolith, you can keep logic cleanly organized by namespacing endpoints. For example, serving client-facing assets under `/app` and raw data endpoints under `/api`.
    
-   **Key Trade-offs**: Decoupling allows different clients (web, mobile, third-party apps) to reuse the same API, while tightly coupled monoliths can be simpler to deploy and sometimes offer faster server-side rendering performance.

# Ch4: JSON
## Chirpy Lesson Notes: JSON & `/api/validate_chirp`

### 1. Separate Handlers from Response Helpers
Keep each function focused on **one job**:
* **Handler (`handlerValidateChirp`)** — decodes `r.Body`, runs validation (`len(body) > 140`), and decides *what* to send back.
* **`respondWithJSON(w, code, payload)`** — generic helper that marshals *any* `payload` to JSON, sets the header, and writes the status + bytes.
* **`respondWithError(w, code, msg)`** — wraps `msg` in `{"error": msg}` and delegates to `respondWithJSON`.

> **Rule of thumb:** Helpers shouldn't know about chirps or length limits.
```go
func respondWithError(w http.ResponseWriter, code int, msg string) {
	if code > 499 {
		log.Printf("Responding with 5XX error: %s", msg)
	}
	type errorResponse struct {
		Error string `json:"error"`
	}
	respondWithJSON(w, code, errorResponse{
		Error: msg,
	})
}

func respondWithJSON(w http.ResponseWriter, code int, payload interface{}) {
	w.Header().Set("Content-Type", "application/json")
	data, err := json.Marshal(payload)
	if err != nil {
		log.Printf("Error marshalling JSON: %s", err)
		w.WriteHeader(http.StatusInternalServerError)
		return
	}
	w.WriteHeader(code)
	if _, err := w.Write(data); err != nil {
		log.Printf("error writing response: %v", err)
	}
}

func handlerValidateChirp(w http.ResponseWriter, r *http.Request) {
	type parameters struct {
		Body string `json:"body"`
	}
	type returnVals struct {
		Valid bool `json:"valid"`
	}

	decoder := json.NewDecoder(r.Body)
	params := parameters{}
	err := decoder.Decode(&params)
	if err != nil {
		log.Printf("Error decoding parameters: %s", err)
		respondWithError(w, http.StatusInternalServerError, "Something went wrong")
		return
	}

	const maxChirpLength = 140
	if len(params.Body) > maxChirpLength {
		respondWithError(w, http.StatusBadRequest, "Chirp is too long")
		return
	}

	respondWithJSON(w, http.StatusOK, returnVals{
		Valid: true,
	})
}

```

### 2. Reading JSON In vs. Sending JSON Out
* **In (Request -> Go struct):** `json.NewDecoder(r.Body).Decode(&params)`
  * `NewDecoder` needs an `io.Reader` (like `r.Body`), not `interface{}`.
* **Out (Go struct -> Response):** `data, err := json.Marshal(payload)`
  * `w.Write` only accepts `[]byte`—always marshal a Go struct, never JS-style `{valid: true}`.

### 3. Struct Rules for `encoding/json`
* Fields **must be capitalized (exported)** so `encoding/json` can read/write them.
* Use struct tags to control JSON key names, and match the field type to the value:
  ```go
  type errorResponse struct {
      Error string `json:"error"` // string, not bool
  }
  ```

## 4. Always `return` After Writing an Error
Sending an error response doesn't stop the handler from running:
```go
if len(params.Body) > 140 {
    respondWithError(w, http.StatusBadRequest, "Chirp is too long")
    return // without this, Go tries to write a second response!
}
```

### 5. HTTP Response Order Matters
Always write in this exact order:
1. `w.Header().Set("Content-Type", "application/json")`
2. `w.WriteHeader(code)`
3. `w.Write(data)`

### 6. Quick Test Command
```bash
curl -i -X POST http://localhost:8080/api/validate_chirp \
  -H "Content-Type: application/json" \
  -d '{"body": "Hello Chirpy"}'
```
## L4: Profane
-   **Goal:** Update the `/api/validate_chirp` endpoint to filter out specific profane words (`kerfuffle`, `sharbert`, `fornax`) by replacing them with `****`.
    
-   **Matching Rules:** Replacement must be case-insensitive (e.g., `Fornax` is replaced), but words attached to punctuation (e.g., `Sharbert!`) should be left alone.
    
-   **Response Format:** Instead of returning a `valid` boolean, the endpoint now always returns a JSON object with a `cleaned_body` field containing the processed text (assuming the 140-character length check passes).
    
-   **Key Go Tools:** `strings.Split`, `strings.ToLower`, and `strings.Join` are used to break the message into words, normalize casing for comparison, and reassemble the cleaned string.
```go
func cleanMessage(msg string) string {
	checkWords := []string{"kerfuffle", "sharbert", "fornax"}
	msgSlice := strings.Split(msg, " ")
	for i, s := range msgSlice {
		if slices.Contains(checkWords, strings.ToLower(s)) {
			msgSlice[i] = "****"
		}
	}
	return strings.Join(msgSlice, " ")
}

func handlerValidateChirp(w http.ResponseWriter, r *http.Request) {
	type parameters struct {
		Body string `json:"body"`
	}
	type returnVals struct {
		Valid bool `json:"valid"`
		CleanedBody string `json:"cleaned_body"`
	}
	...

	cleanedMessage := cleanMessage(params.Body)

	respondWithJSON(w, http.StatusOK, returnVals{
		Valid: true,
		CleanedBody: cleanedMessage,
	})
}
```

# Ch5: Storage
## L1: Storage
### Summary

-   **Memory vs. Disk:** Data stored in memory (variables) is fast but temporary—it is lost when a server restarts. Persistent data must be written to disk.
    
-   **Raw Files vs. Databases:** Saving raw files (like `.json`) directly to disk runs into concurrency, scalability, and complexity issues. A SQL database like **PostgreSQL** manages disk storage, concurrency, and querying safely and efficiently.
    

### Commands & Snippets

**1. Install PostgreSQL (v15+) and verify:**
    
-   **Linux / WSL:**
    
    ```sh
    sudo apt update
    sudo apt install postgresql postgresql-contrib
    ```
    
-   **Check version:**
    
    ```sh
    psql --version
    ```
    

**2. Set system user password (Linux only) & start the server:**

-   **Linux password:**
    
    ```sh
    sudo passwd postgres
    ```
    
-   **Start service:**
    
    ```sh    
    # Linux
    sudo service postgresql start
    ```
    

**3. Connect to `psql`:**

```sh
# Linux
sudo -u postgres psql
```

**4. Create the database, set the DB password (Linux), and test:**

```sql
CREATE DATABASE chirpy;
\c chirpy
ALTER USER postgres WITH PASSWORD 'postgres';
SELECT version();
```

**5. Exit `psql`:**

```text
\q
```
## L2: Goose Migrations

### What Are Migrations?

Database migrations are versioned changes to your database schema (like creating tables or adding columns).

-   **Up migrations** apply changes to move your database forward.
    
-   **Down migrations** revert those changes to roll back to a previous state.
    

**Goose** is a CLI tool written in Go that manages these migrations using raw SQL files.

----------

### 2. Installing Goose

You can install Goose using `go install` and verify it's working:

```sh
go install github.com/pressly/goose/v3/cmd/goose@latest
goose -version
```

----------

### 3. Writing a Migration File

Migrations live in `sql/schema/` and follow a `number_name.sql` naming convention (e.g., `001_users.sql`). They require `-- +goose Up` and `-- +goose Down` comments to tell Goose which SQL to run in each direction.

```sql
-- +goose Up
CREATE TABLE users (
    id UUID PRIMARY KEY,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    email TEXT NOT NULL UNIQUE
);

-- +goose Down
DROP TABLE users;
```

----------

### 4. Running Migrations

To run migrations against your PostgreSQL database, you need a **connection string** in the format:  
`postgres://username:password@host:port/database`

From inside the `sql/schema` directory, you can apply or revert migrations:

```sh
# Run the up migration
goose postgres "postgres://postgres:postgres@localhost:5432/chirpy" up

# Revert the migration
goose postgres "postgres://postgres:postgres@localhost:5432/chirpy" down
```

You can verify that your `users` table was created by connecting with `psql` and listing the tables:

```sh
psql "postgres://postgres:postgres@localhost:5432/chirpy"
\dt
```
## L3: SQLC and Database Integration in Go

### Summary

sqlc is a command-line tool that reads your schema and your SQL queries and generates type-safe Go code to run them. You still write raw SQL, but you call regular Go methods with typed arguments and get typed structs back. It isn't an ORM: there's no query builder, and it does nothing at runtime.

-   The schema directory can be the same one goose uses. sqlc ignores the `-- +goose Down` sections.
    
-   Each query starts with a comment like `-- name: GetBook :one`. The name becomes the Go method name, and the annotation sets the return shape.
    
-   `$1`, `$2`, and so on are query parameters. They become method arguments.
    
-   Every generated method takes a `context.Context` first.
    
-   Run `sqlc generate` from the project root after changing any query or migration.
    

| Annotation | Generated method returns |
| --- | --- |
| `:one` | one struct and an error |
| `:many` | a slice of structs and an error |
| `:exec` | only an error |
| `:execrows` | affected row count (`int64`) and an error |

The generated code uses `database/sql`, which needs a driver for your database. The Postgres driver `github.com/lib/pq` is imported with a blank identifier (`_`) because you only need its side effect of registering itself as `"postgres"`.

### Key Gotchas & Best Practices

- **What `sqlc generate` produces (DO NOT EDIT):**
  - `internal/database/models.go` — Go structs matching your tables.
  - `internal/database/db.go` — `DBTX` interface, `Queries` struct, `New(db)`, and `WithTx(tx)` (for running multiple queries in a transaction).
  - `internal/database/<file>.sql.go` — the generated query methods.
  - Never hand-edit generated files; the next `sqlc generate` overwrites them. Placing them in `internal/` also uses Go's built-in rule that prevents external modules from importing them.
- **Multiple parameters become a `*Params` struct:** A query with 1 parameter (`$1`) takes that value directly (e.g., `email string`). A query with **2 or more** parameters (`$1`, `$2`, ...) generates a `<QueryName>Params` struct and takes that struct as its second argument.
- **Nullable columns vs. `NOT NULL`:** Columns without `NOT NULL` generate wrapper types like `sql.NullString`, `sql.NullTime`, or `uuid.NullUUID` instead of plain Go types. Add `NOT NULL` in schemas wherever appropriate to keep Go code clean.
- **Empty results (`:one` vs. `:many`):** A `:one` query with no matching row returns `sql.ErrNoRows` (useful for mapping to HTTP `404`), while `:many` returns an empty slice and a `nil` error.
- **Pass `r.Context()` in HTTP handlers:** Use `context.Background()` in `main()` or scripts, but pass `r.Context()` inside HTTP handlers so the DB query automatically cancels if the client disconnects or times out.
- **`sql.Open()` doesn't connect immediately:** It only validates the connection string and sets up a thread-safe connection pool (`*sql.DB`). A bad `DB_URL` or stopped Postgres server won't fail until the first query unless you call `db.Ping()` at startup.
- **Wiring into your server:** Load `DB_URL` from `.env` using `godotenv.Load()` (keep `.env` in `.gitignore`), wrap `db` with `database.New(db)`, and store `*database.Queries` on your `apiConfig` struct so handlers access the DB without global variables.
- **New dependencies after generation:** Columns like `UUID` cause sqlc to import `github.com/google/uuid`, so run `go mod tidy` (or `go get github.com/google/uuid`) after generating code.

### Workflow: Updating Queries vs. Updating Schema

#### 1. Updating a query file (e.g., `sql/queries/users.sql`)
Query files can be edited freely in place because they don't change the database state:
1. Edit or add queries in `sql/queries/users.sql`.
2. Run `sqlc generate` from the **project root** (where `sqlc.yaml` lives).
3. Run `go mod tidy` if the generated code pulled in a new package (e.g., `github.com/google/uuid`).
4. Update any Go handlers/callers if a method name, parameter list (`*Params` struct), or return type changed, then build/test.

> No `goose` command is needed for query-only changes.

#### 2. Updating a schema / migration file (e.g., `sql/schema/001_users.sql`)
`goose` tracks applied migrations by version number in its `goose_db_version` table. If you edit an already-applied file like `001_users.sql`, **`goose up` will skip it**, leaving your live database out of sync with the code `sqlc` generates.

**Recommended approach (always use once a migration is applied/committed/shared):**
1. Leave `001_users.sql` untouched and create a **new numbered migration** (e.g., `sql/schema/002_add_user_fields.sql`) using `ALTER TABLE` in `-- +goose Up` and the reverse operation in `-- +goose Down`.
2. Apply the migration to Postgres from `sql/schema/`:
   ```bash
   goose postgres "$DB_URL" up
   ```
3. Update any affected queries in `sql/queries/` (e.g., `sql/queries/users.sql`).
4. Run `sqlc generate` from the **project root** so `models.go` and `*.sql.go` match the new schema.
5. Update Go code referencing the changed structs/methods and run `go mod tidy` if needed.

**Local-only exception (only if you intentionally want to rewrite an unshared `001_users.sql`):**
1. **Roll back first** (before editing `001_users.sql` so `-- +goose Down` still matches the existing table):
   ```bash
   goose postgres "$DB_URL" down
   ```
   *(Warning: this drops the table and deletes all local data in it.)*
2. Edit `sql/schema/001_users.sql`.
3. Re-apply the migration:
   ```bash
   goose postgres "$DB_URL" up
   ```
4. Update `sql/queries/users.sql` if needed, then run `sqlc generate` from the **project root**.
5. Update any affected Go code and verify with `go build` / `go test`.

> **Rule of thumb:** Whenever the schema changes, you must update **both** the database (`goose`) and the generated Go code (`sqlc generate`) so they never drift out of sync.

## Docs

-   [sqlc documentation](https://docs.sqlc.dev/en/latest/)
    
-   [Getting started with PostgreSQL](https://docs.sqlc.dev/en/latest/tutorials/getting-started-postgresql.html)
    
-   [Query annotations](https://docs.sqlc.dev/en/latest/reference/query-annotations.html)
    

## Examples

**Config (`sqlc.yaml`):**

```yaml
version: "2"
sql:
  - schema: "sql/schema"
    queries: "sql/queries"
    engine: "postgresql"
    gen:
      go:
        out: "internal/database"
```

**Queries (`sql/queries/users.sql` & `sql/queries/books.sql`):**

```sql
-- name: CreateUser :one
INSERT INTO users (id, created_at, updated_at, email)
VALUES (
    gen_random_uuid(),
    NOW(),
    NOW(),
    $1
)
RETURNING *;

-- name: GetBook :one
SELECT * FROM books
WHERE id = $1;

-- name: ListBooksByTitle :many
SELECT * FROM books
WHERE title ILIKE $1
ORDER BY created_at;

-- name: DeleteBook :exec
DELETE FROM books
WHERE id = $1;
```

*(Note: `RETURNING *` with `:one` lets Postgres generate `id` and timestamps and return the full row in a single round trip. sqlc expands `*` into an explicit column list in the generated Go code.)*

**Generated method signatures, for a `books` table with a `UUID` id:**

```go
func (q *Queries) GetBook(ctx context.Context, id uuid.UUID) (Book, error)
func (q *Queries) ListBooksByTitle(ctx context.Context, title string) ([]Book, error)
func (q *Queries) DeleteBook(ctx context.Context, id uuid.UUID) error
```

**Opening a connection and calling a query:**

```go
import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"

	"example.com/bookshop/internal/database"
	_ "github.com/lib/pq"
)

func main() {
	db, err := sql.Open("postgres", os.Getenv("DB_URL"))
	if err != nil {
		log.Fatal(err)
	}
	queries := database.New(db)

	books, err := queries.ListBooksByTitle(context.Background(), "%dune%")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(len(books))
}
```

## L5: Context

### Summary

- **Purpose:** Go's `context` package carries request-scoped signals—mainly **cancellation** and **timeouts**—down your call stack.
- **`r.Context()` in HTTP handlers:** Tied to the incoming request's lifecycle. If the client disconnects, times out, or the server shuts down, `r.Context()` is canceled automatically.
- **Database calls:** Pass `r.Context()` as the first argument to `sqlc` queries so Postgres cancels abandoned work instead of wasting connections and CPU.
- **`context.Background()`:** Use as the root context when there is no incoming request (e.g., `main()` startup or background jobs).
- **Best practice:** Always pass `ctx` explicitly as the first parameter—never store a `context.Context` in a struct.

### Example

```go
// Inside an HTTP handler:
user, err := cfg.dbQueries.CreateUser(r.Context(), params.Email)
```

## L6: Create User

### Summary

- **Handler methods on `apiConfig`:** Attach DB-backed handlers as methods on `*apiConfig` (`func (cfg *apiConfig) handler(w, r)`) so they satisfy `http.HandlerFunc` without global variables.
- **Map DB models to API structs:** Convert `database.User` into a custom response struct with explicit `json:"..."` tags (no space after `json:`) to control JSON keys and avoid leaking sensitive DB fields later.
- **`201 Created` for new resources:** Return `http.StatusCreated` (`201`) when `POST /api/users` creates a record.
- **Guard destructive routes with `PLATFORM`:** Read `PLATFORM=dev` from `.env` into `apiConfig`, and return `403 Forbidden` on `POST /admin/reset` if `cfg.platform != "dev"`.
- **Always `return` after errors:** Return immediately after writing any error status (`403`, `400`, `500`) so the handler doesn't fall through into DB writes or double-write responses.
- **Query-only changes:** Adding a new query like `DeleteAllUsers` (`:exec` / `:execrows`) only requires `sqlc generate`—no Goose migration needed.

## L7: Create Chirp

### Summary

- **Foreign key + `ON DELETE CASCADE` (`sql/schema/002_chirps.sql`):** `user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE` ties each chirp to a user and automatically deletes a user's chirps when that user is deleted (including via `POST /admin/reset`), preventing orphaned rows and FK errors.
- **Audit timestamps:** Include `created_at` and `updated_at` (`TIMESTAMP NOT NULL`) on every resource table for an audit trail and easier debugging.
- **Validate before persisting (`handlerCreateChirpInDB`):** Replaced `POST /api/validate_chirp` with `POST /api/chirps`, enforcing the 140-char limit and running `cleanMessage(params.Body)` *before* inserting into Postgres.
- **Multi-param `sqlc` struct (`sql/queries/chirps.sql`):** Because `CreateChirp` takes two parameters (`$1` body, `$2` user_id), `sqlc` generates `database.CreateChirpParams{Body, UserID}` instead of separate arguments.
- **Temporary security gap:** Accepting `user_id` directly from the JSON request body allows posting as any user; this will be replaced once authentication is implemented.

### Example

```go
chirp, err := cfg.dbQueries.CreateChirp(r.Context(), database.CreateChirpParams{
	Body:   cleanMessage(params.Body),
	UserID: params.UserId,
})
```
