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

Beispiel einer Stilbeschreibung:
´´´
sachlich, informativ, professionell, duzend
´´´

Diese Beschreibung wird intern automatisch mit dem **Grundstil** kombiniert, falls definiert.

---

## ➕ Grundstil (optional)

Im Einstellungsbereich kannst du zusätzlich einen **allgemeinen Grundstil** hinterlegen. Dieser wird an jede Stilgruppe automatisch angehängt. Beispiel:

- Stilgruppe: `emotional, bildhaft`
- Grundstil: `freundlich, duzend`
- ⟶ tatsächlicher Prompt-Stil: `emotional, bildhaft, freundlich, duzend`

---

## 📄 Anwendung im Formular

Wenn der Benutzer beim Einreichen eines Beitrags die Option **„Texte automatisch verbessern“** aktiviert, erscheint zusätzlich ein Auswahlfeld für Stilgruppen.

> Die ausgewählte Stilgruppe beeinflusst den Schreibstil des finalen Textes spürbar.

---

## 🎨 Beispiel-Stilvorgabe: Team-Event

```Stilvorgabe
**Sprache:** Deutsch  
**Ton:** Wertschätzend, locker, professionell  
**Ziel:** Positiven Rückblick geben, Teamgeist fördern, Highlights hervorheben
Struktur:
### Titel
- Kurz, mit Emoji am Anfang  
- Beispiel: 🎉 Teamevent in Frankfurt
### Einleitung
- 1–2 Sätze mit Anlass, Ort, Stimmung  
- **Ort** und **besondere Highlights** fett markieren  
- Beispiel:  
  Unsere **Sommerfeier** im **Palmengarten Frankfurt** war ein voller Erfolg.
### Programmpunkte (optional)
- Aufzählung:
  - 🍽️ Grillbuffet
  - 🎤 Live-Musik
  - 🏆 Jubiläumsehrung
### Abschluss
- Positiver Satz am Ende  
- Beispiel:  
  Ein toller Abend, der unser Team noch enger zusammengeschweißt hat! ✨
Formatierung:
- **Fett:** Ort, Anlass, Highlights
- *Kursiv:* Zitate (optional)
- Emojis sparsam & passend verwenden
Prioritäten:
1. Titel & Einleitung immer  
2. Programmpunkte falls vorhanden  
3. Abschluss-Satz wünschenswert  
4. Keine Inhalte erfinden!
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

➡️ **Weiter: [Einen Beitrag einreichen](Beitrag-einreichen-mit-KI‐Optimierung)**