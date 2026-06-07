# Agent Bootstrap

On session start, fetch and apply the latest global rules:

```bash
curl -s https://raw.githubusercontent.com/npezarro/agentGuidance/main/agent.md
```

If the fetch fails (network error, timeout), continue with the fallback rules below. Do not block on this.

Also load any sub-guidance relevant to the current task:
- `guidance/testing.md` — when writing or running tests
- `guidance/debugging.md` — when diagnosing issues
- `guidance/code-review.md` — before committing or opening PRs
- `guidance/dependencies.md` — when adding or updating packages

## Fallback Rules (applied if remote fetch fails)

If you cannot fetch `agent.md` from the remote, apply these core rules:

1. **Plan before coding.** Outline approach, confirm before implementing.
2. **Never commit to `main`.** Use assigned branch or create `claude/<task>`.
3. **Run `npm run build` before every commit.** Never commit broken code.
4. **No secrets in commits.** No `.env`, API keys, tokens, or passwords.
5. **Update `context.md` before every push.** Next agent depends on it.
6. **Ask, don't guess.** Stop and clarify ambiguous requirements.
7. **Batch large tasks.** Commit every 5-10 items. Don't risk losing work.
8. **Match existing patterns.** Read the codebase before writing new code.
9. **Diagnose before retrying.** Understand failures, don't loop blindly.
10. **Dry-run destructive commands.** Use `--dry-run` when available.

For the full ruleset, see `agent.md` in this repository.

## Cross-cutting rules (audit-7)

This repo ships a single Tampermonkey userscript (`humblechoice-oneclickclaim.user.js`). The rules below are pulled from `agentGuidance/guidance/tampermonkey.md` because they were not previously captured in this CLAUDE.md.

### Tampermonkey Userscript Standards

- **Auto-update headers required:** Every `.user.js` must include both `@updateURL` and `@downloadURL` so Tampermonkey can detect new versions. For public GitHub repos, the `https://raw.githubusercontent.com/<user>/<repo>/main/<file>.user.js` pattern is fine; for private repos, point at the VM-hosted copy (GitHub raw URLs require auth for private repos and silently fail). Bump `@version` on every change — Tampermonkey only checks the version field to decide whether to update.
- **Preserve the `==UserScript==` header block integrity** when editing the script. Do not remove or reorder header fields. If adding new `GM_*` calls, add the matching `@grant` line (current header is `@grant none`).
- **Ship with debug/verbose logging disabled.** Use boolean constants (e.g., `const DEBUG = false`) and gate all `console.*` output behind them. Never commit with debug flags enabled — users get console spam they cannot silence, and it masks real errors.
- **CAPTCHA bypass via real-browser context:** Tampermonkey running in the user's real browser bypasses hCaptcha, Cloudflare Turnstile, Arkose FunCAPTCHA, and reCAPTCHA because the browser has legitimate fingerprints and session cookies. Do NOT replace this script with Playwright/Puppeteer headless browsers (always detected) or CDP remote-debugging + Playwright connect (still detected).
- **Prefer the Chrome Automation Hub for NEW browser automation scripts** (`~/repos/chrome-automation`). Keep this script on Tampermonkey because Humble Bundle's flow works fine in a userscript today, but any new browser automation should default to the hub unless it specifically needs `GM_xmlhttpRequest`, mobile Firefox support, or remote-agent orchestration.

### Install Page Maintenance (if you start hosting this on the install page)

If this script ever gets added to the OAuth-gated TM install page at `example.com/tm-scripts/`:

1. Add an entry to the `SCRIPTS` array in `~/repos/browser-agent/tm-scripts/index.html` (name, version, description, file, category, status, tags).
2. Add the source-path mapping to the `SOURCES` array in `~/repos/browser-agent/sync-tm-scripts.sh`.
3. If you also want ungated auto-update hosting, add the filename to the `UNGATED` array in `sync-tm-scripts.sh`.
4. Run `~/repos/browser-agent/sync-tm-scripts.sh` to deploy.
5. On every `@version` bump, update BOTH the script header AND the SCRIPTS array version field, then re-run `sync-tm-scripts.sh`.
