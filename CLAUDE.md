# IHK AP1 Wiki — Pflege-Anleitung für Claude

Dieses Wiki ist eine **fokussierte Wissensdatenbank** zur **IHK-Abschlussprüfung Teil 1 (AP1)** für Fachinformatiker:innen. Es deckt strikt den offiziellen Prüfungsstoff ab — geprüft nach den 7 Fragenkomplexen aus § 4 Abs 2 der Verordnung.

---

## Zweck

Dieses Wiki dient zwei Zielen gleichzeitig:

1. **Schul- und Lernprojekt** — der Eigentümer nutzt es, um den AP1-Prüfungsstoff systematisch zu erarbeiten.
2. **Verkaufbares Lerntemplate** — als Obsidian-Vault verkaufbar an andere Fachinformatiker-Auszubildende.

Beide Ziele lassen sich gleichzeitig erfüllen, weil die Inhalte ausschließlich aus dem **offiziellen, gemeinfreien IHK-Prüfungskatalog** abgeleitet sind — also rechtssicher reproduzierbar und keine Drittquelle als Pflicht-Beleg.

---

## Goldene Regel

> **Der Prüfungskatalog (PK) ist die Bibel.**

Alle Konzepte werden ausschließlich aus dem offiziellen IHK-Prüfungskatalog (PK-01 bis PK-07) belegt. Stoffsammlungen Dritter (z. B. Macke, Westermann, Prozubi) dürfen als **Recherche-Hilfe** verwendet werden, kommen aber **nicht** als Beleg-Quelle in die Wiki-Inhalte.

Der PK ist **amtliches Werk nach § 5 UrhG** und damit **gemeinfrei** — wir dürfen ihn frei zitieren, neu strukturieren und kommerziell verwerten.

---

## Ordnerstruktur

```text
raw/             -- Originale (unveränderlich)
  PK-01.pdf … PK-07.pdf

clippings/       -- OCR-Texte zu den PKs (Belegspur, unveränderlich)
  PK-01-extracted.md … PK-07-extracted.md

wiki/            -- Von Claude gepflegt
  index.md
  log.md
  _tags.md
  quellen/       -- 7 PK-Quellenseiten
  konzepte/      -- 19 Konzeptseiten (flach, ohne Sub-Ordner)
  themen/        -- Eine zentrale Themenkarte (ap1.md)
```

---

## Inhalts-Disziplin

**Was rein darf:** Inhalte, die direkt aus dem PK-Pflicht-Stoff belegt sind. Jede Aussage trägt die Quellenangabe `(Quelle: PK-XX, Themenkreis Y)`.

**Was als „Vertiefung" markiert sein muss:** Inhalte, die in der Praxis und in alten Prüfungen vorkommen, aber im PK nicht namentlich gefordert werden. Diese stehen in einem expliziten Abschnitt `## Vertiefung über AP1-Pflicht hinaus` am Ende der Konzeptseite.

**Was NICHT rein darf:**

- Macke-Cluster-Inhalte oder ähnliche Dritt-Stoffsammlungen als Beleg
- Multimedia (Bildformate, Codecs) — nicht im PK
- Internet / Web-Programmierung (HTML, CSS, JavaScript, PHP) — nicht im PK
- Marketing-Tiefen (AIDA, Produktlebenszyklus, Diffusion of Innovations) — nicht im PK-Pflicht-Stoff (PK-02 fordert nur Vertriebsformen + Nutzwertanalyse)

---

## Aufnahme-Workflow für neue Inhalte

Wenn der PK aktualisiert wird oder ein neues PK-Element ergänzt werden soll:

1. **Original in `raw/` ablegen** — aktualisierte PK-Datei mit Versionssuffix (z. B. `PK-01-v2026.pdf`).
2. **OCR durchführen** — Tesseract auf das PDF, Output in `clippings/PK-XX-extracted-v2026.md`.
3. **Quellenseite aktualisieren** — `wiki/quellen/pk-XX-*.md` mit neuen Themenkreisen ergänzen, Quellenangabe auf neue Version umstellen.
4. **Konzeptseiten anpassen** — alle betroffenen Seiten in `wiki/konzepte/` aktualisieren.
5. **Themenkarte aktualisieren** — `wiki/themen/ap1.md` ergänzen.
6. **`index.md`, `_tags.md`, `log.md`** pflegen.

---

## Seiten-Templates

### Quellenseite (`wiki/quellen/pk-XX-*.md`)

```markdown
# Quelle: PK-XX — [Titel des Fragenkomplexes]

**Typ**: Offizieller IHK-Prüfungskatalog, Fragenkomplex XX
**Rechtsbezug**: § 4 Absatz 2 Nummer X der Verordnung über die Berufsausbildung der Fachinformatiker:innen
**Originaldatei**: `raw/PK-XX.pdf` · OCR-Text: `clippings/PK-XX-extracted.md`
**Lernfelder**: LF X, LF Y, ...
**Qualität**: ⭐⭐⭐⭐⭐ — amtliches Werk nach § 5 UrhG, gemeinfrei
**Tags**: #ap1 #ihk #pruefungskatalog #fragenkomplex-XX
**Zuletzt aktualisiert**: YYYY-MM-DD

---

## Was prüft dieser Fragenkomplex?
…

## Themenkreise
…

## Beispiele für betriebliche Handlungen / Qualifikationen
…

## Verbundene Wiki-Konzeptseiten
…

## Eigene Notizen
…
```

### Konzeptseite (`wiki/konzepte/*.md`)

```markdown
# Konzept: [Name]

**Zusammenfassung**: …
**Quellen**: [[../quellen/pk-XX-*]] (Themenkreis Y)
**Tags**: #ap1 #thema #ihk #fragenkomplex-XX
**Zuletzt aktualisiert**: YYYY-MM-DD

---

## PK-Verankerung
…

## [Pflicht-Inhalte aus dem PK]
… mit (Quelle: PK-XX, Themenkreis Y) nach jeder Aussage

## Praxis-Können (PK-Beispiele)
…

## Vertiefung über AP1-Pflicht hinaus
> *(Optional — alles, was über PK-Pflicht hinausgeht, klar markiert)*

## Verwandte AP1-Konzepte
…
```

### Themenkarte (`wiki/themen/ap1.md`)

Eine zentrale Themenkarte als Wegweiser. Doppel-Sicht:

- **Sicht 1**: nach Fragenkomplex (offizielle PK-Struktur)
- **Sicht 2**: nach Topic (operative Lernsicht)

Plus Lernfeld-Übersicht und „Wichtige PK-Hinweise" mit häufigen Stolperfallen.

---

## Regeln (kompakt)

1. **PK ist die Bibel** — keine andere Quelle als Beleg.
2. **Quellen** — `(Quelle: PK-XX, Themenkreis Y)` nach jeder inhaltlichen Aussage.
3. **Pflicht vs. Vertiefung** klar trennen — Vertiefungs-Stoff in eigenen Abschnitten.
4. **Keine Cross-Cluster-Referenzen** — dieser Vault ist standalone.
5. **Seitennamen** kleingeschrieben mit Bindestrichen.
6. **Sprache**: klar, einfach, deutsch — Fachbegriffe deutsch und englisch nennen, weil PK-02 explizit englische Texte fordert.
7. **OCR-Rohdaten** in `clippings/` bleiben unverändert — sauberer deutscher Text mit korrekten Umlauten landet in den Wiki-Quellen- und Konzeptseiten.
8. **`raw/` und `clippings/` sind heilig** — niemals bearbeiten.

---

## Anti-Patterns (was NICHT tun)

- ❌ Inhalte aus Dritt-Stoffsammlungen als Beleg übernehmen
- ❌ Multimedia, Web-Programmierung, Marketing-Tiefen einfügen
- ❌ Cross-Cluster-Verweise zu anderen Vaults einfügen
- ❌ Eigene Meinungen als Fakten in Konzeptseiten einfließen lassen — solche Aussagen klar als „Eigene Notiz" markieren
- ❌ PK-Inhalte ungenau wiedergeben — der PK ist die Bibel, also wortgenau zitieren
- ❌ Index oder Log „später" aktualisieren — immer sofort

---

## Schlussgedanke

Dieser Vault soll **die rechtssicherste, prüfungstreueste und gleichzeitig didaktisch beste AP1-Wissensdatenbank** im deutschsprachigen Raum sein. Das gelingt nur, wenn jede Quellenangabe sauber sitzt, jeder Vertiefungs-Hinweis klar abgegrenzt ist und die Inhalte in eigener Sprache, nicht in Übernahmen aus Dritt-Material verfasst sind.

> *„Der Prüfungskatalog ist die Bibel — alles andere ist Vertiefung."*
