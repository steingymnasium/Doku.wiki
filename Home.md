# Willkommen im Schoolwebsite-Wiki!

Dieses Wiki enthält die **entwicklerseitige** Dokumentation rund um die
Schulwebsite des Freiherr-vom-Stein-Gymnasiums Spandau (Repo, CI/Deploy,
Infrastruktur). Der Relaunch ist seit dem **12.09.2026** live unter
`steingymnasium.de`.

## 📖 Anleitungen, Plugin-Doku & Redaktion: jetzt im schulinternen Wiki

Alles, was für den laufenden Betrieb relevant ist – Anleitungen für
Fachbereiche/Editoren und Gesamtelternsprecher, der Design-Guide sowie die
Dokumentation zu allen eigenen Plugins – ist umgezogen ins **Wiki direkt auf
der Website**:

**[steingymnasium.de/schulinterne-knowledgebase](https://steingymnasium.de/schulinterne-knowledgebase/)**
(Login als Lehrkraft erforderlich – nicht öffentlich einsehbar)

Diese Doku wird ab jetzt dort gepflegt, nicht mehr hier. Dieses GitHub-Wiki
bleibt für Entwickler-Interna: CI/Deploy-Pipelines, Sicherheits-Scan,
Infrastruktur-Runbooks.

## 📌 Inhalt dieses Wikis

### 🗳️ Konzepte & Planung
* [[Konzept: Digitale Gremienwahlen für die Schulgemeinschaft|Konzept-Schulgemeinschaftswahlen]] — Elternschaft-Plugin als Vorbild auf Schüler- und Lehrerschaft ausweiten, zentrale Sekretariats-Schnittstelle für Fächer/Gremien/Fachgruppenleitungen, mit Berliner-Schulgesetz-Recherche (§ 77, 79, 80, 82, 85, 89, 90, 117 SchulG). Noch nicht umgesetzt.

### 🔧 Entwickler & Betrieb
* [[Plugin- & Theme-Updates|Plugin-Updates]] — wie die Update-Pipeline selbst funktioniert (CI, Releases, neues Plugin hinzufügen).
* [[Go-Live-Automat|Go-Live-Automat]] — Domain-Wechsel auf einen Knopfdruck (Webhook + URL-Changer-Endpoint), inkl. Runbook. Wurde für den Livegang am 12.09.2026 erfolgreich genutzt; bleibt für einen künftigen Domain-Wechsel erhalten.
* [[Fachbereichsseiten – alte Inhalte als Archiv-Seiten|Fachbereich-Archivseiten]] — alte Fachbereichs-Inhalte als `…01`-Archivseiten, weiter erreichbar unter `old.steingymnasium.de`.
* [[Security-Scan-Pipeline]] — automatischer Sicherheits-Check eigener Plugin-/Theme-PRs.

### 🗄️ Archiv (abgeschlossen, nur noch als Referenz)
* [[Go-Live Day To-Do-Liste|Go-Live-Day-Todo]]
* [[Go-Live Walkthrough & Checkliste|Walkthrough-Documentation]]

---
> 💡 *Dieses Wiki wird automatisch gepflegt. Änderungen können über das Git-Repository vorgenommen werden.*
