# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this is

**ProtonMail Pro MCP** — a Model Context Protocol server that gives AI agents
(Claude Code, Claude Desktop, Cursor, any MCP client) email over ProtonMail via
a locally running **Proton Bridge**. Published to npm as
`@ronamosa/protonmail-pro-mcp`, MIT, owned by Ron Amosa.

**It is public and installed by other people** (`npx @ronamosa/protonmail-pro-mcp`).
Treat it as a shipped library, not a personal scratch repo: backward compatibility,
security currency, and the README's documented behaviour are contracts with users.

## Architecture

- `src/index.ts` — entry; selects the transport (stdio by default, StreamableHTTP
  when run as an HTTP server on `PORT`).
- `src/server.ts` — the `McpServer`; registers the 18 tools.
- `src/tools/` — the tool surface, grouped by job: `reading.ts`, `sending.ts`,
  `drafts.ts`, `folders.ts`, `actions.ts` (move/label/mark), `system.ts`.
- `src/services/` — the transport layer to Proton Bridge: `imap.ts` (read/search),
  `smtp.ts` (send), `attachment.ts` (lookup + retrieval, including ambiguous-name
  and index-based cases).
- `src/config.ts` — env config (see the README's variable table). `types.ts`,
  `logger.ts` support them.

Credentials come only from the environment. `PROTONMAIL_PASSWORD` is the
**Bridge-generated** password, never the ProtonMail login. Nothing credential-
shaped belongs in the repo — `.env` stays untracked.

## Commands

Node `>=18`. ProtonMail support depends on Proton Bridge running locally.

```bash
npm run build       # tsc -> dist/
npm run typecheck   # tsc --noEmit
npm run lint        # eslint src/
npm run format      # prettier --write 'src/**/*.ts'
npm test            # vitest run
npm run render:diagrams   # regenerate docs/images/*.svg from docs/diagrams/*.mmd
```

`npm test` is the CI gate and runs **headless** — the vitest suites
(`config`, `server`, `imap`, `attachment`) mock Bridge, so no live account or
credentials are needed. CI runs typecheck → lint → build → test.

## How to verify

- **Unit changes:** `npm run typecheck && npm run lint && npm test`. This is
  what CI enforces and what an unattended session can rely on.
- **Anything touching IMAP/SMTP/attachment behaviour against a real mailbox**
  needs Proton Bridge and real credentials, so it cannot be verified in CI or a
  headless session. The manual path is `npm run test:attachments:manual`
  (Bridge required; it sends a self-addressed email and leaves it in INBOX).
  Flag in the PR when a change affects live-mailbox behaviour that the unit
  suite cannot cover.
- When a diagram's shape changes, update `docs/diagrams/*.mmd` and re-render.

## Rules that bind work on this repo

- **It is a published package with users.** Don't break tool names, arguments,
  or documented env behaviour without a version bump and a note; prefer additive
  change. Keep the README's variable table and tool list true to the code.
- **No credentials, no mailbox data, no `.env` in the repo**, ever — not in
  fixtures, tests, or examples. Tests mock Bridge.
- **Security currency matters here more than in a private repo:** this handles
  email credentials for third parties. Keep dependencies current.
- Conventional-commit messages (`feat:`, `fix:`, `build(deps):`, `docs:`).
