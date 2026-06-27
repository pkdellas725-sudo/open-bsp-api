# AGENTS.md

See `README.md`, `CONTRIBUTING.md`, and `AUTH.md` for the full picture.
`CLAUDE.md` covers production/edge-function debugging against the hosted
Supabase project.

## Cursor Cloud specific instructions

This is a Supabase project: Deno Edge Functions (TypeScript) under
`supabase/functions/` plus a Postgres schema, all orchestrated by the local
Supabase stack. There is no Node `package.json` to install (it is gitignored);
the Supabase CLI is run via `npx supabase`, and Deno fetches its own deps on
demand. Deno and Docker are pre-installed in the VM; the startup update script
only warms the Supabase CLI and the Deno module cache.

### Services / how to run

- Local stack (Postgres + PostgREST REST API + Kong + Auth + Storage + Studio +
  edge runtime): `npx supabase start`. It applies all migrations and loads
  `supabase/seed.sql`. Studio is at http://127.0.0.1:54323, the API gateway at
  http://127.0.0.1:54321, Postgres at
  `postgresql://postgres:postgres@127.0.0.1:54322/postgres`.
  `npx supabase start` prints the local `anon`/`service_role`/publishable keys.
- Edge Functions (dev, hot-reload):
  `npx supabase functions serve --env-file supabase/functions/.env.example`.
  `supabase/functions/.env.example` only holds (empty) Meta/WhatsApp secrets;
  `SUPABASE_URL`/`SUPABASE_ANON_KEY` are injected automatically.
- Docker must be running for any of the above. `dockerd` is started in the
  background during setup; if Docker is down, start it (`sudo dockerd &`) and
  ensure the socket is accessible (`sudo chmod 666 /var/run/docker.sock`). This
  VM runs Docker 29 with `fuse-overlayfs` and the containerd snapshotter
  disabled (`/etc/docker/daemon.json`); do not switch the storage driver.

### Lint / type-check (mirrors `.github/workflows/check.yml`)

- `deno fmt --check`
- `cd supabase/functions && deno lint && deno check .`
- `cd plugin && deno lint && deno check .`

Note: `deno fmt --check` currently reports `README.md` as unformatted (a
pre-existing trailing `# deploy` line at the end of the file) — this is
unrelated to any code change.

### Auth quick reference (see `AUTH.md`)

- REST API: send the local `anon` (or publishable) key as the `apikey` header
  and the OpenBSP API key as the `api-key` header. Do NOT put the OpenBSP key in
  `Authorization` (PostgREST rejects it as a non-JWT).
- The seed creates an OpenBSP API key `1234567890` scoped to the "Mountain
  Peaks" organization (`3a182d8d-d6d8-44bd-b021-029915476b8c`), handy for local
  REST/MCP calls.

### Known gotcha: edge function boot vs esm.sh

Invoking edge functions that import `@supabase/supabase-js@2.54` (e.g. `mcp`,
`agent-client`, `whatsapp-*`) can fail locally with `Worker failed to boot` /
`Module not found ".../@supabase/storage-js@2.90.0/dist/module/StorageClient"`.
This is an upstream esm.sh problem serving the `dist/module` type chain that the
edge runtime's graph builder follows; plain `deno run`/`deno check` succeed
because Deno uses the `denonext` target. It is transient and external to this
repo — retry later, or exercise the underlying logic through the REST API /
`deno` directly. The hosted deployment is unaffected.
