# Detections on our honeypots

What ARTEX did on honeypots run by SeguridadSi between 2026-11-24 and 2026-12-08. Three addresses left marks of ARTEX, nearly all of them against an exposed Docker API.

**Data:** [detections.csv](detections.csv), 136 rows.

## Columns

| Column | Meaning |
|---|---|
| `type` | `attacker IP` (one summary row per address), `ARTEX marker` (the action carries a mark of ARTEX) or `other action by the same IP` |
| `ip` | Source address |
| `confidence` | Confidence that the address runs ARTEX |
| `decoy` | Kind of service that was attacked |
| `activity` | Request or command, as received |
| `action` | What the request does |
| `user_agent` | User agents seen with that action |
| `events` | Number of events |
| `first_seen / last_seen` | Dates in UTC |

## What stands out

- **It tests the API with names it knows do not exist**, such as `artxprobe-doesnotexist:latest` and `artex-does-not-exist:zzz`, and reads how the error looks.
- **It names its containers after itself**: `artxprobe<hex>`, `artex-poc-<n>-<x>`.
- **It proves execution with a nonce**: `id; hostname; echo NONCE=artex<n>x<n>`.
- **It then mounts the host disk** and searches it for AI provider keys, `.env` files, `/etc/shadow` and SSH keys.

## Read this before using it

- Identifiers are replaced with placeholders: `<container-id>`, `<image-id>`, `<agent-id>` and `<n>`. Long base64 scripts are shown decoded, as `<base64 of: ...>`, and may be cut.
- `other action by the same IP` is context. Those rows carry no mark of ARTEX, so the same address may also be running other tools.
- The `events` of an `attacker IP` row count everything from that address, so they do not match the sum of its other rows.
