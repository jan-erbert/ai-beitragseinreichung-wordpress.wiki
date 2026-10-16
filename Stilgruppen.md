# 🎨 Stilgruppen verwalten

Stilgruppen beschreiben, wie ein Beitrag klingen soll. Sie sind keine Kategorien und ersetzen keine fachliche Prüfung. Sie geben der KI eine klare sprachliche Richtung.

---

## Wofür Stilgruppen gedacht sind

Mit Stilgruppen lassen sich unterschiedliche Beitragsarten sauber unterscheiden, zum Beispiel:

- Einladung
- Rückblick
- Vereinsmeldung
- Ergebnisbericht
- kurzer Hinweis
- ausführlicher Bericht

Dadurch muss der Nutzer im Formular nicht jedes Mal lange KI-Anweisungen schreiben. Er wählt einfach die passende Stilgruppe aus.

---

## Aufbau einer Stilgruppe

Eine Stilgruppe besteht typischerweise aus:

| Feld | Zweck |
|------|-------|
| **Bezeichnung** | Wird im Formular angezeigt. |
| **Stilbeschreibung** | Wird an die KI übergeben. |
| **Ziel/Hinweis** | Erklärt im Formular, wofür die Stilgruppe gedacht ist. |

---

## Gute Stilbeschreibungen

Eine gute Stilbeschreibung ist konkret und praxisnah.

Beispiel:

```text
Freundlich, einladend, duzend. Titel kurz halten, optional ein passendes Emoji am Anfang. Wichtige Daten wie Ort, Datum und Uhrzeit hervorheben. Keine Inhalte erfinden.
```

Weniger hilfreich:

```text
Mach schöner.
```

---

## Grundstil

Zusätzlich kann ein globaler Grundstil gepflegt werden. Dieser gilt für alle Stilgruppen und sorgt für eine einheitliche Sprache auf der Webseite.

Beispiel:

```text
Deutsch, freundlich, verständlich, duzend. Keine Fakten erfinden. Emojis nur passend und sparsam einsetzen.
```

---

## Import und Export

Stilgruppen können in den Einstellungen als JSON-Datei exportiert und importiert werden.

Neue und bestehende Stilgruppen werden in einem Bearbeiten-Popup gepflegt. **Speichern** übernimmt die Stilgruppe und speichert direkt die kompletten Einstellungen; ein zusätzlicher Speichervorgang am Seitenende ist dafür nicht erforderlich.

### Einzelne Stilgruppe exportieren

1. Einstellungen öffnen.
2. Unter **Stilgruppen verwalten** eine Stilgruppe auswählen.
3. Im Bearbeiten-Popup auf **Exportieren** klicken.

Der Export enthält Bezeichnung, Stilbeschreibung und Ziel/Hinweis.

### Einzelne Stilgruppe importieren

1. Unter **Stilgruppen verwalten** auf **Stilgruppe importieren** klicken.
2. Eine passende JSON-Datei auswählen.
3. Die importierte Stilgruppe wird im Bearbeiten-Popup geöffnet.
4. Erst mit **Speichern** wird sie wirklich übernommen.

Wenn bereits eine Stilgruppe mit gleicher Bezeichnung existiert, ergänzt das Plugin automatisch einen Zusatz wie `(Import)`.

### Mehrere Stilgruppen importieren

Mehrere Stilgruppen können über eine gemeinsame JSON-Datei importiert werden. In diesem Fall fragt das Plugin nach einer Bestätigung und speichert die ergänzten Stilgruppen anschließend direkt.

### JSON-Format

Einzelne Stilgruppe:

```json
{
  "type": "ai-beitragseinreichung-style-group",
  "version": 1,
  "data": {
    "label": "🏃‍♂️Wettkampfergebnis",
    "stil": "Sprache: Deutsch...",
    "ziel": "Sportliche Leistungen einheitlich und motivierend präsentieren"
  }
}
```

Mehrere Stilgruppen:

```json
{
  "type": "ai-beitragseinreichung-style-groups",
  "version": 1,
  "data": [
    {
      "label": "🏃‍♂️Wettkampfergebnis",
      "stil": "Sprache: Deutsch...",
      "ziel": "Sportliche Leistungen einheitlich und motivierend präsentieren"
    }
  ]
}
```

---

## Titel-Regeln

Der Titel wird von der KI mit verbessert, soll aber nahe an der Nutzereingabe bleiben.

Wichtig:

- keine Markdown-Zeichen im Titel
- keine überlangen Titel
- Emojis sind erlaubt, wenn sie zum Stil passen
- der Titel soll den Inhalt klar zusammenfassen

---

## Beispiel-Stilgruppen

### Einladung

```text
Freundlich, motivierend und klar. Der Text soll Lust auf Teilnahme machen. Datum, Uhrzeit, Ort und Anmeldefrist deutlich hervorheben. Keine zusätzlichen Programmpunkte erfinden.
```

### Rückblick

```text
Wertschätzend und lebendig. Highlights nennen, aber nur wenn sie im Originaltext enthalten sind. Abschluss positiv formulieren.
```

### Ergebnisbericht

```text
Sachlich, sportlich und übersichtlich. Namen, Platzierungen, Zeiten und Orte klar darstellen. Keine Ergebnisse ergänzen, die nicht im Text stehen.
```

---

## Entwicklerhinweis

Stilgruppen werden in der Option `beitragseinreichung_ki_stilgruppen` gespeichert. Neue Logik rund um Stilgruppen sollte weiterhin über die vorhandene Einstellungsstruktur laufen.

Der Import und Export nutzt bewusst ein versioniertes JSON-Format. Dadurch kann das Format später erweitert werden, ohne bestehende Exporte sofort unbrauchbar zu machen.

---

➡️ **Weiter: [Benutzerrechte & Rollen](Benutzerrechte)**

## Symbole je Stilgruppe

Bei aktiviertem Symbolpool kann jede Stilgruppe ein optionales Erkennungssymbol erhalten. Per Checkbox wird festgelegt, welche Symbole die KI in diesem Stil verwenden darf. Bezeichnung und Verwendung aus dem Pool helfen der KI bei der Auswahl. Eine leere Freigabe bedeutet: keine KI-Symbole für diesen Stil. Zusätzlich muss das Symbol im Symbolpool für die KI freigegeben sein; dort wird auch festgelegt, ob es im Text oder in Zwischenüberschriften verwendet werden darf. Den Pool bearbeitest du in den Einstellungen über ein Popup mit Vorschaukacheln.

Import und Export übernehmen `icon` und `symbols` zusätzlich zu den bisherigen Stilfeldern. Ältere Dateien ohne diese Felder bleiben importierbar. Bei einem Umzug müssen die verwendeten Poolkennungen auch auf der Zielinstallation existieren.
