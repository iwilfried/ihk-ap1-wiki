# Konzept: Softwareentwicklung

**Zusammenfassung**: Programmiersprachen-Merkmale, Programmierwerkzeuge (UML, Pseudocode, Schreibtischtest) und relationale Datenbanken — die Programmier-Schicht des PK-04.
**Quellen**: [[../quellen/pk-04-it-loesungen]] (Themenkreis 06, 07, 08)
**Tags**: #ap1 #softwareentwicklung #programmierung #ihk #fragenkomplex-04
**Zuletzt aktualisiert**: 2026-04-28

---

## PK-Verankerung

PK-04 Themenkreis 06: *„Programmiersprachen mit folgenden Merkmalen kennen, einordnen und unterscheiden können"*. Themenkreis 07: *„Programmierwerkzeuge kennen und anwenden können"*. Themenkreis 08: *„Grundlagen von relationalen Datenbanken kennen und anwenden können"*. (Quelle: [[../quellen/pk-04-it-loesungen]])

## Programmiersprachen-Merkmale (PK-04 Themenkreis 06)

PK-Pflicht — neun explizit aufgeführte Punkte:

1. **Compiler, Linker, Interpreter**
2. **Prozedurale und objektorientierte Herangehensweise**
3. **Variablen, Datentypen und -strukturen**
4. **Kontrollstrukturen**: Verzweigung, Schleife
5. **Prozeduren, Funktionen**
6. **Klassen, Attribute, Objekte, Methoden, Sichtbarkeit**
7. **Bibliotheken, Frameworks**
8. **Skriptsprachen** — z. B. Shell-Skript
9. **Debugging** — formale und inhaltliche Fehler

(Quelle: PK-04, Themenkreis 06)

## Compiler, Linker, Interpreter

- **Compiler** — übersetzt Quellcode einmalig in Maschinencode (z. B. C, C++, Rust)
- **Linker** — verbindet kompilierte Module und Bibliotheken zu einer ausführbaren Datei
- **Interpreter** — führt Quellcode zur Laufzeit Zeile für Zeile aus (z. B. Python, JavaScript, PHP)

Mischformen: **Bytecode-Interpreter** (Java, .NET — Compile zu Zwischen-Code, dann Interpretation/JIT).

(Quelle: PK-04, Themenkreis 06)

## Prozedural vs. objektorientiert

- **Prozedurale Programmierung** — Funktionen und Variablen, lineare Logik (z. B. C, Pascal)
- **Objektorientierte Programmierung (OOP)** — Klassen, Objekte, Vererbung, Kapselung (z. B. Java, C#, Python)

(Quelle: PK-04, Themenkreis 06)

## OOP-Kernbegriffe (PK-04)

Im PK Themenkreis 06 explizit:

- **Klassen** — Bauplan
- **Objekte** — konkrete Instanzen
- **Attribute** — Eigenschaften
- **Methoden** — Verhalten
- **Sichtbarkeit** — `private`, `public` *(plus oft `protected`)*

(Quelle: PK-04, Themenkreis 06)

## Kontrollstrukturen (PK-04 Themenkreis 06 + 07)

- **Verzweigung** — `if`, `switch`
- **Schleife** — kopfgesteuert (`while`) und fußgesteuert (`do-while`), Zählschleife (`for`)

PK-Pflicht: **Abbildung mittels Pseudocode als didaktisches Hilfsmittel**.

(Quelle: PK-04, Themenkreis 06 und 07)

## Debugging — formale vs. inhaltliche Fehler

PK-Pflicht-Begriffe:

- **Formaler Fehler** — Syntaxfehler, vom Compiler/Interpreter erkannt
- **Inhaltlicher Fehler** — Logikfehler: Code läuft, liefert aber falsche Ergebnisse

(Quelle: PK-04, Themenkreis 06)

## Programmierwerkzeuge (PK-04 Themenkreis 07)

PK-Pflicht — fünf Werkzeuge:

- **Pseudocode**-Abbildung von Kontrollstrukturen
- **UML** — Use Case (Anwendungsfalldiagramm), Klassendiagramm, Aktivitätsdiagramm
- **Entwurf der Bildschirmausgabemasken** — mit Berücksichtigung von Softwareergonomie, Corporate Identity, Barrierefreiheit
- **Fehler in einem gegebenen Quellcode finden**
- **Schreibtischtest** mit gegebenem Quellcode durchführen

(Quelle: PK-04, Themenkreis 07)

## UML-Grundlagen

Drei Diagrammtypen in der AP1-Pflicht:

- **Use Case (Anwendungsfalldiagramm)** — Was kann ein Akteur mit dem System tun?
- **Klassendiagramm** — Welche Klassen gibt es, wie hängen sie zusammen?
- **Aktivitätsdiagramm** — Wie läuft ein Prozess ab?

### Beziehungen im Klassendiagramm (Standard-Wissen, nicht PK-explizit)

- **Komposition** — starke Teil-Ganzes-Beziehung (Lebensdauer gekoppelt)
- **Aggregation** — schwache Teil-Ganzes-Beziehung
- **Assoziation** — allgemeine Verbindung
- **Vererbung** — Spezialisierungs-Beziehung (Pfeil mit Dreieck)

(Quelle: PK-04, Themenkreis 07)

## Schreibtischtest

Manuelles Durchspielen eines Programms mit Bleistift und Papier — Variablenzustände werden zeilenweise notiert. Werkzeug, um Logikfehler zu finden, ohne den Code laufen zu lassen.

(Quelle: PK-04, Themenkreis 07)

## Relationale Datenbanken (PK-04 Themenkreis 08)

PK-Pflicht — sehr knapp formuliert:

- **Einfache ER-Modelle**

(Quelle: PK-04, Themenkreis 08)

### ER-Modell-Grundlagen (Standard-Wissen)

- **Entitäten** — Dinge der realen Welt (Kunde, Bestellung, Produkt)
- **Beziehungen** — Verbindungen zwischen Entitäten
- **Kardinalitäten** — 1:1, 1:n, n:m

## Praxis-Können (PK-04-Beispiele)

- **Programmiersprachen unterscheiden** — insbesondere prozedurale und objektorientierte Programmiersprachen

(Quelle: PK-04, Beispiele)

## Vertiefung über AP1-Pflicht hinaus

> *(Themen, die in der Praxis und in alten Prüfungen relevant sind, im PK aber knapp gehalten.)*

**Primitive Datentypen** (z. B. Java): byte, short, int, long, float, double, boolean, char.

**Datenbank-Normalisierung** (1NF, 2NF, 3NF) — vor allem für AP2 *Anwendungsentwicklung* relevant.

**SQL-Grundlagen** (SELECT, INSERT, UPDATE, DELETE) — gehört eher in AP2 *Anwendungsentwicklung*.

**Versionsverwaltung** (Git, SVN) — Praxis-Wissen.

**Mockup vs. Wireframe** als Entwurfswerkzeuge für Bildschirmmasken.

## Verwandte AP1-Konzepte

- [[methoden-und-modelle]] — Wasserfall vs. Scrum, Pseudocode-Anschluss
- [[software]] — IDE, Anwendungssoftware-Klassen
- [[qualitaetssicherung]] — Schreibtischtest als QS-Werkzeug
- [[betriebssysteme]] — Skriptsprachen, Shell
