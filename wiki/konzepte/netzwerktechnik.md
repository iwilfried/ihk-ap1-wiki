# Konzept: Netzwerktechnik

**Zusammenfassung**: Netzwerkprotokolle, OSI-Modell, Netzwerkkomponenten und VPN-Konfiguration — die Pflicht-Stoff-Schicht des PK-03 und PK-04.
**Quellen**: [[../quellen/pk-03-it-systeme]] (Themenkreis 02, 03) · [[../quellen/pk-04-it-loesungen]] (Themenkreis 05)
**Tags**: #ap1 #netzwerk #ihk #fragenkomplex-03 #fragenkomplex-04
**Zuletzt aktualisiert**: 2026-04-28

---

## PK-Verankerung

PK-03 Themenkreis 02: *„Typische IT-Systeme und deren Einsatzbereiche identifizieren und zuordnen können"* — explizit mit **Netzwerkprotokollen und OSI-Modell**. PK-04 Themenkreis 05: Konfiguration und Troubleshooting von **Netzwerkverbindungen** und **Konsolenbefehle** dafür. (Quelle: [[../quellen/pk-03-it-systeme]], [[../quellen/pk-04-it-loesungen]])

## OSI-Modell (PK-03 Themenkreis 02)

Im PK explizit als Pflicht-Wissen genannt. Sieben Schichten — Standard-Lesart:

| Schicht | Name | Beispiele |
|---|---|---|
| **7** | Anwendung (Application) | HTTP, FTP, SMTP, DNS |
| **6** | Darstellung (Presentation) | TLS/SSL, MIME |
| **5** | Sitzung (Session) | NetBIOS, RPC |
| **4** | Transport | TCP, UDP |
| **3** | Vermittlung (Network) | IP, ICMP, Routing |
| **2** | Sicherung (Data Link) | Ethernet, MAC, ARP |
| **1** | Bitübertragung (Physical) | Kabel, Stecker, LWL |

(Quelle: PK-03, Themenkreis 02) — die Schicht-Namen sind im PK selbst nicht ausgeführt; obige Tabelle ist die Standard-Lesart.

## Netzwerkprotokolle (PK-03 Themenkreis 02)

Im PK explizit als Beispiele:

- **Ethernet**
- **IP**
- **DNS**

(Quelle: PK-03, Themenkreis 02)

## Netzwerk-Hardware (PK-03 Themenkreis 01 + 03)

Im PK aufgeführt:

- **WLAN-Router**
- **Switch**
- **Gateway**
- **Access Point**
- **LWL** (Lichtwellenleiter)
- **Netzwerkkarte**

Plus: **Ethernet-Standards** und **WLAN-Standards** als Vergleichskriterien.

(Quelle: PK-03, Themenkreis 01 und 03)

## Konfiguration und Troubleshooting (PK-04 Themenkreis 05)

PK-Pflicht — sehr operative Liste:

- **IP-Adressen**
- **DHCP**
- **WLAN-Zugang**: Pre-shared Key vs. Enterprise
- **VPN**

(Quelle: PK-04, Themenkreis 05) — Vertiefung VPN siehe unten.

## Konsolenbefehle (PK-04 Themenkreis 05)

Im PK **namentlich aufgeführt** — alle prüfungsrelevant:

**Dateioperationen** (plattformübergreifend):

- `dir` *(Windows)* / `ls` *(Linux)*
- `mkdir`
- `del` *(Windows)* / `rm` *(Linux)*
- `cp`, `copy`
- `chmod` *(Linux)*
- `alias`

**Netzwerk-Troubleshooting**:

- `ipconfig` *(Windows)* / `ifconfig`, `ip` *(Linux)*
- `iproute2`
- `arp`
- `ping`
- `traceroute` *(Linux)* / `tracert` *(Windows)*
- `nslookup`

(Quelle: PK-04, Themenkreis 05)

## VPN

Im PK-04 explizit als Bestandteil der Netzwerkkonfiguration. **Drei Topologien** in der Praxis:

- **End-to-End** — zwei Endgeräte direkt verbinden
- **Site-to-Site** — zwei Netzwerke verbinden (typisch Standort-zu-Standort)
- **End-to-Site** — ein Endgerät an ein Netzwerk anbinden (typisch Home-Office)

**Pflicht-Protokolle** für AP1:

- **L2TP**
- **IPsec**

(Quelle: PK-04, Themenkreis 05) — die obigen Topologie-Bezeichnungen sind im PK nicht namentlich aufgeführt; sie sind die Standard-VPN-Lesart.

## Praxis-Können (PK-03 + PK-04 Beispiele)

- IT-Systeme **konzeptionieren, konfigurieren, testen und dokumentieren** unter Beachtung von Lizenzmodellen, Urheberrechten und Barrierefreiheit
- Marktgängige IT-Systeme hinsichtlich Leistungsfähigkeit beurteilen

(Quelle: PK-03 + PK-04, Beispiele)

## Vertiefung über AP1-Pflicht hinaus

> *(In der Praxis wichtige Inhalte, die im PK nicht explizit genannt sind.)*

**TCP/IP-Modell** (4 Schichten — Vereinfachung gegenüber OSI): Network Access, Internet, Transport, Application.

**TCP vs. UDP**: TCP verbindungsorientiert, UDP verbindungslos. **3-Way-Handshake** (SYN → SYN-ACK → ACK).

**Subnetting**: Netzmasken, CIDR-Notation, Broadcast — wichtig in alten Prüfungen.

**APIPA** (IPv4 169.254.0.0/16) und **SAA — Stateless Address Autoconfiguration** (IPv6).

**DHCP-Lease (DORA-Schema)**: Discover → Offer → Request → Acknowledge.

**DNS-Eintragstypen**: A, AAAA, NS, PTR, MX, SOA, CNAME.

**Firewall-Arten**: Packet Filter, Stateful Inspection, Application Layer (WAF).

**Virtualisierung**: Hypervisor Typ 1 (Bare-Metal) vs. Typ 2 (Hosted), VDI, Container (Docker).

**Cloud-Service-Modelle**: SaaS, IaaS, PaaS, FaaS — siehe [[software]].

## Verwandte AP1-Konzepte

- [[hardware]] — Netzwerk-Hardware
- [[software]] — Cloud, Client-Server
- [[betriebssysteme]] — Konsolenbefehle, IP-Konfiguration
- [[it-sicherheit]] — VPN, Verschlüsselung, Firewall
