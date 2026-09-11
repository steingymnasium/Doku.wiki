# 🛡️ Automatischer Security-Scan (eigener Code)

Ergänzt Renovate (deckt nur Abhängigkeiten ab) um einen Scan des eigenen
PHP-Codes in `steingymnasium/webiste`.

Workflow: [`.github/workflows/security-scan.yml`](https://github.com/steingymnasium/webiste/blob/main/.github/workflows/security-scan.yml)
· Ruleset: [`tools/phpcs-security-ruleset.xml`](https://github.com/steingymnasium/webiste/blob/main/tools/phpcs-security-ruleset.xml)
· Baseline-Diff: [`tools/phpcs-baseline-diff.py`](https://github.com/steingymnasium/webiste/blob/main/tools/phpcs-baseline-diff.py)

## Ablauf

Läuft bei jedem Push auf `main` + wöchentlich (montags, wie Renovate).

1. **Grep-Check** auf gefährliche Funktionen (`eval`, `create_function`,
   `phpinfo`, `assert`) + liegengebliebene Debug-Dateinamen. Genau der Fund
   vom 2026-09-11: ein öffentlich erreichbares `myinfo.php`
   (`phpinfo()`-Probe) auf der Produktivseite.
2. **PHPCS** mit *nur* sicherheitsrelevanten WordPress-Coding-Standards-
   Sniffs (Escape-Output/XSS, Nonce/CSRF, Prepared-SQL, gefährliche
   PHP-Funktionen) – bewusst nicht das volle `WordPress-Extra`-Regelwerk,
   sonst geht bei diesem Codebase-Umfang jedes echte Signal im
   Style-Rauschen unter.
3. Gegen `tools/phpcs-baseline.json` abgeglichen (Bestand zum
   Einführungszeitpunkt, 1619 Funde – größtenteils False-Positives bei
   dynamisch gebauten SQL-`IN`-Klauseln, die WPCS statisch nicht auflösen
   kann). **Gemeldet wird nur, was danach neu dazukommt.**

## Was mit Funden passiert

- Mechanisch fixbare neue Funde (`phpcbf`) → automatischer Pull Request
  zur Freigabe.
- Alles andere (braucht echtes Urteilsvermögen – Nonce-/Capability-Logik,
  SQL-Kontext) → ein einziges, sich selbst aktualisierendes
  [Tracking-Issue „Security-Scan-Report"](https://github.com/steingymnasium/webiste/issues?q=Security-Scan-Report).

## Vorbereitendes Audit (2026-09-11) fand + fixte bereits

- Kontaktformular-Handler (`MetroStyle/functions/contact-form.php`): zwei
  in PHP 8 entfernte Funktionen (`get_magic_quotes_gpc()`,
  `create_function()`) hätten auf dem produktiven PHP 8.1 jede Einreichung
  mit Fatal Error abbrechen lassen, plus XSS-in-Mail über einen
  unescaped Feld-Namen.
- Theme-Options-Import (`MetroStyle/admin/admin-interface.php`): lief ohne
  Capability-Check für JEDEN eingeloggten Nutzer (auch Schüler-/
  Lehrer-Konten via M365-SSO), Import-Datei wurde direkt per
  `unserialize()` verarbeitet (Object-Injection) und durfte beliebige
  `wp_options`-Einträge überschreiben.
- Öffentlich erreichbares `myinfo.php` auf der (alten) Produktivseite
  entfernt.

## Erweiterungsoption (noch nicht gebaut)

Für Funde, die echtes Urteilsvermögen brauchen, könnte eine spätere Phase
zusätzlich eine Claude-Code-Session aus der CI heraus aufrufen, die einen
echten Fix-Vorschlag schreibt und als PR öffnet – bräuchte einen als
Repo-Secret hinterlegten API-Key und laufende Kosten pro Lauf, deshalb
bewusst (noch) nicht automatisch gebaut.
