# 📅 Plugin: Steingymnasium Kalender

Importiert einen freigegebenen Outlook-365-Kalender per ICS, zeigt ihn in
Wochen-/Monatsansicht auf der Website und bietet ihn als eigenen,
abonnierbaren Kalender-Feed an.

Repo: [`Steingym-Calendar_Plugin/` im Website-Repo](https://github.com/steingymnasium/webiste/tree/main/Steingym-Calendar_Plugin)

## Einrichtung

**Einstellungen → Kalender Import:**

1. **ICS Kalender-URL (Outlook 365):** die Freigabe-URL des Quell-Kalenders.
2. **Diesen Ort ausblenden:** Termine, deren Feld „Ort" diesen Begriff
   enthält (Standard: `intern`), werden auf der Website nicht angezeigt.

Der importierte Kalender wird 1 Stunde zwischengespeichert
(`sgc_ics_cache`-Transient) – beim Speichern der Einstellungen wird der Cache
sofort geleert, neue Filter/URLs greifen also ohne Wartezeit.

## Shortcodes

| Shortcode | Zeigt |
| --- | --- |
| `[sg_kalender_woche]` | Wochenansicht mit Vor/Zurück-Navigation |
| `[sg_kalender_monat]` | Monatsansicht mit Vor/Zurück-Navigation |
| `[sg_kalender_abo]` | Echter „Kalender abonnieren"-Button (siehe unten). Optional: `text="..."` für eine eigene Beschriftung. |

Termine, deren Titel/Beschreibung „wichtig" oder „gesamt" enthalten, werden
optisch hervorgehoben (`is-gesat`-Klasse, andere Rahmenfarbe).

## Echtes Kalender-Abo (`sgc_feed=ics`)

Unter `https://steingymnasium.de/?sgc_feed=ics` liefert das Plugin die
(gefilterten) Termine als ICS-Feed aus – mit stabilen UIDs, damit ein
Kalender-Client beim erneuten Abruf nichts dupliziert.

**Wichtig für den Unterschied „Abo" vs. „Einmal-Import":** Ein
`https://`-Link, den man im Browser anklickt, wird vom Browser als
Datei-Download behandelt – das Ergebnis ist ein einmaliger Import, keine
laufende Synchronisierung. Trägt man dieselbe URL dagegen **direkt in eine
Kalender-App** ein (Google „Über URL hinzufügen", Apple Kalender „Neues
Kalenderabo", Outlook „Kalender aus dem Internet hinzufügen", Nextcloud
„Neues Abonnement"), holt sich die App den Feed periodisch selbst ab – das
ist ein echtes Abo.

Der Shortcode `[sg_kalender_abo]` löst dieses Problem für einen normalen
Button-Klick: Er verlinkt auf `webcal://` statt `https://`. Das übergibt den
Klick direkt an die Standard-Kalender-App zum Abonnieren (funktioniert nativ
bei Apple Kalender, Google Kalender, meist auch Nextcloud). Darunter zeigt
der Button einen „Link kopieren"-Fallback für den klassischen
Windows-Outlook-Desktop-Client, der `webcal://` nicht kennt – dort muss die
`https://`-URL manuell eingefügt werden.

Der Feed selbst schickt außerdem `X-WR-CALNAME` (Anzeige-Name in der
Kalender-App statt nackter URL) sowie `X-PUBLISHED-TTL`/`REFRESH-INTERVAL`
als Hinweis an Clients, die das respektieren, den Feed stündlich neu
abzurufen – passend zum eigenen 1h-Cache.

## Technik

| | |
| --- | --- |
| Quelle | Outlook-365-ICS-Export, in der Option `sgc_ics_url` hinterlegt |
| Cache | Transient `sgc_ics_cache`, 1 Stunde |
| Feed-Route | `template_redirect`-Hook auf `?sgc_feed=ics`, `Content-Disposition: inline` (nicht `attachment`) |
