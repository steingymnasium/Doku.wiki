# 🗳️ Technik-Doku: Plugin-Suite Schulgemeinschaftswahlen

Diese Seite ist die **technische** Referenz (Entwickler-Kontext) für die vier
Plugins, die das [[Konzept: Digitale Gremienwahlen für die Schulgemeinschaft|Konzept-Schulgemeinschaftswahlen]]
umsetzen. Stand: v1.0.0 aller vier Plugins, 2026-09-13 gebaut und auf `main`
gemergt. Die kurze Anleitung für den laufenden Betrieb (Sekretariat,
Wahlleitung, Ombudslehrkräfte) steht im schulinternen Wiki
(`/schulinterne-knowledgebase/`, Login als Lehrkraft erforderlich).

## Überblick

```
steingymnasium-elternschaft        (bestehend, strukturell unangetastet + 1 optionaler Hook)
steingymnasium-schulgemeinschaft   (zentrale Schnittstelle: Fächer/Gremien/Besetzungen)
steingymnasium-versammlungen-core  (geteilte Wahl-Engine, Utility-Plugin ohne eigenes Frontend)
steingymnasium-schuelerschaft      (konsumiert die Engine + Klassensprecher*innen-Erfassung)
steingymnasium-lehrerschaft        (konsumiert die Engine)
```

Jedes Plugin hat seine eigenen Datenbanktabellen und kann unabhängig von den
anderen deaktiviert werden – die Kopplung läuft ausschließlich über
WordPress-Hooks und `function_exists()`-Prüfungen, nie über direkte
Tabellen-JOINs zwischen Plugins.

## Zugriffsberechtigung (einheitliches Muster in allen vier Plugins)

Jedes der vier Plugins hat eine eigene Capability, die **zusätzlich zur
Administrator*in-Rolle** gezielt an einzelne Personen vergeben werden kann
(Combobox-Personensuche unter „Einstellungen“, Kandidat*innenliste jeweils
auf Redakteur*in/Administrator*in-Rolle vorgefiltert, da es sich um
Lehrkräfte/Verwaltungspersonal handelt):

| Plugin | Capability | Wer üblicherweise |
| --- | --- | --- |
| `steingymnasium-schulgemeinschaft` | `sgg_manage` | Sekretariat |
| `steingymnasium-elternschaft` | `ep_manage` | von der Schulleitung benannte Lehrkräfte |
| `steingymnasium-schuelerschaft` | `sgs_manage` | Ombudslehrkräfte **+ automatisch die amtierende Schulsprecher*in** |
| `steingymnasium-lehrerschaft` | `sgl_manage` | Wahlausschuss |

Vergabe/Entzug läuft über `<prefix>_grant_manage_caps()`/`<prefix>_revoke_manage_caps()`
(`WP_User::add_cap()`/`remove_cap()`) auf eine in `<prefix>_manage_ids`
gespeicherte User-ID-Liste, Administrator*innen bekommen die Capability
einmalig bei Aktivierung auf die Rolle registriert
(`<prefix>_register_manage_cap_on_administrator()`).

**Elternschaft-Sonderfall (Commit-Nachtrag 2026-09-14):** Vor diesem
Nachtrag lief die komplette Verwaltung über die pauschale Capability
`edit_posts` (= jede Person mit Redakteur*in-Rolle). Neue Tabelle/Option
`ep_manage_ids` + `includes/capabilities.php` bringen das Plugin auf
dasselbe Muster wie die anderen drei; `EP_DB_VERSION` 5→6 sorgt dafür, dass
Administrator*innen die Capability auch auf bereits aktiven Installationen
automatisch bekommen (kein Neu-Aktivieren nötig). **Wer das Plugin vorher
schon verwaltet hat, muss sich nach dem Update einmalig selbst unter
Elternschaft → Einstellungen → Zugriffsberechtigung eintragen** (Admins
ausgenommen) – die alte Blanko-Berechtigung lässt sich nicht automatisch in
eine Personenliste übersetzen.

**Schülerschaft-Sonderfall:** die amtierende Schulsprecher*in bekommt
`sgs_manage` nicht als statischen Grant, sondern **dynamisch per
`user_has_cap`-Filter** (`includes/capabilities.php`,
`sgs_is_active_schulsprecher()`): geprüft wird bei jedem Capability-Check
live, ob die Person aktuell ein aktives Mandat im als „Schulsprecher-Amt“
konfigurierten Amt hält. Vorteil gegenüber einem statischen `add_cap()`:
kein Nachsynchronisieren nötig, wenn ein neues Mandat beginnt oder das
bestehende ausläuft – die Berechtigung folgt dem Wahlergebnis automatisch,
auch rückwirkend korrekt nach Amtsende.

Alle vier `doc_url`-Einstellungen zeigen inzwischen auf die jeweilige
Anwender-Seite im **Website-Wiki** (`/schulinterne-knowledgebase/`) statt
auf das GitHub-Konzept – letzteres bleibt die technische/rechtliche
Hintergrund-Referenz, ist für den täglichen Betrieb aber die falsche
Zielgruppe.

## `steingymnasium-schulgemeinschaft`

Vom Sekretariat gepflegte zentrale Registry. Capability `sgg_manage`
(Vergabe wie die Betreuer*innen-Capability im Redaktions-Plugin, siehe
`includes/capabilities.php`).

**Tabellen** (`wp_sgg_*`):
- `sgg_faecher` — Fächer + `fachleitung_user_id` (Zuweisung, keine Wahl).
- `sgg_gremien` — Register aller Gremien. `typ` ∈
  `fachkonferenz|pflicht|autonom|vertretung|spitze` (Schema 3, 2026-09-15),
  `heimgruppe` (Schema 3, nullable) markiert bei `vertretung`/`spitze`-Typen,
  wessen Gremium/Amt es ist (siehe eigener Abschnitt unten), `gesetzlich`
  (Flag für die Kommunikation, siehe Konzept 2.5), `sitzverteilung`
  (JSON je Gruppe, z. B. `{"eltern":2,"schueler":2,"lehrer":0}`), `fach_id` bei
  automatisch erzeugten Fachkonferenzen.
- `sgg_mandate` — Besetzungen (manuell eintragbar **und** per Hook gemeldet).

**Automatik:** `sgg_create_fach()` legt beim Anlegen eines Fachs automatisch
ein Gremium `Fachkonferenz {Name}` mit 2 Schüler*innen- und 2 Elternsitzen an
(§ 82 SchulG). `sgg_update_fach()` hält den Gremium-Namen synchron, solange er
noch dem Standardmuster entspricht.

**Öffentliche API** (`includes/api.php`) – von den drei Gruppen-Plugins genutzt:

```php
sgg_get_gremien( $gruppe = null );  // Gremien mit offenen Sitzen für $gruppe
sgg_get_faecher();                  // Fächer inkl. Fachleitung (WP_User)

do_action( 'sgg_mandat_melden', [
    'gremium_id'  => 42,
    'gruppe'      => 'schueler',    // eltern|schueler|lehrer
    'person_name' => 'Max Mustermann',
    'term_start'  => '2026-09-01',
    'term_end'    => '2027-08-31',
    'source'      => 'election',    // oder 'manual'
] );
```

Ist das Plugin nicht aktiv, existieren diese Funktionen schlicht nicht –
jeder Aufrufer prüft `function_exists( 'sgg_get_gremien' )` zuerst.

**Import/Sync aus Elternschaft** (`admin/import.php`,
`sgg_import_from_elternschaft()`, Button auf der Gremien-Seite „Von
Elternschaft übernehmen/synchronisieren“, capability `sgg_manage`): liest
`ep_offices`/`ep_mandates` direkt (weiches Abhängigkeits-Muster über
`sgg_elternschaft_tables_exist()`, kein `require` auf Elternschaft-Code
nötig). Für jedes Elternschaft-Amt ohne `gremium_id` wird ein neues Gremium
angelegt **und der Rückverweis in `ep_offices.gremium_id` gespeichert** –
danach läuft die laufende Synchronisation neuer Mandate ohnehin automatisch
über den bestehenden `sgg_mandat_melden`-Hook (Elternschaft
`ep_maybe_report_mandat_zentral()`). Aktive Mandate bereits verknüpfter
Ämter, die noch nicht im zentralen Register stehen, werden einmalig
nachgetragen (Dedupe-Schlüssel: Gremium + Gruppe `eltern` + Name +
Amtszeit-Beginn). Gefahrlos mehrfach ausführbar.

**Bugfix 2026-09-14:** `sgg_sitzverteilung_decode()` erwartete ausschließlich
einen rohen DB-String und wurde intern trotzdem mit einem bereits fertigen
PHP-Array aufgerufen (`sgg_sitzverteilung_encode()` reicht sein
Array-Argument direkt an `decode()` durch) – `(string) $array` ergibt
`"Array"`, `json_decode()` scheitert daran lautlos, das Ergebnis war immer
`{"eltern":0,"schueler":0,"lehrer":0}` unabhängig von der Eingabe. Betraf
sowohl automatisch erzeugte Fachkonferenzen als auch manuell im Gremien-
Formular angelegte Gremien. Fix: `decode()` erkennt jetzt `is_array($raw)`
und überspringt `json_decode()` in dem Fall. **Vor dem Fix live bereits
angelegte Gremien haben eine falsche (Null-)Sitzverteilung und müssen einmal
manuell über „Bearbeiten“ neu eingetragen werden** – die ursprünglich
gemeinten Zahlen waren nicht aus der DB rekonstruierbar.

## Zentrale Vertretungsgremien (GK/GSV/GEV) + Spitzenämter je Gruppe (2026-09-15)

Bis dahin bildete das System nur den **einseitigen** Weg ab (z. B. „Elternvertretung
in der Gesamtkonferenz"). Tatsächlich entsenden sich Gesamtkonferenz (GK),
Gesamtschülervertretung (GSV) und Gesamtelternvertretung (GEV) laut SchulG
**gegenseitig** je zwei beratende Mitglieder:

| Gremium | heimgruppe | bekommt beratende Sitze von | Rechtsgrundlage |
| --- | --- | --- | --- |
| Gesamtkonferenz (GK) | `lehrer` (automatisch, keine Sitzzahl) | 2× Schüler (aus GSV) + 2× Eltern (aus GEV) | § 79 SchulG |
| Gesamtschülervertretung (GSV) | `schueler` | 2× Eltern (aus GEV) + 2× Lehrkräfte (aus GK gewählt) | § 85 SchulG |
| Gesamtelternvertretung (GEV) | `eltern` | 2× Schüler (aus GSV) + 2× Lehrkräfte (aus GK gewählt) | § 90 SchulG |

Diese drei Gremien haben `typ='vertretung'`. `sgg_enforce_sitzverteilung()`
(`includes/helpers.php`) erzwingt serverseitig, dass die **eigene**
`heimgruppe` dort nie einen Sitz bekommt (das ist ja ihr eigenes Gremium) –
unabhängig davon, was ein Formular übergibt. `sgg_upsert_gremium_from_gruppe()`
ignoriert zusätzlich einen Push aus genau der `heimgruppe` (No-Op statt
fälschlicher Sitzanlage).

**Spitzenämter je Gruppe** (`typ='spitze'`): Elternschaft (Vorsitz der GEV +
GEV-Vertretung, § 90 Abs. 2 Nr. 1) und seit Schema 3 auch Schülerschaft
(Vorsitz der GSV + Stellvertretende, § 85) haben eigene, rein
gruppen-interne Leitungsämter – hier gilt die umgekehrte Regel: nur die
`heimgruppe` darf dort Sitze halten, die anderen beiden werden auf 0
gezwungen. Lehrerschaft hat kein Pendant (keine gewählte „Lehrersprecher"-
Funktion in diesem System).

**Migration:** `sgg_maybe_upgrade()` Schema 3 legt die bis dahin fehlende
GEV sowie Vorsitz/Stellv. der GSV **namensbasiert und idempotent** neu an
und ergänzt GK/GSV um die jeweils fehlenden Sitze, ohne bereits vergebene
Mandate anzufassen (gleiche `gremium_id`, nur `typ`/`sitzverteilung`
ergänzt).

**Gremien-Register-Ansicht** (`admin/gremien.php`, `sgg_gremien_sektionen()`)
gruppiert seitdem in vier feste Abschnitte statt einer flachen Liste:
Zentrale Vertretungsgremien / Fachkonferenzen / Spitzenämter je Gruppe /
Sonstige Pflichtgremien & Beiräte.

**Nicht modelliert (bewusst offen):** § 85 erlaubt der GSV zusätzlich, bis
zu drei eigene Vertrauenslehrkräfte mit beratender Stimme zu wählen – das
ist eine eigene, dritte Kategorie (schülerseitig gewählt, nicht von der
Gesamtkonferenz entsandt) und aktuell nicht abgebildet.

### Automatische Gast-Einladung (`sgg_get_gastvertreter()`)

```php
sgg_get_gastvertreter( $ziel_gruppe );  // 'eltern'|'schueler'|'lehrer'
// → [ ['name'=>…, 'email'=>…, 'herkunft_gruppe'=>…, 'gremium_name'=>…], … ]
```

Liefert alle Personen mit aktivem Mandat in einem `typ='vertretung'`-Gremium
der `heimgruppe = $ziel_gruppe`, deren eigene Mandats-Gruppe **nicht**
`$ziel_gruppe` ist – also genau die gewählten Gesandten der jeweils anderen
beiden Gruppen. E-Mail-Auflösung: `person_email`, sonst
`get_userdata(person_user_id)->user_email` (deckt Schüler-/Lehrer-Mandate
ohne separat gepflegte E-Mail ab), sonst leerer String (wird von den
Aufrufern übersprungen, nie geraten).

- **Elternschaft** (`admin/assemblies.php`, Einladungsversand): volle
  Integration – diese Personen bekommen normale Magic-Link-Einladungen wie
  jeder andere Attendee, da Elternschaft ohnehin beliebige Gast-E-Mails
  unterstützt.
- **Schülerschaft** (`admin/versammlungen.php`, v1): nur Anzeige +
  optionale einfache `wp_mail()`-Ankündigung ohne Check-in-Link, bewusst
  **kein** Eingriff in das login-basierte `vc_attendees`-Schema von
  `versammlungen-core` (Rolle ist ohnehin nur beratend, § 85).
- **Lehrerschaft:** keine Integration – die Gesamtkonferenz wird nicht
  digital „versammelt", kein eingehender Gast-Bedarf dort.

## `steingymnasium-versammlungen-core`

Reines Utility-Plugin **ohne eigenes Frontend** – wird von Schüler- und
Lehrerschaft-Plugin eingebunden, Elternschaft bleibt strukturell unangetastet.
Ein Satz Tabellen (`wp_vc_*`) für beide Gruppen, unterschieden über die Spalte
`gruppe` (`schueler|lehrer`).

**Tabellen:** `vc_assemblies`, `vc_attendees`, `vc_offices`, `vc_elections`,
`vc_election_offices`, `vc_candidates`, `vc_votes`, `vc_ballots_cast`,
`vc_mandates`. Details: `includes/schema.php`.

### Wahlgeheimnis (Konzept 3.3)

Zentrale Design-Entscheidung, die dieses Plugin von Elternschafts bestehendem
`ep_votes`-Schema unterscheidet (das `attendee_id` direkt mit `candidate_id`
verknüpft):

- `vc_ballots_cast (election_office_id, attendee_id)` — UNIQUE-Constraint,
  vermerkt **dass** jemand abgestimmt hat (verhindert Doppelabstimmung).
- `vc_votes (election_office_id, candidate_id, vote_value)` — **ohne**
  `attendee_id`. Die eigentliche Stimme ist nicht mehr auf eine Person
  zurückführbar.

`vc_cast_ballot()` schreibt beides in einer Reihenfolge, die race-sicher ist:
zuerst der `vc_ballots_cast`-Insert (schlägt bei Doppelklick durch den
UNIQUE-Key fehl, bevor irgendeine Stimme geschrieben wird), danach erst die
`vc_votes`-Zeilen.

### Zwei Wahlmodi (`vc_offices.wahlmodus`)

- `mehrfachwahl` — mehr Kandidat*innen als Sitze, Wähler*in wählt bis zu
  `seats` Kandidat*innen (Checkboxen). Jede Auswahl erzeugt eine
  `vote_value = 'ja'`-Zeile.
- `zustimmung` — höchstens so viele Kandidat*innen wie Sitze, je Kandidat*in
  wird Ja/Nein/Enthaltung abgefragt (§ 5 SchulGWahlO). Verallgemeinert aus
  `ep_candidates.paper_yes/paper_no/paper_abstain`.

### Papierstimmen

`vc_record_paper_votes( $candidate_id, $counts )` addiert Papierstimmen zu
`vc_candidates.paper_yes/paper_no/paper_abstain` (Modus `zustimmung`) bzw.
`paper_votes` (Modus `mehrfachwahl`). `vc_election_results()` addiert digitale
und Papierstimmen zum Gesamtergebnis. `vc_record_paper_stats()` erfasst
zusätzlich verteilte Stimmzettel + ungültige Stimmen je `election_office`
(fürs Protokoll).

### Wahlleitung (§ 4 SchulGWahlO)

`vc_set_election_status( $election_id, 'voting' )` ruft intern
`vc_validate_wahlleitung()` auf und gibt bei Verstoß ein `WP_Error`-Objekt
zurück, statt den Statuswechsel durchzuführen. Geprüft wird: Wahlleitung
hinterlegt? Ist die Wahlleitung selbst Kandidat*in (Abgleich über
`wahlleitung_user_id`/`wahlleitung_email` gegen alle Kandidaturen der Wahl)?

### Protokoll (§ 6 Abs. 3 SchulGWahlO)

`vc_get_protocol_data()` / `vc_render_protocol_html()`
(`includes/protocol.php`) liefern alle 8 Pflichtangaben: Ort, Zeit,
Wahlleitung, Anzahl Wahlberechtigte (Parameter, da die Engine die
Gesamtzahl selbst nicht kennt – wird vom Gruppen-Plugin übergeben), Anzahl
anwesender Wahlberechtigter + Namen, je Amt: Sitze, verteilte Stimmzettel,
ungültige Stimmen, Enthaltungen, sowie die nach Stimmen sortierte
Kandidat*innen-Liste (= zugleich Stellvertretungs-Reihenfolge).

### Mandate & zentrale Meldung

`vc_create_mandate()` schreibt in `vc_mandates` und feuert automatisch
`sgg_mandat_melden`, sofern `office.gremium_id` gesetzt und
`steingymnasium-schulgemeinschaft` aktiv ist. `vc_finalize_election_office()`
ist der bewusst **nicht automatische** letzte Schritt nach einer Wahl: die
Wahlleitung/Administration sichtet `vc_election_results()` und bestätigt
explizit, welche Kandidat*innen ein Mandat erhalten (Gleichstände/
Amtsannahme-Bereitschaft sind situativ zu klären, § 4 Abs. 3 SchulGWahlO).

### QR-Code

`includes/qr.php` ist ein 1:1 aus `steingymnasium-elternschaft/includes/qr.php`
portierter, dependency-freier QR-Encoder (`ep_qr_*` → `vc_qr_*`
umbenannt) – kein GD/Imagick, kein externer Dienst.

## `steingymnasium-schuelerschaft` / `steingymnasium-lehrerschaft`

Strukturell fast identisch, konsumieren beide `versammlungen-core` über
`SGS_GRUPPE = 'schueler'` bzw. `SGL_GRUPPE = 'lehrer'`. Eigene Capability
(`sgs_manage`/`sgl_manage`) für die jeweilige Verwaltungsgruppe
(Ombudslehrkräfte bzw. Wahlausschuss). Admin-Seiten:
Versammlungen → Ämter/Wahlen → Papierstimmen/Protokoll → Einstellungen.
Frontend-Shortcode (`[sgs_frontend]`/`[sgl_frontend]`) für Check-in
(`?sgs_checkin=TOKEN&sgs_pin=PIN`), Stimmabgabe und Kandidatur
(`?sgs_nominate=TOKEN`) – Login-basiert (M365-SSO), das QR+PIN-Verfahren
bestätigt zusätzlich die physische Anwesenheit (Konzept 4).

### Nur in Schülerschaft: Klassensprecher*innen-Erfassung

Klassen-/Jahrgangssprecher*innen werden **klassenintern offline** gewählt
(Konzept 5.4) – die eigene Tabelle `sgs_klassensprecher` erfasst nur das
Ergebnis. Klassen-Zuordnung aus dem M365-SSO-synchronisierten
`position`-Usermeta, geparst von `sgs_parse_position_klasse()`
(`includes/klassen.php`):

- `Klasse {Stufe}{Buchstabe}` (z. B. „Klasse 7b“) → 5.–10. Jahrgang.
- `Klassenstufe {Stufe}` **exakt ohne Zusatz** (nur „11“ oder „12“) →
  Oberstufe (Kurssystem, kein Buchstabe).
- Alles andere (Willkommensklassen, Kooperationen wie „Klassenstufe 11
  (Kant)“, Gast-/Abgang-Status) wird **bewusst nicht erkannt** – positiver
  Filter statt Ausschlussliste, damit ein unbekanntes/künftiges Format nie
  fälschlich als reguläre Klasse durchgeht. Gegen echte Live-Daten am
  13.09.2026 verifiziert.

Zugriff auf die Erfassungsseite: `sgs_manage`-Capability – die amtierende
Schulsprecher*in hat diese seit dem `user_has_cap`-Nachtrag (siehe
„Zugriffsberechtigung“ oben) automatisch, ganz ohne Sonderfall auf dieser
Seite.

### Team-Kandidatur zum Schülerschaftsvorsitz (seit v1.5.0, 2026-09-18)

Der Schulsprecher*in-Vorsitz + bis zu 3 Stellvertretende (§ 85 SchulG, siehe
[[Konzept-Schulgemeinschaftswahlen]] 2.1) traten bisher als **4 unabhängige
Einzelkandidaturen/-wahlgänge** über dieselbe Engine an (ein Amt „Vorsitz",
1 Sitz + ein Amt „Stellvertretung", 3 Sitze – wie jedes andere Amt auch).
Neu: die 4 Personen können stattdessen als **ein gemeinsames Ticket**
kandidieren, mit einer frei gestaltbaren Kandidaturseite und **einer**
Stimme pro Wähler*in fürs ganze Team. Reine Zusatzschicht in
`steingymnasium-schuelerschaft` – die Engine selbst kennt weiterhin nur
einzelne `vc_candidates`.

**Kernidee:** ein Team **ist** technisch die `vc_candidates`-Zeile der
Vorsitz-Person am Vorsitz-Amt (`office_id` = Einstellung
„Schulsprecher-Amt"). `sgs_teams.candidate_id` verweist genau darauf – alle
bestehenden Engine-Mechanismen (Kandidatur-Validierung, `vc_cast_ballot()`,
Wahlgeheimnis-Trennung, `vc_election_results()`, `vc_finalize_election_office()`)
laufen dadurch **unverändert weiter**, ohne dass die Engine je von „Teams"
weiß.

**Neue Tabellen** (`wp_sgs_*`, `steingymnasium-schuelerschaft`):
- `sgs_teams` — `candidate_id` (FK auf `vc_candidates`), `team_name`,
  `page_html` (Kandidaturseiten-Text), `status` (`draft`/`submitted`).
- `sgs_team_members` — die 4 Personen (`role` ∈
  `vorsitz|stellv1|stellv2|stellv3`), je mit eigenem `edit_token`.
- `sgs_team_media` — Bilder/Videos der Kandidaturseite (`type` ∈
  `image|video_upload|video_embed`).
- `sgs_klassenlehrer` — Zuordnung Klassenlehrkraft → Klasse (Grundlage der
  stellvertretenden Stimmabgabe, siehe unten).

**Magic-Link statt Login** (`includes/teams.php`, `frontend/team-kandidatur.php`):
anders als die reguläre Schülerschaft-Kandidatur (Login-basiert, siehe oben)
läuft die Team-Kandidatur **komplett ohne WP-Account** – exakt das
Vertrauensmodell der Elternschaft (kryptographisches 64-Zeichen-Hex-Token,
`vc_generate_token()`). Jede der 4 Personen bekommt einen **eigenen**
`edit_token` zur selben gemeinsamen Seite (nicht ein geteilter Team-Link),
damit ein verlorener/kompromittierter Link nicht die anderen 3 betrifft.
Einstiegspunkte am bestehenden `[sgs_frontend]`-Shortcode, über die neuen
Filter `sgs_frontend_route` (login-frei) und `sgs_frontend_logged_in_route`
(login-pflichtig) in `frontend/shortcode.php`:

| Parameter | Login nötig? | Zweck |
| --- | --- | --- |
| `?sgs_team_apply=WAHL-TOKEN` | Nein | Team registrieren (4× Name/E-Mail) |
| `?sgs_team_edit=PERSÖNLICHER-TOKEN` | Nein | Seite bearbeiten, Medien, „Einreichen" |
| `?sgs_wahlkampf=WAHL-TOKEN` | **Ja** (M365) | Übersicht aller eingereichten Teams |
| `?sgs_wahlkampf=…&sgs_team_view=ID` | **Ja** (M365) | Einzelne Kandidaturseite |
| `?sgs_online=VERSAMMLUNGS-TOKEN` | **Ja** (M365) | Online-Stimmabgabe, kein QR/PIN |
| `?sgs_proxy=1` | **Ja** (M365) + Klassenlehrkraft/`sgs_manage` | Stellvertretende Stimmabgabe |

**Neuer Wahl-Status `campaign`** (Schema 1→2 in `versammlungen-core`,
`vc_elections.status`): eingefügt zwischen `nomination` und `voting` –
Kandidatur ist geschlossen, Kandidaturseiten sind einsehbar, es kann aber
noch nicht abgestimmt werden. Generischer Engine-Zustand, nicht
schuelerschaft-spezifisch (steht auch `steingymnasium-lehrerschaft` offen,
wird dort aber aktuell nicht genutzt).

**Text/Medien statt HTML-Kenntnisse:** `sgs_team_markdown_to_html()`/
`sgs_team_html_to_markdown()` (`frontend/team-kandidatur.php`) – bewusst
**kein** volles WYSIWYG (zusätzliche JS-Abhängigkeit + eigene
XSS-Angriffsfläche), sondern ein kleines eigenes Format
(leerzeilengetrennte Absätze, `**fett**`, `*kursiv*`, `- Liste`), serverseitig
nach `wp_kses_post()`-gefiltertem HTML konvertiert. Bild-/Video-Upload über
`sgs_team_handle_upload()` mit engem Limit (Default: 8 Bilder × 8 MB, 1 Video
× 60 MB via `wp_handle_upload()` + `wp_check_filetype_and_ext()`-Allowlist –
Filter `sgs_team_media_limits` zum Anpassen) **oder** eingebetteter Link
(YouTube/Vimeo/Nextcloud, max. 3) über `sgs_team_add_embed()` – auf dem
gemeinsam mit anderen Plugins genutzten Strato-Webspace bewusst kein
unbegrenzter Upload.

**Online-Stimmabgabe ohne QR/PIN:** `sgs_render_online_voting()` ruft
direkt `vc_checkin_user()` auf, sobald `is_user_logged_in()` wahr ist – kein
`vc_verify_checkin_credentials()`-Schritt wie beim bisherigen
Präsenz-Check-in. Rechtlich bewusst als eigener Modus behandelt (siehe
[[Konzept-Schulgemeinschaftswahlen]] 8, offene Frage zur „persönlichen"
Stimmabgabe nach § 2 Abs. 1 SchulGWahlO): der Wahl-Login **ist** hier der
Anwesenheitsnachweis, es gibt keine zusätzliche physische Komponente. Nutzt
ansonsten exakt dieselbe `vc_attendees`/`vc_ballots_cast`/`vc_votes`-Kette
wie das bestehende QR-Verfahren – Wahlgeheimnis-Trennung unverändert.

**Stellvertretende Stimmabgabe** (`includes/proxy-voting.php`,
`includes/klassenlehrer.php`): für Schüler*innen ohne eigenständigen
Online-Zugang (v. a. jüngere Klassen). Zwei berechtigte Rollen:
1. **Klassenlehrkraft**, vom Wahlvorstand pro Klasse zugewiesen (neue
   Admin-Seite „Klassenlehrkräfte", Tabelle `sgs_klassenlehrer`).
2. **Wahlvorstand** (= bestehende `sgs_manage`-Ombudslehrkräfte) – darf jede
   Klasse vertreten, unabhängig von einer Klassenlehrkraft-Zuweisung.

`sgs_proxy_cast_vote()` ruft **dieselbe** `vc_checkin_user()` +
`vc_cast_ballot()`-Kette wie die reguläre Online-Stimmabgabe auf – der
einzige Unterschied ist, wer den Klick auslöst. Die Wahlgeheimnis-Trennung
(`vc_votes` ohne Personenbezug, siehe „Wahlgeheimnis" oben) gilt dadurch
**identisch auch gegenüber der eintragenden Lehrkraft**: nach dem Speichern
zeigt die Oberfläche bewusst nur „Stimme gespeichert", nie eine
Zusammenfassung „Stimme X für Team Y" im selben Vorgang.

> ⚠️ **Rechtlich noch offen, vor echtem Einsatz zu klären:** § 2 Abs. 1
> SchulGWahlO verlangt, dass Wahlberechtigte ihr Wahlrecht **„nur persönlich"**
> ausüben. Die bisherige Argumentation der Engine für digitale Wahlen
> stützt sich auf den physischen QR/PIN-Check-in bei einer Versammlung
> („digitale Präsenzwahl", s. Konzept 4). Sowohl die neue Online-Stimmabgabe
> ohne Check-in als auch – stärker noch – die stellvertretende Stimmabgabe
> durch Klassenlehrkraft/Wahlvorstand sind **rechtlich nicht in gleicher
> Weise abgesichert** wie das bisherige Verfahren und sollten vor dem
> ersten echten Einsatz mit Schulleitung/Datenschutzbeauftragter geklärt
> werden (ergänzt die offenen Fragen in
> [[Konzept-Schulgemeinschaftswahlen]] 3.5/8). Technisch ist die
> stellvertretende Erfassung so gebaut, dass sie **im Beisein** der/des
> Schüler*in gedacht ist (Erfassung nach Rücksprache, nicht autonome
> Fremdentscheidung) – das ersetzt aber keine rechtliche Prüfung.

**Automatische Mandats-Vergabe:** gewinnt ein Team, legt
`sgs_on_election_office_finalized()` (Hook nach
`vc_finalize_election_office()` in `admin/wahlen.php`) automatisch auch die
3 Stellvertretungs-Mandate im dafür konfigurierten Amt an (Einstellung
„Stellvertretung-Amt") – ohne dass die Wahlleitung jede Person einzeln
nacherfassen muss.

**Bugfix, gefunden beim ersten echten End-zu-Ende-Test dieser Engine**
(`vc_cast_ballot()`, `includes/elections.php`): `$wpdb` liefert Spaltenwerte
als Strings, der Kandidat*innen-Abgleich verglich aber mit striktem
`in_array(..., true)` gegen `(int)`-Werte – **jede** digitale Stimmabgabe
wurde dadurch als „ungültige Kandidat*in" abgelehnt. Betraf alle drei
Gruppen (Schüler-/Lehrerschaft), nicht nur die Team-Kandidatur, war aber nie
zuvor produktiv durchlaufen (bis dahin fand keine einzige digitale Wahl über
diese Engine statt). Fix: `array_map('intval', …)` auf die
Kandidat*innen-ID-Liste.

## `steingymnasium-elternschaft`: die punktuellen Erweiterungen

Bewusst **keine** strukturellen Änderungen an Datenmodell/Wahllogik – zwei
gezielte, additive Ergänzungen:

1. **Hook-Erweiterung** (Commit `235d05f`): neue, nullable Spalte
   `ep_offices.gremium_id` (Schema 4→5) + `ep_maybe_report_mandat_zentral()`,
   aufgerufen an beiden bestehenden `ep_mandates`-Insert-Stellen (manuelle
   Eintragung, `ep_close_election()`). Ohne aktives
   `steingymnasium-schulgemeinschaft` ist weder das Formularfeld sichtbar
   noch feuert der Hook.
2. **Zugriffsberechtigung** (Schema 5→6, siehe „Zugriffsberechtigung“ oben):
   `ep_manage`-Capability ersetzt die vorherige pauschale `edit_posts`-Prüfung.

## Versetzte Amtszeiten bei mehrjährigen Ämtern (2026-09-15)

Mehrjährige Ämter (z. B. Elternvertretung in der Schulkonferenz, 4 Sitze,
2 Jahre Amtszeit) werden in der Praxis oft **versetzt** besetzt – nicht alle
Sitze laufen im selben Jahr aus, sondern z. B. 2 von 4 pro Jahr (reale
Vorbild-Daten: `Gremienbesetzung_EV-SV-LV.xlsx`, Zeile „SK 2jährig
UNGERADE"). Zwei zusammenhängende Bugs dazu gefunden und behoben:

1. **`ep_office_term_info()` (Elternschaft) lieferte nur ein Boolean**
   `expiring`, nicht die tatsächliche Zahl auslaufender Sitze – die
   automatische Vorbelegung (`ep_autofill_expiring`) und das manuelle
   „Amt zur Wahl hinzufügen"-Formular boten deshalb immer die **volle**
   Amtsgröße zur Wahl an, selbst wenn nur ein Teil der Mandate wirklich
   ausläuft. Fix: neue `expiring_count`-Berechnung (Mandate mit `term_end`
   innerhalb 6 Monaten + unbesetzte Sitze), Sitzfeld jetzt **je Amt einzeln**
   (`seats[office_id]`) statt eines globalen Werts für alle angehakten Ämter.
2. **Kritischer Bug in `ep_close_election()`:** beim Abschließen einer Wahl
   wurden **alle** aktiven Mandate des Amtes auf `expired` gesetzt,
   unabhängig von der Sitzzahl der Wahl. Bei einer Nachwahl für 2 von 4
   Schulkonferenz-Sitzen hätte das auch die 2 noch laufenden Mandate der
   nicht zur Wahl stehenden Sitze fälschlich beendet. Fix: es werden nur die
   `$eo->seats` am längsten laufenden aktiven Mandate beendet (früheste
   `term_end` zuerst), der Rest bleibt unangetastet.

**`vc_office_term_info()`** (neu, `versammlungen-core/includes/mandates.php`)
überträgt dieselbe Logik auf Schüler-/Lehrerschaft – dort gab es zuvor
**gar keine** Vorauswahl/Hinweis beim Hinzufügen eines Amtes zu einer Wahl.
Kein Auto-Expire-Bug dort (`vc_finalize_election_office()` beendet nie
automatisch bestehende Mandate – wer ein Amt niederlegt, wird bewusst
separat über `vc_vacate_mandate()` erledigt), aber als Sicherheitsnetz gegen
versehentliches Übererfüllen deckelt `vc_finalize_election_office()` jetzt
die Zahl neuer Mandate auf `$eo->seats` (`capped`-Flag im Rückgabewert, von
den Admin-Handlern in `admin/wahlen.php` als Fehlermeldung angezeigt).

## Vertrauenslehrkräfte der GSV (§ 85 SchulG, 2026-09-15)

Die GSV kann zusätzlich zu den 2 von der Gesamtkonferenz entsandten
Lehrervertreter*innen (siehe „Zentrale Vertretungsgremien" oben) **bis zu 3
eigene Vertrauenslehrkräfte** mit beratender Stimme wählen – eine dritte,
eigenständige Kategorie (von der Schülerschaft selbst gewählt, nicht von der
Gesamtkonferenz entsandt). Als neues Amt „Vertrauenslehrkräfte der GSV"
(Schülerschaft, 3 Sitze, 1 Jahr Amtszeit) angelegt – strukturell ein
gewöhnliches Amt, keine Sonderlogik nötig: die bestehende Kandidatur-/
Stimmabgabe-Infrastruktur prüft bei der Selbst-Kandidatur nur
`is_user_logged_in()`, keine Rollen-Einschränkung auf Schüler*innen – eine
Lehrkraft kann sich über denselben Kandidatur-Link genauso aufstellen lassen.
Bewusst **kein** eigenes zentrales Gremium in der Schulgemeinschaft (rein
GSV-interne Besetzung, kein Meldebedarf an andere Gruppen).

## Fachkonferenz-/Schulkonferenz-Sitze (gremienübergreifend)

Braucht **keinen weiteren Code** – reine Konfiguration:

1. Sekretariat legt im Schulgemeinschafts-Plugin ein Gremium an (oder nutzt
   ein automatisch erzeugtes Fachkonferenz-Gremium).
2. In jedem betroffenen Gruppen-Plugin (Eltern/Schüler/Lehrer) ein Amt
   anlegen und über das Feld „Zentrales Gremium“ mit diesem Gremium
   verknüpfen (`office.gremium_id`).
3. Jede Wahl/manuelle Eintragung dieses Amtes meldet sich automatisch ans
   zentrale Register.

## Frontend-Shortcodes

Drei eigenständige Shortcodes, je einer pro Personengruppe (kein
gemeinsamer Frontend-Code – Eltern sind account-los/Magic-Link-basiert, die
anderen beiden login-basiert über die geteilte Engine, siehe
`versammlungen-core`). Alle drei laufen auf einer eigenen, **bewusst aus
keinem Navigationsmenü verlinkten** Seite (nur über QR-Code/direkten Link
erreichbar) und werden über eine URL-Einstellung im jeweiligen Plugin
konfiguriert:

| Shortcode | Plugin | Seite (live) | Einstellung |
| --- | --- | --- | --- |
| `[ep_frontend]` | Elternschaft | `/elternschaft/` | Elternschaft → Einstellungen → Frontend-Seiten-URL |
| `[sgs_frontend]` | Schülerschaft | `/schuelerschaft/` | Schülerschaft → Einstellungen → Frontend-Seite |
| `[sgl_frontend]` | Lehrerschaft | `/lehrerschaft/` | Lehrerschaft → Einstellungen → Frontend-Seite |

**`[ep_frontend]`** (`frontend/shortcodes.php`): ein einziger Shortcode
bedient alle Magic-Link-Rollen anhand des mitgegebenen `?ep_token=`
(Eltern-Registrierung, Elternsprecher-Ansicht, Datenpflege/Abmeldung,
Versammlungs-Anwesenheit/Stimmabgabe, Saal-Check-in, Kandidatur) sowie den
öffentlichen Gremium-Überblick (separater Shortcode, siehe
Plugin-eigene Shortcode-Anleitung unten auf der Einstellungen-Seite).

**`[sgs_frontend]` / `[sgl_frontend]`** (`frontend/shortcode.php`,
strukturell identisch): unterscheiden per GET-Parameter statt Token-Typ,
da die Person bereits eingeloggt ist (M365-SSO):
- `?sgs_checkin=TOKEN&sgs_pin=PIN` — QR-Check-in (PIN nur beim ersten
  Scan nötig, danach reicht `?sgs_checkin=TOKEN`), zeigt im selben Aufruf
  offene Stimmabgaben laufender Wahlen der Versammlung.
- `?sgs_nominate=TOKEN` — Kandidatur-Formular für alle Ämter der Wahl, die
  gerade in der `nomination`-Phase steht.
- Kein Login → Hinweis + `wp_login_url()`-Link zurück auf dieselbe URL.

## Sicherheit

Nonce-Schutz auf allen Formularen/Aktionen (`check_admin_referer()`),
Capability-Prüfung vor jeder schreibenden Aktion, `hash_equals()` für
Check-in-Token/PIN-Vergleich, keine Klartext-Token in Redirect-URLs über das
für die Funktion nötige Maß hinaus, digitale Stimmabgabe nur nach Login +
Check-in (nie ohne beides), Wahlgeheimnis technisch erzwungen (s. o.), keine
IP-Adressen-Protokollierung im Wahlkontext.

## Verwandte Seiten

- [[Konzept: Digitale Gremienwahlen für die Schulgemeinschaft|Konzept-Schulgemeinschaftswahlen]] — Rechtsgrundlage, Datenschutz, Architektur-Entscheidungen.
- [[Verordnung über die Wahlen schulischer und überschulischer Gremien und Versammlungen nach dem Schulgesetz 2024|Verordnung-über-die-Wahlen-schulischer-und-überschulischer-Gremien-und-Versammlungen-nach-dem-Schulgesetz-2024]] — vollständiger SchulGWahlO-Verordnungstext.
- [[Plugin- & Theme-Updates|Plugin-Updates]] — wie neue Plugins in die Auto-Release-Pipeline aufgenommen werden.
