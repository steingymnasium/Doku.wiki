# 🔌 Steingymnasium URL Changer

Dieses Plugin wurde speziell entwickelt, um URL-Änderungen in der WordPress-Datenbank sicher und unkompliziert durchzuführen. Dies ist besonders nützlich, wenn eine Website von einer Testdomain (wie `freiherr-vom-stein-spandau.de`) auf die Live-Domain (wie `freiherr-vom-stein-gymnasium.de`) umgezogen wird.

## ⚠️ Warum ein spezielles Plugin?

Standardmäßige Suchen-und-Ersetzen-Methoden (z.B. direkt in SQL) beschädigen in der Regel **serialisierte PHP-Daten** in den Tabellen `wp_options` und `wp_postmeta`. Themes, Menüs, Widgets und Page Builder speichern ihre Einstellungen oft serialisiert (z.B. `a:2:{s:3:"url";s:38:"https://freiherr-vom-stein-spandau.de";...}`). Wenn sich die Länge der URL ändert, stimmt die Längenangabe im serialisierten String nicht mehr und WordPress ignoriert die Daten (was zum Verlust von Menüs oder Widgets führt).

Der **Steingymnasium URL Changer** löst dies, indem er:
1. PHP-serialisierte Strings in der Datenbank identifiziert.
2. Diese deserialisiert.
3. Die URLs im PHP-Array/Objekt ersetzt.
4. Das Array wieder korrekt serialisiert und in die Datenbank schreibt.

## 🚀 Nutzung am Go-Live Tag

Das Plugin kann direkt im WordPress-Backend unter **Einstellungen → URL Changer** aufgerufen werden.
* **Quelle:** `https://freiherr-vom-stein-spandau.de`
* **Ziel:** `https://steingymnasium.de`
* **Aktion:** Durchlauf starten. Das Plugin meldet die Anzahl der korrigierten Tabellenzeilen.

## 🔌 Headless Go-Live-Endpoint (ab v1.1.2)

Für den [[Go-Live-Automat]] gibt es eine token-geschützte REST-Route, die den
Domain-Wechsel ohne Backend-Login ausführt:

```
POST /wp-json/sgc/v1/golive
Header: X-SGC-Token: <SGC_GOLIVE_TOKEN>
Body:   from=<alte URL>&to=<neue URL>&tables=core&dry_run=0
```

* **Token:** `define( 'SGC_GOLIVE_TOKEN', '…' );` in `wp-config.php` (ohne den Wert ist der Endpoint inaktiv, HTTP 503).
* **`tables`:** `core` (nur WP-Standardtabellen – schnell, empfohlen) · `prefix` (alle Tabellen der Installation) · `all` (wirklich alle, inkl. Backup-Kopien).
* **`dry_run=1`:** nur zählen, nichts ändern.
* Führt aus: serialisierungssicheres Suchen-Ersetzen über die gewählten Tabellen,
  `siteurl`/`home` (nur wenn sie die alte URL enthalten), `flush_rewrite_rules()`,
  Cache-Flush (WP-Optimize, Object-Cache, Transients, OPcache).
* Antwort: JSON mit `rows_changed`, `replacements`, `per_table`, `duration_sec`.
