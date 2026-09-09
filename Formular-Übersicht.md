# 📝 Formular-Übersicht

Das Einreichungsformular befindet sich im WordPress-Backend. Es ist für Nutzer sichtbar, die die Capability `beitragseinreichung_submit` besitzen.

---

## Felder im Formular

| Feld | Beschreibung |
|------|--------------|
| **Titel** | Arbeitstitel des Beitrags. Mit KI wird der Titel stilistisch verbessert, bleibt aber nahe an der Nutzereingabe. |
| **Inhalt** | Haupttext des Beitrags. Unterstützte Markdown-Formatierungen werden beim Speichern in Gutenberg-Blöcke oder sicheres HTML umgewandelt. |
| **Textauszug** | Optionaler Kurztext für Übersichten. Kann manuell eingetragen oder per KI erzeugt werden. |
| **Schlagwörter** | Werden als Kacheln erfasst. Doppelte Schlagwörter werden vermieden. |
| **Kategorie** | Auswahl aus den vorhandenen WordPress-Kategorien. |
| **Beitragsbild** | Optionales Hauptbild des Beitrags. |
| **Zusätzliche Bilder** | Optional mehrere Bilder, die im Beitrag als Galerie bzw. Slider erscheinen. |

---

## Schlagwörter

Schlagwörter werden nicht mehr als einfache kommaseparierte Textzeile gepflegt, sondern als Kacheln.

- Neue Schlagwörter werden per Enter oder Komma hinzugefügt.
- Doppelte Schlagwörter werden automatisch verhindert.
- Das aktuelle Jahr kann über die Einstellungen automatisch vorgeschlagen werden.
- Bei aktiver KI-Schlagwortoption werden Schlagwörter im KI-Bereich angezeigt und von der KI vorgeschlagen.
- Häufig verwendete Schlagwörter können der KI als Orientierung dienen.

---

## KI-Bereich

Der KI-Bereich erscheint nur, wenn die KI in den Einstellungen aktiviert ist.

Dort kann der Nutzer:

- **Texte automatisch verbessern** aktivieren
- eine Stilgruppe auswählen
- zusätzliche Hinweise für die KI eintragen
- den Textauszug automatisch erstellen lassen
- bei aktivierter KI-Schlagwortoption Schlagwörter durch die KI vorschlagen lassen

Wenn KI-Schlagwörter aktiv sind, werden eigene Schlagwort-Eingaben im KI-Modus gesperrt. Die Schlagwörter werden dann über die Vorschau erzeugt.

Die automatische Generierung kann im Formular für einen einzelnen Beitrag abgewählt werden. Danach lassen sich wieder eigene Schlagwörter eintragen.

---

## Formatierung

Für den Beitragstext werden folgende Markdown-Elemente unterstützt:

- Überschriften von `#` bis `######`
- Aufzählungen mit `-`, `*`, `•`, `–` oder `—`
- nummerierte Listen mit `1.` oder `1)`
- Zitate mit `>`
- horizontale Trennlinien
- einfache Tabellen mit Kopfzeile
- Links und Inline-Code
- Fett- und Kursivschrift

Markdown-Bilder, Codeblöcke und freie HTML-Ausgabe sind nicht vorgesehen. Im Titel entfernt das Plugin Markdown und HTML automatisch.

---

## Vorschau

Vor dem finalen Speichern kann eine Vorschau erstellt werden.

Die Vorschau zeigt:

- finalen Titel
- formatierten Beitragstext
- Textauszug
- Kategorie und Schlagwörter
- Beitragsbild
- Zusatzbilder

In der Vorschau kann zusätzlich ein Änderungswunsch an die KI eingegeben werden, zum Beispiel:

```text
Bitte etwas kürzer und freundlicher formulieren.
```

Wenn der Beitrag ohne Vorschau direkt eingereicht wird, weist das Plugin deutlich darauf hin. Bei aktiver KI erscheint der Hinweis zu möglichen KI-Fehlern nur in diesem direkten Ablauf ohne vorherige Vorschau.

---

➡️ **Weiter: [Gute Beiträge schreiben](Gute-Beiträge)**
