# 🔐 Benutzerrechte & Rollen

Das Plugin nutzt eigene WordPress-Capabilities. Dadurch lässt sich genau steuern, wer Beiträge einreichen, Einstellungen verwalten oder administrative Funktionen nutzen darf.

---

## Capabilities

| Capability | Bedeutung |
|------------|-----------|
| `beitragseinreichung_submit` | Erlaubt das Öffnen des Formulars und das Einreichen von Beiträgen. |
| `beitragseinreichung_view_log` | KI-Protokoll lesen. |
| `beitragseinreichung_delete_log` | Protokolleinträge löschen; zusätzlich ist das Leserecht erforderlich. |
| `beitragseinreichung_settings` | Erlaubt den Zugriff auf die Plugin-Einstellungen. |
| `beitragseinreichung_admin` | Erlaubt erweiterte Adminfunktionen, z. B. API-Key-Verwaltung. |

---

## Typisches Rollenkonzept

| Rolle | Formular nutzen | Einstellungen öffnen | Erweiterte Adminfunktionen |
|-------|-----------------|----------------------|-----------------------------|
| Administrator | ja | ja | ja |
| Redaktion | ja | nein, optional vergebbar | nein, optional vergebbar |
| Autor | ja | nein | nein |
| normaler Benutzer | nein | nein | nein |

Bei der Aktivierung erhalten Administratoren alle Plugin-Rechte. Redakteure und Autoren erhalten standardmäßig das Einreichungs- und das Protokoll-Leserecht. Das Löschen bleibt getrennt. Beim Upgrade werden bisherige Zugriffe einmalig übernommen; spätere manuelle Rollenänderungen bleiben erhalten. Die Vergabe kann anschließend an die Anforderungen der Webseite angepasst werden.

---

## Nutzung mit dem Members-Plugin

Das Plugin ist für die Verwaltung mit dem WordPress-Plugin **Members** geeignet.

Vorgehen:

1. Plugin **Members** installieren und aktivieren.
2. Unter **Benutzer → Rollen** eine Rolle bearbeiten oder neu anlegen.
3. Die gewünschten Capabilities der Gruppe **AI Beitragseinreichung** aktivieren.
4. Rolle den passenden Nutzern zuweisen.

So können z. B. Vereinsmitglieder Beiträge vorbereiten, während nur Redakteure oder Admins veröffentlichen und Einstellungen ändern.

---

## Sicherheitsprinzip

Bei Formularen, Einstellungen und AJAX-Funktionen prüft das Plugin die passenden Capabilities. Zusätzlich werden Nonces genutzt, damit Aktionen nicht unbemerkt von außen ausgelöst werden können.

---

## Entwicklerhinweis

Capabilities können auch direkt per Code geprüft werden:

```php
current_user_can('beitragseinreichung_submit');
```

Oder einer Rolle hinzugefügt werden:

```php
$role = get_role('editor');
$role->add_cap('beitragseinreichung_submit');
```

---

➡️ **Weiter: [Protokoll & Fehlersuche](Protokoll)**

Direktes Veröffentlichen erfordert zusätzlich `publish_posts`. Ohne dieses native WordPress-Recht wird im Veröffentlichungsmodus nur ein Entwurf angeboten.
