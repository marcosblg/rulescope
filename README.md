***Español** · [English](README.en.md)*

# RuleScope

**Qué deja pasar tu firewall y qué no debería.** Auditor de reglas de pfSense y OPNsense en un solo archivo HTML. Sin servidor, sin instalación y sin que el `config.xml` salga de tu equipo.

[![RuleScope con el ejemplo incluido: clic para ver el vídeo](docs/captura.png)](docs/demo.mp4)

**[Pruébalo en el navegador](https://marcosblg.github.io/rulescope/)** · [Vídeo de demo (37 s)](docs/demo.mp4)

[RackScope](https://github.com/marcosblg/rackscope) te dice *dónde está* cada equipo, [SubnetScope](https://github.com/marcosblg/subnetscope) *qué IP tiene*, [AssetScope](https://github.com/marcosblg/assetscope) *cuándo caduca su garantía* y [CertScope](https://github.com/marcosblg/certscope) *cuándo caduca su certificado*. RuleScope te dice *qué queda abierto a Internet*.

🌐 En español y en inglés: sale en el idioma de tu navegador y se cambia con el botón **ES / EN**.

## Cómo se usa

1. Descarga la configuración **sin cifrar**:
   - pfSense: *Diagnostics › Backup & Restore › Download configuration as XML*.
   - OPNsense: *System › Configuration › Backups › Download configuration*.
2. Abre `index.html` y arrastra el `config.xml` (o pulsa **Cargar ejemplo**).
3. Arriba ves la **nota de 0 a 100**, el **mapa de lo que queda expuesto a Internet** (clic en una caja para ir a su regla o NAT) y los **hallazgos por interfaz**. Debajo, la lista completa por gravedad.

## Qué revisa

| Gravedad | Qué busca |
|---|---|
| **Crítica** | Desde la WAN, *any → any*. Servicios de administración o inseguros abiertos a cualquier origen: RDP, SMB/NetBIOS, Telnet, bases de datos (SQL Server, MySQL, PostgreSQL, Oracle, MongoDB, Redis), VNC, WinRM, SNMP, Winbox, la web o el SSH del propio firewall, NAS y grabadores de cámaras. También por NAT. |
| **Alta** | Rangos de más de 100 puertos abiertos desde la WAN. SSH o FTP abiertos a cualquier origen. NAT a un equipo interno sin limitar el origen. |
| **Media** | Reglas que nunca se aplican porque otra anterior ya cubre ese tráfico. LAN que sale a Internet sin control. Reglas de la WAN sin registro. |
| **Baja** | Reglas y NAT desactivados, reglas sin descripción, duplicadas. Alias vacíos o sin usar. |

- Si el origen está limitado a IPs concretas (dirección o alias de hosts/redes), la gravedad baja un nivel.
- Las VPN abiertas desde la WAN (OpenVPN, WireGuard, IPsec) no se marcan.
- La regla de filtro que crea un NAT no se marca aparte: se juzga en el NAT.

## Qué muestra

- Arriba, el **recuento por gravedad**; cada tarjeta filtra.
- En medio, los **hallazgos**: gravedad, regla o NAT, motivo e interfaz. Filtro por interfaz y búsqueda. Al pulsar uno, salta a su fila.
- Abajo, **todas las reglas** por interfaz y en orden (más NAT y alias), con los hallazgos marcados en cada fila.
- **Comparar** con otro `config.xml` (el de después): reglas y NAT añadidos, quitados y cambiados, y hallazgos nuevos y resueltos.
- **Exportar**: informe en PDF (vía imprimir) y CSV para Excel.

## Privacidad y seguridad

- Solo lectura: no se conecta a nada (CSP `connect-src 'none'`) ni guarda el archivo; al cerrar la pestaña se olvida. Solo recuerda el tema y el idioma.
- Del `config.xml` solo se leen interfaces, alias, reglas y NAT. Usuarios, hashes, claves y certificados no se tocan.
- Se rechazan XML con DOCTYPE o entidades, copias cifradas, archivos de más de 50 MB y más de 20 000 reglas. Cada campo se valida; lo que no vale se descarta con aviso.
- El CSV neutraliza las celdas que empiezan por `=`, `+`, `-`, `@` o `＠`.

## Límites de la v1

- OPNsense: solo reglas en formato clásico (`<filter>`). Si hay reglas del formato nuevo (*Automation*), se avisa y no se revisan.
- El sombreado se busca dentro de cada interfaz. Las reglas flotantes se listan aparte.
- FortiGate y el cruce con SubnetScope llegarán más adelante.

## Ejemplos y pruebas

- `docs/ejemplos/`: configuraciones inventadas (pfSense de una pyme, la misma tras corregir, y OPNsense).
- `index.html#selftest`: comprobación automática; el título de la pestaña dice `OK` o `FALLA`.

## Licencia

[AGPL-3.0](LICENSE).
