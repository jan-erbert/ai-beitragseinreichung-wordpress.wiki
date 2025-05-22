# 📋 Protokoll & Fehlersuche

Im Admin-Menü unter **„KI-Protokoll“** findest du:

- 🕓 Zeitpunkt und Autor der letzten KI-Verarbeitung  
- 📝 Original- und optimierte Texte (inkl. Textauszug, wenn generiert)  
- 🤖 Verwendetes Modell und Stilgruppe  
- ⚠️ Fehlermeldungen bei Problemen mit der API (z. B. Timeouts, ungültiger Key)

---

## 🛠️ Debug-Hinweise

- **API-Key prüfen:** Stelle sicher, dass ein gültiger OpenAI-API-Key hinterlegt ist (unter Einstellungen).
- **KI-Funktion deaktiviert?** → Bei ungültigem Key wird die KI automatisch deaktiviert.
- **`WP_DEBUG_LOG` aktivieren:** In der `wp-config.php`  
  ```php
  define('WP_DEBUG', true);
  define('WP_DEBUG_LOG', true);
  define('WP_DEBUG_DISPLAY', false);
  ```
  → Fehler werden in `/wp-content/debug.log` protokolliert.
- **Fehler bei Stilgruppen oder Feldern?** → Prüfe, ob alle Stilvorgaben korrekt gespeichert wurden (ohne leere Felder).
- **Formular lädt nicht?** → Browser-Konsole (F12) prüfen, besonders bei JavaScript-Fehlern.

---

## 🧩 Bekannte Probleme melden

Wenn du einen Bug entdeckst oder Fragen hast, öffne gerne ein GitHub-Issue:

👉 [Zum Issue-Tracker auf GitHub](https://github.com/jan-erbert/ai-beitragseinreichung/issues)

Bitte schildere dein Problem so genau wie möglich:

- Was hast du gemacht?  
- Was war das erwartete Ergebnis?  
- Was ist stattdessen passiert?  
- (Optional) Screenshots, Logauszüge etc.

---

> 🔄 Zurück zur [Startseite des Wikis](Home)