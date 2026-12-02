# school-app

Multi-user student management system in Go, built by following the
**Session 12** (Relational CRUD and User Management) and
**Session 13** (Secure JSON API) practical modules.

## Features

- Relational tables (`students` -> `majors` with FOREIGN KEY, JOIN, dropdown from DB)
- Login with bcrypt password hashes and server-side sessions (HttpOnly cookie)
- Roles: `admin` and `staff`, enforced by middleware (`requireLogin`, `requireAdmin`)
- Admin-only user management with friendly duplicate-username handling (MySQL error 1062)
- JSON API (`/api/...`) with correct status codes (200/201/204/400/401/403/404/422/429)
- CSRF tokens, POST-only delete, login rate limiting (429), 30-minute idle session expiry
- Security headers, 1 MB body limit, server timeouts, optional `Secure` cookies

## Requirements

Go 1.22+, MySQL/MariaDB (XAMPP), a browser, curl.

## Run

1. Start MySQL in XAMPP, then run `schema.sql` in phpMyAdmin (SQL tab).
2. In this folder:

```
go mod tidy
go run ./cmd/seedadmin     # creates admin / admin123 (run once)
go run .
```

3. Open http://localhost:8080 and log in as `admin` / `admin123`.

Set `SECURE_COOKIES=1` when serving over HTTPS.

## Project structure

```
main.go                routes, middleware chain, server timeouts
db.go                  DB connection + mysqlErrNo helper
auth.go                sessions, expiry, CSRF check, requireLogin/requireAdmin
security.go            rate limiter, security headers, body limit
api.go                 JSON API + guards
handlers_students.go   students CRUD (JOIN, dropdown, POST-only delete)
handlers_auth.go       login/logout + authenticate()
handlers_users.go      admin user management
cmd/seedadmin/         creates the first admin
templates/             HTML templates (Bootstrap 5)
schema.sql             database setup
```

## API quick test (Command Prompt)

```
curl -i -c cookies.txt -d "{\"username\":\"admin\",\"password\":\"admin123\"}" http://localhost:8080/api/login
curl -b cookies.txt http://localhost:8080/api/students
curl -i -b cookies.txt -H "X-CSRF-Token: TOKEN_FROM_LOGIN" -d "{\"nim\":\"5551\",\"name\":\"Tok\",\"major_id\":1}" http://localhost:8080/api/students
```
