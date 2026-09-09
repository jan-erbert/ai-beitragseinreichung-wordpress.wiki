# 🚀 Installation & Einrichtung

Diese Seite beschreibt die grundlegende Einrichtung des Plugins **AI Beitragseinreichung**.

---

## Voraussetzungen

- WordPress 5.8 oder neuer
- PHP 7.4 oder neuer
- Berechtigung, Plugins zu installieren und zu aktivieren
- Optional: OpenAI API-Key, wenn KI-Funktionen genutzt werden sollen

> Hinweis: Die KI-Funktion ist optional. Das Formular, die Vorschau, Kategorien, Schlagwörter, Bilder und Benachrichtigungen funktionieren auch ohne KI.

Aktueller dokumentierter Plugin-Stand: **1.2.6**.

---

## Installation

1. Lade das Plugin als ZIP-Datei hoch oder kopiere den Plugin-Ordner nach:

   ```text
   /wp-content/plugins/
   ```

2. Aktiviere das Plugin im WordPress-Backend unter **Plugins**.

3. Öffne anschließend den Menüpunkt **AI Beitragseinreichung**.

4. Prüfe die Einstellungen und richte mindestens Folgendes ein:

   - Standard-Kategorie
   - Benachrichtigungs-Empfänger
   - Benutzerrechte
   - optional: OpenAI API-Key
   - optional: Stilgruppen für die KI

---

## OpenAI API-Key einrichten

Für KI-Funktionen wird ein API-Key benötigt. Dieser kann auf zwei Arten hinterlegt werden.

### Variante 1: In der `wp-config.php`

Empfohlen für produktive Seiten:

```php
define('OPENAI_API_KEY', 'dein-api-key-hier');
```

Wenn diese Konstante gesetzt ist, nutzt das Plugin diesen Key bevorzugt. Der Key wird dann nicht in den Plugin-Einstellungen angezeigt oder überschrieben.

### Variante 2: In den Plugin-Einstellungen

Alternativ kann der API-Key in den Einstellungen gespeichert werden. Beim Speichern wird die Verbindung getestet und der API-Status angezeigt. Schlägt der Test bei aktivierter KI fehl, entscheidet ein Administrator anschließend bewusst, ob die KI aktiviert bleiben oder deaktiviert werden soll.

---

## Nach der Einrichtung testen

Nach der Installation empfiehlt sich ein kurzer Test:

1. Formular öffnen.
2. Testtitel, Inhalt, Kategorie und Schlagwörter eintragen.
3. Optional ein Beitragsbild und Zusatzbilder auswählen.
4. Vorschau erstellen.
5. Beitrag final einreichen.
6. Beitrag im Status **in Verarbeitung** prüfen.

---

➡️ **Weiter: [Formular-Übersicht](Formular-Übersicht)**
