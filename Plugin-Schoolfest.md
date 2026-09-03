# 🔌 Steingymnasium Schoolfest Plugin

Dieses Plugin dient der Organisation von Bedarfen und Standbesetzungen für Schulfeste. Es ermöglicht es dem Elternvorstand oder Orgateam, Bedarfe (Essen, Getränke, Hilfen) auszuschreiben und Eltern die Möglichkeit zu geben, sich direkt einzutragen.

## 📊 Tabellenstruktur in der Datenbank

Das Plugin arbeitet mit fünf Tabellen:
1. `wp_sfo_classes` – Klassenstufen, Buchstaben, Elternsprecher-E-Mails und Magic Tokens.
2. `wp_sfo_global_requirements` – Globale Bedarfs-Sollwerte (z.B. "Kartoffelsalat", "30 Portionen").
3. `wp_sfo_stands` – Feststände mit Start- und Endzeiten.
4. `wp_sfo_requirements` – Klassen-spezifische Bedarfe (Essen, Trinken, Schichten).
5. `wp_sfo_assignments` – Zuweisungen (wer bringt was mit / wer macht welche Schicht).

## 📋 Funktionsweise

* **Bedarfsermittlung:** Der Admin legt globale Bedarfe fest und ordnet sie Klassen zu.
* **Schichtplanung:** Stände und Schichtzeiten werden erfasst und den Klassen zur Besetzung zugeteilt.
* **Eltern-Eintragung:** Eltern können sich über Frontend-Seiten für bestimmte Aufgaben oder Sachspenden eintragen. Die Zuweisungen werden in `wp_sfo_assignments` als `confirmed` gespeichert. Beim Absenden wird serverseitig geprüft, ob die Aufgabe noch frei ist und ob dieselbe E-Mail-Adresse nicht bereits eingetragen ist – so kann ein Bedarf nicht überzeichnet werden.
* **Klassen-Links domain-unabhängig (ab 2.1.0):** „Link senden" baut die URL mit `home_url()`; aus der Einstellung „URL der Frontend-Seite" zählt nur der Pfad. Ein `?token=<gültiger magic_token>` auf einer beliebigen Seite wird per 301 auf die `[sfo_eltern_ansicht]`-Seite umgeleitet. Bereits verschickte Links überleben dadurch den Domain-Wechsel (siehe [[Go-Live-Automat#magic-links--domain-wechsel]]).
* **Daten-Export/Import:** Das Plugin bietet Schnittstellen, um Klassenlisten und Elternkontakte in das *Stein-Gymnasium Elternschafts-Plugin* zu exportieren.

## 📈 Fortschrittsanzeige im Dashboard

Die Balken in „Klassenfortschritt", „Planungsmapping" und „Stände & Schichten" werden **je Bedarf getrennt** berechnet und je Bedarf auf den tatsächlichen Bedarf gedeckelt. Ein Balken ist erst dann **100 % / grün**, wenn *jeder* einzelne Bedarf gedeckt ist – inklusive jeder Standschicht. Überzähliche Rückmeldungen bei einem Bedarf können offene Standschichten nicht mehr „grün überdecken".

* Der „Klassenfortschritt" hat eine eigene Spalte **„davon Standschichten"** (z. B. „3 offen").
* Eine Standschicht gilt als besetzt, sobald mindestens eine Rückmeldung vorliegt (nicht Rückmeldungssumme ÷ Schichtenzahl).
