# 🚀 Go-Live Day To-Do-Liste

Ziel: Die **neue** Website läuft künftig unter der Hauptdomain **`steingymnasium.de`**.
`freiherr-vom-stein-spandau.de` wird danach die (nicht mehr gepflegte) Adresse der
**alten** Seite.

| | vor dem Go-Live | nach dem Go-Live |
| --- | --- | --- |
| `steingymnasium.de` | alte Seite (`wordpress_01/app`) | **neue Seite (`wordpress_02/app`)** |
| `freiherr-vom-stein-spandau.de` | neue Seite (`wordpress_02/app`) | alte Seite (`wordpress_01/app`) |

> ⚙️ **Schritte 2, 3 und 5 macht der [[Go-Live-Automat]] auf einen Knopfdruck.**
> Diese Liste ist die Vorbereitung + der manuelle Fallback.

## 1. Backups

* [ ] Entfällt bewusst – die Website-Daten bleiben zunächst online im Webspace liegen,
  der Weg zurück ist der Rollback des Automaten (`POST /rollback`).

## 2. Domain & Routing bei Strato

* [x] **Anmeldung bei Strato:** https://strato.de/apps/CustomerService (User 76227053)
* [x] **M365-Redirect-URI** im Entra-Portal auf `https://steingymnasium.de/wp-login.php` gesetzt.
* [ ] **Einmalige Vorbereitung für den Automaten** (siehe [[Go-Live-Automat]], „Einmalige Vorbereitung → 3"):
  * Symlinke `domain-steingymnasium` / `domain-spandau` sind bereits im Webspace-Root angelegt.
  * Im **Strato-Kundenbereich → Domainverwaltung** die Zielverzeichnisse ändern:
    * `steingymnasium.de` → `…/htdocs/domain-steingymnasium`
    * `freiherr-vom-stein-spandau.de` → `…/htdocs/domain-spandau`
  * **Sofort beide Seiten im Browser testen** – laden sie normal, funktioniert das
    Symlink-Routing. Wenn nicht: Panel-Änderung zurücknehmen und den Automaten auf
    `swapRouting: "0"` stellen (dann die zwei Domains am Launch-Tag von Hand tauschen).

## 3. URL-Umschreibung in der Datenbank

* [ ] **Erledigt der Automat** über den token-geschützten Endpoint des
  **[[URL Changer|Plugin-UrlChanger]]** (`POST /wp-json/sgc/v1/golive`,
  `tables=core`, serialisierungssicher, inkl. `siteurl`/`home`).
  * Neue Seite: `https://freiherr-vom-stein-spandau.de` → `https://steingymnasium.de`
  * Alte Seite: `https://steingymnasium.de` → `https://freiherr-vom-stein-spandau.de`
* Manueller Fallback: im WP-Backend unter *Einstellungen → URL Changer*.

## 4. Microsoft 365 SSO (Entra ID)

* [x] **Redirect-URI** in der App-Registrierung auf `https://steingymnasium.de/wp-login.php`.
* [ ] Nach dem Go-Live Login im Inkognito-Modus testen (Lehrkraft + Schüler).

## 5. Permalinks & Caching

* [ ] **Erledigt der Automat**: `flush_rewrite_rules()` + Cache-Flush (WP-Optimize,
  Object-Cache, Transients, OPcache) auf beiden Installationen.
* [ ] **DNS-Auflösung prüfen:** löst `steingymnasium.de` extern **und** intern
  (Fritzbox/AdGuard, Hairpin-DNS) korrekt auf?

## 6. Funktionstest (Smoke Tests) direkt nach dem Klick

* [ ] `https://steingymnasium.de` über HTTPS – lädt alles ohne Mixed-Content-Warnung?
* [ ] Microsoft-Login für Lehrkräfte und Schüler.
* [ ] Footer-Links (Impressum, Datenschutzerklärung).
* [ ] `https://freiherr-vom-stein-spandau.de` zeigt jetzt die alte Seite (kein Redirect-Loop).
