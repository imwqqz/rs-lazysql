# ru-lazysql

A terminal database client in Rust for browsing tables, editing cells, and running SQL
against Postgres, MySQL and SQLite. A minimal rebuild of
[sqlmux](https://github.com/kackerx/sqlmux) that keeps the useful core
(transactional in-place editing) and drops the rest

## Previews

![img.png](images/img3.png)

![img_2.png](images/img_2.png)

```
ru-lazysql ./app.db
ru-lazysql "postgres://me@localhost:5432/app"
ru-lazysql "mysql://me:env:DB_PW@localhost/app"
```

## Profiles

Saved connections live in `~/.config/ru-lazysql/connections.toml`
(`%APPDATA%\ru-lazysql\connections.toml` on Windows):

```toml
[connection.prod]
dsn = "postgres://me:env:PG_PW@db.example.com/app"
readonly = true
query_timeout = 60

[connection.local]
dsn = "sqlite://./app.db"
default = true
```

`default = true` opens the profile on startup. `readonly = true` refuses
cell saves and non-row SQL in the console. `query_timeout` is the limit for
one background job, in seconds (default 30). `env:NAME` expands an
environment variable. Query history lives in `history.txt` in the same
directory.

The binary and config directory are now named `ru-lazysql`. The first run
copies `connections.toml` and `history.txt` from the old `ru-sqlmux`
directory when they are missing from the new one.

## Keys

| Where | Key | Action |
|---|---|---|
| anywhere | `Tab` | cycle focus: tables → grid → SQL → results |
| anywhere | `C-s` / `C-c` | save pending changes / quit (`?` shows all keys) |
| anywhere | `C-g` / `?` | stop a running job / toggle the key list |
| tables | `j k / Enter` | move, filter (`/`), open table; Esc clears the filter |
| grid | `h j k l` `g G` `[ ]` | move, page; `s` sort column |
| grid | `e o d` | edit cell, insert row, delete row |
| grid | `R` / `E` | refresh / export the page |
| SQL | `Enter` `C-f` `C-p/n` | run, format, history |
| SQL | `Alt-Enter` `Alt-Up/Down` | newline, history |
| results | `j k` / `Enter` | scroll / back to grid |
