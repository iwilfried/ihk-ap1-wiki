# Änderungsprotokoll

Chronologisches Log aller Änderungen am Vault. Neueste Einträge oben.

Format pro Eintrag: `JJJJ-MM-TT — Quelle/Aktion — kurze Beschreibung`

---

## 2026-04-28

- **Vault initialisiert** als eigenständiger AP1-Vault — abgesplittet aus dem persönlichen `llm-wiki`-Vault.
- **Inhaltsbasis**: ausschließlich der offizielle IHK-Prüfungskatalog (PK-01 bis PK-07) — amtliches Werk nach § 5 UrhG, gemeinfrei.
- **Struktur**:
  - 7 Quellenseiten (`wiki/quellen/pk-01-arbeitsaufgaben.md` bis `pk-07-leistungserbringung.md`)
  - 19 Konzeptseiten in `wiki/konzepte/` (flach, ohne Sub-Ordner)
  - 1 zentrale Themenkarte `wiki/themen/ap1.md` mit Doppel-Sicht
  - 7 Original-PKs in `raw/`
  - 7 OCR-Texte in `clippings/` als Belegspur
- **Bewusst ausgeschlossen**:
  - **Multimedia** und **Internet/Web-Programmierung** (HTML/CSS/JS/PHP) — im PK nicht namentlich gefordert
  - **Marketing-Tiefen** (AIDA, Produktlebenszyklus, Diffusion of Innovations) — im PK nur knapp gefordert
  - **Macke-Cluster-Quellenseite** und **Stefan-Macke-Personenseite** — bleiben im persönlichen Wiki, nicht im Verkaufsprodukt
  - **Cross-Cluster-Referenzen** zu anderen Themen (Karriere, Lernen) — entfernt für standalone-Tauglichkeit
- **Inhaltliche PK-Korrekturen**, die in den Konzeptseiten enthalten sind:
  - PK-06 nennt **3 Schutzziele** (CIA), nicht 4
  - PK-06 fordert **hybride Verschlüsselung** als drittes Pflicht-Glied
  - PK-07 nennt nur **3 Aufbauorganisations-Formen** (Mehrlinien, Einlinien, Matrix)
  - PK-04 nennt **KI-Software** namentlich als Pflicht-Konfigurationsgegenstand
  - PK-03 hat eigenständigen **Energieeffizienz-Themenkreis**
  - PK-04 nennt **NAS** als Verfügbarkeits-Maßnahme
  - PK-02 fordert mehrfach **englischsprachige Texte**
- **Verwaltungsdateien neu erstellt**:
  - `CLAUDE.md` — Pflege-Anleitung für künftige Updates (PK-Bibel-Regel, Ordnerstruktur, Templates)
  - `README.md` — für den Käufer / Lerner: Was ist das, wie nutzt du es, Lerntipp
  - `wiki/index.md` — Inhaltsverzeichnis aller 27 Wiki-Seiten
  - `wiki/_tags.md` — Tag-Übersicht
  - `wiki/log.md` — diese Datei
