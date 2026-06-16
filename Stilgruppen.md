# 🎨 Stilgruppen verwalten

Mit **Stilgruppen** kannst du der KI mitteilen, **wie** Texte optimiert oder umgeschrieben werden sollen. Sie dienen als stilistische Vorgabe für die automatische Textverbesserung – etwa ob der Text eher sachlich, humorvoll oder emotional klingen soll.

---

## 🧠 Was ist eine Stilgruppe?

Eine Stilgruppe ist eine benutzerdefinierte Sammlung von Eigenschaften, die dem KI-Modell als Prompt übergeben werden, z. B.:

- Sprachstil (z. B. locker, seriös, emotional)
- Zielgruppe (z. B. Kinder, Sportbegeisterte, Fachpublikum)
- Tonalität (z. B. duzend, sachlich, werbend)

Die Kombination dieser Vorgaben hilft der KI dabei, den Text im gewünschten Stil zu formulieren.

---

## ✍️ Beispiel-Stilgruppen

| Stilgruppe       | Beschreibung                                                  |
|------------------|---------------------------------------------------------------|
| **„Sachlich“**   | Neutraler, professioneller Ton – ideal für Berichte oder News |
| **„Humorvoll“**  | Lockerer Stil mit Witz und Charme                              |
| **„Emotional“**  | Ausdrucksstark und gefühlvoll – z. B. für persönliche Texte    |
| **„Werbend“**    | Überzeugende Sprache mit Call-to-Action                        |
| **„Kindgerecht“**| Einfache Sprache, kurze Sätze – geeignet für Kindertexte      |

---

## ⚙️ Verwaltung im Backend

Die Stilgruppen kannst du im Admin-Menü unter **„Beitragseinreichung → Einstellungen → Stilgruppen verwalten“** erstellen und bearbeiten.

### Jede Stilgruppe besteht aus:

- **Bezeichnung**  
  Wird im Formular als Auswahlmöglichkeit angezeigt.
  
- **Stilbeschreibung**  
  Dient als Prompt-Bestandteil, der an OpenAI übergeben wird.

- **Ziel (optional)**  
  Ein kurzer erklärender Hinweis, *wozu* die Stilgruppe gedacht ist (z. B. „Für Informationen innerhalb der Organisation“ oder „Einladungen zu sportlichen Events“).  
  → Wird im Formular als Tooltip angezeigt, ist aber für die KI-Optimierung unrelevant.

Beispiel einer Stilbeschreibung:
``` 
sachlich, informativ, professionell, duzend
``` 

Diese Beschreibung wird intern automatisch mit dem **Grundstil** kombiniert, falls definiert.

---

## ➕ Grundstil (optional)

Im Einstellungsbereich kannst du zusätzlich einen **allgemeinen Grundstil** hinterlegen. Dieser wird an jede Stilgruppe automatisch angehängt. Beispiel:

- Stilgruppe: `emotional, bildhaft`
- Grundstil: `freundlich, duzend`
- ⟶ tatsächlicher Prompt-Stil: `emotional, bildhaft, freundlich, duzend`

Damit lässt sich sicherstellen, dass der Grundstil der Webseite in jeden Beitrag zu finden ist.

---

## Import und Export

Stilgruppen können in den Einstellungen als JSON-Datei exportiert und importiert werden.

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

## 📄 Anwendung im Formular

Wenn der Benutzer beim Einreichen eines Beitrags die Option **„Texte automatisch verbessern“** aktiviert, erscheint zusätzlich ein Auswahlfeld für Stilgruppen.

> Die ausgewählte Stilgruppe beeinflusst den Schreibstil des finalen Textes spürbar.

---

## 🎨 Beispiel-Stilvorgaben: 

### Standard-Artikel

```Stilvorgabe Standard-Artikel
Sprache: Deutsch
Ton: Sachlich, freundlich, informativ
Ziel: Neutraler Beitrag für allgemeine Themen – vielseitig einsetzbar für Infos, Updates, Berichte
Struktur:
Titel: Klar, ohne Übertreibung, ggf. mit neutralem Emoji (z. B. 📝 Neuigkeiten aus dem Verein, 📄 Infos zur Mitgliedschaft)
Einleitung: 1–2 Sätze zur Einführung ins Thema
Hauptteil: Reine Information – Hintergründe, Fakten, ggf. Zitate oder Zusammenhänge
Abschluss (optional): Hinweis, Kontakt, Verweis oder kurzer Ausblick
Formatierung:
Fett: Namen, Schlüsselbegriffe, wichtige Daten oder Fakten
Emojis: Optional, dezent (📄 Info, 📝 Bericht, 📌 Hinweis, 📣 Ankündigung)
Beispiel:
"📄 Änderung der Trainingszeiten ab Mai
Ab dem **6. Mai** gelten neue **Trainingszeiten** für die **Jugendmannschaften**. 
Das Training findet ab dann **dienstags** und **donnerstags** jeweils um **15:30 Uhr** auf der **Sportanlage Rebstock** statt.
Weitere Infos erhaltet ihr direkt bei Trainerin Julia oder auf unserer Webseite."
```

### Team-Event

```Stilvorgabe Team-Event
Sprache: Deutsch
Ton: Wertschätzend, locker, professionell
Ziel: Positiven Rückblick geben, Teamgeist fördern, Highlights hervorheben
Struktur:
Titel: Kurz, mit Emoji am Anfang
→ z.B. 🎉 Teamevent in Frankfurt
Einleitung:
1–2 Sätze mit Anlass, Ort, Stimmung
→ Ort und besondere Highlights fett hervorheben
→ z.B.: Unsere Sommerfeier im Palmengarten Frankfurt war ein voller Erfolg.
Programmpunkte (optional):
Stichpunktartige Aufzählung möglicher Highlights:
🍽️ Grillbuffet
🎤 Live-Musik
🏆 Jubiläumsehrung
Abschluss:
Positiver, verbindender Satz zum Ende
→ z.B.: Ein toller Abend, der unser Team noch enger zusammengeschweißt hat! ✨
Formatierung:
Fett: Ort, Anlass, Highlights
Kursiv: Zitate (optional)
Emojis: sparsam & passend einsetzen
Prioritäten:
Titel & Einleitung immer enthalten
Programmpunkte, falls vorhanden
Abschluss-Satz wünschenswert
Keine Inhalte erfinden!
```
### Veranstaltung

```
Sprache: Deutsch
Ton: Freundlich, einladend, informativ
Ziel: Über eine bevorstehende oder vergangene Veranstaltung informieren und zum Mitmachen motivieren
Struktur:
Titel: Kurz, mit Emoji passend zum Anlass (z. B. 🎪 Sommerfest geplant, 📆 Rückblick auf die Jahresfeier)
Einleitung: 1–3 Sätze zum Event (Was? Wann? Wo?)
Hauptteil: Was wurde geboten / wird geboten? Wer war/ist dabei? Highlights?
Abschluss: Einladung, Dank, Ausblick (z. B. Wir freuen uns auf euer Kommen! 🙌)
Formatierung:
Fett: Veranstaltungsname, Datum, Ort, wichtige Programmpunkte
Emojis: Gezielt zur Auflockerung (🎉 Feier, 📸 Rückblick, 📆 Termin, 👨‍👩‍👧‍👦 Gemeinschaft)
Beispiel:
"🎉 Sommerfest am 15. Juni
Das diesjährige Sommerfest der Mustermann GmbH findet am 15. Juni ab 14 Uhr im englischen Garten statt. 
Neben Spielen für Groß und Klein gibt es Leckereien vom Grill und einen Rückblick auf die Saison. 
Wir freuen uns auf euch! 🙌"
```

---
## 🛠 Entwicklerhinweis

Stilgruppen werden als Option unter `beitragseinreichung_ki_stilgruppen` gespeichert. Sie bestehen aus einem Array von Objekten mit `label` und `stil`.

Beispiel:
```php
[
  ['label' => 'Sachlich', 'stil' => 'neutral, informativ, professionell'],
  ['label' => 'Humorvoll', 'stil' => 'locker, witzig, unterhaltsam']
]
``` 

---

➡️ **Weiter: [Benutzerrechte & Rollen](Benutzerrechte)**