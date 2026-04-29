# Willkommen in unserem AP1-Wiki

Hallo! Du wurdest als **Mitglied unserer Lerngruppe** eingeladen, dieses Wiki zu nutzen. Es enthält den **kompletten Pflicht-Prüfungsstoff zur IHK-Abschlussprüfung Teil 1 (AP1)** für Fachinformatiker:innen — strukturiert, vernetzt und sofort einsetzbar.

---

## Was ist das?

Eine **Obsidian-Wissensdatenbank** mit:

- **7 offiziellen Fragenkomplexen** *(PK-01 bis PK-07 nach § 4 Abs 2 der Verordnung)*
- **19 Pflicht-Konzeptseiten**, alle mit Quellenangabe `(Quelle: PK-XX, Themenkreis Y)`
- **1 zentrale Themenkarte** mit Doppel-Sicht *(Fragenkomplex + Topic)*
- **Original-PKs** als PDF in `raw/` und **OCR-Texte** in `clippings/`

**Inhaltlich** strikt aus dem **offiziellen IHK-Prüfungskatalog** abgeleitet — einem **amtlichen Werk nach § 5 UrhG**, also rechtssicher gemeinfrei. Was über das Pflicht-Curriculum hinausgeht, ist klar als **„Vertiefung über AP1-Pflicht hinaus"** markiert — du weißt also immer, was Pflicht und was Bonus ist.

---

## Schritt 1 — Voraussetzungen

Du brauchst:

- **Obsidian** *(kostenlos)* — herunterladen von <https://obsidian.md>
- *(Optional, aber empfohlen für die volle Erfahrung):* **Git for Windows** — von <https://git-scm.com/download/win>

Ohne Git kannst du den Vault als ZIP herunterladen — funktioniert auch, aber du bekommst keine Updates automatisch mit.

---

## Schritt 2 — Repo-Einladung annehmen

Du hast eine Email von GitHub bekommen mit dem Betreff *„X invited you to be a collaborator on iwilfried/ihk-ap1-wiki"*.

1. Email öffnen → grüner Button **„Accept Invitation"** anklicken
2. Du landest auf <https://github.com/iwilfried/ihk-ap1-wiki>
3. Falls du noch keinen GitHub-Account hast: erst <https://github.com/signup> *(kostenlos, 2 Minuten)*

---

## Schritt 3 — Repo herunterladen

Zwei Wege:

### Variante A — Per ZIP *(am einfachsten, ohne Git-Kenntnisse)*

1. Auf der Repo-Seite den grünen Button **„Code"** anklicken
2. **„Download ZIP"** wählen → entpacken in einen Ordner deiner Wahl, z. B. `C:\Users\<name>\obsidian\ihk-ap1-wiki`
3. Bei Updates: erneut ZIP herunterladen, alten Ordner überschreiben *(Achtung: eigene Notizen-Ergänzungen gehen verloren — siehe Variante B)*

### Variante B — Per Git *(empfohlen, wenn du Git installiert hast)*

In der Eingabeaufforderung / PowerShell:

```powershell
cd C:\Users\<name>\obsidian
git clone git@github.com:iwilfried/ihk-ap1-wiki.git
```

*(Bei „Permission denied": du brauchst einen SSH-Key bei GitHub hinterlegt — Anleitung unter <https://docs.github.com/en/authentication/connecting-to-github-with-ssh>)*

Bei Updates später:

```powershell
cd C:\Users\<name>\obsidian\ihk-ap1-wiki
git pull
```

→ Du bekommst die neuesten Änderungen, **deine eigenen Ergänzungen werden automatisch zusammengeführt** *(soweit keine Konflikte entstehen)*.

---

## Schritt 4 — In Obsidian öffnen

1. Obsidian starten
2. **„Ordner als Tresor öffnen"** wählen
3. Den `ihk-ap1-wiki`-Ordner auswählen
4. *„Vertraue dem Autor"* bestätigen *(es sind keine Plugins von Drittanbietern enthalten)*
5. Die Datei **`README.md`** *(im Wurzelverzeichnis)* öffnen → vollständige Übersicht

---

## Schritt 5 — Lernen

**Empfohlener Einstiegspunkt:** Die Themenkarte **`wiki/themen/ap1.md`**. Sie zeigt dir:

- **Sicht 1**: nach Fragenkomplex *(PK-01 bis PK-07 — wie die IHK prüft)*
- **Sicht 2**: nach Topic *(wie du Schritt für Schritt lernst)*
- **Lernfeld-Übersicht** und **wichtige PK-Stolperfallen**

**Tipp**: drück **Strg + G** für die **Graph-Ansicht** — du siehst auf einen Blick, wie alle Themen zusammenhängen.

---

## Eigene Notizen ergänzen

Du kannst beliebige eigene Notizen einfügen — der Vault gehört nach dem Klonen *dir*. Empfehlung: leg einen eigenen Ordner an, z. B. `wiki/eigene-notizen/`, damit du später bei `git pull` keine Konflikte mit den Original-Inhalten bekommst.

---

## Spielregeln in unserer Lerngruppe

- **Du hast Read-Zugang** zum Repo. Du kannst den Vault nutzen, lokal ergänzen und privat lernen.
- **Wenn du was beitragen willst** *(z. B. Tippfehler korrigieren, ein Beispiel ergänzen, ein Subnetting-Beispiel reinpacken)*: macht einen **Pull Request**. Anleitung dazu: <https://docs.github.com/en/pull-requests>
- **Bei Fragen / Verbesserungsideen**: GitHub Issues nutzen *(Tab „Issues" im Repo)*. Wir können dann gemeinsam diskutieren.
- **Kein Klau-Risiko**: Inhalte sind aus gemeinfreier IHK-Quelle, du darfst alles davon für **deine** Prüfungsvorbereitung nutzen.

---

## Probleme?

Schreib in der Lerngruppen-WhatsApp / per Email. Oder eröffne ein **GitHub Issue** im Repo *(nützlich, wenn andere das gleiche Problem haben — bleibt durchsuchbar)*.

---

## Viel Erfolg in der AP1! 🎯

*Diese Wissensdatenbank ist gemeinsame Lernarbeit. Je mehr ehrliches Feedback, je mehr Pull Requests, desto besser wird sie für die nächste Auszubildenden-Generation. Du arbeitest daran mit, dass das Wiki über die Zeit immer besser wird.*
