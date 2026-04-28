# Quelle: PK-06 — Umsetzen, Integrieren und Prüfen von Maßnahmen zur IT-Sicherheit und zum Datenschutz

**Typ**: Offizieller IHK-Prüfungskatalog, **Fragenkomplex 06**
**Rechtsbezug**: § 4 Absatz 2 Nummer 6 der Verordnung über die Berufsausbildung der Fachinformatiker:innen
**Originaldatei**: `raw/PK-06.pdf` *(gescannt)* · OCR-Text: `clippings/PK-06-extracted.md`
**Lernfelder**: LF 4
**Qualität**: ⭐⭐⭐⭐⭐ — amtliches Werk nach § 5 UrhG, gemeinfrei
**Tags**: #ap1 #ihk #pruefungskatalog #fragenkomplex-06
**Zuletzt aktualisiert**: 2026-04-28

---

## Was prüft dieser Fragenkomplex?

Umsetzen, Integrieren und Prüfen von Maßnahmen zur **IT-Sicherheit** und zum **Datenschutz** — der einzige Fragenkomplex, der sich exklusiv auf LF 4 (das Sicherheits-Lernfeld) bezieht. (Quelle: `clippings/PK-06-extracted.md`)

## Themenkreise

### 01 — Regelungen zur IT-Sicherheit auf Grundschutzniveau im eigenen Arbeitsbereich analysieren, anwenden und ihre Einhaltung überprüfen

**Schutzziele:**

- **Verfügbarkeit, Vertraulichkeit und Integrität der Daten**

**Maßnahmen zur Informationssicherheit:**

- **Technisch-organisatorische Maßnahmen (TOM)**
- **Unterscheidung** von IT-Sicherheitsbeauftragtem und Datenschutzbeauftragtem im Betrieb
- **IT-Sicherheitsrichtlinien** wie Passwort-Policy
- **Technische Maßnahmen**: Virenschutz, Personal Firewall, Verschlüsselung *(inkl. Unterscheidung **symmetrisch, asymmetrisch und hybrid**)*
- **Personelle Maßnahmen**, Entwicklung des Sicherheitsbewusstseins
- **Auszüge aus BSI IT-Grundschutz-Kompendium**

**Datenschutz** — Einhaltung der Grundzüge der Datenschutzgesetze, **national und auf EU-Ebene**:

- **DSGVO, BDSG**
- **Definition von personenbezogenen Daten**
- **Rechte der Betroffenen**
- **Konsequenzen der Einwilligung der Betroffenen**
- **Maßnahmen** wie Anonymisierung und Pseudonymisierung

(Quelle: ebd.)

### 02 — Schutzbedarfsanalyse im eigenen Arbeitsbereich aufgrund betrieblicher Vorgaben nach BSI IT-Grundschutz durchführen

Schutzbedarfsanalyse für vier Objekt-Kategorien:

- **Anwendungen**
- **IT-Systeme**
- **Räume, Infrastruktur**
- **Kommunikationsverbindungen**

(Quelle: ebd.)

### 03 — Modellierung eines arbeitsplatzbezogenen Sicherheitskonzepts nach BSI IT-Grundschutz

- **Bausteine** aus dem Grundschutzkatalog
- **Schutzbedarfskategorien** (normal, hoch, sehr hoch) ableiten und begründen
- **Risiko-Klassifikation**, z. B. mit Matrix
- **Informations-Sicherheitsmanagementsystem (ISMS)** kennen und unterstützen

(Quelle: ebd.)

### 04 — Umsetzung des arbeitsplatzbezogenen Sicherheitskonzepts unterstützen können

- **Schaffung eines Sicherheitsbewusstseins** bei den Mitarbeitern, z. B. **Security by Design, Security by Default**
- **IT-Sicherheitsmanagement** durch technische (infrastrukturelle), organisatorische und personelle Schutzmaßnahmen
- **Härtung Betriebssystem** (Schwachstellen schließen)
- **Datensicherung/Backup-Verfahren**
- **Sicherung der Verfügbarkeit**, z. B. NAS
- **Zugangs- und Zugriffskontrolle**
- **Verschlüsselungstechniken** (symmetrische, asymmetrische und hybride Verschlüsselung)
- **Hashwerte, Zertifikate und digitale Signaturen** verwenden
- **Authentifizierung** (z. B. Zweifaktor) kennen, **Passwort-Policy** bewerten
- **Personal Firewall** anpassen, z. B. Softwarezugriff auf Internet sperren

(Quelle: ebd.)

## Beispiele für betriebliche Handlungen / Qualifikationen

- **Betriebliche Vorgaben und rechtliche Regelungen** zur IT-Sicherheit und zum Datenschutz **einhalten**
- **Sicherheitsanforderungen** von IT-Systemen analysieren und Maßnahmen zur IT-Sicherheit **ableiten, abstimmen, umsetzen und evaluieren**

(Quelle: ebd.)

## Verbundene Wiki-Konzeptseiten

- [[../konzepte/it-sicherheit]] — Schutzziele, BSI, Backup, Bedrohungen, Kryptographie
- [[../konzepte/datenschutz]] — DSGVO, Grundsätze, Betroffenenrechte
- [[../konzepte/netzwerktechnik]] — Firewall-Anschluss

## Eigene Notizen

- **PK-06 nennt nur 3 Schutzziele** (Vertraulichkeit, Integrität, Verfügbarkeit) — Macke und meine bisherige Konzeptseite haben **vier** (plus Authentizität). Authentizität ist **nicht** im offiziellen PK-Pflicht-Stoff. **Wichtig zu wissen für die Prüfung.**
- **Verschlüsselung** wird im PK explizit als Trio gefordert: **symmetrisch, asymmetrisch UND hybrid** — das hybride Schema (z. B. wie es TLS nutzt) wird oft übersehen.
- **NAS** ist explizit genannt — Network Attached Storage als Verfügbarkeits-Maßnahme.
- **Was Macke hat, was im PK nicht steht**: WLAN-Sicherheit (WEP, WPA, WPS), Malware-Familien-Liste (Trojaner, Keylogger etc.), Angriffsarten (XSS, SQL-Injection, CSRF), DMZ. Das ist **Bonus-Wissen**, nicht Pflicht.
