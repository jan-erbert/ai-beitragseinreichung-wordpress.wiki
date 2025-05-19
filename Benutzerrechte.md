# 🔐 Benutzerrechte & Rollen

Das Plugin verwendet eigene Capabilities:

| Capability         | Beschreibung                          |
|--------------------|---------------------------------------|
| `submit_posts`     | Beiträge über das Frontend einreichen |
| `settings_access`  | Plugin-Einstellungen ändern           |
| `admin_access`     | Vollzugriff (inkl. Stilgruppen, Logs) |

Nur Nutzer mit der Rolle `Autor` oder höher können Beiträge einreichen.
