# Local patches — omarchy-openclaw

This clone tracks upstream `AlexandrLebegue/omarchy-openclaw` (`origin`) and carries
local patches on branch `fix/secretref-resolution`, pushed to our fork
(`fork` remote → `Aldubai78/omarchy-openclaw`) for cleaner update tracking.

## Patch 1 — Resolve SecretRef gateway tokens (bridge.mjs)
**Commits:** `74cdbab`, `c9e8b94`

Upstream reads `gateway.auth.token` / `gateway.remote.token` from openclaw.json and
stringifies whatever it finds. When the token is a SecretRef object
(`{source, provider, id}` — how OpenClaw stores secrets), the bridge sends
`"[object Object]"` as the bearer token and the gateway rejects every connection
with `token_mismatch`.

The patch:
- Detects SecretRef objects among the token candidates and resolves them to plaintext
  via OpenClaw's own SDK resolver (`plugin-sdk/secret-ref-runtime`,
  `resolveSecretRefValues({config, env, cache})`) — the same code path the CLI uses.
- Preserves candidate precedence: `OC_GATEWAY_TOKEN` env > `gateway.remote.token` >
  `gateway.auth.token`; first usable candidate wins; plaintext strings pass through
  unchanged.
- On resolution failure: warns on stderr (never logging token values), skips to the
  next candidate, falls back to an empty token.
- SDK lookup uses the stable export path `dist/plugin-sdk/secret-ref-runtime.js`
  (no hardcoded hashed dist filenames), honors `OC_OPENCLAW_ROOT`, and searches known
  install roots.
- Hardening (review round): loud warning for unsupported non-string token candidates;
  SDK error messages sanitized (high-entropy runs redacted) before stderr relay.

## Patch 2 — @openclaw/gateway-client bump
**Commit:** `4b7c8f8`
`2026.10.5` → `^2026.12.8` (package.json + lockfile) to match the gateway version.

## Round-2 review hardening (v2.1, 2026-12-26)
- Arrays are no longer misrouted into the SecretRef path; they get the loud
  unsupported-candidate warning (review A2 finding).
- Warnings never include `ref.id` or raw SDK error text; diagnostics keep
  `source:provider`, error code, and error name only. Regex redaction was
  bypassable (short/dotted secrets) — removed in favor of not relaying messages
  (review B2 findings F1/F2).
- SDK import + resolution bounded by a 5s timeout; on timeout the bridge warns
  and falls through to the next candidate / empty token instead of hanging
  (review B2 finding F3).
- Whitespace-only string candidates deliberately fall through to the next
  candidate; upstream main short-circuits to an empty token. Documented
  deviation (review A2 finding).
- Accepted risk (review B2 finding F4): importing OpenClaw's SDK executes it
  with `process.env` access. `OC_OPENCLAW_ROOT` and install roots are trusted
  configuration; a malicious SDK is out of scope for this patch.

## Re-applying after a plugin update
1. Update the plugin to the new upstream release (Omarchy plugin update).
2. In this directory:
   ```bash
   git fetch origin
   git checkout fix/secretref-resolution
   git rebase origin/main    # if upstream touched bridge.mjs, resolve conflicts keeping the patch hunks
   git push --force-with-lease fork fix/secretref-resolution
   ```
3. Restart the plugin (toggle off/on in Omarchy settings) and confirm the bridge
   connects: `client connected ... auth=token` in the gateway journal.
