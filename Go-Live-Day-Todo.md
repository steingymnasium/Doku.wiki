# 🚀 Go-Live Day To-Do-Liste

> ✅ **Archiviert – erledigt.** Der Go-Live fand am **12.09.2026** statt, diese
> Liste ist vollständig abgearbeitet. Bleibt als Referenz stehen (u.a. für
> [[Fachbereich-Archivseiten]]), ist aber kein aktives To-Do mehr. Für einen
> künftigen Domain-Wechsel siehe [[Go-Live-Automat]].

Ziel war: Die **neue** Website läuft künftig unter der Hauptdomain **`steingymnasium.de`**.
`freiherr-vom-stein-spandau.de` wird danach die (nicht mehr gepflegte) Adresse der
**alten** Seite.

| | vor dem Go-Live | nach dem Go-Live |
| --- | --- | --- |
| `steingymnasium.de` | alte Seite | **neue Seite** |
| `freiherr-vom-stein-spandau.de` | neue Seite | alte Seite |

> ℹ️ Bei `routingMode: rename` bleibt die Domain-Zuordnung, wie sie ist
> (`steingymnasium.de` → Verzeichnis `wordpress_01/app`) – der Automat tauscht nur die
> **Inhalte** der beiden `app/`-Verzeichnisse. Nach dem Go-Live liegt die neue Seite also
> physisch in `wordpress_01/app`, die alte in `wordpress_02/app`. Pfad-basierte Zulieferungen
> (z. B. der Untis-FTP-Upload nach `wordpress_01/app/wp-content/uploads/…`) folgen dadurch
> automatisch der Live-Seite – siehe Schritt 6.

> ⚙️ **Schritte 2, 3, 5 und 6 macht der [[Go-Live-Automat]] auf einen Knopfdruck.**
> Diese Liste ist die Vorbereitung + der manuelle Fallback.

> 🗂️ **Vorab (T‑3 bis T‑1):** Fachbereichsseiten-Archiv anlegen und das Menü
> darauf umstellen – siehe [[Fachbereichsseiten – alte Inhalte als Archiv-Seiten|Fachbereich-Archivseiten]].
> Läuft beim Domain-Swap unverändert mit.

## 1. Backups

* [ ] Entfällt bewusst – die Website-Daten bleiben zunächst online im Webspace liegen,
  der Weg zurück ist der Rollback des Automaten (`POST /rollback`).

## 2. Domain & Routing bei Strato

* [x] **Anmeldung bei Strato:** https://strato.de/apps/CustomerService (User 76227053)
* [x] **M365-Redirect-URI** im Entra-Portal auf `https://steingymnasium.de/wp-login.php` gesetzt.
* [x] **Keine Panel-Änderung nötig.** Der [[Go-Live-Automat]] tauscht die *Inhalte*
  von `wordpress_01/app` und `wordpress_02/app` (`routingMode: rename`) – die
  Domain-Zuordnungen bleiben, wie sie sind.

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

## 6. Vertretungsplan-Uploads in die neue Seite mitnehmen

> **Warum:** Der `routingMode: rename` tauscht die *Inhalte* von `wordpress_01/app` ↔
> `wordpress_02/app`. `steingymnasium.de` bleibt auf `wordpress_01/app` gemappt, dort liegt
> nach dem Swap die **neue** Seite. Der Untis-FTP-Upload schreibt weiterhin nach
> `…/wordpress_01/app/wp-content/uploads/vertretungsplan/` und landet damit automatisch in der
> neuen (dann live) Seite. **Aber:** Die neue Seite (heute `wordpress_02/app`) hat den Ordner
> `wp-content/uploads/vertretungsplan/` noch gar nicht – bis zum nächsten FTP-Lauf zeigt das
> [[Vertretungsplan-Plugin|Plugin-Vertretungsplan]] sonst kurz sein „nicht aktuell"-Banner.

* [x] **Erledigt der Automat** (seit 2026-09-11): `golive.sh` kopiert den Ordner additiv
  (`cp -a`, keine Löschung) von `$APP_OLD` nach `$APP_NEW/wp-content/uploads/`, bevor die
  App-Verzeichnisse getauscht werden – Schritt 1c, config-Schalter
  `vertretungsplanSync.enabled` (Default `true`). Kein manueller SSH-Schritt mehr nötig.
  Nicht kritisch für den Go-Live selbst: schlägt die Kopie fehl, bricht der Automat nicht ab,
  sondern loggt eine Warnung – dann greift der alte manuelle Fallback unten.
* [ ] Manueller Fallback, falls der Automat die Kopie meldet als fehlgeschlagen (per SSH,
  User `511016978.swh.strato-hosting.eu@ssh.strato.de`):

  ```bash
  SRC=~/STRATO-apps/wordpress_01/app/wp-content/uploads/vertretungsplan
  DST=~/STRATO-apps/wordpress_02/app/wp-content/uploads
  cp -a "$SRC" "$DST/"
  ```

  (Der veraltete Unterordner `…/vertretungsplan/drives/` wurde am 2026-09-02 gelöscht –
  falls er wieder auftaucht, vor dem Kopieren erneut entfernen.)
* [ ] Alternativ/zusätzlich: einmal manuell den FTP-/Power-Automate-Flow auslösen, sobald die
  neue Seite live ist.

## 6b. Magic-Links (Elternschaft & Schulfest)

> **Erledigt der Automat.** Elternschaft ≥ 1.3.0 / Schulfest ≥ 2.1.0 bauen ihre
> Links domain-unabhängig; zusätzlich kopiert der Automat vor dem Swap das
> MU-Plugin `sg-legacy-magiclink-redirect.php` in die Archiv-Installation, das
> die **schon verschickten** Links der Alt-Domain per 301 auf `steingymnasium.de`
> umleitet. Details: [[Go-Live-Automat#magic-links--domain-wechsel]].

* [ ] Beide Plugins **vor** dem Go-Live auf ≥ 1.3.0 / ≥ 2.1.0 aktualisieren.
* [ ] Nach dem Klick prüfen (siehe Schritt 7).

## 7. Funktionstest (Smoke Tests) direkt nach dem Klick

* [ ] `https://steingymnasium.de` über HTTPS – lädt alles ohne Mixed-Content-Warnung?
* [ ] Microsoft-Login für Lehrkräfte und Schüler.
* [ ] Footer-Links (Impressum, Datenschutzerklärung).
* [ ] **Vertretungsplan-Seite**: zeigt den aktuellen Plan (kein „nicht aktuell"-Banner);
  Lehrer-Plan nur für angemeldete Lehrkräfte sichtbar.
* [ ] `https://freiherr-vom-stein-spandau.de` zeigt jetzt die alte Seite (kein Redirect-Loop).
* [ ] **Alt-Domain-Magic-Link:** `https://freiherr-vom-stein-spandau.de/elternschaft/?ep_token=test`
  leitet per 301 auf `https://steingymnasium.de/elternschaft/?ep_token=test` um
  (der Automat testet das selbst und meldet `legacy_redirect: true`).
* [ ] Einen echten, bereits verschickten Eltern- **oder** Schulfest-Link im Inkognito öffnen
  (alte Domain) → landet auf der neuen Seite mit funktionierendem Formular.
