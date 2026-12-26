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
