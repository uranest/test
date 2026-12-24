<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">test</h1>

<p align="center">
  Unit and end-to-end tests for <a href="https://github.com/uranest/ura">Ura</a>: compare values, start a server, talk to it over TCP, exit 1 on failure.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
  <img src="https://img.shields.io/badge/deps-core-555" alt="deps core">
</p>

---

```ura
use "@/core"
use "@/test"

test::group("strings")
test::same("two", "2", "2")
test::holds("hello", "hello ura", "ura")
test::same("count", 3, 3)
return test::finish()
```

Each check prints one line, `ok`, `fail` or `skip`, coloured on a terminal. A failed `same` prints what was wanted and what came back, with `\r`, `\n` and quotes made visible. `finish` prints the totals and returns `1` when anything failed, so `return test::finish()` sets the exit code.

## API

| Call | Result |
|---|---|
| `test::pass(name)` / `test::fail(name, why)` | print one result |
| `test::skip(name, why)` | count a check that could not run |
| `test::group(name)` | print a heading for the checks after it |
| `test::check(name, held)` | pass when `held` is true |
| `test::check(name, held, why)` | the same, printing `why` on failure |
| `test::same(name, got, want)` | pass when the two match: `String`, `i64` or `bool` |
| `test::holds(name, body, part)` | pass when `body` contains `part` |
| `test::lacks(name, body, part)` | pass when `body` does not contain `part` |
| `test::status(name, done)` | pass when a `Status` is `ok`; returns whether it was |
| `test::shown(text)` | `text` quoted, with control bytes escaped and long text cut |
| `test::waitPort(port, ms)` | true once `127.0.0.1:port` accepts, waiting up to `ms` |
| `test::opens(port)` | true when `127.0.0.1:port` accepts now |
| `test::bail(name, why)` | fail `name` and end the run: `return test::bail(...)` |
| `test::run(command)` | start `sh -c "exec command"` and return its `Process` |
| `test::serve(command, port, ms)` | `run`, then wait for `127.0.0.1:port`; stopped and failed on timeout |
| `test::stop(&kid)` | `SIGTERM`, then reap it |
| `test::dial(source, port)` / `test::connect(name, source, port)` | TCP to `127.0.0.1:port`, from `source` when set; `connect` fails `name` on error |
| `test::send(&sock, text)` / `test::hear(&sock, ms)` | send exact bytes / read until close or `ms` of quiet |
| `test::hungUp(&sock, ms)` | true when the peer closed within `ms` |
| `test::talk(port, text)` / `test::talkFrom(source, port, text)` | one connection: send, read the answer, close |
| `test::finish()` | print the totals and return `0` or `1` |

`test::passCount`, `test::failCount` and `test::skipCount` hold the totals so far.

## Testing a server

```ura
use "@/core"
use "@/test"

kid Process = match test::serve("./app", 8080, 5000):
              case fail(e):   return test::bail("start", e.trim())
              case pending(): return test::bail("start", "pending")
              case ok(got):   got
reply String = test::talk(8080, "GET / HTTP/1.1\r\nHost: t\r\n\r\n")
test::holds("home", reply, "200 OK")
test::stop(&kid)
return test::finish()
```

## Tests

```
ura tests && ./check
```

## Install

```
ura install test
```

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

- [Atelier](https://github.com/mohammedhrima/ura-booking) — Open studios, held sessions, and notes.
- [json](https://github.com/uranest/json) — package tests.
- [http](https://github.com/uranest/http) — package tests.
- [postgres](https://github.com/uranest/postgres) — package tests.
- [mongo](https://github.com/uranest/mongo) — package tests.
- [clickhouse](https://github.com/uranest/clickhouse) — package tests.
- [csv](https://github.com/uranest/csv) — package tests.
- [llama](https://github.com/uranest/llama) — package tests.
- [ai](https://github.com/uranest/ai) — package tests.
