# bootdev-chirpy

A Go HTTP server built while following [Boot.dev's **Learn HTTP Servers in Go**](https://www.boot.dev/courses/learn-http-servers-golang) course.

> **Note:** The summary below is distilled from notes taken during the **Boot.dev Learn HTTP Servers in Go** course (covering **Ch. 1 – Ch. 5, Lesson 7**). For full lesson-by-lesson details, see [`HTTP Servers Notes.md`](./HTTP%20Servers%20Notes.md).

---

## 1. HTTP Servers, Handlers & Static Files

- **`http.ServeMux`** routes requests to handlers and returns `404` for unmatched paths.
- **`http.Server`** lets you configure options (like timeouts) before calling `ListenAndServe()`, which blocks until an error occurs (wrap in `log.Fatal`).
- **`http.Handler`** is any type implementing `ServeHTTP(http.ResponseWriter, *http.Request)`. `http.HandlerFunc(...)` is a **type conversion** that turns a plain function into an `http.Handler` (which `mux.HandleFunc` does automatically).
- **`http.StripPrefix`** removes a URL prefix (like `/app`) before `http.FileServer` resolves the path on disk. A trailing slash (`/app/`) matches the entire subtree.

```go
mux := http.NewServeMux()
mux.Handle("/app/", http.StripPrefix("/app", http.FileServer(http.Dir("."))))
mux.HandleFunc("GET /api/healthz", handlerReadiness)

srv := &http.Server{Addr: ":8080", Handler: mux}
log.Fatal(srv.ListenAndServe())
```

---

## 2. Routing, Middleware & Stateful Handlers

- **Method-based routing (Go 1.22+):** Prefix patterns with an HTTP verb (`"GET /api/healthz"`, `"POST /api/users"`). Unsupported methods automatically return `405 Method Not Allowed`.
- **Middleware:** Wraps an `http.Handler` and returns a new `http.Handler` to run shared logic (logging, metrics, auth) before calling `next.ServeHTTP(w, r)`.
- **Stateful handlers (`apiConfig`):** Store shared dependencies/state on a single struct and attach handlers as **pointer-receiver methods** (`*apiConfig`) so they avoid globals and satisfy `http.HandlerFunc`.
- **Concurrency safety:** Every HTTP request runs in its own goroutine—use `atomic.Int32` (`.Add(1)`, `.Load()`, `.Store(0)`) instead of a plain `int` for shared counters.

```go
type apiConfig struct {
	fileserverHits atomic.Int32
	dbQueries      *database.Queries
	platform       string
}

func (cfg *apiConfig) middlewareMetricsInc(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		cfg.fileserverHits.Add(1)
		next.ServeHTTP(w, r)
	})
}
```

---

## 3. JSON & HTTP Response Discipline

- **Strict write order:** Always set headers → `w.WriteHeader(code)` → `w.Write(data)`.
- **Always `return` after an error:** Writing an error status doesn't stop handler execution; omitting `return` can run DB writes or write a second response.
- **Struct rules:** Fields must be **exported (capitalized)**, with **no space** after `json:` (`json:"user_id"`).
- **Separate helpers from handlers:** Keep `respondWithJSON` and `respondWithError` generic so handlers stay focused on decoding, validation, and business logic.
- **Map DB models to API structs:** Convert `sqlc` models (`database.User`, `database.Chirp`) into explicit response structs to control JSON keys and prevent leaking sensitive columns later.
- **Validate before persisting:** Enforce length limits (e.g., 140 chars) and sanitize/clean input before inserting into the database; return `201 Created` when creating a resource.

```go
func respondWithJSON(w http.ResponseWriter, code int, payload any) {
	w.Header().Set("Content-Type", "application/json")
	data, err := json.Marshal(payload)
	if err != nil {
		w.WriteHeader(http.StatusInternalServerError)
		return
	}
	w.WriteHeader(code)
	_, _ = w.Write(data)
}
```

```go
// Decoding incoming JSON:
type chirpParams struct {
	Body   string    `json:"body"`
	UserID uuid.UUID `json:"user_id"`
}
if err := json.NewDecoder(r.Body).Decode(&params); err != nil {
	respondWithError(w, http.StatusBadRequest, "Invalid JSON")
	return
}
```

---

## 4. Storage: PostgreSQL, Goose & `sqlc`

### Goose Migrations (`sql/schema/`)
- Schema changes are versioned SQL files (`001_users.sql`, `002_chirps.sql`) with `-- +goose Up` and `-- +goose Down`.
- Include **`created_at` and `updated_at` (`TIMESTAMP NOT NULL`)** on every resource table for auditing and debugging.
- Use **`REFERENCES ... ON DELETE CASCADE`** on foreign keys so deleting a parent record automatically removes its children instead of leaving orphans or throwing FK errors.
- **Never edit an already-applied migration**—Goose tracks versions in `goose_db_version` and will skip it. Add a new numbered migration instead.

```sql
-- +goose Up
CREATE TABLE chirps (
  id UUID PRIMARY KEY,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  body TEXT NOT NULL,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE
);

-- +goose Down
DROP TABLE chirps;
```

### `sqlc` Queries (`sql/queries/` → `internal/database/`)
- `sqlc` compiles raw SQL into type-safe Go at **build time** (no ORM, no runtime query builder). It shares `sql/schema/` with Goose and ignores `-- +goose Down`.
- **Never hand-edit generated files** in `internal/database/` (`models.go`, `db.go`, `*.sql.go`).

| Annotation | Generated Return Type | Notes |
| --- | --- | --- |
| `:one` | `(Model, error)` | Returns `sql.ErrNoRows` when nothing matches (ideal for `404`). |
| `:many` | `([]Model, error)` | Returns an empty slice and `nil` error when nothing matches. |
| `:exec` | `error` | For writes that don't need returned rows. |
| `:execrows` | `(int64, error)` | Returns affected row count. |

- **2+ parameters** generate a `<QueryName>Params` struct (e.g., `database.CreateChirpParams{Body, UserID}`).
- Add **`NOT NULL`** where appropriate to avoid `sql.Null*` wrapper types.
- **Driver & lazy connection:** `database/sql` needs a blank-imported driver (`_ "github.com/lib/pq"`) to register `"postgres"`. `sql.Open()` does **not** connect immediately—call `db.Ping()` at startup to verify connectivity.

```go
db, err := sql.Open("postgres", os.Getenv("DB_URL"))
if err != nil {
	log.Fatal(err)
}
dbQueries := database.New(db)
```

- **Workflow rule of thumb:**
  - *Query-only change:* edit `sql/queries/*.sql` → `sqlc generate` → update Go callers (no Goose needed).
  - *Schema change:* add migration → `goose up` → update queries → `sqlc generate` → update Go callers.

---

## 5. Request Context (`context.Context`)

- Carries **cancellation** and **timeout** signals down the call stack.
- **`r.Context()` in HTTP handlers:** Tied to the request's lifecycle—if the client disconnects or times out, Postgres cancels the in-flight query instead of wasting resources.
- **`context.Background()`:** Use when there is no incoming request (e.g., startup code or background jobs).
- Always pass `ctx` as the **first parameter**; never store it inside a struct.

```go
chirp, err := cfg.dbQueries.CreateChirp(r.Context(), database.CreateChirpParams{
	Body:   cleanMessage(params.Body),
	UserID: params.UserID,
})
```

---

## 6. Environment Config & Guarding Destructive Routes

- Store secrets/config (`DB_URL`, `PLATFORM=dev`) in `.env` (kept in `.gitignore`) and load with `godotenv.Load()`.
- Gate dangerous endpoints like `POST /admin/reset` behind `PLATFORM=dev` so they cannot wipe data in production:

```go
if cfg.platform != "dev" {
	w.WriteHeader(http.StatusForbidden)
	return
}
```

---

## Quick Commands

```bash
# Build and run the server
go build -o out && ./out

# Run migrations (from sql/schema/)
goose postgres "$DB_URL" up
goose postgres "$DB_URL" down

# Regenerate Go code from SQL (from project root)
sqlc generate
go mod tidy
```
