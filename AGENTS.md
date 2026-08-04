# AGENTS.md

## Commands

- Run: `npm run dev` (nodemon) or `npm start`. Both use `node --env-file=.env .`, so a `.env` file must exist (requires Node 20.6+; repo runs Node 26). Copy `.env.example` and fill `PORT`, `HOSTNAME`, `MONGO_URI`, `ORIGINS`. `.env` is gitignored.
- No lint, formatter, or typecheck configured. `npm test` is a no-op (`echo "No test specified"`); do not add tests expecting a runner.

## Dependencies

- Only `express` and `exhandlers` are direct deps (plus dev `nodemon`). `mongoose`, `cors`, and `bcrypt` are transitive deps of `exhandlers` and are imported directly by models — this only works via npm hoisting. Do not remove `exhandlers` or add direct deps without checking.

## `exhandlers` package

Custom middleware/utility library. Everything the app's custom logic needs comes from it:
- Middleware: `errorHandler`, `corsHandler(origins)`, `logHandler`, `notFoundHandler`, `mongoHandler(uri)`
- Utilities: `asyncHandler`, `hashHandler` (bcrypt)

Controllers wrap handlers in `asyncHandler` and throw errors instead of returning error responses. `errorHandler` in `index.js` maps them to `res.status(err.status || 500).json({ success: false, message: err.message })` — bare `Error`s always return 500, so attach a `status` (e.g. `const e = new Error("bad request"); e.status = 400; throw e;`) to return 4xx. Follow this pattern for new endpoints.
- `corsHandler(origins)` treats `ORIGINS` as a comma-separated string matched by exact `origin` header equality (no trimming) — no spaces between entries.

## Architecture

- Entrypoint: `index.js` (express app; no `app.js`/`server.js`). Mounts routers at `/api/health`, `/api/auth`, `/api/user`, `/api/posts`, then `notFoundHandler` and `errorHandler`.
- Per-domain folders in `src/`: `routes/*.js` (express.Router, `module.exports = router`), `controllers/*.js`, `models/*.js` (Mongoose schemas, `module.exports = model`).
- Mostly a stub template: all controllers except `authController.register` are empty async handlers.

## Gotchas

- MongoDB is **disabled**: `mongoHandler(uri)` is commented out in `index.js:29`. DB routes will hang/fail until uncommented.
- `server.listen(port, hostname, ...)` in `index.js:31` reads env vars directly; no default values, so missing `.env` breaks startup.
- Never return raw Mongoose docs in responses — they include `password`/`token`/`tokenExpiry`. `authController.register` strips them via destructuring; copy that pattern.
