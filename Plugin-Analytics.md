# 📊 Plugin: Steingymnasium Analytics

Schlanke, cookielose Website-Statistik – Ersatz für Burst/Koko
Analytics/WP Statistics ohne deren Bloatware/Premium-Paywall.

Repo: [`steingymnasium-analytics/`](https://github.com/steingymnasium/webiste/tree/main/steingymnasium-analytics)
· Technische Doku: [`docs/steingymnasium-analytics-doku.md`](https://github.com/steingymnasium/webiste/blob/main/steingymnasium-analytics/docs/steingymnasium-analytics-doku.md)

## Backend-Menü „Statistik"

- **Übersicht**: Echtzeit-Besucher (letzte 5 Min), Seitenaufrufe/Besucher-
  Verlauf als Diagramm, meistbesuchte Seiten, Herkunft (Referrer-Domain),
  Geräte-/Browser-Aufschlüsselung, Ziele, CSV-Export.
- **Einstellungen**: eigene (Redakteurs-)Aufrufe mitzählen ja/nein,
  Aufbewahrungsfrist in Tagen (Standard 365, danach automatische Löschung).

## Warum kein Cookie-Consent-Banner nötig ist

Kein Tracking-Cookie, keine persistente Besucher-ID. Intern wird nur ein
**täglich rotierender** Hash aus IP + User-Agent + Datum + Salt gebildet –
ein Besucher lässt sich damit nicht über mehrere Tage hinweg
zurückverfolgen. Dieselbe Grundlage, mit der auch Burst ohne
Einwilligungsbanner auskommt.

## Bewusst nicht enthalten

Länder-/GeoIP-Statistik (bräuchte eine große lokale Datenbank oder einen
externen Dienst je Seitenaufruf – siehe Doku im Repo) und
Verweildauer/Session-Tracking (bräuchte Cookie/Heartbeat, würde die
Cookielos-Eigenschaft aufweichen).

## Weitere Einstiegspunkte (2026-09-11)

- **Dashboard-Widget**: Echtzeit-Besucher, 7-Tage-Summe, 14-Tage-Verlauf,
  Top-5-Beiträge der Woche – direkt auf der WP-Startseite.
- **Spalte „Aufrufe"** in der Beitrags-/Seitenübersicht (Beiträge **und**
  Seiten): Gesamt + letzte 30 Tage.
- **Detailansicht im Editor**: eigene Box unterhalb des Inhalts mit
  Gesamt-/7-/30-Tage-Zahlen, 30-Tage-Diagramm und Top-Referrern dieses
  einen Beitrags.

## „Gerade da" → Detailansicht + Nutzerpfade (2026-09-11)

Klick auf „● N gerade da" öffnet eine Detailansicht: pro aktivem Besucher
aktuelle Seite, Herkunft (Referrer der ersten Seite der Sitzung), Gerät,
Browser/OS, aktiv seit (Sitzungsstart) und Anzahl aufgerufener Seiten.

Auf der Übersicht zusätzlich **Nutzerpfade**: häufigste Einstiegs-/
Ausstiegsseiten, häufigste Seitenübergänge (A → B), Ø Seiten pro Besuch.
Sitzungen werden aus den einzelnen Seitenaufrufen rekonstruiert (5 Min.
Lücke = Sitzungsende für „gerade da", 30 Min. für die Pfad-Auswertung,
branchenüblich).

## Dark-Mode-Kompatibilität (2026-09-11)

Nach Installation von „Dark Mode for WP Dashboard" (setzt `body.dark-mode`,
stylt nur WP-Kernelemente) bekamen KPI-Kacheln, SVG-Diagramm und
Referrer-/Top-Seiten-Listen eigene `body.dark-mode`-Overrides (dessen
`--dm-*`-CSS-Variablen wiederverwendet, optisch konsistent). Nebenbei
gefixt: Dashboard-Widget und Editor-Detailansicht hatten gar keine eigenen
Basis-Styles für Diagramm/Listen – rufen jetzt dieselbe gemeinsame
Style-Funktion mit auf.

## Sankey-Flussdiagramm ("Energyflow") der Seitenübergänge

Unter „Nutzerpfade" auf der Übersicht: server-seitig gebautes SVG-
Flussdiagramm, links die Ausgangsseiten, rechts die Zielseiten,
Bandbreite proportional zur Häufigkeit des Übergangs (Ribbons als
Bezier-Kurven) – wie ein Energyflow-/Sankey-Diagramm. Keine externe
Chart-Bibliothek, dieselbe Technik wie die anderen Diagramme im Plugin.

## Mehrstufiges Pfad-Diagramm (2026-09-11)

Das Sankey war zunächst zweispaltig und zeigte nur direkt aufeinander-
folgende Seitenpaare zusammengefasst – echte Mehrfachsprünge (Home →
Aktuelles → Schulfest als zusammenhängende Route) ließen sich daraus
nicht ablesen. Jetzt zusätzlich ein mehrspaltiges "Schritt 1/2/3…"-
Diagramm (wie Google Analytics' altes Behavior Flow): pro Spaltenpaar
die Übergänge an genau dieser Position der Sitzung, "Ende" als eigene
durchlaufende Spur für alle, die bis dahin schon ausgestiegen sind.
Nur Sitzungen mit ≥2 Seitenaufrufen. Zusammenführen (mehrere Quellen →
ein Ziel) und Auftrennen (eine Quelle → mehrere Ziele) funktionieren
dabei auch über mehrere Schritte hinweg.

Dabei nebenbei gefixt: ein Neuladen derselben Seite (z. B. bei den
Token-URLs von Elternschaft/Schulfest) zählte bisher als eigener
Schritt – blähte "Ø Seiten pro Besuch" auf und erzeugte bedeutungslose
A→A-Übergänge im Diagramm.

## Ziel-Tracking für andere Plugins

```php
if ( function_exists( 'sga_track_event' ) ) {
    sga_track_event( 'feedback_submitted', $post_id );
}
```

Bewusst noch nicht automatisch in andere Plugins verdrahtet.
