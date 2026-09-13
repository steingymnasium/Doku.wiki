# 🔄 Plugin- & Theme-Updates

Alle **eigenen** Plugins und das Theme aus
[steingymnasium/webiste](https://github.com/steingymnasium/webiste) melden neue
Versionen selbstständig an WordPress – genau wie Plugins aus dem offiziellen
Verzeichnis. Kein SFTP, kein manuelles ZIP mehr.

Diese Seite ist die **technische** Referenz für die Update-Pipeline selbst
(Entwickler-Kontext). Die kurze Anleitung „So spielst du ein Update ein" für
den laufenden Website-Betrieb steht jetzt im schulinternen Wiki
(`/schulinterne-knowledgebase/`, Login als Lehrkraft erforderlich).

## Für Entwickler

**Workflow:**

```
Code in steingymnasium/webiste ändern  →  Push auf main
        │
        ▼
CI "Test & Release changed components"
  1. Tests:  php -l  +  node --test  (Klartext)
  2. je geänderte Komponente:
       - Version bestimmen  (Auto-Patch-Bump; eine manuelle Erhöhung im
         "Version:"-Header wird respektiert → so macht man Minor/Major)
       - <slug>.zip bauen
       - GitHub-Release  <slug>-v<version>  im Repo website-updates  (Asset = ZIP)
       - metadata/<slug>.json dort aktualisieren
       - alte Releases der Komponente aufräumen (die letzten 2 bleiben)
       - Version-Bump-Commit zurück nach main  [skip ci]
        │
        ▼
WordPress fragt  raw.githubusercontent.com/…/metadata/<slug>.json  ab
        │
        ▼
"Aktualisierung verfügbar"
```

**Neues Plugin hinzufügen:**

1. Verzeichnis anlegen, Haupt-Datei mit `Plugin Name:` + `Version:` + `Update URI: https://github.com/steingymnasium/website-updates/`.
2. In `tools/components.txt` eine Zeile ergänzen (`<dir>  <code-datei>  <versions-datei>  plugin`).
3. `bash tools/vendor-puc.sh` – bettet den Update-Checker ein.
4. In der Haupt-Datei nach dem `ABSPATH`-Guard:
   ```php
   require_once __DIR__ . '/vendor/steingym-updates.php';
   steingym_enable_updates( __FILE__, '<verzeichnis-name>' );
   ```
5. Commit + Push → das erste Release entsteht automatisch. Ein **neues**
   Plugin/Theme muss danach einmalig manuell als ZIP von der Release-Seite
   in *Plugins → Installieren → Plugin hochladen* eingespielt werden – erst
   ab diesem ersten Mal läuft es über die automatische Update-Erkennung.

**Bibliothek (Plugin Update Checker):** eingebettet unter
`<komponente>/vendor/plugin-update-checker/`, Version in `tools/PUC_VERSION`.
Die CI `puc-refresh.yml` öffnet monatlich einen PR, wenn eine neue Version erscheint.

## Technik

| | |
| --- | --- |
| Bibliothek | [YahnisElsts/plugin-update-checker](https://github.com/YahnisElsts/plugin-update-checker) v5, „generic"-Modus (JSON-Metadaten) |
| Update-Kanal | öffentliches Repo `steingymnasium/website-updates` – `metadata/<slug>.json` + Releases mit ZIP-Asset |
| CI | `.github/workflows/auto-release.yml` (im `webiste`-Repo) |
| Nötiges Secret | `RELEASES_TOKEN` im `webiste`-Repo – ein Fine-grained PAT mit **Contents: Read and write** nur auf `website-updates` |
| Renovate | `renovate.json` – GitHub-Actions-Versionen + Sicherheits-Updates, kleinere automatisch gemergt |

Das `webiste`-Repo bleibt **internal**; nur `website-updates` ist öffentlich und
enthält ausschließlich Versionsnummern + fertige ZIPs.
