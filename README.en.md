*[Español](README.md) · **English***

# RuleScope

**What your firewall lets through, and what it shouldn't.** A rule auditor for pfSense and OPNsense in a single HTML file. No server, no install, and the `config.xml` never leaves your computer.

[![RuleScope with the built-in example: click to watch the video](docs/captura.png)](docs/demo.mp4)

**[Try it in your browser](https://marcosblg.github.io/rulescope/)** · [Demo video (37 s)](docs/demo.mp4)

[RackScope](https://github.com/marcosblg/rackscope) tells you *where* each device is, [SubnetScope](https://github.com/marcosblg/subnetscope) *which IP it has*, [AssetScope](https://github.com/marcosblg/assetscope) *when its warranty ends* and [CertScope](https://github.com/marcosblg/certscope) *when its certificate expires*. RuleScope tells you *what's open to the Internet*.

🌐 In Spanish and English: it follows your browser's language and switches with the **ES / EN** button.

## How to use it

1. Download the configuration **unencrypted**:
   - pfSense: *Diagnostics › Backup & Restore › Download configuration as XML*.
   - OPNsense: *System › Configuration › Backups › Download configuration*.
2. Open `index.html` and drop the `config.xml` (or click **Load example**).
3. At the top you get a **0–100 score**, a **map of what's exposed to the Internet** (click a box to jump to its rule or NAT) and **findings by interface**. Below, the full list by severity.

## What it checks

| Severity | What it looks for |
|---|---|
| **Critical** | *any → any* from the WAN. Management or insecure services open to any source: RDP, SMB/NetBIOS, Telnet, databases (SQL Server, MySQL, PostgreSQL, Oracle, MongoDB, Redis), VNC, WinRM, SNMP, Winbox, the firewall's own web UI or SSH, NAS and camera recorders. Also through NAT. |
| **High** | Ranges of more than 100 ports open from the WAN. SSH or FTP open to any source. NAT to an internal host without a source limit. |
| **Medium** | Rules that never apply because an earlier rule already covers that traffic. LAN going out to the Internet unchecked. WAN rules without logging. |
| **Low** | Disabled rules and NAT, rules without a description, duplicates. Empty or unused aliases. |

- If the source is limited to specific IPs (an address or a host/network alias), the severity drops one level.
- VPNs open from the WAN (OpenVPN, WireGuard, IPsec) are not flagged.
- The filter rule created by a NAT is not flagged on its own: the NAT is judged instead.

## What it shows

- At the top, **counts by severity**; each card is a filter.
- In the middle, the **findings**: severity, rule or NAT, reason and interface. Interface filter and search. Click one to jump to its row.
- At the bottom, **every rule** by interface and in order (plus NAT and aliases), with findings marked on each row.
- **Compare** with another `config.xml` (the later one): added, removed and changed rules and NAT, plus new and resolved findings.
- **Export**: PDF report (via print) and CSV for Excel.

## Privacy and security

- Read-only: it connects to nothing (CSP `connect-src 'none'`) and doesn't store the file; closing the tab forgets it. Only the theme and language are remembered.
- Only interfaces, aliases, rules and NAT are read from the `config.xml`. Users, hashes, keys and certificates are never touched.
- XML with a DOCTYPE or entities, encrypted backups, files over 50 MB and more than 20,000 rules are refused. Every field is validated; anything invalid is skipped with a note.
- The CSV neutralises cells starting with `=`, `+`, `-`, `@` or `＠`.

## v1 limits

- OPNsense: classic-format rules only (`<filter>`). If new-format (*Automation*) rules are present, you get a note and they're not checked.
- Shadowing is checked within each interface. Floating rules are listed separately.
- FortiGate and the SubnetScope cross-check will come later.

## Examples and tests

- `docs/ejemplos/`: made-up configurations (a small-business pfSense, the same one after fixing, and OPNsense).
- `index.html#selftest`: automatic check; the tab title says `OK` or `FALLA`.

## License

[AGPL-3.0](LICENSE).
