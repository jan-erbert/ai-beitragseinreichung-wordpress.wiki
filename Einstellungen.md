# ⚙️ Einstellungen im Backend

Alle Plugin-Einstellungen findest du unter **„Einstellungen“ → „AI Beitragseinreichung“** im WordPress-Backend. Je nach Benutzerrolle (z. B. Administrator) stehen unterschiedliche Optionen zur Verfügung.

---

## 🔧 Wichtige Optionen

| Einstellung                             | Beschreibung                                                                                          |
|----------------------------------------|--------------------------------------------------------------------------------------------------------|
| **KI aktivieren**                      | Aktiviert alle KI-Funktionen im Frontend-Formular (z. B. Textverbesserung, Textauszug). Nur verfügbar bei gültigem API-Key. |
| **Textauszugsfeld anzeigen**           | Blendet im Formular ein optionales Feld für die Lesevorschau ein – manuell oder automatisch generiert. |
| **Standard-Kategorie**                 | Legt die Standard-Kategorie für neue Beiträge fest. Kann im Formular angepasst werden.                |
| **Benachrichtigungs-Empfänger**        | Definiert, welche Benutzer bei neuen Einreichungen per Mail informiert werden.                        |
| **Stilgruppen verwalten**              | Hier lassen sich eigene Stilvorgaben wie „freundlich, sachlich“ definieren und im Formular auswählen. |
| **Grundstil (global)**                 | Dieser Stil wird automatisch an alle Stilgruppen angehängt (z. B. „duzend, sportlich“).               |
| **Modellwahl (GPT-Version)**           | Auswahl zwischen GPT-4 Turbo, GPT-4 und GPT-3.5 Turbo – je nach gewünschter Qualität und Kosten.       |

---

## 🔑 OpenAI API-Key

Um die KI-Funktionen nutzen zu können, muss ein gültiger **OpenAI API-Key** hinterlegt werden.

- **Woher bekomme ich den?**  
  ➤ Registriere dich bei [platform.openai.com](https://platform.openai.com/signup) und generiere im Dashboard unter **API Keys** deinen persönlichen Schlüssel.

- **Wichtiger Hinweis:**  
  Der API-Key wird beim Speichern automatisch auf Gültigkeit geprüft. Ist er ungültig oder nicht vorhanden, wird die KI-Funktion **automatisch deaktiviert**.

> 🔒 **Sicherheitshinweis:**  
> Dein API-Key ist sensibel und sollte niemals öffentlich gemacht oder unverschlüsselt gespeichert werden. Trage ihn idealerweise in der `wp-config.php` ein, um ihn sicher vor unberechtigtem Zugriff zu schützen.

---
➡️ **Weiter: [Benutzerrechte & Rollen](Benutzerrechte-und-Rollen)**