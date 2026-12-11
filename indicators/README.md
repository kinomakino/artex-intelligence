# Indicators

Strings, user agents, file names, domains, hashes, URL paths and other marks of ARTEX and its renamed builds. IP addresses are in [ips](../ips/).

**Data:** [indicators.csv](indicators.csv), 217 rows.

## Columns

| Column | Meaning |
|---|---|
| `type` | Kind of indicator |
| `value` | The indicator. `<n>`, `<ip>` and `*` are variable parts |
| `confidence` | `high`: a mark of ARTEX itself. `medium`: behaviour, or an address from a past incident. `low`: generic, do not block on it alone. `unrated`: the source gives no rating. |
| `mmd_tier` | MalwareMustDie tier, when it has one: T1 confirmed, T2 behaviour, T3 past incident, T4 generic |
| `description` | What it is |
| `source` | Who published it |
| `first_reported` | Date given by the source |
| `reference` | Link to the source |

## Read this before using it

- **The Azure app ids are legitimate ConnectWise applications. Do not block them.** They matter only when roles or credentials change, or when the sign-in comes from an address in the list.
- Some values are shared with legitimate software or services, such as `webhook.site` or the mitmproxy certificate. They are marked `low`.
