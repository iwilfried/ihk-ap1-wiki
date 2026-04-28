# Konzept: Methoden und Modelle

**Zusammenfassung**: Vorgehensmodelle (Wasserfall, Scrum) und Visualisierungs-Werkzeuge (Strukturplan, Netzplan, Gantt) — die operative Methoden-Schicht des Projektmanagements für AP1.
**Quellen**: [[../quellen/pk-01-arbeitsaufgaben]] (Themenkreis 01) · [[../quellen/pk-04-it-loesungen]] (Themenkreis 07: Pseudocode)
**Tags**: #ap1 #projektmanagement #methoden #ihk #fragenkomplex-01
**Zuletzt aktualisiert**: 2026-04-28

---

## PK-Verankerung

PK-01 Themenkreis 01 verlangt: *„Projektphasen am Beispiel des Wasserfallmodells bzw. SCRUM definieren können"* sowie *„Projektplanung mithilfe von Strukturplan, Netzplan und Gantt-Diagramm"*. (Quelle: [[../quellen/pk-01-arbeitsaufgaben]])

## Wasserfallmodell

Klassische sequenzielle Projektphasen — jede Phase wird abgeschlossen, bevor die nächste beginnt:

1. **Analyse** (Anforderungen)
2. **Entwurf** (Konzept)
3. **Implementierung** (Bau)
4. **Test** (Verifikation)
5. **Betrieb** (Betreuung)

Vorteile: klar strukturiert, dokumentationsfreundlich. Nachteile: rigide, späte Korrekturen schwierig.

(Quelle: PK-01, Themenkreis 01) — Konkrete Phasennamen sind im PK nicht ausgeführt; die obige Reihung ist die Standard-Lesart.

## SCRUM (agiles Projektmanagement)

Iterativ-inkrementelles Vorgehen mit kurzen Zyklen (Sprints, typisch 1–4 Wochen). Im PK explizit neben Wasserfall als „Beispiel" genannt.

Drei zentrale Rollen *(im PK nicht namentlich gefordert, aber Standard-Wissen)*:

- **Product Owner** — Verantwortlich für Produkt-Vision und Backlog-Priorisierung
- **Scrum Master** — Coach des Teams, sorgt für Methodik-Einhaltung
- **Entwicklungsteam** — selbstorganisiert

Pflicht-Bezug aus PK: SCRUM-Phasen unterscheiden zu können vs. Wasserfall (was ist sequenziell vs. iterativ).

(Quelle: PK-01, Themenkreis 01)

## Strukturplan (Projektstrukturplan, PSP)

Statische Sicht: Zerlegung des Gesamtprojekts in Arbeitspakete und Teil-Aufgaben. Drei Vorgehensweisen:

- **Top-Down (deduktiv)** — vom Großen zum Kleinen
- **Bottom-Up (induktiv)** — vom Kleinen zum Großen
- **Yo-Yo (Gegenstromverfahren)** — beide Richtungen iterativ

(Quelle: PK-01, Themenkreis 01) — Im PK sind diese drei Verfahren nicht namentlich ausgeführt; sie sind die Standard-PM-Lesart und kommen häufig in alten Prüfungen vor.

## Netzplan

Dynamische Sicht: zeigt zeitliche und logische Abhängigkeiten.

**Pflicht-Begriffe** (PK-01):

- **Kritischer Weg** — Vorgangsfolge mit Gesamtpuffer = 0; bestimmt die Projektdauer
- **Pufferzeiten** — Gesamtpuffer und freier Puffer
- **Frühester / spätester Anfangszeitpunkt** und **Endezeitpunkt** pro Vorgang

(Quelle: PK-01, Themenkreis 01)

## Gantt-Diagramm

Visualisiert die zeitliche Reihenfolge auf einer Zeitachse (z. B. Kalenderwochen).

- **Parallelität** sichtbar
- **Abhängigkeiten** als Pfeile darstellbar
- Im Vergleich zum Netzplan **leichter lesbar**, aber weniger detailliert bei komplexen Abhängigkeiten

(Quelle: PK-01, Themenkreis 01)

## Pseudocode (PK-04)

PK-04 Themenkreis 07 verlangt zusätzlich: *„Abbildung der Kontrollstrukturen mittels Pseudocode als didaktisches Hilfsmittel"* — primär für Programmierung, methodisch verwandt zu Strukturplänen.

(Quelle: [[../quellen/pk-04-it-loesungen]], Themenkreis 07) — Vertiefung siehe [[softwareentwicklung]].

## Vertiefung über AP1-Pflicht hinaus

> *(Diese Inhalte sind **nicht** im offiziellen PK-Pflicht-Stoff, gehören aber zum gängigen Methoden-Wissen. Klar als „Über AP1-Pflicht hinaus" markiert.)*

**Kanban-Board**: WIP-Limit (Work in Progress), Pull statt Push, Spalten als Prozessschritte. In der Praxis sehr verbreitet, vor allem als leichtere Alternative zu Scrum für Wartungs- und Service-Teams.

## Verwandte AP1-Konzepte

- [[projektmanagement]] — der größere Rahmen
- [[teamarbeit]] — Scrum-Retrospektive als Reflexionsmethode
- [[softwareentwicklung]] — wo Pseudocode methodisch anschließt
- [[qualitaetssicherung]] — PDCA als Verbess