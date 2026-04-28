# IHK AP1 Wiki — für Fachinformatiker:innen

Eine vernetzte, durchsuchbare Wissensdatenbank zur **IHK-Abschlussprüfung Teil 1 (AP1)** für angehende Fachinformatiker:innen. Aufgebaut auf dem offiziellen Prüfungskatalog der IHK.

---

## Was ist das?

Dieser **Obsidian-Vault** enthält den kompletten Pflicht-Prüfungsstoff der AP1 — strukturiert, vernetzt und sofort einsetzbar. Egal ob du **Anwendungsentwicklung**, **Systemintegration**, **Daten- und Prozessanalyse** oder **Digitale Vernetzung** lernst: Die AP1 ist für alle vier Fachrichtungen (und einige weitere IT-Berufe) **gleich** — und dieser Vault deckt sie ab.

---

## Was ist drin?

- **7 Quellenseiten** — eine pro Fragenkomplex der offiziellen IHK-Prüfung (PK-01 bis PK-07)
- **19 Konzeptseiten** — eine pro Pflicht-Thema, mit Quellenangaben, Verlinkungen und Praxis-Beispielen
- **1 zentrale Themenkarte** — Wegweiser durch den ganzen Stoff, mit Doppel-Sicht (Fragenkomplex + Topic)
- **Original-PKs** als PDF in `raw/`
- **OCR-Texte** der PKs als Markdown in `clippings/` — falls du nachvollziehen willst, woher eine Aussage stammt

---

## Wie nutzt du das?

### 1. Vault in Obsidian öffnen

Wenn du Obsidian noch nicht hast: kostenlos auf [obsidian.md](https://obsidian.md) herunterladen.

In Obsidian: **Datei → Tresor wechseln → Ordner als Tresor öffnen** → diesen Ordner auswählen.

### 2. Mit der Themenkarte starten

Öffne `wiki/themen/ap1.md` — das ist dein Einstiegspunkt. Sie zeigt dir:

- **Sicht 1 (Fragenkomplex)** — wie die IHK den Stoff in der Prüfung abfragt
- **Sicht 2 (Topic)** — wie du am besten Schritt für Schritt lernst

Klick einfach auf einen Link — du springst zur Detailseite.

### 3. Lernen mit der Graph-Ansicht

In Obsidian: **Strg + G** öffnet die Graph-Ansicht. Du siehst auf einen Blick, welche Themen wie zusammenhängen. Sehr hilfreich, um den Überblick zu behalten.

### 4. Quellen prüfen

Jede Aussage hat eine Quellenangabe wie `(Quelle: PK-03, Themenkreis 04)`. Du kannst direkt zur Quellenseite (`wiki/quellen/pk-03-it-systeme.md`) und von dort zum OCR-Text in `clippings/PK-03-extracted.md` springen — falls du das offizielle PDF in `raw/PK-03.pdf` anschauen willst.

### 5. Eigene Notizen ergänzen

Du kannst beliebige eigene Notizen anhängen — der Vault gehört dir. Empfehlung: lege einen eigenen Ordner `wiki/eigene-notizen/` an, damit du die Original-Inhalte und deine Ergänzungen sauber trennen kannst.

---

## Was diesen Vault besonders macht

**Rechtssicher**: Alle Inhalte sind aus dem offiziellen IHK-Prüfungskatalog abgeleitet — einem amtlichen Werk nach § 5 UrhG, also gemeinfrei. Keine Übernahmen aus geschützten Lernhilfen.

**Prüfungstreu**: Was im Pflicht-Stoff ist, steht im Hauptteil jeder Konzeptseite mit Quellenangabe. Was darüber hinausgeht (z. B. Lewin-Modell, USV-Klassen, Schadprogramm-Familien), ist klar als **„Vertiefung über AP1-Pflicht hinaus"** abgesetzt — du weißt also immer, was Pflicht und was Bonus ist.

**Vernetzt**: Anders als ein PDF oder Lehrbuch ist der Vault **bidirektional verlinkt** — wenn du auf der Hardware-Seite bist und „Netzwerktechnik" anklickst, springst du dorthin und siehst auch, welche anderen Themen auf Hardware verlinken.

**Aktualisierbar**: Wenn die IHK den Prüfungskatalog ändert (passiert alle paar Jahre), kannst du Updates eines aktualisierten Vaults bekommen.

---

## Struktur des Vaults

```text
ihk-ap1-wiki/
├── README.md                       <- diese Datei (für dich)
├── CLAUDE.md                       <- Pflege-Anleitung (technisch, optional)
├── raw/                            <- offizielle IHK-PKs als PDF
│   └── PK-01.pdf … PK-07.pdf
├── clippings/                      <- OCR-Texte zur Belegspur
│   └── PK-01-extracted.md … PK-07
└── wiki/                           <- der eigentliche Inhalt
    ├── index.md                    <- Inhaltsverzeichnis
    ├── log.md                      <- Änderungsprotokoll
    ├── _tags.md                    <- Tag-Übersicht
    ├── quellen/                    <- 7 Fragenkomplex-Seiten
    ├── konzepte/                   <- 19 Pflicht-Themen
    └── themen/
        └── ap1.md                  <- ← HIER ANFANGEN
```

---

## Lerntipp

**Lerne in dieser Reihenfolge** (entspricht der PK-Reihenfolge — die ist nicht zufällig):

1. **Block A** — Projektmanagement, Team, Wirtschaft *(PK-01, PK-02)*
2. **Block B** — Technik *(PK-03, PK-04)* — am umfangreichsten
3. **Block C** — IT-Sicherheit, Datenschutz, Verträge *(PK-06, PK-07 Themenkreis 01)*
4. **Block D** — Service, Change Management *(PK-07)*
5. **Querschnitt** — Qualitätssicherung *(PK-05)* — der kürzeste Block, kann am Ende kommen

Tipp: Wenn du dich beim Lernen langweilst, drück **Strg + G** und schau dir den Wissens-Graphen an. Du siehst, dass alles miteinander verbunden ist — Projektmanagement hängt mit Wirtschaft und Verträgen zusammen, Hardware mit Netzwerk und Sicherheit. Das hilft dir, ganzheitlich zu denken — und genau das prüft die IHK.

---

## Viel Erfolg in der Prüfung! 🎯
