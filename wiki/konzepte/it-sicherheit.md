# Konzept: IT-Sicherheit

**Zusammenfassung**: Schutzziele (CIA-Trio nach offiziellem PK), Maßnahmen-Trias (technisch-organisatorisch-personell), BSI-Grundschutz, Verschlüsselung, Backup, Authentifizierung — der gesamte Sicherheits-Komplex aus PK-06.
**Quellen**: [[../quellen/pk-06-it-sicherheit-datenschutz]] (Themenkreis 01–04)
**Tags**: #ap1 #it-sicherheit #security #ihk #fragenkomplex-06
**Zuletzt aktualisiert**: 2026-04-28

---

## PK-Verankerung

PK-06 ist der **einzige Fragenkomplex** der AP1, der sich exklusiv auf **Lernfeld 4** bezieht. Themenkreise 01–04 decken alle Aspekte der IT-Sicherheit + Datenschutz ab. (Quelle: [[../quellen/pk-06-it-sicherheit-datenschutz]])

## Schutzziele — drei nach offiziellem PK (CIA)

> ⚠️ **Wichtig**: Das **offizielle PK-06 nennt drei Schutzziele**, nicht vier. Authentizität ist *kein* PK-Pflicht-Stoff für AP1.

PK-06 Themenkreis 01 explizit: *„Gewährleistung von Verfügbarkeit, Vertraulichkeit und Integrität der Daten."*

- **Vertraulichkeit (Confidentiality)** — Daten nur für Berechtigte zugänglich
- **Integrität (Integrity)** — Daten unverändert / korrekt
- **Verfügbarkeit (Availability)** — Daten / Systeme nutzbar, wenn benötigt

(Quelle: PK-06, Themenkreis 01)

## Maßnahmen-Trias (PK-06 Themenkreis 01)

PK-Pflicht — drei Maßnahmen-Klassen:

### Technisch-organisatorische Maßnahmen (TOM)

PK-06 nennt explizit:

- **Virenschutz**
- **Personal Firewall**
- **Verschlüsselung** *(siehe unten — Trio Pflicht)*

### Organisatorische Maßnahmen

- **IT-Sicherheitsbeauftragter** im Betrieb
- **Datenschutzbeauftragter** *(zu unterscheiden vom IT-Sicherheitsbeauftragten — PK-Pflicht!)*
- **IT-Sicherheitsrichtlinien** wie Passwort-Policy

### Personelle Maßnahmen

- Entwicklung des **Sicherheitsbewusstseins** der Mitarbeiter

(Quelle: PK-06, Themenkreis 01)

## Verschlüsselung — Trio Pflicht (PK-06 Themenkreis 01)

PK-06 fordert **drei** Verschlüsselungstechniken:

- **Symmetrische Verschlüsselung** — ein Schlüssel für Verschlüsseln und Entschlüsseln (z. B. AES)
- **Asymmetrische Verschlüsselung** — Schlüsselpaar: öffentlich + privat (z. B. RSA)
- **Hybride Verschlüsselung** — Kombination beider; in der Praxis Standard (z. B. TLS)

(Quelle: PK-06, Themenkreis 01)

> Praxis-Beispiel hybrid: TLS nutzt asymmetrisch zur Schlüsselübergabe, dann symmetrisch für die schnelle Massenverschlüsselung.

## BSI IT-Grundschutz (PK-06 Themenkreis 01–03)

PK-Pflicht über mehrere Themenkreise verteilt:

- **Auszüge aus BSI IT-Grundschutz-Kompendium** (Themenkreis 01)
- **Schutzbedarfsanalyse** für vier Objekt-Kategorien (Themenkreis 02):
  - Anwendungen
  - IT-Systeme
  - Räume, Infrastruktur
  - Kommunikationsverbindungen
- **Bausteine** aus dem Grundschutzkatalog (Themenkreis 03)
- **Schutzbedarfskategorien** — drei Stufen:
  - **Normal**
  - **Hoch**
  - **Sehr hoch**
- **Risiko-Klassifikation**, z. B. mit Matrix
- **Informations-Sicherheitsmanagementsystem (ISMS)** kennen und unterstützen

(Quelle: PK-06, Themenkreis 02 und 03)

## Sicherheitskonzept-Umsetzung (PK-06 Themenkreis 04)

PK-Pflicht — sehr operative Liste:

- **Security by Design, Security by Default**
- **IT-Sicherheitsmanagement** durch technische, organisatorische, personelle Schutzmaßnahmen
- **Härtung des Betriebssystems** — Schwachstellen schließen
- **Datensicherung / Backup-Verfahren**
- **Sicherung der Verfügbarkeit** — z. B. **NAS** *(Network Attached Storage — namentlich im PK!)*
- **Zugangs- und Zugriffskontrolle**
- **Hashwerte, Zertifikate und digitale Signaturen** verwenden
- **Authentifizierung** — z. B. Zweifaktor *(2FA)*
- **Passwort-Policy** bewerten
- **Personal Firewall** anpassen — z. B. Softwarezugriff auf Internet sperren

(Quelle: PK-06, Themenkreis 04)

## Datenschutz-Bezug innerhalb PK-06 (Themenkreis 01)

PK-06 verklammert IT-Sicherheit und Datenschutz. Vertiefung siehe [[datenschutz]].

## Praxis-Können (PK-06-Beispiele)

- **Betriebliche Vorgaben und rechtliche Regelungen** zur IT-Sicherheit und zum Datenschutz **einhalten**
- **Sicherheitsanforderungen** von IT-Systemen analysieren und Maßnahmen zur IT-Sicherheit **ableiten, abstimmen, umsetzen und evaluieren**

(Quelle: PK-06, Beispiele)

## Vertiefung über AP1-Pflicht hinaus

> *(Sicherheits-Wissen, das in der Praxis und in alten Prüfungen relevant ist, im PK aber nicht namentlich aufgeführt.)*

### Authentizität als 4. Schutzziel

In der deutschen Lehrbuch-Tradition oft als **viertes Schutzziel** ergänzt — international und im PK-06 aber **nicht** Pflicht. Bedeutung: Echtheit / Herkunftsnachweis von Daten.

### Schadprogramm-Familien

Virus, Wurm, Trojaner, Ransomware, Spyware, Adware, Scareware, Hoax, Keylogger, Rootkit, Botnetz, Dialer (veraltet).

### Angriffsarten

Phishing, Sniffing, Spoofing, Man-in-the-Middle, SQL-Injection, XSS, CSRF, Session Hijacking, DoS/DDoS.

### Hacker-Typen

White Hat, Black Hat, Gray Hat, Cracker, Script-Kiddies.

### WLAN-Sicherheit

WEP (unsicher), WPA, WPA2, WPA3 — jeweils PSK oder Enterprise (RADIUS). Verschlüsselungs-Standards: AES, TKIP, SAE.

### Firewall-Typen

Packet Filter, Stateful Inspection, Application Layer (WAF), Personal Firewall.

### DMZ und Port-Forwarding

DMZ — Demilitarized Zone als Pufferzone zwischen Internet und Internem Netz.

## Verwandte AP1-Konzepte

- [[datenschutz]] — der rechtliche Bruder, im PK-06 verklammert
- [[netzwerktechnik]] — VPN, Firewall, Verschlüsselungs-Protokolle
- [[hardware]] — NAS, Härtung-Anschluss
- [[software]] — Sicherheitsbestimmungen bei Software-Einsatz
- [[betriebssysteme]] — Härtung, Rechte, Berechtigungen
- [[change-management]] — Patch-Management
