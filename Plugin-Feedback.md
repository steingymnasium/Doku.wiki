# 💬 Plugin: Steingymnasium Feedback

Anonymes Freitext-Feedback statt öffentlicher WordPress-Kommentare – bewusst
**pro Beitrag** freigeschaltet, nicht sitesweit.

Repo: [`steingymnasium-feedback/` im Website-Repo](https://github.com/steingymnasium/webiste/tree/main/steingymnasium-feedback)
· Technische Doku: [`docs/steingymnasium-feedback-doku.md`](https://github.com/steingymnasium/webiste/blob/main/steingymnasium-feedback/docs/steingymnasium-feedback-doku.md)

## Für Redakteure: Feedback auf einem Beitrag aktivieren

1. Beitrag im Editor öffnen.
2. Rechte Seitenleiste → Box **„Feedback"** → Häkchen **„Feedback auf diesem
   Beitrag aktivieren"** setzen.
3. Speichern/aktualisieren.

Ohne dieses Häkchen passiert auf dem Beitrag gar nichts – **standardmäßig
aus**, damit niemand versehentlich auf der falschen Seite ein Kommentarfeld
freischaltet. Es gibt bewusst **keinen globalen Schalter**.

Auf einem aktivierten Beitrag erscheint unten am Beitragstext ein Formular
(„Dein Feedback zu diesem Beitrag") und – sobald mindestens 3 verschiedene
Wörter aus freigegebenem Feedback vorliegen – eine Wortwolke darüber.

## Für Moderator*innen: Feedback freigeben

Backend-Menü **Feedback** (links, Sprechblasen-Icon):

* **Einstellungen**: Empfänger-Adresse für die Benachrichtigungsmail. Leer
  lassen = die allgemeine Admin-Mail der Seite.
* **Liste**: alle eingereichten Texte, standardmäßig auf „Ausstehend"
  gefiltert. **Freigeben** lässt das Wort/die Wörter des Eintrags in die
  Wortwolke des jeweiligen Beitrags einfließen, **Ablehnen** verwirft nur die
  Anzeige (bleibt aber gespeichert), **Löschen** entfernt den Eintrag ganz.

Jede Einreichung geht **sofort** per Mail raus, unabhängig davon, ob sie
später freigegeben wird – die Wortwolke ist nur der optionale öffentliche
Teil.

## Datenschutz & Spam-Schutz

Komplett anonym (kein Namensfeld). Gespeichert wird nur der Text plus ein
gesalzener Hash der IP (kein Klartext) für ein kurzes Cooldown. Schutz vor
Bots: unsichtbares Honeypot-Feld + Mindest-Ausfüllzeit + REST-Nonce – bewusst
ohne externen CAPTCHA-Dienst.

## 2026-09: Go-Live-Einsatz

Beim Website-Relaunch wurde das Häkchen gezielt auf dem Beitrag **„Die neue
Seite ist online"** gesetzt – als einziger Beitrag mit aktivem
Feedback-Formular. Siehe [[Go-Live-Automat]] / [[Go-Live-Day-Todo]].
