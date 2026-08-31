# 🚀 Go-Live Day To-Do-Liste

Diese Liste beschreibt die genauen technischen Schritte, die am Tag des Livegangs in der vorgegebenen Reihenfolge durchgeführt werden müssen, um die neue Website unter der Hauptdomain `freiherr-vom-stein-gymnasium.de` live zu schalten.

## 🛠 Ablaufplan für den Go-Live Tag

### 1. Backups erstellen (Sicherheitsnetz)
* [ ] **Backup der alten Seite (@old):** Backup von Datenbank und `wp-content/uploads` erstellen.
* [ ] **Backup der neuen Seite (@new):** Komplettes Backup der neuen WordPress-Installation (`wordpress_02`) erstellen.

### 2. Domain & Routing bei Strato einrichten
* [X] **Anmeldung bei Strato** Auf dieser Seite in der Stratoverwaltung anmelden: https://strato.de/apps/CustomerService User: 76227053
* [x] **Hauptdomain umleiten:** Im Strato-Kundenbereich die Domain `freiherr-vom-stein-gymnasium.de` auf den Pfad `/mnt/web224/b0/78/511016978/htdocs/STRATO-apps/wordpress_02/app` (die neue Seite) umleiten.
* [x] **SSL-Zertifikat aktivieren:** Ein SSL-Zertifikat (Let's Encrypt) für `freiherr-vom-stein-gymnasium.de` über das Strato-Backend anfordern und der Domain zuweisen. (Derzeit zeigt HTTPS einen SSL-Fehler).
* [ ] **Weiterleitung der alten Domain:** Die Domain `steingymnasium.de` ebenfalls auf das Verzeichnis `wordpress_02/app` umleiten und sicherstellen, dass 301-Weiterleitungen auf die neue Domain aktiv sind.

### 3. URL-Umschreibung in der WordPress-Datenbank
* [ ] **URL-Changer Plugin nutzen:** Da die Website von `https://freiherr-vom-stein-spandau.de` auf `https://steingymnasium.de` umzieht, müssen die URLs in der Datenbank angepasst werden.
  * Verwende dazu das installierte Plugin **Steingymnasium URL Changer**, um die URLs sicher unter Berücksichtigung von serialisierten Daten in `options` und `postmeta` zu ersetzen.
  * *Alternativ via WP-CLI:*
    ```bash
    wp @new search-replace "https://freiherr-vom-stein-spandau.de" "https://steingymnasium.de" --all-tables
    ```

### 4. Microsoft 365 SSO (Entra ID) Anpassung
* [x] **Redirect URI im Azure Portal anpassen:**
  * Melde dich im Azure/Entra ID Portal als Administrator an.
  * Gehe zur App-Registrierung für das M365-SSO-Plugin.
  * Ändere die erlaubte Redirect-URI (Umleitungs-URI) auf:
    `https://steingymnasium.de/wp-login.php`
  * Teste den Login im Inkognito-Modus.

### 5. DNS & Caching
* [ ] **Permalinks neu generieren:** Im WordPress-Backend unter *Einstellungen -> Permalinks* auf "Änderungen speichern" klicken, um die `.htaccess` neu zu schreiben.
* [ ] **Cache leeren:** Falls Caching-Plugins aktiv sind, den gesamten Cache leeren.
* [ ] **DNS-Auflösung prüfen:** Prüfen, ob die neue Domain von extern sowie intern über die Fritzbox/AdGuard (Hairpin DNS) korrekt auflöst.

### 6. Funktionstest (Go-Live Smoke Tests)
* [ ] Hauptseite über HTTPS aufrufen und prüfen, ob alle CSS/JS-Ressourcen ohne Mixed-Content-Warnungen laden.
* [ ] Den Microsoft-Login für Lehrkräfte und Schüler testen.
* [ ] Testen der Links im Footer (Impressum, Datenschutzerklärung).
