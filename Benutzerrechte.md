# 🔐 Benutzerrechte & Rollen

Das Plugin „AI Beitragseinreichung“ verwendet eigene, feingranulare **Capabilities** (Rechte), die einzelnen Benutzerrollen zugewiesen werden. So kannst du exakt steuern, wer welche Funktionen im Backend nutzen darf.

---

## 📋 Übersicht der Capabilities

| Capability                         | Beschreibung                                                                 |
|------------------------------------|------------------------------------------------------------------------------|
| `beitragseinreichung_submit`       | Erlaubt das Einreichen von Beiträgen über das Backend-Formular.             |
| `beitragseinreichung_settings`     | Erlaubt den Zugriff auf die allgemeinen Plugin-Einstellungen.               |
| `beitragseinreichung_admin`        | Erlaubt erweiterten Zugriff (API-Key, Logs löschen). |

---

## 👤 Rollen & Rechte

| Benutzerrolle     | Beitrag einreichen | Einstellungen ändern | Admin-Zugriff (Stilgruppen, API-Key etc.) |
|-------------------|--------------------|----------------------|-------------------------------------------|
| **Administrator** | ✅                 | ✅                   | ✅                                        |
| **Editor**        | ✅                 | ✅                   | ❌                                        |
| **Autor**         | ✅                 | ❌                   | ❌                                        |
| **User**          | ❌                 | ❌                   | ❌                                        |

> Hinweis: Nur **Benutzer mit `Autor`-Rang oder höher** haben Zugriff auf das Einreichungsformular (Standard).

---

## 🔧 Integration mit „Members“-Plugin (optional)

Wenn du das Plugin [Members](https://de.wordpress.org/plugins/members/) nutzt, kannst du die Capabilities grafisch verwalten. Dort erscheinen die Rechte in der Gruppe **„AI Beitragseinreichung“** mit folgenden Icons und Beschreibungen:

- ✏️ **Beiträge einreichen** (`beitragseinreichung_submit`)
- ⚙️ **Einstellungen verwalten** (`beitragseinreichung_settings`)
- 🛠 **Erweiterte Admin-Rechte** (`beitragseinreichung_admin`)

So kannst du benutzerdefinierte Rollen erstellen oder bestehende gezielt anpassen.

---

## 🧩 Hinweis für Entwickler

Du kannst die Capabilities auch manuell vergeben oder auslesen, z. B.:

```php
user_can( $user_id, 'beitragseinreichung_settings' );
```
Oder Rollen erweitern:
```php
$role = get_role( 'editor' );
$role->add_cap( 'beitragseinreichung_settings' );
```

---
➡️ **Weiter: [Stilgruppen verwalten](./Stilgruppen-verwalten)**