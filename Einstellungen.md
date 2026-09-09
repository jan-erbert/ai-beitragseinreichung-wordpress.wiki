# ⚙️ Einstellungen im Backend

Die Einstellungen befinden sich im WordPress-Backend im Bereich **AI Beitragseinreichung**. Welche Optionen sichtbar sind, hängt von den Benutzerrechten ab.

---

## Allgemeine Einstellungen

| Einstellung | Beschreibung |
|-------------|--------------|
| **Standard-Kategorie** | Kategorie, die im Formular vorausgewählt wird. |
| **Textauszugsfeld anzeigen** | Blendet das Feld für den manuellen Textauszug ein oder aus. |
| **Benachrichtigungs-Empfänger** | Legt fest, welche Nutzer bei neuen Einreichungen informiert werden. |
| **Autor benachrichtigen** | Sendet optional eine Bestätigung an den einreichenden Nutzer. |
| **Versionshinweise noch einmal anzeigen** | Öffnet den aktuellen Versionshinweis erneut, ohne den Nutzerstatus zurückzusetzen. |

---

## KI-Einstellungen

| Einstellung | Beschreibung |
|-------------|--------------|
| **KI aktivieren** | Aktiviert den KI-Bereich im Formular. |
| **OpenAI API-Key** | Wird entweder in den Einstellungen gespeichert oder bevorzugt aus `OPENAI_API_KEY` in der `wp-config.php` gelesen. |
| **API-Verbindungsstatus** | Zeigt den letzten Verbindungstest und mögliche Fehlermeldungen. |
| **Modell** | Auswahl aus den zentral freigeschalteten Modellen. |
| **KI-Protokoll aufbewahren** | Legt fest, wie viele der neuesten Protokolleinträge erhalten bleiben. Erlaubt sind 1 bis 500, Standard sind 100. |
| **Grundstil** | Allgemeine Stilvorgabe, die zusätzlich zu den Stilgruppen genutzt wird. |
| **Stilgruppen** | Bearbeitbare Stilprofile für unterschiedliche Beitragsarten. |

Nach jedem Speichern wird die OpenAI-Verbindung weiterhin automatisch geprüft. Bei einem Fehlschlag wird die KI nicht mehr ungefragt deaktiviert. Administratoren können im anschließenden Dialog zwischen **KI aktiviert lassen** und **KI deaktivieren** wählen.

Standardmodell in Version 1.2.6 ist `gpt-5.6-terra`. Das Modell-Dropdown zeigt ausschließlich die in `includes/ai/ai-models.php` freigeschalteten Modelle.

---

## Schlagwort-Einstellungen

Der Schlagwort-Assistent kann über die Einstellungen gesteuert werden.

| Einstellung | Beschreibung |
|-------------|--------------|
| **Aktuelles Jahr automatisch vorschlagen** | Fügt das aktuelle Jahr als vorgeschlagenes Schlagwort ein. |
| **KI-Schlagwörter vorschlagen** | Erlaubt der KI, passende Schlagwörter zu erzeugen. |
| **Maximale KI-Schlagwörter** | Begrenzt die Anzahl der KI-generierten Schlagwörter. |
| **Häufig verwendete Schlagwörter nutzen** | Übergibt häufig genutzte Tags als Orientierung an die KI. |
| **Bevorzugte Schlagwörter für die KI** | Bearbeitbarer KI-Pool mit bevorzugten Schreibweisen. |
| **Hinweise für KI-Schlagwörter** | Zusätzliche Regeln, z. B. „wenn sinnvoll den Ort aufnehmen“. |

Wenn KI-Schlagwörter aktiv sind, wird der Schlagwortbereich im Formular bei aktiver KI in den blauen KI-Kasten verschoben. Eigene Eingaben sind dann gesperrt, damit klar ist, dass die KI die Tags vorschlägt.

Das aktuelle Jahr kann unabhängig von der KI als bearbeitbare Kachel vorgeschlagen werden. Die übrigen Schlagwortoptionen benötigen eine aktivierte KI und werden andernfalls sichtbar deaktiviert.

Häufig verwendete WordPress-Schlagwörter lassen sich über ein Popup in den KI-Pool übernehmen. Bereits übernommene Begriffe werden markiert; die angezeigte Zahl gibt ihre bisherige Verwendung in WordPress an.

---

## Berechtigungen in den Einstellungen

Nutzer mit `beitragseinreichung_settings` können die Einstellungsseite öffnen und allgemeine Vorgaben sowie Stilgruppen pflegen. Besonders sensible oder technische Optionen benötigen zusätzlich `beitragseinreichung_admin`, darunter:

- Benachrichtigungs-Empfänger
- KI-Aktivierung und Modellwahl
- OpenAI API-Key
- Aufbewahrungsgrenze des KI-Protokolls
- Schlagwort-Automatisierung und KI-Schlagwort-Pool

---

## Benachrichtigungen

Bei neuen Einreichungen sendet das Plugin eine strukturierte E-Mail mit:

- Titel
- Autor
- Kategorie
- Schlagwörtern
- Textauszug
- Beitragsvorschau
- Bildinformationen

Die Empfängerauswahl ist so gestaltet, dass sie auch bei vielen Benutzerkonten nutzbar bleibt.

---

➡️ **Weiter: [Stilgruppen verwalten](Stilgruppen)**
