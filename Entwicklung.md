# 🛠️ Entwicklung & Roadmap

Diese Seite beschreibt den aktuellen Entwicklungsstand und die wichtigsten technischen Leitplanken.

---

## Plugin-Infos

- Entwickler: Jan Erbert
- Lizenz: GPLv2 oder neuer
- Aktueller dokumentierter Stand: 1.2.3
- Einstiegspunkt: `wp-form.php`

---

## Aktuelle Architektur

Das Plugin wird schrittweise aus einer historisch gewachsenen Hauptdatei in klarere Module überführt.

```text
includes/
├─ admin/       Admin-Menüs, Einstellungen, AJAX und UI-Skripte
├─ ai/          Modellverwaltung, OpenAI-Client, Prompts und KI-Protokoll
├─ core/        Verarbeitung, Preview, Tags, Capabilities und Post-Erstellung
├─ formatting/  Markdown- und Gutenberg-Formatierung
└─ frontend/    Formularausgabe und Galerie-Slider
```

`wp-form.php` soll langfristig schlank bleiben und nur noch Plugin-Header, Sicherheitsprüfung, Includes und grundlegende Initialisierung enthalten.

---

## Qualität und Tools

Projektlokale PHP-Tools werden über Composer verwaltet.

Wichtige Checks:

```bash
composer run lint
composer run phpcs
```

Automatisch reparierbare PHPCS-Befunde können gezielt mit `composer run phpcbf` korrigiert werden.

---

## Stand 1.2.3

- Vorschau-Workflow mit Änderungswunsch ist umgesetzt.
- KI-Schlagwörter und Schlagwort-Kacheln sind integriert.
- Stilgruppen werden in einem Popup bearbeitet.
- Hinweis-Dialoge ersetzen einfache Browser-Popups.
- Vorschauen werden zusätzlich serverseitig kurzzeitig per Token gespeichert.
- Versionshinweise und kleine Versionsanzeige sind ergänzt.
- KI-Protokoll und Benachrichtigungen sind übersichtlicher.

---

## Aktuelle Schwerpunkte

- Formular-JavaScript aus Inline-Blöcken in eigene Admin-Asset-Dateien auslagern
- Vorschau-Workflow weiter verfeinern
- KI-Schlagwörter weiter stabilisieren
- Einstellungen weiter nutzerfreundlicher machen
- Dokumentation aktuell halten
- Hauptdatei weiter entlasten

---

## Roadmap-Ideen

- Mehrsprachigkeit vorbereiten
- Weitere Vorschau-Optionen
- bessere Import-/Export-Möglichkeit für Stilgruppen
- ausführlichere Tests für Vorschau und Post-Erstellung
- noch klarere Trennung von Admin-UI und Fachlogik

---

## Mitmachen

Issues und Pull Requests sind willkommen:

[Zum Repository](https://github.com/jan-erbert/ai-beitragseinreichung)

---

⬅️ **Zurück: [Startseite](Home)**
