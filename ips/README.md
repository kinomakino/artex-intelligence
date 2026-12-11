# IP addresses

Addresses of ARTEX consoles, command and control servers and attack sources, merged from several public lists and our honeypots.

**Data:** [ips.csv](ips.csv), 4,446 rows.

## Columns

| Column | Meaning |
|---|---|
| `ip_or_network` | Address or CIDR range |
| `confidence` | `high`: a mark of ARTEX itself. `medium`: behaviour, or an address from a past incident. `low`: generic, do not block on it alone. `unrated`: the source gives no rating. |
| `class` | Console, probable console, infrastructure, attack report, or seen on our honeypots. Several can apply |
| `port` | Console port, when known |
| `campaign_or_context` | Campaign or reason it is listed |
| `source` | Who published it |
| `last_reported` | Last date given by the source |
| `review_by` | Date after which it should be checked again |
| `other_tools` | Other tools seen on the same address |

## Read this before using it

- **Addresses change hands.** Check `last_reported` and `review_by` before blocking.
- **An exposed console is not proof that the address attacks.** It may also be a decoy.
- Ranges cover addresses that nobody has reported one by one. Use them to hunt, not to block.
