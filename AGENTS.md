# Agent notes (product repo)

Product commands, once dependencies are installed (none of these has been run yet):

- `npm install` (first time; creates the lockfile - commit it), then `npm ci`
- `npm test` - Vitest over `tests/**/*.test.ts`
- `npm run typecheck` - `tsc --noEmit` (excludes `supabase/functions/draft-approve`, which is Deno)
- `npm run build` / `npm run dev`
- `npm run eval` - prints the synthetic pilot tables (see `results/results.md`)
- Edge function: `deno check supabase/functions/draft-approve/index.ts`

Rules: keep the pure core in `supabase/functions/_shared/provenance/` free of browser/Deno/npm imports;
use explicit `.ts` import extensions; never put server secrets in `VITE_` variables; synthetic data only in
fixtures/eval. Plans, status and agent notes live in the outer folder, not in this repo.

<!-- xexport-auto:begin -->
## Chat autosave

Export this session at start, after a completed batch, and before a final report. Use the exact session id. Use `--format both`.

    xexport current --source <claude|codex|cursor|grok|antigravity> --session-id "<exact own session id>" \
        --format both --mode append --out "C:\Users\Roy Harden\OneDrive\PJ-OD\SoftwareFactory\.chatexports"

Session id: `CODEX_THREAD_ID`, `CURSOR_CONVERSATION_ID`, `CLAUDE_CODE_SESSION_ID`, `GROK_SESSION_ID`, or `ANTIGRAVITY_CONVERSATION_ID`. Verify the returned session id. Do not use `--mode replace` to repair identity.
<!-- xexport-auto:end -->

