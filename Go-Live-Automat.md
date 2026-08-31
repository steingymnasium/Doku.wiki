# 🚀 Go-Live-Automat

> Quelle & Code: [`golive/` im Website-Repo](https://github.com/steingymnasium/webiste/tree/main/golive)

Domain-Wechsel der Schulwebsite auf **einen Knopfdruck** – gebaut für den
Launch-Moment mit Countdown auf dem Sommerfest.

**Endzustand nach dem Klick:**
`steingymnasium.de` zeigt die **neue** Seite (heute `wordpress_02/app`),
`freiherr-vom-stein-spandau.de` wird die Adresse der **alten** Seite
(heute `wordpress_01/app`).

## Was der Knopf macht

1. **App-Verzeichnisse tauschen** – die Inhalte von `wordpress_01/app` und
   `wordpress_02/app` werden per 3-fach-`mv` vertauscht (atomarer Rename im
   selben Dateisystem, Größe egal, Fenster < 1 s). Die Strato-Domains bleiben
   unverändert auf `STRATO-apps/wordpress_0X/app` gemappt – **keine
   Panel-Änderung nötig.**
2. **DB-URLs umschreiben** – auf beiden WordPress-Installationen serialisierungssicher
   (`freiherr-vom-stein-spandau.de` ↔ `steingymnasium.de`), `tables=core`, inkl. `siteurl`/`home`.
3. **Permalinks neu schreiben** (`flush_rewrite_rules`).
4. **Caches leeren** (WP-Optimize, Object-Cache, Transients, OPcache).
5. **Verifizieren** und den Browser nach 10 s auf die neue Seite weiterleiten.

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
| Ablauf-Skript | `golive/webhook/golive.sh` / `rollback.sh` | Preflight → SSH-Symlink-Swap → beide Endpoints → Verifikation |
| Button | `golive/button/button.html`, ausgeliefert unter `https://golive.kapeplus.de/` | die Launch-Seite |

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
| **Button auf der alten Seite einbinden** | ⏳ **du** (Anleitung unten) |
| **Generalprobe** (Dry-Run-Button + echter Swap+Rollback) | ⏳ **du / Claude** |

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

## Sicherheits-Hinweise

- `config.json` + `known_hosts` sind `.gitignore` – nie committen.
- `sftp_config.json` im Website-Repo enthält aktuell das Strato-Passwort im
  Klartext – gehört da nicht rein (Repo ist „internal", aber trotzdem). Bei
  Gelegenheit entfernen + Passwort rotieren. Der Automat nutzt es nicht (SSH-Key).
- wp-config-Backups liegen auf dem Server als `wp-config.php.golive-bak-<zeit>`.
