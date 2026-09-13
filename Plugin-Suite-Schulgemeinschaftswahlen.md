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

## `steingymnasium-schulgemeinschaft`

Vom Sekretariat gepflegte zentrale Registry. Capability `sgg_manage`
(Vergabe wie die Betreuer*innen-Capability im Redaktions-Plugin, siehe
`includes/capabilities.php`).

**Tabellen** (`wp_sgg_*`):
- `sgg_faecher` — Fächer + `fachleitung_user_id` (Zuweisung, keine Wahl).
- `sgg_gremien` — Register aller Gremien. `typ` ∈ `fachkonferenz|pflicht|autonom`,
  `gesetzlich` (Flag für die Kommunikation, siehe Konzept 2.5), `sitzverteilung`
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

Zugriff auf die Erfassungsseite: `sgs_manage`-Capability **oder** die
amtierende Person im als „Schulsprecher-Amt“ konfigurierten Amt
(`sgs_user_can_manage_klassensprecher()`, Einstellungen-Seite).

## `steingymnasium-elternschaft`: die eine Hook-Erweiterung

Einziger struktureller Eingriff (Commit `235d05f`): neue, nullable Spalte
`ep_offices.gremium_id` (Schema 4→5) + `ep_maybe_report_mandat_zentral()`,
aufgerufen an beiden bestehenden `ep_mandates`-Insert-Stellen (manuelle
Eintragung, `ep_close_election()`). Ohne aktives
`steingymnasium-schulgemeinschaft` ist weder das Formularfeld sichtbar noch
feuert der Hook – das Plugin verhält sich exakt wie vor dieser Änderung.

## Fachkonferenz-/Schulkonferenz-Sitze (gremienübergreifend)

Braucht **keinen weiteren Code** – reine Konfiguration:

1. Sekretariat legt im Schulgemeinschafts-Plugin ein Gremium an (oder nutzt
   ein automatisch erzeugtes Fachkonferenz-Gremium).
2. In jedem betroffenen Gruppen-Plugin (Eltern/Schüler/Lehrer) ein Amt
   anlegen und über das Feld „Zentrales Gremium“ mit diesem Gremium
   verknüpfen (`office.gremium_id`).
3. Jede Wahl/manuelle Eintragung dieses Amtes meldet sich automatisch ans
   zentrale Register.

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
