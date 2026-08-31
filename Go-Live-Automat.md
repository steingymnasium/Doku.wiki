# 🚀 Go-Live-Automat

> Quelle & Code: [`golive/` im Website-Repo](https://github.com/steingymnasium/webiste/tree/main/golive)

Domain-Wechsel der Schulwebsite auf **einen Knopfdruck** – gebaut für einen
Launch-Moment mit Countdown auf dem Sommerfest.

**Endzustand nach dem Klick:**
`steingymnasium.de` zeigt die **neue** Seite (heute `wordpress_02/app`),
`freiherr-vom-stein-spandau.de` wird die Archiv-URL der **alten** Seite
(heute `wordpress_01/app`).

## Was der Knopf macht

1. **Strato-Routing tauschen** – zwei Symlinks im Webspace umbiegen (`ln -sfn`, atomar).
2. **DB-URLs umschreiben** – auf beiden WordPress-Installationen serialisierungssicher
   (`freiherr-vom-stein-spandau.de` ↔ `steingymnasium.de`), inkl. `siteurl`/`home`.
3. **Permalinks neu schreiben** (`flush_rewrite_rules`).
4. **Caches leeren** (WP-Optimize, Object-Cache, Transients, OPcache).
5. **Verifizieren** und den Browser nach 10 s auf die neue Seite weiterleiten.

Backup entfällt bewusst – alle Daten bleiben im Webspace liegen, der Weg zurück
ist `POST /rollback` (siehe unten).

## Bausteine

| Teil | Ort | Zweck |
| --- | --- | --- |
| Go-Live-Endpoint | `steingymnasium-url-changer` Plugin (`includes/golive-rest.php`) | `POST /wp-json/sgc/v1/golive`, token-geschützt: Schritt 2–4 |
| Webhook-Dienst | `golive/webhook/server.js` (Node, systemd auf `vscode`) | nimmt den Klick entgegen, ruft `golive.sh` |
| Ablauf-Skript | `golive/webhook/golive.sh` / `rollback.sh` | SSH-Symlink-Swap + curl der Endpoints + Verifikation |
| Button | `golive/button/button.html` | die Launch-Seite (unter `golive.kapeplus.de/`) |

---

## Einmalige Vorbereitung

### 1. Token in beide `wp-config.php`

Auf **beiden** Installationen je eine lange Zufallszeile ergänzen (verschiedene Werte!):

```php
define( 'SGC_GOLIVE_TOKEN', '<64 Hex-Zeichen, z.B. aus: openssl rand -hex 32>' );
```

- `…/STRATO-apps/wordpress_02/app/wp-config.php` → Token **T_NEW**
- `…/STRATO-apps/wordpress_01/app/wp-config.php` → Token **T_OLD**

### 2. URL-Changer-Plugin auf **beide** Installationen

`wordpress_02` hat es schon (nur auf ≥ 1.1.0 aktualisieren). `wordpress_01`
hat es **noch nicht** – ZIP aus der Pipeline (`steingymnasium-url-changer_vX.Y.Z.zip`)
per *Plugins → Hochladen* installieren **und aktivieren**.

Test je Installation (liefert JSON, nichts wird geändert):

```bash
curl -sS -X POST 'https://freiherr-vom-stein-spandau.de/wp-json/sgc/v1/golive' \
  -H 'X-SGC-Token: T_NEW' \
  -d 'from=https://freiherr-vom-stein-spandau.de&to=https://steingymnasium.de&dry_run=1'
```

### 3. Strato: Symlinks + Panel-Umstellung  ⚠️ **mit Abbruchkriterium**

Per SSH im Webspace-Root (`/mnt/web224/b0/78/511016978/htdocs`):

```bash
ln -sfn STRATO-apps/wordpress_01/app domain-steingymnasium   # steingymnasium.de = heute alt
ln -sfn STRATO-apps/wordpress_02/app domain-spandau          # spandau.de      = heute neu
```

Dann im **Strato-Kundenbereich → Domainverwaltung** die Zielverzeichnisse ändern:

- `steingymnasium.de` → `…/htdocs/domain-steingymnasium`
- `freiherr-vom-stein-spandau.de` → `…/htdocs/domain-spandau`

**Sofort danach beide Seiten im Browser aufrufen.**
- Beide laden normal → Symlink-Routing funktioniert, weiter mit Schritt 4.
- Eine Seite ist kaputt (403/500/Strato-Fehlerseite) → **Panel-Änderung zurücknehmen**,
  Symlinke löschen. Dann statt des Symlink-Wegs die **manuelle Variante** nutzen:
  `swapRouting: "0"` in der Config, und am Launch-Tag die zwei Domains von Hand im
  Panel tauschen, bevor der Button geklickt wird.

### 4. Webhook-Dienst auf `vscode`

```bash
cd ~/workspaces/webiste/golive/webhook
cp config.example.json config.json
# config.json ausfüllen: webhookSecret (openssl rand -hex 24), T_NEW, T_OLD,
#   strato.swapRouting ("1" wenn Schritt 3 geklappt hat, sonst "0")
ssh 511016978.swh.strato-hosting.eu@ssh.strato.de 'echo ok'   # SSH-Key muss ohne Passwort gehen (tut er bereits)

sudo cp golive-webhook.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now golive-webhook
curl -s localhost:18901/health
```

### 5. NPM + DNS

- DNS (deSEC): `golive.kapeplus.de` → WAN-IP (wie die anderen `*.kapeplus.de`).
- Nginx Proxy Manager: neuer Proxy Host `golive.kapeplus.de` → `192.168.178.135:18901`,
  Let's-Encrypt-Zertifikat, „Block Common Exploits" an. **Websockets nicht nötig.**
- Danach: `https://golive.kapeplus.de/health` muss von außen antworten.

---

## Generalprobe (Pflicht, vor dem Sommerfest)

1. **Dry-Run über den Button:** `https://golive.kapeplus.de/`, Sicherheitscode eingeben,
   „Testlauf" klicken → muss „alle Vorprüfungen bestanden" melden, **nichts** ändern.
2. **Echter Test auf einer Wegwerf-Subdomain** (empfohlen): eine dritte Domain/Subdomain
   kurz auf `domain-steingymnasium` mappen, Button „live schalten", prüfen, danach
   `POST /rollback` und Subdomain wieder entfernen.
3. Prüfen: neue Seite lädt unter der Zieldomain, Menüs/Bilder ok, M365-Login ok
   (Redirect-URI im Azure-Portal muss `https://steingymnasium.de/wp-login.php` enthalten –
   siehe [[Go-Live Day To-Do-Liste|Go-Live-Day-Todo]]).

---

## Am Sommerfest

1. Countdown läuft.
2. `swapRouting: "0"`? → jetzt die zwei Domains im Strato-Panel tauschen.
3. `https://golive.kapeplus.de/` öffnen, Sicherheitscode eingeben.
4. **„JETZT LIVE SCHALTEN"** klicken → Status abwarten (wenige Sekunden) → automatische Weiterleitung.

## Rollback

`https://golive.kapeplus.de/` gibt es dafür keinen Button (Absicht). Auf `vscode`:

```bash
curl -sS -X POST localhost:18901/rollback -H "X-Webhook-Secret: <secret>"
```

Setzt Symlinks zurück und schreibt die URLs auf beiden Seiten zurück.

## Sicherheits-Hinweise

- `config.json` enthält Secrets → per `.gitignore` ausgeschlossen, **nie committen**.
- Der Endpoint ist ohne gültigen `SGC_GOLIVE_TOKEN` (≥ 20 Zeichen) inaktiv (HTTP 503).
- **`sftp_config.json` im Repo enthält aktuell das Strato-Passwort im Klartext** –
  gehört da nicht rein (auch wenn das Repo „internal" ist). Bei Gelegenheit entfernen
  und Passwort rotieren. Der Go-Live-Automat nutzt es nicht (nur SSH-Key).
