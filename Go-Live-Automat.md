# 🚀 Go-Live-Automat

> Quelle & Code: [`golive/` im Website-Repo](https://github.com/steingymnasium/webiste/tree/main/golive)

Domain-Wechsel der Schulwebsite auf **einen Knopfdruck** – gebaut für den
Launch-Moment mit Countdown auf dem Sommerfest.

> ✅ **Erfolgreich eingesetzt am 12.09.2026.** Der Code bleibt im Repo
> (`golive/`) und dieses Runbook gültig für einen künftigen Domain-Wechsel
> oder eine Rückabwicklung – ist aber kein offener To-Do-Punkt mehr.

**Endzustand nach dem Klick (Stand 2026-09-12):**
`steingymnasium.de` zeigt die **neue** Seite (heute `wordpress_02/app`).
`freiherr-vom-stein-spandau.de` leitet komplett (301, Pfad+Query erhalten)
auf `steingymnasium.de` weiter – damit bereits verteilte QR-Codes/Links auf
diese Domain weiterhin auf der dann aktuellen Seite landen. Die eigentliche
**Archiv-Seite** (heute `wordpress_01/app`) bekommt dafür eine eigene, neue
Domain: **`old.steingymnasium.de`** (2026-09-12 im Strato-Panel angelegt,
zeigt auf denselben Webspace-Pfad wie `freiherr-vom-stein-spandau.de` –
das MU-Plugin unterscheidet rein nach angefragtem Hostnamen, siehe
[Magic-Links & Domain-Wechsel](#magic-links--domain-wechsel)).

> **Update 2026-09-12 06:26:** `old.steingymnasium.de` bekommt kein SSL-
> Zertifikat (Daniels Entscheidung). Deshalb läuft die Archiv-Seite bewusst
> über **`http://old.steingymnasium.de`** (nicht https) – `config.json`s
> `oldsite.postSwapUrl`/`oldsite.to` entsprechend gesetzt. Per direktem
> curl-Test verifiziert: der Go-Live-Endpoint ist über reines HTTP
> vollständig erreichbar (kein TLS-Handshake nötig, kein Problem). Keine
> Code-Änderung nötig – `esc_url_raw()` und die Skripte akzeptieren `http://`
> genauso wie `https://`.

## Was der Knopf macht

1. **Legacy-Redirect vorbereiten** – ein MU-Plugin
   (`golive/mu-plugins/sg-legacy-magiclink-redirect.php`) wird **vor** dem Swap
   in die künftige Archiv-Installation (`$APP_OLD/wp-content/mu-plugins/`)
   kopiert. Es ist host-bedingt und bis zum Swap inert. Siehe
   [Magic-Links & Domain-Wechsel](#magic-links--domain-wechsel).
2. **Vertretungsplan-Uploads mitnehmen** – der Untis-FTP-Ordner
   (`wp-content/uploads/vertretungsplan/`) wird additiv (`cp -a`) von `$APP_OLD`
   nach `$APP_NEW` kopiert, damit die neue Seite sofort einen aktuellen Plan
   zeigt (config: `vertretungsplanSync.enabled`, Default `true`; nicht
   kritisch – Fehler hier bricht den Go-Live nicht ab, siehe
   [[Go-Live-Day-Todo]] §6).
3. **App-Verzeichnisse tauschen** – die Inhalte von `wordpress_01/app` und
   `wordpress_02/app` werden per 3-fach-`mv` vertauscht (atomarer Rename im
   selben Dateisystem, Größe egal, Fenster < 1 s). Die Strato-Domains bleiben
   unverändert auf `STRATO-apps/wordpress_0X/app` gemappt – **keine
   Panel-Änderung nötig.**
4. **DB-URLs umschreiben** – auf beiden WordPress-Installationen serialisierungssicher
   (`freiherr-vom-stein-spandau.de` ↔ `steingymnasium.de`), `tables=core`, inkl. `siteurl`/`home`.
5. **Permalinks neu schreiben** (`flush_rewrite_rules`).
6. **Caches leeren** (WP-Optimize, Object-Cache, Transients, OPcache).
7. **Verifizieren** (u. a. Sonde gegen den Legacy-Redirect) und den Browser nach 10 s
   auf die neue Seite weiterleiten.

Backup entfällt bewusst – der Weg zurück ist `POST /rollback` (tauscht die
Verzeichnisse und URLs wieder zurück).

> **Warum kein Symlink-Weg?** Die Strato-Domainverwaltung lässt beim
> Zielverzeichnis nur *echte* Verzeichnisse auswählen, keine Symlinks. Deshalb
> `routingMode: "rename"` (Verzeichnis-Inhalte tauschen). `symlink` und `manual`
> bleiben als Alternativen in der Config.

## Bausteine

| Teil | Ort | Zweck |
| --- | --- | --- |
| Go-Live-Endpoint | `steingymnasium-url-changer` ≥ 1.1.2 (`includes/golive-rest.php`) | `POST /wp-json/sgc/v1/golive`, token-geschützt: Schritt 2–4 |
| Webhook-Dienst | `golive/webhook/server.js` – Node, `systemd` auf `vscode`, öffentlich über `golive.kapeplus.de` | nimmt den Klick entgegen, ruft `golive.sh` |
| Ablauf-Skript | `golive/webhook/golive.sh` / `rollback.sh` | Preflight → MU-Plugin-Deploy → Verzeichnis-Swap → beide Endpoints → Verifikation |
| Legacy-Redirect | `golive/mu-plugins/sg-legacy-magiclink-redirect.php` | 301 der Alt-Domain-Magic-Links auf die neue Domain (siehe unten) |
| Vertretungsplan-Sync | `golive.sh` Schritt 1c (`vertretungsplanSync`) | kopiert die Untis-Uploads additiv auf die neue Seite mit |
| Button | `golive/button/button.html`, ausgeliefert unter `https://golive.kapeplus.de/` **und** eingebettet unter `https://steingymnasium.de/launch/` | die Launch-Seite |

---

## Stand der Einrichtung

| Schritt | Status |
| --- | --- |
| `SGC_GOLIVE_TOKEN` in beide `wp-config.php` (mit Backup, `php -l` geprüft) | ✅ erledigt |
| URL-Changer ≥ 1.1.2 mit Go-Live-Endpoint auf beiden Installationen | ✅ erledigt |
| Verzeichnis-Swap (`routingMode: rename`) – auf Strato mit Scratch-Dirs getestet | ✅ ok (3-fach-mv instant) |
| Webhook-Dienst `golive-webhook.service` auf `vscode` (Port 18901) | ✅ läuft |
| `config.json` mit Tokens + Secret befüllt | ✅ erledigt |
| `golive.kapeplus.de` (NPM + DNS) | ✅ erreichbar (`/health` → 200) |
| Endpoint-Dry-Run beide Seiten (alt 4 Tab./10,7k Zeilen/0,7 s · neu 3/648/0,1 s) | ✅ ok |
| Voll-Dry-Run über `golive.kapeplus.de` (SSH + beide Endpoints) | ✅ ok |
| **Strato-Panel** | ✅ **nichts zu tun** (Domains bleiben auf `wordpress_0X/app`) |
| `legacyRedirect` / `vertretungsplanSync` explizit in `config.json` | ✅ erledigt (2026-09-11, vorher fehlende Keys erzeugten harmlose aber unschöne Stacktraces im Log) |
| **Button auf der alten Seite einbinden** | ✅ erledigt (2026-09-11, `steingymnasium.de/launch/` veröffentlicht) |
| Dry-Run (Vorprüfungen) | ✅ mehrfach ok, zuletzt 2026-09-11 16:09 |
| **Generalprobe – echter Swap + sofortiger Rollback** | ✅ **erfolgreich, 2026-09-11 23:00** (Daniel hat selbst auf `steingymnasium.de/launch` geklickt) – siehe [Generalprobe-Ergebnis](#generalprobe-ergebnis-2026-09-11) unten. **Echter Go-Live geplant: 2026-09-12 ca. 14:00 Uhr** (`rewriteOldSite: true`), gleicher Ablauf. |

Die Secrets (Webhook-Code + die zwei Tokens) stehen **nicht** hier, sondern in
`golive/webhook/config.json` auf `vscode` (Modus 600, `.gitignore`).

---

## Was du noch machen musst

### A. Strato-Panel – nichts

Die Domains bleiben auf `STRATO-apps/wordpress_01/app` bzw.
`STRATO-apps/wordpress_02/app` gemappt. Der Automat tauscht die *Inhalte* dieser
Verzeichnisse (`routingMode: rename`). Die freie Testdomain
`freiherrvomstein-gymnasium.de` brauchst du dafür **nicht** – optional kannst du
sie im Panel auf `STRATO-apps/wordpress_02/app` legen, um die neue Seite vorab
unter einer echten Domain (SSL, Rendering) zu prüfen.

### B. Button auf der alten Seite

> ✅ **Erledigt (2026-09-11):** `https://steingymnasium.de/launch/` ist veröffentlicht.

Die Launch-Seite gibt es fertig unter **`https://golive.kapeplus.de/`** – du
kannst sie am Sommerfest einfach am Handy öffnen. Wer den Knopf lieber *in* der
alten WordPress-Seite haben will:

**Variante 1 – „Individuelles HTML"-Block auf einer (nicht verlinkten) Seite:**

Neue Seite anlegen (z. B. Titel „Launch", Sichtbarkeit *privat*), einen Block
**Individuelles HTML** einfügen und das hier hineinkopieren:

```html
<iframe src="https://golive.kapeplus.de/"
        style="width:100%;max-width:520px;height:640px;border:0;border-radius:16px"
        title="Website Go-Live"></iframe>
```

Das iFrame lädt immer die aktuelle Button-Seite – nichts zu pflegen.
Aufrufen unter `https://steingymnasium.de/launch/` (nur du kennst die URL).

**Variante 2 – Popup mit Popup Maker** (Plugin ist auf der alten Seite aktiv):

*Popup Maker → Popups → Add Popup*, Inhalt = derselbe `<iframe>`-Code wie oben,
Trigger z. B. „Click Open" auf einen Menüpunkt oder einen Shortcode-Button
`[popup_trigger id="…"]Launch[/popup_trigger]`, den du dir für den Moment auf eine
Seite legst.

**Variante 3 – der Button direkt eingebettet** (ohne iFrame): den Inhalt von
`golive/button/button.html` (den `<style>`- + `<div class="card">`- + `<script>`-Teil)
in einen „Individuelles HTML"-Block kopieren. Im Script `var API` fest auf
`'https://golive.kapeplus.de'` setzen. Funktioniert auch, wenn die alte Seite
später unter `freiherr-vom-stein-spandau.de` läuft.

> Der Sicherheitscode wird **im Browser abgefragt** (nicht im Seitenquelltext) –
> die Button-Seite ist damit unkritisch, selbst wenn jemand die URL kennt.

### C. Generalprobe (Pflicht)

**Priorität:** die produktive alte Seite bleibt stabil. Die Generalprobe läuft
deshalb im **Schon-Modus** (`rewriteOldSite: false`): die DB der alten Seite
wird **überhaupt nicht** angefasst, getestet wird nur, ob `wordpress_02` sauber
auf `steingymnasium.de` hochkommt.

1. **Dry-Run:** `https://golive.kapeplus.de/` → Code → **„Testlauf"**. Muss
   „alle Vorprüfungen bestanden" melden, nichts ändern.
2. **Echter Swap + sofortiger Rollback** zu einer ruhigen Uhrzeit (nachts),
   von Claude terminiert/begleitet:
   * In `config.json` `rewriteOldSite: false` setzen, `sudo systemctl restart golive-webhook`.
   * „JETZT LIVE SCHALTEN": `mv` (< 1 s) tauscht die Verzeichnisse, dann wird
     **nur** `wordpress_02` von `spandau.de` auf `steingymnasium.de` umgeschrieben (~15 s).
   * Prüfen: `steingymnasium.de` zeigt die neue Seite fehlerfrei (Startseite,
     Menüs, Bilder, ein paar Unterseiten, M365-Login im Inkognito).
     `freiherr-vom-stein-spandau.de` leitet in dieser Zeit per WP-Redirect auf
     `steingymnasium.de` – das ist ok, die alte Seite ist unverändert.
   * `curl -sS -X POST https://golive.kapeplus.de/rollback -H "X-Webhook-Secret: <code>"`
     → Verzeichnisse zurück, `wordpress_02`-DB zurück auf `spandau.de`.
   * Prüfen: alte Seite wieder normal unter `steingymnasium.de`, neue Seite unter `spandau.de`.
   * Danach `rewriteOldSite: true` **zurücksetzen** + Dienst-Neustart.
   * Gesamt-Beeinträchtigung: die alte Seite ist ~2–4 min nicht unter ihrer
     Domain erreichbar (leitet auf die neue), ihre Daten bleiben unangetastet.

Am echten Go-Live-Tag läuft dann `rewriteOldSite: true`, damit auch die alte
Seite danach sauber unter `freiherr-vom-stein-spandau.de` steht.

---

## Generalprobe-Ergebnis (2026-09-11)

Die Generalprobe lief in der Nacht vom 2026-09-11 auf 2026-09-12 über mehrere
Stunden mit etlichen echten Swap/Rollback-Zyklen (Dry-Runs reichten nicht, um
den eigentlichen Fehler zu finden – nur ein echter `mv` löst den Cache-Bug
unten aus). Ende gut: Daniels **eigener** Klick auf
`https://steingymnasium.de/launch/` um 23:00 Uhr lief fehlerfrei durch
(Verifikation bestätigt, DB-Umschreibung ok, Legacy-Redirect-Sonde ok),
danach sauberer Rollback. Für den echten Go-Live morgen (2026-09-12, ca.
14 Uhr) muss nur noch `rewriteOldSite: true` gesetzt und der Dienst
neugestartet werden – der Ablauf selbst ist unverändert.

### Root Cause: Web-seitiger PHP-FPM-OPcache, nicht realpath_cache

Der wiederkehrende Fehler ("Ungültiger oder fehlender Token" direkt nach dem
Verzeichnis-Swap) wurde zunächst fälschlich auf PHPs `realpath_cache`
zurückgeführt (Diagnose-Skript maß `realpath_cache_ttl=120s`). Das erwies
sich live als falsch – 26 Versuche über 130s brachten keine Besserung.
Per gezieltem Marker-Test (Wert per SSH direkt in die DB geschrieben, per
HTTP über die Domain zurückgelesen) zweifelsfrei nachgewiesen: der
**web-seitige PHP-FPM-OPcache** validiert Datei-Änderungen an einem Pfad auf
diesem Strato-Host **nicht zuverlässig automatisch**. Ein `mv` tauscht nur
Verzeichniseinträge, nicht Inodes/mtimes – ein Worker kann für denselben Pfad
(z. B. `wp-config.php`) **unbegrenzt lange** (nicht nur Sekunden) die vor dem
Swap kompilierte Version weiterverwenden, bis ein `opcache_reset()`
tatsächlich greift. Zeit allein löst das nie.

Wichtige Nebenbefunde aus derselben Nacht:
- **CLI- und Web-SAPI haben getrennte OPcaches.** `wp eval "opcache_reset()"`
  (WP-CLI, CLI-SAPI) hat null Effekt auf den echten, web-facing PHP-FPM-Cache.
  Der einzige Weg, den Web-Cache von der Kommandozeile aus zu leeren, ist ein
  echter HTTP-Request auf ein kleines PHP-Skript, das `opcache_reset()` von
  innerhalb des Web-Kontexts aufruft.
- **Ein echter, produktionswirksamer Fehler passierte während der Diagnose**:
  ein manueller Ad-hoc-Fix-Versuch (Skript per SSH in einen Verzeichnispfad
  gelegt, per Domain aufgerufen) traf durch genau diesen Cache-Effekt kurzzeitig
  die **falsche** Installation und schrieb Alt-Site-Daten um. Wurde erkannt und
  vollständig repariert, bevor reale Besucher betroffen waren – Lehre: Domain
  ≠ Verzeichnispfad verlässlich, solange der Web-Cache nicht nachweislich
  frisch ist.
- **Ein Bugfix im URL-Changer-Plugin selbst war überfällig**: eine Freemius-
  Option enthält ein serialisiertes `FS_Plugin`-Objekt; `unserialize()` liefert
  dafür ohne geladene Klasse ein `__PHP_Incomplete_Class`-Objekt zurück – ein
  Schreibzugriff darauf (wie es die rekursive Such-Ersetzen-Funktion tat) ist
  ein fataler Fehler. Das hätte **jeden echten** (nicht dry-run) Lauf, sobald
  die Auth durchkommt, mitten in der Tabellenschleife zum Absturz bringen
  können. Gefixt (`sgc_replace_serialized_safe()` überspringt solche Objekte)
  und auf beiden Installationen deployed.

### Der Fix: aktiv verifizieren statt hoffen

`golive.sh`/`rollback.sh` haben jetzt eine `verify_ready()`-Gate-Funktion:
nach dem Verzeichnis-Swap wird per harmlosem Dry-Run-Aufruf aktiv geprüft,
dass eine Domain wirklich schon ihre erwartete Vor-Rewrite-Identität meldet
(mit Reset-Burst + bis zu 15 Wiederholungsrunden) – **erst danach** wird der
schreibende Aufruf gewagt. Das läuft für **beide** Domains, unabhängig von
`rewriteOldSite`, weil der Verzeichnis-Swap den Web-Cache für beide stale
macht und echte Besucher auf beiden landen. Schlägt die Verifikation in
`golive.sh` fehl, wird **automatisch zurückgerollt** statt die Seiten im
halb getauschten Zustand hängen zu lassen.

Ein handfester Bug in der ersten Fassung dieses Fixes (die innere
Reset-Burst-Schleife nutzte dieselbe Zählvariable `i` wie die äußere
Verify-Schleife, ohne `local` – das ließ die äußere Schleife immer nach nur
einer statt 15 Runden abbrechen) wurde noch in derselben Nacht gefunden und
behoben, nachdem er Daniels ersten echten Klick unnötig fehlschlagen ließ.

---

## Am Sommerfest

1. Countdown läuft.
2. `https://golive.kapeplus.de/` öffnen, Sicherheitscode eingeben.
3. **„JETZT LIVE SCHALTEN"** klicken → Status abwarten → automatische Weiterleitung.

## Rollback

```bash
curl -sS -X POST https://golive.kapeplus.de/rollback -H "X-Webhook-Secret: <code>"
```

Setzt die Symlinks zurück und schreibt die URLs auf beiden Seiten zurück.

## Dienst-Betrieb (auf `vscode`)

```bash
sudo systemctl status golive-webhook
journalctl -u golive-webhook -f
curl -s localhost:18901/last      # Ergebnis des letzten Laufs
sudo systemctl restart golive-webhook   # nach Änderung an config.json
```

## Magic-Links & Domain-Wechsel

Die Plugins **Elternschaft** (`?ep_token=…`) und **Schulfest** (`?token=…`)
verschicken personalisierte Links per E-Mail. Diese wurden mit der Domain
verschickt, unter der die neue Seite **heute** läuft
(`freiherr-vom-stein-spandau.de`). Nach dem Swap liefert genau diese Domain die
**Archiv-Seite** aus – die Links würden dort ins Leere laufen.

Zwei Ebenen fangen das ab:

**Ebene A – in den Plugins (ab Elternschaft 1.3.0 / Schulfest 2.1.0):**
Die Links werden nicht mehr mit fester Domain gebaut, sondern immer mit
`home_url()` (aktuell ausgelieferte Adresse). Aus der Einstellung
„Frontend-Seiten-URL" zählt nur der Pfad. Zusätzlich gibt es einen
pfad-unabhängigen Resolver: ein `?ep_token=` / `?token=` mit gültigem Token auf
**irgendeiner** Seite der Live-Installation wird per 301 auf die richtige
Frontend-Seite umgeleitet. → Alle **künftig** verschickten Links sind robust,
und die DB-Umschreibung (`tables=core` fasst auch `wp_options` an) korrigiert die
gespeicherte Einstellung ohnehin mit.

**Ebene B – MU-Plugin auf der Archiv-Seite** (`sg-legacy-magiclink-redirect.php`,
seit v2.0.0 / 2026-09-12): fängt nicht mehr nur Magic-Links ab, sondern
leitet standardmäßig **jeden** Aufruf der Alt-Domain per 301 mit voll
erhaltenem Pfad + Query auf `steingymnasium.de` um. Hintergrund: bereits
verteilte QR-Codes/Links zeigen auf `freiherr-vom-stein-spandau.de` (galt
bis zum Go-Live als „die neue Seite") – nach dem Swap wird genau diese
Domain zur Archiv-Domain der alten Seite, und diese Links/Codes sollen
trotzdem auf der dann aktuellen Seite landen, nicht auf dem Archiv.

**Zwei Domains, eine Installation:** `freiherr-vom-stein-spandau.de` und
`old.steingymnasium.de` zeigen im Strato-Panel auf **denselben**
Webspace-Pfad (der nach dem Swap die Archiv-Installation enthält). Das
MU-Plugin unterscheidet rein per `$_SERVER['HTTP_HOST']`:
`freiherr-vom-stein-spandau.de`/`www.` stehen in `SG_LMR_LEGACY_HOSTS` →
werden umgeleitet; `old.steingymnasium.de` steht **nicht** in dieser Liste
→ die Archiv-Installation wird dort ganz normal (unumgeleitet) ausgeliefert.
`config.json`s `oldsite.postSwapUrl`/`oldsite.to` zeigen entsprechend auf
`https://old.steingymnasium.de` (nicht mehr auf `freiherr-vom-stein-spandau.de`)
– dort läuft nach dem Go-Live die eigentliche URL-Umschreibung der alten
Seite, entkoppelt von der reinen Weiterleitungs-Domain.

* **Host-bedingt:** greift nur, wenn die Seite unter
  `freiherr-vom-stein-spandau.de` (oder `www.`) aufgerufen wird – auf der
  Live-Seite passiert nichts (Schleifenschutz).
* Der Automat kopiert es **vor** dem Swap nach
  `$APP_OLD/wp-content/mu-plugins/` (= die Inhalte, die nach dem Swap unter der
  Alt-Domain liegen). `rollback.sh` entfernt es wieder.
* Ausnahmen, die auf der Archiv-Installation erreichbar bleiben (sonst
  weder administrierbar noch für den Automaten selbst je wieder ansprechbar):
  `wp-admin`, `wp-login.php`, `wp-cron.php`, `wp-json` **und** `?rest_route=`-
  Aufrufe (so, nicht über den hübschen Pfad, ruft `golive.sh` den eigenen
  Endpoint auf), sowie `_ocr.php` (der OPcache-Reset-Helfer, den
  `golive.sh`/`rollback.sh` nach jedem Verzeichnis-Swap gegen beide Domains
  feuert).
* Überschreibbar per `wp-config.php`:
  `define( 'SG_LMR_TARGET', 'https://steingymnasium.de' );`,
  `SG_LMR_LEGACY_HOSTS`, `SG_LMR_PATH_PREFIXES`, `SG_LMR_EXEMPT_PREFIXES`,
  `SG_LMR_DISABLE`. `define( 'SG_LMR_REDIRECT_ALL', false );` schaltet
  zurück auf die alte, enge Nur-Magic-Link-Logik.
* Config: `legacyRedirect.enabled` (Default `true`). Selbsttest (17 Fälle,
  beide Modi + alle Ausnahmen):
  `php golive/mu-plugins/sg-legacy-magiclink-redirect.php --selftest`.
* Die Verifikation des Automaten sendet eine Sonde
  (`…/elternschaft/?ep_token=__golive_probe__`) und erwartet 301 → neue Domain.

---

## Sicherheits-Hinweise

- `config.json` + `known_hosts` sind `.gitignore` – nie committen.
- `sftp_config.json` im Website-Repo enthält aktuell das Strato-Passwort im
  Klartext – gehört da nicht rein (Repo ist „internal", aber trotzdem). Bei
  Gelegenheit entfernen + Passwort rotieren. Der Automat nutzt es nicht (SSH-Key).
- wp-config-Backups liegen auf dem Server als `wp-config.php.golive-bak-<zeit>`.
