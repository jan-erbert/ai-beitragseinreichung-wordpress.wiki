# 🤖 KI-Funktionen

Das Plugin „AI Beitragseinreichung“ nutzt die OpenAI API, um eingereichte Beiträge automatisch zu verbessern und bei Bedarf stilistisch anzupassen. Dafür ist ein **gültiger OpenAI API-Key** erforderlich.

---

## 🧠 Unterstützte Funktionen

- **Automatische Textverbesserung**  
  Titel und Inhalt werden überarbeitet, um stilistisch besser zur Webseite zu passen (z. B. flüssiger, klarer oder lebendiger formuliert).

- **Stilgruppenbasierte Optimierung**  
  Je nach gewähltem Stil (z. B. „freundlich & sachlich“, „sportlich & direkt“) passt sich die Sprache der Zielgruppe an.

- **Automatische Generierung des Textauszugs (Teaser)**  
  Auf Wunsch erstellt die KI einen 1–2 Sätze langen Auszug als Vorschau für Beitragsübersichten.

---

## 🎨 Stilgruppen

Im Admin-Bereich unter **„Stilgruppen verwalten“** können benutzerdefinierte Schreibstile angelegt werden, z. B.:

- **Journalistisch – sachlich & informativ**
- **Freizeit – locker & duzend**
- **PR – aktivierend & positiv**

Die Stilbeschreibung wird beim Optimieren automatisch an die KI übergeben.

---

## 🔐 Voraussetzungen: OpenAI API-Key

Damit die KI-Funktionen genutzt werden können, ist ein kostenloses Konto bei **[https://platform.openai.com](https://platform.openai.com)** erforderlich. Nach der Registrierung kann dort ein API-Key erzeugt werden.

### 📝 Voraussetzungen

- Ein OpenAI-Account (kostenlos anlegen)
- Ein Zahlungsmittel (Kreditkarte oder z. B. Apple Pay) für das Abrechnungskonto
- Zugang zur API (standardmäßig freigeschaltet)

### 💰 Typische Kosten

Die Abrechnung erfolgt **pro Zeichen**, nicht pauschal. Für einen typischen Beitrag (Titel + Inhalt + Vorschau) betragen die Kosten mit GPT ca.:

| Modell            | Ø Kosten pro Beitrag | Empfehlung           |
|-------------------|----------------------|-----------------------|
| `gpt-4-turbo`     | ca. 1–2 Cent         | **Empfohlen** (schnell & günstig) |
| `gpt-3.5-turbo`   | unter 1 Cent         | Gut für einfache Texte |
| `gpt-4`           | ca. 4–8 Cent         | Höchste Qualität, teurer |

> 💡 **Hinweis:** In den Plugin-Einstellungen kannst du wählen, welches Modell verwendet werden soll. Der API-Key wird **nicht öffentlich angezeigt** und kann alternativ auch in der `wp-config.php` gespeichert werden.

> 🔒 Sicherheitshinweis:
Dein OpenAI API-Key ist sensibel und funktioniert wie ein Passwort. Gib ihn niemals weiter, speichere ihn nicht in Repositories und achte darauf, dass er nicht öffentlich sichtbar ist. Wenn möglich, trage ihn in der wp-config.php ein – das ist sicherer als die Speicherung in der Datenbank.

---

## ⚙️ Aktivierung im Formular

Die erweiterten KI-Funktionen werden **nur angezeigt**, wenn:

1. Die Option **„KI aktivieren“** in den Plugin-Einstellungen aktiv ist.
2. Ein gültiger API-Key vorliegt und erfolgreich getestet wurde.
3. Der Beitragseinreicher die Checkbox **„Texte automatisch verbessern“** aktiviert.

Weitere Optionen erscheinen dann automatisch:
- Stilgruppen-Auswahl
- Hinweisfeld (optional)
- Checkbox zur automatischen Vorschauerstellung

---

## ⚠️ Hinweise zur Verwendung

- Die KI verändert **nicht den Inhalt**, sondern nur **Stil & Formulierung**.
- Der Inhalt basiert immer auf dem Originaltext
- Wenn kein API-Key vorliegt oder die Verbindung fehlschlägt, wird der Beitrag unverändert übernommen.
- Alle Optimierungen werden im **KI-Protokoll** gespeichert (inkl. Originaltext & überarbeitetem Text).

---

➡️ **Weiter: [Einstellungen im Backend](./Einstellungen-im-Backend)**
