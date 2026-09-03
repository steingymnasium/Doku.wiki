# 🔌 Steingymnasium Vertretungsplan

Bindet den **Untis-Vertretungsplan** (`subst_001.htm`) in die Website ein –
serverseitig geladen, zwischengespeichert, mit **Aktualitäts-Prüfung** und
Rollenschutz für den Lehrer-Plan.

> 📄 Ausführliche Doku im Repo: [`Doku/steingymnasium-vertretungsplan-doku.md`](https://github.com/steingymnasium/webiste/blob/main/Doku/steingymnasium-vertretungsplan-doku.md)
> · Ursachenanalyse des Ausfalls im August 2026: [`Doku/Vertretungsplan-Rootcause-und-Loesung.md`](https://github.com/steingymnasium/webiste/blob/main/Doku/Vertretungsplan-Rootcause-und-Loesung.md)

| | |
| :--- | :--- |
| **Ort im Repo** | [`steingymnasium-vertretungsplan/`](https://github.com/steingymnasium/webiste/tree/main/steingymnasium-vertretungsplan) |
| **Aufruf** | Shortcode `[vertretungsplan]` oder Block **„Vertretungsplan“** |
| **Einstellungen** | *Einstellungen → Vertretungsplan* |
| **Build** | keiner – reines `wp.*`-Global-Script (wie der Theme-Block *Design-Box*) |

## 🩹 Das Problem, das es löst

Die bisherige Einbindung stand als jQuery-`load()`-Schnipsel **direkt im
Seiteninhalt** der Seiten *Vertretungsplan* (ID 17457) und *Vertretungsplan
Lehrende* (ID 17682) und zog den Plan im Browser aus einer fest verdrahteten
Datei-URL:

```
/wp-content/uploads/vertretungsplan/drives/b!3vJcqL…/root:/Schüler heute/subst_001.htm
```

Ende August 2026 wurde das automatische Upload-System auf einen **neuen, flachen
Zielpfad** umgestellt:

```
/wp-content/uploads/vertretungsplan/Schüler heute/subst_001.htm
```

Die Seiten zeigten weiter auf den **alten** Pfad. Dieser lieferte weiterhin
HTTP 200 – nur eben die eingefrorene Datei vom **8. Juli 2026**. Ergebnis: Wochen
mit sichtbar veraltetem Plan, ohne dass irgendetwas Alarm schlug.

## 🧠 Wie es jetzt funktioniert

* **Serverseitiger Abruf** der vier Exporte (Schüler/Lehrer × heute/morgen) über
  die WP-HTTP-API – kein CORS, kein Zeichensatz-Gefrickel im Browser.
* ISO-8859-1 → UTF-8, dann wird die Datei **in Daten zerlegt** (Tag, „Nachrichten
  zum Tag“, Tabellenzeilen mit `entfällt`/`geändert`-Status).
* **Darstellung im Seiten-Design:** Aus den Daten wird eine schlichte semantische
  `<table>` **ohne Untis-Klassen und ohne feste Farben** gebaut. Rahmen, Kopfzeile
  und Farben kommen vom **Theme der jeweiligen Seite** – alte Website (*metro*) und
  neue Website (*MetroStyle*) zeigen den Plan je im dortigen Design. Entfällt =
  durchgestrichen, geändert = halbfett. Einstellung *„Darstellung“*: *Im Design der
  Seite* (Standard) oder *Dezenter Eigen-Stil* (theme-neutral, Karten-Ansicht mobil).
* **Sortierung nach Klasse** (seit 1.2.0): die Zeilen werden je Tag nach
  Klasse/Jahrgangsstufe sortiert (`5a` … `10a`, `10b` … `12`), sekundär nach Stunde.
  Sonderklassen ohne führende Jahrgangszahl (`WK1`, `WK2`, …) ans Ende; ohne
  erkennbare Klassen-Spalte bleibt die Original-Reihenfolge.
* **Transient-Cache** (Standard 5 min) – ein Abruf pro Intervall, nicht pro
  Besucher.
* **Stand-Erkennung**: liest `Stand: TT.MM.JJJJ HH:MM` und das Plandatum. Ist der
  Plan älter als die Schwelle (Standard 18 h) **oder** liegt das Plandatum in der
  Vergangenheit → **deutliches Warnbanner** statt stillschweigend alter Daten.
* **Rollenschutz**: Lehrer-Plan nur mit Capability `edit_pages` (Rolle *Editor*,
  die der [[M365 SSO|Plugin-SSO]] den Lehrkräften vergibt). Schüler-Plan optional
  nur für Angemeldete.
* **Live-Aktualisierung** im Frontend über die REST-API, ohne Seiten-Neuladen.
* **Überwachung**: stündlicher WP-Cron prüft alle vier Feeds und meldet Störungen
  per Admin-Notiz (Dashboard/Plugins/Einstellungen) und optional per E-Mail.

## 📝 Verwendung

```
[vertretungsplan]                                   automatisch nach Rolle
[vertretungsplan target="schueler" days="heute,morgen"]
[vertretungsplan target="lehrer"  days="heute"]
```

Auf den beiden Vertretungsplan-Seiten den alten HTML-Block durch den Shortcode
bzw. den Block ersetzen.

## 🔌 REST-API

| Methode | Route | Zweck |
| :--- | :--- | :--- |
| `GET` | `/wp-json/sg-vplan/v1/plan?target=schueler&day=heute` | gerendertes Plan-HTML + `stale`, `stand`, `plan_date` |
| `POST` | `/wp-json/sg-vplan/v1/push?slot=schueler_heute` (oder `?path=<Ordner>`) | externes System sendet `subst_001.htm` direkt an die Seite. Header `X-SG-VPlan-Token`. `slot` ∈ {`schueler_heute`, `schueler_morgen`, `lehrer_heute`, `lehrer_morgen`}, Rumpf = reiner Dateiinhalt. Aktivieren in den Einstellungen **oder** – empfohlen vor dem Go-Live – `define( 'SG_VPLAN_PUSH_TOKEN', '…' )` in **beide** `wp-config.php` (ein gemeinsames Token, überlebt den Domain-Swap). Power-Automate-Rezept: siehe [Repo-Doku §6](https://github.com/steingymnasium/webiste/blob/main/Doku/steingymnasium-vertretungsplan-doku.md). |

**Empfohlener Zielzustand:** Das Untis-/OneDrive-Upload-System schickt die Datei
per authentifiziertem HTTP-`POST` direkt an die Website, statt sie per SFTP in ein
Verzeichnis zu legen, dessen Pfad separat gepflegt werden muss. Damit kann der
Pfad nicht mehr auseinanderlaufen.

## ⚙️ Einstellungen

*Einstellungen → Vertretungsplan*: Basis-URL, vier Pfade, Zeichensatz,
Cache-/Aktualisierungsintervall, „veraltet nach“-Schwelle, Zugriff (Login-Pflicht,
Lehrer-Capability), REST-Push (an/aus + Token), Störungs-E-Mail. Eine Statusbox
zeigt für jeden der vier Pläne Stand, Quelle (`http`/`push`) und Status.

## 🛠️ Entwicklung

Build-frei, gleiche Konventionen wie die übrigen `steingymnasium-*`-Plugins.
Update-Kanal `steingymnasium/website-updates` (siehe [[Plugin- & Theme-Updates|Plugin-Updates]]),
Release über `.github/workflows/auto-release.yml`. Tests: `node --test steingymnasium-vertretungsplan/tests/`.
