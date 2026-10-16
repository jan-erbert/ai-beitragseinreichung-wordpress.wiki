# 🧠 Beitrag einreichen

Diese Anleitung beschreibt den normalen Ablauf für Nutzer, die einen Beitrag über das Plugin einreichen.

---

## 1. Formular öffnen

1. Im WordPress-Backend anmelden.
2. Den Menüpunkt **AI Beitragseinreichung** öffnen.
3. Das Formular **Beitrag einreichen** aufrufen.

![image](https://github.com/user-attachments/assets/ec202852-0c0b-4768-a510-2eddd107aa66)

Voraussetzung ist die Berechtigung `beitragseinreichung_submit`.

---

## 2. Beitrag vorbereiten

Fülle mindestens aus:

- Titel
- Inhalt
- Kategorie
- Schlagwörter, sofern sie nicht automatisch durch die KI erzeugt werden

Optional:

- Textauszug
- Beitragsbild
- zusätzliche Bilder
- KI-Verbesserung

---

## 3. Schlagwörter erfassen

Ohne KI-Schlagwörter werden Tags direkt als Kacheln eingegeben.

So funktioniert es:

1. Schlagwort eintippen.
2. Enter oder Komma drücken.
3. Das Schlagwort erscheint als Kachel.
4. Über das X kann eine Kachel entfernt werden.

Doppelte Schlagwörter werden automatisch vermieden.

Wenn KI-Schlagwörter aktiv sind und die KI-Verbesserung eingeschaltet wird, wandert der Schlagwortbereich in den KI-Kasten. Eigene Eingaben sind dann gesperrt und die KI schlägt die Tags in der Vorschau vor. Deaktivierst du **Schlagwörter automatisch generieren**, kannst du für diesen Beitrag wieder eigene Schlagwörter eintragen.

---

## 4. KI optional aktivieren

Wenn die KI in den Einstellungen aktiv ist, kann der Nutzer **Texte automatisch verbessern** auswählen.

![Unbenannt](https://github.com/user-attachments/assets/494460f1-f08b-47c4-bee8-1e2a13f7b2b6)

Dann erscheinen:

- Stilgruppen-Auswahl
- optionales Hinweisfeld
- optional automatische Erstellung des Textauszugs
- bei aktivierter Einstellung: KI-Schlagwörter

Beispiel für einen zusätzlichen Hinweis:

```text
Bitte etwas kürzer schreiben und den Ort stärker hervorheben.
```

---

## 5. Vorschau erstellen

Mit **Vorschau erstellen** wird der Beitrag vorbereitet, aber noch nicht gespeichert.

Die Vorschau zeigt:

- finalen Titel
- formatierten Inhalt
- Textauszug
- Kategorie
- Schlagwörter
- Bilder

Wenn die KI aktiv ist, wird die überarbeitete Version angezeigt.

---

## 6. Vorschau überarbeiten

In der Vorschau kann ein Änderungswunsch eingetragen werden.

Beispiele:

```text
Bitte freundlicher formulieren.
```

```text
Bitte kürzer und mit klarerer Einladung am Ende.
```

Danach wird die Vorschau erneut erstellt. Der finale Beitrag wird erst gespeichert, wenn der Nutzer ihn einreicht.

---

## 7. Beitrag einreichen

Nach Prüfung der Vorschau wird der Beitrag final gespeichert.

![image](https://github.com/user-attachments/assets/edb72ea4-1c42-4552-8fe2-cf881f187065)

Wenn ohne vorherige Vorschau direkt eingereicht wird, zeigt das Plugin eine zusätzliche Warnung. Diese sollte bewusst gelesen werden, weil der Beitrag dann ohne vorherige Plugin-Vorschau gespeichert wird.

Bei aktivierter KI weist die Warnung zusätzlich darauf hin, dass KI-Ausgaben Fehler enthalten können. Nach einer bereits geprüften Vorschau wird dieser zusätzliche Hinweis nicht erneut angezeigt.

Der Beitrag erhält den Status:

```text
in_verarbeitung
```

Damit kann ein Admin oder Redakteur den Beitrag prüfen, bearbeiten und später veröffentlichen.

![image](https://github.com/user-attachments/assets/b1c4f091-1973-47fe-8f15-6be051bd5a06)

Nicht veröffentlichte Beiträge findest du alternativ in deinem WordPress Backend unter: Beiträge > Alle Beiträge > In Verarbeitung

![image](https://github.com/user-attachments/assets/db6170db-c24f-4838-94a9-e57504a1add5)

---

## 8. Nach der Einreichung

Nach dem Speichern:

- erscheint eine Erfolgsmeldung
- wird eine Benachrichtigungsmail verschickt
- wird bei KI-Nutzung ein Protokolleintrag angelegt
- bleibt der Beitrag zunächst unveröffentlicht im Status **in Verarbeitung**

---

➡️ **Weiter: [KI-Funktionen](KI-Funktionen)**

## Speichern ab Version 1.3.0

Die Einstellungen legen fest, ob die Hauptaktion zur Prüfung einreicht oder direkt veröffentlicht. Daneben ist ein Entwurf möglich. Veröffentlichung erfordert das native WordPress-Recht `publish_posts` und bei aktivierter Bildpflicht ein Beitragsbild. Eine KI-Vorschau bleibt ohne Bild möglich.

Abgelaufene Vorschauen müssen neu erstellt werden. Wiederholte Speicherung derselben Einreichung erzeugt keinen zweiten Beitrag. Bei Fehlern bleiben Vorschauen bis zum Ablauf verfügbar. Speichere einen Entwurf, wenn du den Ausgangstext ohne erneuten KI-Aufruf sichern möchtest. Ein bereits vorhandener Vorschautext wird dabei übernommen.

Die Benachrichtigung zeigt den tatsächlichen Status und die gewählte Stilgruppe. Der Mailstatus steht im Beitragseditor; Entwürfe werden nicht als neue Einreichung gemeldet.
