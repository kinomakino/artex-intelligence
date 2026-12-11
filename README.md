# ARTEX threat intelligence

Indicators, detection rules and first-hand observations of **ARTEX**, an autonomous penetration testing framework driven by AI agents that is being used in real attacks, and of its renamed builds (AntiFox, ScopeWeaver, FORANG, ycode and others).

It brings together what [SeguridadSi](https://www.seguridadsi.com) has seen on its own [Sugardaddy](https://sugardaddy.seguridadsi.com) honeypots and what other teams have published, with the source of every row.

Snapshot of 2026-12-11.

## Contents

Each folder has a `README.md` that explains the data and a CSV file with the data itself.

| Section | Data | Rows |
|---|---|---|
| [Detections on our honeypots](detections/) | [detections.csv](detections/detections.csv) | 136 |
| [Indicators](indicators/) | [indicators.csv](indicators/indicators.csv) | 217 |
| [IP addresses](ips/) | [ips.csv](ips/ips.csv) | 4,446 |
| [Signatures](signatures/) | [signatures.csv](signatures/signatures.csv) | 95 |
| [Suricata rules](suricata-rules/) | [suricata-rules.csv](suricata-rules/suricata-rules.csv) | 157 |
| [Microsoft Sentinel rules](sentinel-rules/) | [sentinel-rules.csv](sentinel-rules/sentinel-rules.csv) | 3 |
| [Behaviour](behaviour/) | [behaviour.csv](behaviour/behaviour.csv) | 14 |

CSV files are UTF-8, comma separated, with a header row.

## Before you block

- **Check dates.** Addresses change hands.
- **Check confidence.** `low` and `unrated` rows are for hunting, not for blocking.
- **Azure app ids are legitimate applications.** Read the note in [indicators](indicators/).

## Who is behind this

- **[SeguridadSi](https://www.seguridadsi.com)**: cybersecurity training and services for companies.
- **[Sugardaddy](https://sugardaddy.seguridadsi.com)**: the deception and honeypot platform by SeguridadSi that recorded the [detections](detections/) in this repository. It has a free Community edition.

## Sources and licences

| Source | Licence |
|---|---|
| [SeguridadSi](https://www.seguridadsi.com): honeypot observations, own signatures and text | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [ThreatDefence, agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections), commit `b82d006` | [MIT](licenses/threatdefence-MIT.txt) |
| [MalwareMustDie MMD-072-2026](https://github.com/unixfreaxjp/malwaremustdie/tree/master/etc/artex-stix-osquery-sigma-kql-snort-suricata-yara), by MalwareMustDie.org - @unixfreaxjp | [Detection Rule License 1.1](licenses/malwaremustdie-DRL-1.1.txt) |
| [Cisco Talos, ARTEX and beyond](https://github.com/Cisco-Talos/IOCs/blob/main/2026/11/artex-and-beyond.txt) | [CC0 1.0](licenses/cisco-talos-CC0-1.0.txt) |

Each row keeps the licence of its source. Where a row names another team, such as Eye Security or Datadog, ThreatDefence or MalwareMustDie collected it from that team's public report.

The data is provided as is, without warranty.
