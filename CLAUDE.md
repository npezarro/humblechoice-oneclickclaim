# Agent Bootstrap

On session start, read and apply the global rules from the local clone:

```bash
AG="$HOME/repos/agentGuidance"; [ -d "$AG" ] || AG="$HOME/agentGuidance"; cat "$AG/agent.md"
```

If the clone is missing, continue with the fallback rules below. Do not block on
this. The source repo is private, so an unauthenticated fetch returns 404; the
public mirror is github.com/npezarro/openAgentGuidance (infrastructure-specific
guidance excluded).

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

## Tampermonkey Standards

- Every `.user.js` file must include `@updateURL` and `@downloadURL` headers pointing to the hosting domain (not GitHub raw URLs, which require auth for private repos).
- Bump `@version` on every change so Tampermonkey detects the update.
- Ship with all debug/verbose logging flags disabled. Use boolean constants (`const DEBUG = false`) and gate console output behind them. Never commit `true` to production.
- Deploy updated scripts via `~/repos/browser-agent/sync-tm-scripts.sh` to sync to VM hosting.

## Userscript Header Integrity

- Preserve the `==UserScript==` header block integrity when editing `humblechoice-oneclickclaim.user.js`. Do not remove or reorder header fields.
- The header currently uses `@grant none`. If adding new `GM_*` functions, add the corresponding `@grant` line to the userscript header.

## CAPTCHA Bypass Pattern

- This is a claim/checkout flow that runs in the user's real browser. Tampermonkey scripts in a real browser bypass CAPTCHA (hCaptcha, Cloudflare Turnstile, Arkose FunCAPTCHA, Google reCAPTCHA) because the browser has legitimate fingerprints and session cookies. This is the preferred approach for automating claim flows on sites that may add a challenge.
- **Do NOT** try to replace this script with headless Playwright/Puppeteer (always detected), CDP remote debugging + Playwright connect (challenges still detect it), or eval-based loaders (`GM_*` functions are sandboxed per-script and can't be shared via `window.*` or passed to `eval`).

## Preferred Platform for New Automation

- **New browser automation scripts should default to the Chrome Automation Hub extension** (`~/repos/chrome-automation`) rather than Tampermonkey. The hub provides module management, URL pattern matching, autoRun/FAB-triggered execution, and avoids TM's per-tab sandbox CPU overhead. This existing script stays on Tampermonkey because it predates the hub and works fine here.
- **Still use Tampermonkey when:** the script needs `GM_xmlhttpRequest` for CORS bypass on sites that block extension fetch; the remote agent pattern with server-side orchestration applies; mobile Firefox automation is required (extensions don't run on Firefox Android); or a dedicated extension already exists. See `chrome-automation/CLAUDE.md` for the module system, porting guide, and world selection rules.

## Userscript Hosting & Install Page

This script is registered in two places outside this repo — the OAuth-gated userscript install page (`browser-agent/tm-scripts/index.html`) and the `SOURCES` map in `browser-agent/sync-tm-scripts.sh`. From `agentGuidance/guidance/tampermonkey.md`:

- **Bumping the version is a two-file change.** Update `@version` in `humblechoice-oneclickclaim.user.js` AND the matching `version` field for this script in the install page's `SCRIPTS` array, then run `sync-tm-scripts.sh`. Updating only the userscript leaves the install page advertising a stale version, and users installing from it think they already have the fix.
- **Ungated hosting is required for self-hosted auto-update.** `sync-tm-scripts.sh` publishes every script into the OAuth-gated install directory; only filenames listed in its `UNGATED` array are also copied to the public path. If `@updateURL`/`@downloadURL` are ever repointed from GitHub raw to the self-hosted copy, add this filename to `UNGATED` in the same change — otherwise Tampermonkey's update check receives a login page instead of the script and auto-update silently stops.
- **A new userscript added to this repo is not deployed until it is registered.** Add it to the `SCRIPTS` array in the install page and to the `SOURCES` map in `sync-tm-scripts.sh`, then run the sync script.

## DOM Interaction Rules for the Claim Loop

`startClaim()` drives someone else's JS-rendered page: it clicks the multiselect toggle, then
clicks every unclaimed card in a loop, then clicks "claim all". From the DOM Interaction Gotchas
in `agentGuidance/guidance/tampermonkey.md`:

- **Re-query selectors inside click loops; never reuse a node list captured before a state
  change.** Modern frameworks replace DOM nodes on each state update, so the elements collected
  by `getUnclaimedBoxes()` before the multiselect toggle can be detached by the time the loop
  clicks them. A click on a detached node throws no error and does nothing — the loop finishes,
  the status message still says every item was selected, and the user is told games were claimed
  that never were. Re-run `document.querySelector`/`querySelectorAll` on each iteration (or
  re-collect after the toggle settles) rather than trusting the cached array.
- **Add a stall guard and report what actually happened.** After each click, read the element's
  own state (e.g. the selected/claimed class on its `.content-choice` parent) and confirm it
  changed. If it did not, retry once and then stop and surface a partial-result message. Never
  print a success count derived only from how many clicks were *issued*.
- **A click that silently does nothing usually means an intercepting overlay, not a rotted
  selector.** Cookie-consent banners, modals, and sticky headers swallow pointer events on the
  element underneath. Dismiss them at the start of the flow, and check for one as the first
  diagnostic before rewriting a selector that used to work.
- **Prefer real interactive elements over text or wrapper matches.** When a target has to be
  found by text, query `button` elements first, then `[aria-label*="..."]`, and use a generic
  text search last — a non-interactive `<div>`/`<span>` carrying the same label often appears
  earlier in the DOM, and clicking it is a no-op.
