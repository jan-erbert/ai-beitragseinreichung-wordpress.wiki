# 🤖 KI-Funktionen

Das Plugin kann eingereichte Beiträge mit der OpenAI API stilistisch verbessern. Die KI ist optional und wird nur genutzt, wenn sie in den Einstellungen aktiviert ist und der Nutzer sie im Formular auswählt.

---

## Unterstützte KI-Funktionen

- Titel verbessern, ohne Markdown oder überlange Titel zu erzeugen
- Beitragstext stilistisch überarbeiten
- Inhalte strukturieren und unterstützte Markdown-Formatierungen erhalten
- Textauszug automatisch erstellen
- Schlagwörter vorschlagen
- Vorschau überarbeiten, wenn der Nutzer einen Änderungswunsch eingibt

Die KI soll keine neuen Fakten erfinden. Sie arbeitet mit dem vorhandenen Inhalt, Stilgruppen und optionalen Hinweisen.

---

## Modellverwaltung

Die verfügbaren Modelle werden zentral im Code gepflegt:

```text
includes/ai/ai-models.php
```

Dort können Modelle für die Auswahl im Backend freigeschaltet oder deaktiviert werden. Das Dropdown in den Einstellungen zeigt nur aktivierte Modelle.

Wenn ein gespeichertes Modell nicht mehr gültig ist, fällt das Plugin automatisch auf das Standardmodell zurück.

Standardmodell in Version 1.2.6 ist `gpt-5.6-terra`. Im Dropdown sind derzeit freigeschaltet:

- `gpt-5.6-luna`
- `gpt-5.6-terra`
- `gpt-5.6-sol`
- `gpt-5.4-nano`
- `gpt-5.4-mini`
- `gpt-5.4`
- `gpt-5.5`

Vorbereitete, aber deaktivierte Modelle erscheinen nicht in der Auswahl.

---

## Aktueller API-Ansatz

Das Plugin nutzt die OpenAI Responses API mit einem strikten JSON-Schema. Dadurch erhält das Plugin Titel, Inhalt, Textauszug und Schlagwörter geordnet zurück, statt diese Werte aus freiem Text zu lesen.

Das macht die Vorschau robuster und reduziert typische Fehler wie:

- Markdown im Titel
- viel zu lange Titel
- fehlende Schlagwörter
- unklare Trennung zwischen Titel und Beitragstext

---

## Stilgruppen

Stilgruppen steuern, wie die KI formulieren soll. Beispiele:

- sachlich und informativ
- locker und einladend
- sportlich und aktivierend
- kurz und prägnant

Die Stilgruppe wird im Formular gewählt, sobald **Texte automatisch verbessern** aktiviert ist.

---

## KI-Schlagwörter

Wenn KI-Schlagwörter aktiviert sind, kann die KI passende Tags vorschlagen.

Dabei können zusätzlich berücksichtigt werden:

- aktuelles Jahr als Standard-Schlagwort
- häufig verwendete Schlagwörter der Webseite
- ein bearbeitbarer KI-Pool mit bevorzugten Schreibweisen
- Hinweise wie „wenn sinnvoll den Ort aufnehmen“

Ziel ist, ähnliche Schreibweisen zu vermeiden und wiederkehrende Schlagwörter konsistenter zu verwenden.

Eigene Hinweise für KI-Schlagwörter werden im Prompt priorisiert. Sie haben Vorrang vor allgemeinen Empfehlungen und bevorzugten vorhandenen Schlagwörtern, dürfen aber keine erfundenen Inhalte erzwingen.

---

## Formatierungen im Beitragstext

Die KI darf Zwischenüberschriften, Listen, nummerierte Listen, Zitate, Trennlinien, Links, Fett- und Kursivschrift sowie einfache Tabellen als Markdown zurückgeben. Das Plugin wandelt diese beim Speichern in Gutenberg-Blöcke oder sicheres HTML um.

Nicht vorgesehen sind Markdown-Bilder, Codeblöcke und freie HTML-Ausgabe. Titel und Textauszüge werden ohne Markdown ausgegeben.

---

## Sicherheit und Grenzen

- Der OpenAI API-Key darf niemals öffentlich geteilt oder in Git gespeichert werden.
- Inhalte werden nur an die OpenAI API gesendet, wenn die KI-Funktion aktiv genutzt wird.
- Die KI verbessert Stil und Struktur, ersetzt aber keine fachliche Prüfung.
- Jeder eingereichte Beitrag sollte vor der Veröffentlichung kontrolliert werden.

---

➡️ **Weiter: [Einstellungen im Backend](Einstellungen)**
