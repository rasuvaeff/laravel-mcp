# Changelog

## 0.2.0 — 2026-12-29

- **Changed:** requires `rasuvaeff/mcp-openapi` `^0.2` (#8). An allow-listed operation whose
  required request body has no `application/json` (a form, multipart, a stream) is refused
  with `InvalidSpecException` when the server is built: before, the tool had no `body`
  argument and every call was sent without the body. Remove such an operation from
  `openapi.operations` or expose a custom tool.
- **Changed:** requires `laravel/framework` `^12.77 || ^13.46`, `guzzlehttp/guzzle` `^7.19.1 || ^8.8.1`,
  `symfony/cache`, `symfony/http-foundation` and `symfony/psr-http-message-bridge`
  `^7.4.27 || ^8.1.15`: versions with security advisories are no longer allowed.
- **Added:** OpenAPI 3.2 documents in the OpenAPI bridge, with streams (`itemSchema`) and
  multipart bodies read by position. An operation with an `in: querystring` parameter is
  refused.
- **Fixed:** a response stream (JSON lines, `json-seq`, server-sent events) is always
  returned as text; a stream of one JSON line was decoded before.

## 0.1.1 — 2026-11-27

- Requires `laravel/framework` `^12.71 || ^13.40`, `guzzlehttp/guzzle` `^7.15.2`, `symfony/cache` `^7.4.12 || ^8.0.12`, `symfony/http-foundation` `^7.4.23 || ^8.1.11`: versions with security advisories are no longer allowed.

## 0.1.0 — 2026-11-26

- Initial package: Laravel integration of `rasuvaeff/mcp` and `rasuvaeff/mcp-openapi`.
- Agent skill `rasuvaeff-laravel-mcp` in `resources/skills`.
- A PSR-18 client is bound when the application has none; `symfony/cache` is required for the PSR-6 pool.
- The cache the server counts with keeps the types of numbers: on a Redis store the call budget did not limit and notifications were lost.
- Requires `rasuvaeff/mcp` `^0.1.3`: the server rejects a call when the cache reports a failed write and counts a counter the store keeps as text.
- An unknown or empty `guard` fails with `Unknown MCP guard` instead of a `ValueError`.
- Documented: Swoole and RoadRunner checked; under RoadRunner a listen stream arrives when it ends.
- Requires `rasuvaeff/mcp` `^0.1.4`: a listen stream no longer ends the output buffer of Swoole or of the PSR-7 capture under RoadRunner.
