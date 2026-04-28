# Konzept: Betriebssysteme

**Zusammenfassung**: Aufgaben eines Betriebssystems, Filemanagement, Konsolenarbeit und Konfiguration — die System-Ebene zwischen Hardware und Anwendung.
**Quellen**: [[../quellen/pk-04-it-loesungen]] (Themenkreis 03, 05) · [[../quellen/pk-03-it-systeme]] (Themenkreis 02, 03)
**Tags**: #ap1 #betriebssysteme #ihk #fragenkomplex-04
**Zuletzt aktualisiert**: 2026-04-28

---

## PK-Verankerung

PK-04 Themenkreis 03 nennt Betriebssysteme explizit: *„Einsatzzweck, Filemanagement, Freigaben managen"*. Themenkreis 05 vertieft mit *„Installation und Konfiguration des Betriebssystems"* sowie *„Arbeiten mit der Kommandozeile"*. (Quelle: [[../quellen/pk-04-it-loesungen]])

## Aufgaben eines Betriebssystems (PK-04 Themenkreis 03)

Im PK explizit:

- **Einsatzzweck** — Vermittler zwischen Hardware und Anwendung
- **Filemanagement** — Verwaltung von Dateien und Verzeichnissen
- **Freigaben managen** — Zugriffsrechte, Netzwerkfreigaben

(Quelle: PK-04, Themenkreis 03)

## Filesysteme (PK-03 Themenkreis 03)

Im PK namentlich:

- **FAT32** — älter, plattformübergreifend, max. 4 GB Dateigröße
- **NTFS** — Windows-Standard, Rechtevergabe, große Dateien
- **APFS** — Apple File System (macOS, iOS)
- **ext4** — Linux-Standard

(Quelle: PK-03, Themenkreis 03)

## Installation und Konfiguration (PK-04 Themenkreis 01 und 05)

Im PK-Pflicht:

- **Betriebssysteme**, **BIOS, UEFI**
- **Partitionierungen / Formatierungen**
- **Netzwerkanbindungen**
- **IP(v4/v6)-Konfiguration**
- **Remote-Desktop**
- **KI-Software** *(modernes PK-Element)*

(Quelle: PK-04, Themenkreis 01 und 05)

## Kommandozeile (PK-04 Themenkreis 05)

Im PK explizit als Pflicht-Tätigkeit:

- **Arbeiten mit der Kommandozeile**
- **Befehlssyntax**
- **Parameter**

### Konsolenbefehle (PK-04 Themenkreis 05)

Plattformübergreifend in der Prüfung verlangt:

**Dateioperationen:**

- `dir` *(Windows)* / `ls` *(Linux)*
- `mkdir`
- `del` *(Windows)* / `rm` *(Linux)*
- `cp`, `copy`
- `chmod` *(Linux)* — Rechte ändern
- `alias` — Befehlsabkürzungen

**Netzwerk-Troubleshooting:**

- `ipconfig` *(Windows)* / `ifconfig`, `ip` *(Linux)*
- `iproute2`
- `arp`
- `ping`
- `traceroute` *(Linux)* / `tracert` *(Windows)*
- `nslookup`

(Quelle: PK-04, Themenkreis 05) — Vertiefung Netzwerk-Konsole siehe [[netzwerktechnik]].

## Einbindung in eine Domäne (PK-03 Themenkreis 02)

Im PK explizit als Lernziel — typisch im Active-Directory-Kontext (Windows) oder via LDAP/Kerberos (plattformübergreifend). (Quelle: PK-03, Themenkreis 02)

## Praxis-Können (PK-04-Beispiele)

- IT-Systeme **konzeptionieren, konfigurieren, testen und dokumentieren** — was die Betriebssystem-Konfiguration einschließt

(Quelle: PK-04, Beispiele)

## Vertiefung über AP1-Pflicht hinaus

> *(Wissen, das in der Praxis und in alten Prüfungen vorkommt, im PK aber nicht namentlich.)*

**Multitasking**: kooperativ vs. präemptiv.

**Prozess vs. Task vs. Thread**: Prozess hat eigenen Speicher, Threads teilen sich Speicher innerhalb eines Prozesses.

**Betriebssystem-Familien**: Linux, Windows, Android, iOS, macOS, BSD.

**Linux-Distributionen**: Debian, Ubuntu, SUSE, Red Hat, Arch.

**Linux-Verzeichnisbaum**: `/bin`, `/boot`, `/dev`, `/etc`, `/home`, `/lib`, `/root`, `/sbin`, `/var`.

**Linux-Rechte**: `ugo + rwx` — User/Group/Others mit Read/Write/Execute. Beispiel: `chmod 755 file` = rwxr-xr-x.

**Unterschied Unix vs. Linux**: Unix ist ältere Familie und zertifiziert; Linux ist Unix-ähnlich, aber kein zertifiziertes Unix.

## Verwandte AP1-Konzepte

- [[hardware]] — BIOS, UEFI, Bootvorgang
- [[software]] — Betriebssystem als Systemsoftware
- [[netzwerktechnik]] — IP-Konfiguration, Konsolen-Tools
- [[it-sicherheit]] — Härtung, Berechtigungen
- [[softwareentwicklung]] — Skript-Sprachen, Shell-Skripte
