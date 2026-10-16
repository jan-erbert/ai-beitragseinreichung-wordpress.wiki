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

Standardmodell ist `gpt-5.6-terra`. Das Modell-Dropdown zeigt ausschließlich die in `includes/ai/ai-models.php` freigeschalteten Modelle.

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

## Abschlussmodus und KI-Grenzen

In **Abschluss der Einreichung** wählst du die einzige Hauptaktion: Prüfung oder direkt veröffentlichen. Ein Entwurf bleibt möglich. Direktes Veröffentlichen setzt `publish_posts` voraus. Optional ist beim Veröffentlichen über das Einreichungsformular ein Beitragsbild erforderlich; diese Einstellung ist keine globale Regel für den normalen WordPress-Editor.

Die KI-Grenzen sind einstellbar. Vorgaben: mindestens 30 Wörter, maximal 40.000 Zeichen und 20 Anfragen pro Benutzer innerhalb einer Stunde ab seiner ersten Anfrage. Erneute Überarbeitungen zählen mit. Ein Entwurf ohne Vorschau speichert den Ausgangstext ohne neuen KI-Aufruf.

## Lokaler Symbolpool

Optional aktivieren; standardmäßig ist die Funktion aus. Zwei neutrale Einträge sind vorbereitet. Über **Symbolpool mit Vorschau verwalten** öffnet sich ein Popup mit Vorschaukacheln. Ein Klick auf eine Kachel zeigt die große Vorschau und die Eingabefelder für Symbolname, Bezeichnung und Verwendung. Über **Neues Symbol** ergänzt du einen Eintrag. Im aufklappbaren Lucide-Katalog kannst du Symbole nach Namen suchen und anhand der Bilder auswählen. Unbekannte Namen und doppelte Kennungen werden abgelehnt.

Je Symbol stehen vier Freigaben zur Verfügung: **Im manuellen Formular verfügbar**, **Für die KI-Auswahl freigeben**, **Im Text verwendbar** und **Für Zwischenüberschriften verwendbar**. Bestehende Kennungen bleiben fest, damit zugehörige Texte und Stilgruppen weiterpassen. **Symbolpool speichern** speichert auch die übrigen Einstellungen dieser Seite. Abbrechen verwirft nicht gespeicherte Änderungen.

In jeder Stilgruppe lassen sich ein Erkennungssymbol und erlaubte KI-Symbole per Checkbox auswählen. Die globale KI-Freigabe im Pool muss ebenfalls aktiv sein. Die KI bekommt nur diese Einträge mit Bedeutung und Verwendung. Freies SVG oder externe Symbolbilder werden nicht akzeptiert. Im manuellen Formular öffnet **Symbol mit Vorschau auswählen** die bebilderte Auswahl. Ein Klick fügt das gewählte Symbol an der Cursorposition ein. Die Auswahl berücksichtigt, ob es im Text oder in einer Markdown-Zwischenüberschrift verwendet werden darf.

## Versandstatus und Wiederholung

Im Beitragseditor zeigt **Beitragseinreichung: Mailversand** den gespeicherten Status pro Empfänger. Eindeutige Fehler werden über WP-Cron nach fünf Minuten erneut versucht, insgesamt höchstens dreimal. Erfolgreiche und unklare, unterbrochene Versuche werden nicht wiederholt. „An Maildienst übergeben“ bestätigt keine Zustellung. Entwürfe lösen keine Benachrichtigung aus. Die gewählte Stilgruppe steht in der Mail.

Bei einem unerwarteten Abbruch bleibt der Zustand bewusst gesperrt oder unklar. Zuerst Beiträge und Mailzustellung prüfen lassen, bevor eine technische Betreuung Sperren zurücksetzt; sonst können Duplikate entstehen.
