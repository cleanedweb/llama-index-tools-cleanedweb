# Changelog

## 0.2.0 - 2026-12-17

- `api_filters`: list an endpoint's filters (keys, kinds, allowed values) before `run_api`; free (sync and async).
- `run_changes`: what is new, changed or removed since an earlier finished run (sync and async).
- Error text lists the valid keys or nearest values when the API refuses a request with them.
- Requires `cleanedweb>=0.4.0`.

## 0.1.0 - 2026-11-20

- `CleanedWebToolSpec` with `find_api`, `get_api` and `run_api` (sync and async).
