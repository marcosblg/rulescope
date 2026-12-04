***Español** · English below*

# Novedades de RuleScope

## v1.1 — 4 de diciembre de 2026

- Vista gráfica: nota de 0 a 100, mapa de lo que queda expuesto a Internet (clic para ir a la regla o NAT) y hallazgos por interfaz con barras de gravedad (clic para filtrar).

## v1.0 — 27 de noviembre de 2026

- Auditor de reglas de firewall: arrastra el `config.xml` de pfSense u OPNsense y te dice qué queda expuesto a Internet, por gravedad (crítica, alta, media, baja).
- Detecta *any → any* desde la WAN, servicios de administración abiertos (RDP, SMB, bases de datos, la web o el SSH del firewall, NAS, cámaras), NAT sin limitar el origen, rangos amplios, reglas tapadas, duplicadas, sin registro o sin descripción, y alias vacíos o sin usar.
- Recuento por gravedad, lista de hallazgos con filtros y tabla completa de reglas, NAT y alias con los hallazgos marcados.
- Compara dos `config.xml`: reglas añadidas, quitadas y cambiadas, y hallazgos nuevos y resueltos.
- Informe en PDF y CSV para Excel. No guarda el archivo ni se conecta a nada.

---

# RuleScope changelog

## v1.1 — December 4, 2026

- Visual overview: a 0–100 score, a map of what's exposed to the Internet (click to jump to the rule or NAT) and findings by interface with severity bars (click to filter).

## v1.0 — November 27, 2026

- Firewall rule auditor: drop a pfSense or OPNsense `config.xml` and it tells you what's exposed to the Internet, by severity (critical, high, medium, low).
- Finds *any → any* from the WAN, open management services (RDP, SMB, databases, the firewall's web UI or SSH, NAS, cameras), NAT without a source limit, wide port ranges, shadowed, duplicate, unlogged or undescribed rules, and empty or unused aliases.
- Counts by severity, a filterable findings list and the full table of rules, NAT and aliases with findings marked.
- Compares two `config.xml` files: added, removed and changed rules, plus new and resolved findings.
- PDF report and CSV for Excel. It doesn't store the file or connect anywhere.
