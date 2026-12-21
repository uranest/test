<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">test</h1>

<p align="center">
  Checks for <a href="https://github.com/uranest/ura">ura</a> programs.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
  <img src="https://img.shields.io/badge/deps-core-555" alt="deps core">
</p>

---

```ura
use "@/core"
use "@/test"

test::same("two", "2", "2")
test::holds("hello", "hello ura", "ura")
return test::finish()
```

## API

| Call | Result |
|---|---|
| `test::pass(name)` / `test::fail(name, why)` | print one result |
| `test::check(name, held)` | pass when `held` is true |
| `test::same(name, got, want)` | pass when the strings match |
| `test::holds(name, body, part)` | pass when `body` contains `part` |
| `test::finish()` | print the totals and return `0` or `1` |

## Install

```
ura install test
```

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

- [Atelier](https://github.com/mohammedhrima/booking) — Open studios, held sessions, and notes.
