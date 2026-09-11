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

## Ziel-Tracking für andere Plugins

```php
if ( function_exists( 'sga_track_event' ) ) {
    sga_track_event( 'feedback_submitted', $post_id );
}
```

Bewusst noch nicht automatisch in andere Plugins verdrahtet.
