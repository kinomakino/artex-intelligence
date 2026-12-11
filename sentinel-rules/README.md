# Microsoft Sentinel rules

Three behaviour rules in KQL, written by MalwareMustDie and adapted by SeguridadSi. They look for how ARTEX works in the cloud, not for its name.

**Data:** [sentinel-rules.csv](sentinel-rules.csv), 3 rows.

## Columns

| Column | Meaning |
|---|---|
| `rule` | Name |
| `tables` | Tables it needs |
| `detects` | What it looks for |
| `source` | Author |
| `kql` | Full query |

## Read this before using it

- Test each query against your own data first. The thresholds (20 accounts, 3 seconds, 20 to 120 seconds) may need adjusting.
- B6 can also match legitimate automation that manages applications.
- Original rules: [MalwareMustDie MMD-072-2026](https://github.com/unixfreaxjp/malwaremustdie/tree/master/etc/artex-stix-osquery-sigma-kql-snort-suricata-yara). Keep the author line when you share them.
