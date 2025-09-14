Assistant directive: Node.js service (status dashboard) — containerized with Docker. Keep instructions short and self-contained. Do not consult external resources.

Project overview

- Purpose: a small web service that aggregates health/status information from dockerized microservices and serves a status dashboard and simple API endpoints for health checks.
- Goals: reliable status reporting, minimal dependencies, container-first development and CI-friendly builds.

Expected folder structure (adjust if different)

- `src/` — TypeScript source (entry: `src/index.ts`)
- `tests/` — Jest tests
- `Dockerfile`, `docker-compose.yml` (optional) — container and local compose dev
- `package.json`, `package-lock.json`, `tsconfig.json`, `.eslintrc.js`
- `.github/workflows/ci.yml` — CI pipeline
- `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md` (optional)

Coding standards & conventions (short, enforceable)

- Use TypeScript with `strict` enabled in `tsconfig.json`.
- Prefer async/await and small, pure functions where practical.
- Use `eslint` with a standard/airbnb/recommended base and `prettier` for formatting (run `npm run lint` before commits).
- Write unit tests with `jest` and keep tests under `tests/` mirroring `src/` structure.

Tools, libraries, and guessed versions (confirm with maintainer)

- Node.js LTS (>=18, prefer 18 or 20).
- TypeScript ^5.0, Jest ^29, ts-jest for TypeScript support.
- ESLint, Prettier, and optionally `husky` + `lint-staged` for pre-commit checks.
- Docker (for local builds and CI image builds).

Developer commands (canonical — record these in README after confirmation)

- Install (CI):

```bash
npm ci
```

- Build:

```bash
npm run build
```

- Test:

```bash
npm test
```

- Lint:

```bash
npm run lint
```

When unsure or before large changes

- If the repo is empty or you ask to scaffold, propose the exact files to add and wait for user confirmation before creating them.
- Ask the maintainer to confirm Node and TypeScript versions and any preferred eslint rules if not present.

Keep this file short. Put longer style guides and rules in `CONTRIBUTING.md` or `styleguide.md` and reference them from this file.
