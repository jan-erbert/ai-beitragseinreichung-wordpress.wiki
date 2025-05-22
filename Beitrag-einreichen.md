# 🧠 Beitrag einreichen mit KI-Optimierung


Diese Schritt-für-Schritt-Anleitung zeigt dir, wie du im WordPress-Backend erfolgreich einen Beitrag mit Bild, Kategorie und optionaler KI-Optimierung einreichst.



## Voraussetzungen

- Du hast Zugriff auf das WordPress-Backend.
- Der Administrator hat den OpenAI API-Key eingerichtet.
- Die KI-Funktion ist aktiviert.
- Du hast die Berechtigung `beitragseinreichung_submit` vom Administrator zugewiesen bekommen.

---

## 📄 Schritt 1: Formular aufrufen

1. Melde dich im WordPress-Backend an.
2. Klicke im linken Menü auf **„Beitrag einreichen“**.

   ![image](https://github.com/user-attachments/assets/ec202852-0c0b-4768-a510-2eddd107aa66)

3. Das Einreichungsformular wird angezeigt.
---

## 📝 Schritt 2: Beitrag ausfüllen

Fülle die folgenden Felder aus:

- **Titel** – z. B.: `Spannende Events in Ingelheim und Umgebung`
- **Inhalt** – Der Haupttext deines Beitrags
- **Schlagwörter** – z. B.: `Weinberg, Ingelheim, 2025`
- **Kategorie** – Wähle eine passende Kategorie aus
- **Beitragsbild** – Lade ein Bild hoch oder wähle ein bestehendes
- **Zusätzliche Bilder** – Optional: Galerie-Bilder zum Beitrag (Werden dem Beitrag angehangen)

---

## 🤖 Schritt 3: KI aktivieren

1. Aktiviere die Checkbox **„Texte automatisch verbessern“**.
   
![Unbenannt](https://github.com/user-attachments/assets/494460f1-f08b-47c4-bee8-1e2a13f7b2b6)

2. Wähle eine [zuvor angelegte **Stilgruppe**](Stilgruppen), z. B. `Berichterstattung`. 
3. Optional: Gib der KI **Hinweise** wie z. B. `Bitte locker und journalistisch formulieren` (ergänzend zu Stilgruppe und Grundstil).
4. Optional: Aktiviere **„Textauszug automatisch generieren“** oder trage einen Auszug manuell ein.

---

## ✅ Schritt 4: Beitrag einreichen

1. Klicke auf **„Beitrag einreichen“**.
2. Je nach Einstellung wird:
   - Der Beitrag automatisch mit GPT überarbeitet
   - Direkt gespeichert, falls keine KI aktiviert wurde

---

## 🎉 Schritt 5: Erfolg & Weiterverarbeitung

Nach der Einreichung:

Eine **Erfolgsmeldung** erscheint mit Link zum Beitrag.

![image](https://github.com/user-attachments/assets/edb72ea4-1c42-4552-8fe2-cf881f187065)

**Wichtig:**
Der Beitrag hat den Status **`in_verarbeitung`**.
Ein Redakteur oder Admin muss ihn freischalten indem er diesen öffnet und auf Veröffentlichen klickt.

![image](https://github.com/user-attachments/assets/b1c4f091-1973-47fe-8f15-6be051bd5a06)

Dies hat den Hintergrund, dass bei einer KI-Optimierung Fehler passieren können. Es ist empfehlenswert den Beitrag auf inhaltliche Korrektheit zu überprüfen bevor man diesen veröffentlicht.

Nicht veröffentlichte Beiträge findest du alternativ in deinem WordPress Backend unter: Beiträge > Alle Beiträge > In Verarbeitung

![image](https://github.com/user-attachments/assets/db6170db-c24f-4838-94a9-e57504a1add5)

---

## 🛠 Beispiel

### Eingaben

- **Titel:**  
  `🎉 Rückblick auf unsere Sommerfeier in Frankfurt`

- **Inhalt:**  
  > Unsere diesjährige Sommerfeier fand am 12. Juli im Hofgut Kronberg bei Frankfurt statt. Das Team wurde mit leckerem Essen, einer Fotobox und Livemusik überrascht. Besonders beliebt war das Cocktail-Tasting am Abend. Danke an alle, die diesen Tag unvergesslich gemacht haben!

- **Stilgruppe:**  
  `Bericht – locker, unterhaltsam`

- **KI-Hinweis:**  
  > kein weiterer Hinweis

- **Beitragsbild:**  
  `sommerfeier-frankfurt.jpg`

- **Textauszug (automatisch generieren aktiviert):**  
  → GPT erzeugt z. B.:  
  > Ein Tag voller guter Laune, Musik und kulinarischer Highlights: Unsere Sommerfeier in Frankfurt war ein voller Erfolg!


---

## 📋 Hinweis für Admins

- KI-Aktivitäten werden im **KI-Protokoll** gespeichert.
- Nur Nutzer mit `beitragseinreichung_admin` dürfen dort Einträge löschen.
- Der API-Verbindungsstatus kann unter **Einstellungen → KI** überprüft werden.

---
Weiter: [📋 Protokoll & Fehlersuche](Protokoll)

> 🔄 Zurück zur [Startseite des Wikis](Home)
