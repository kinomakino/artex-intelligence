# Suricata rules

Suricata rules for ARTEX and related agentic attack tools, by ThreatDefence and MalwareMustDie.

**Data:** [suricata-rules.csv](suricata-rules.csv), 157 rows.

## Columns

| Column | Meaning |
|---|---|
| `sid` | Rule identifier |
| `message` | Alert text |
| `source` | Author |
| `rule` | Full rule, ready to load |

## Use

The `rule` column holds each rule as published. To write them to a file:

```bash
python3 -c "import csv; [print(r['rule']) for r in csv.DictReader(open('suricata-rules.csv'))]" > artex.rules
```

Most rules look at HTTP in clear text, so they need to run where TLS is already terminated.

For updates, go to the authors: [ThreatDefence](https://github.com/ThreatDefence/agentic-attack-detections) and [MalwareMustDie](https://github.com/unixfreaxjp/malwaremustdie/tree/master/etc/artex-stix-osquery-sigma-kql-snort-suricata-yara).
