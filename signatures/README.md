# Signatures

Regular expressions that name ARTEX, or a renamed build of it, in honeypot, proxy or web server logs.

**Data:** [signatures.csv](signatures.csv), 95 rows.

## Columns

| Column | Meaning |
|---|---|
| `names` | Tool the pattern names: ARTEX, FORANG or ycode |
| `confidence` | `high` names the tool. `medium` is a hint that needs a second sign |
| `where` | Field to search: user agent, any attacker text, url path, command or mcp client name |
| `pattern` | JavaScript regular expression, without delimiters |
| `flags` | Flags of the expression. `i` ignores case |
| `description` | What it matches |
| `source` | Who wrote it |

## Read this before using it

- Apply each pattern only to the field in `where`. A pattern meant for the user agent gives false positives on other text.
- The patterns use lookbehind, so engines such as RE2 need them adapted.
