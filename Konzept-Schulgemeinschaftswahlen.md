# 🗳️ Konzept: Digitale Gremienwahlen für die gesamte Schulgemeinschaft

> **Status:** Konzept – ausgearbeitet und bereit zur Freigabe. **Noch nicht umgesetzt.**
> Baut auf dem Elternschafts-Organisator (technische Doku im [Website-Wiki](https://steingymnasium.de/schulinterne-knowledgebase/), Login als Lehrkraft erforderlich) und dessen bewährter Versammlungs-/Wahl-Logik auf.
> **Änderungshistorie:** 13.09.2026 Erstfassung · 13.09.2026 (2) erweitert um SchulGWahlO-Fristen, Datenschutz-Kapitel, geteilte Wahl-Engine, Offline-Stimmen, Klassensprecher*innen-Erfassung.

## 1. Ausgangslage

Das bestehende `steingymnasium-elternschaft`-Plugin digitalisiert die Wahlen der **Elternvertretung** (Magic-Links, QR-Codes, digitale Stimmabgabe bei der Gesamtelternversammlung). Das Berliner Schulgesetz schreibt Wahlen aber nicht nur für die Elternschaft vor, sondern in vergleichbarer Form auch für die **Schülerschaft** und die **Lehrkräfte/pädagogischen Mitarbeiter*innen** (Gesamtkonferenz) – und für gemeinsame Gremien wie die Schulkonferenz und die Fachkonferenzen, in denen alle drei Gruppen zusammenwirken.

**Ziel:** Alle drei Wahlbereiche digitalisieren und über eine zentrale, vom Sekretariat gepflegte Schnittstelle zusammenführen – ohne das bewährte, extern (magic-link-basiert) funktionierende Elternschaft-Plugin strukturell anzufassen.

## 2. Rechtliche Grundlage

Recherchiert gegen den Gesetzestext (SchulG) auf [schulgesetz-berlin.de](https://www.schulgesetz-berlin.de/) sowie den **vollständigen Verordnungstext der SchulGWahlO** (vom Nutzer bereitgestellt, GVBl. Nr. 38/2024, in Kraft seit 01.01.2025 – siehe [[Verordnung über die Wahlen schulischer und überschulischer Gremien und Versammlungen nach dem Schulgesetz 2024]]). Vor der Umsetzung unbedingt gegen die Amtliche Fassung ([gesetze.berlin.de](https://gesetze.berlin.de/)) gegenprüfen – Stand dieser Recherche: 13.09.2026.

### 2.1 Die drei Teil-Gremien

| Gremium | Paragraph | Zusammensetzung | Wahl/Bestimmung | Amtszeit |
| --- | --- | --- | --- | --- |
| **Gesamtelternvertretung** | § 90 SchulG | Elternsprecher*in jeder Klasse/Jahrgangsstufe (aus § 89-Elternversammlungen) | Elternversammlung je Klasse wählt Elternsprecher*in + Vertretung | 1 Schuljahr (§ 117 Abs. 1 SchulG), sofern Amt nicht anders geregelt |
| **Gesamtschülervertretung** | § 85 SchulG | Alle gewählten Klassen-/Jahrgangssprecher*innen + Schulsprecher*in + Stellvertretung | Klassen/Jahrgänge wählen ihre Sprecher*innen; Schülerschaft insgesamt wählt Schulsprecher*in (+ bis zu 3 Stellvertretungen) | 1 Schuljahr |
| **Gesamtkonferenz** | § 79 SchulG | Alle Lehrkräfte + pädagogischen Mitarbeiter*innen der Schule | Kraft Amtes (kein Wahlgremium, alle sind automatisch Mitglied) | laufend |

Jedes der drei Gremien **wählt aus seiner Mitte** Vertreter*innen in die gemeinsamen Gremien:

| Gemeinsames Gremium | Rechtsgrundlage | Sitze je Gruppe |
| --- | --- | --- |
| **Schulkonferenz** | § 77 SchulG | 1 Schulleitung + 4 Lehrkräfte + 4 Schüler*innen + 4 Eltern + 1 externe Person = **14 Mitglieder**. Wahl innerhalb von 2 Monaten nach Schuljahresbeginn, **Amtszeit 2 Jahre**. |
| **Fachkonferenz** (je Fach/Fachbereich, Pflicht laut § 80) | § 82 SchulG | **Stimmberechtigt:** Fachbereichs-/Fachleitung (Vorsitz, **zugewiesen, nicht gewählt** – siehe unten) + Lehrkräfte des Fachs. **Beratend:** je **2 Schüler*innen** + **2 Erziehungsberechtigte**. |
| **Erweiterte Schulleitung** | § 79 Abs. 2 SchulG | Bis zu 4 von der Gesamtkonferenz gewählte Mitglieder |

**Fachleitung wird zugewiesen, nicht gewählt:** § 80/§ 82 SchulG regeln die Bestellung der Fachbereichs-/Fachleitung nicht als Wahl – schulorganisatorische Funktionsstelle, die die Schulleitung/das Sekretariat besetzt. Passt exakt zum gewünschten Ablauf: **Fachgruppenleitungen werden vom Sekretariat zugewiesen**, nur die je 2 beratenden Schüler*innen- und Elternsitze je Fachkonferenz sind Wahlämter.

### 2.2 SchulGWahlO – die Fristen im Detail

Die Verordnung regelt das **Wahlverfahren einheitlich für alle drei Gruppen** – das ist die gemeinsame technische Grundlage aller vier Plugins. Wichtigste Fristen und Vorgaben:

| Regelung | Frist/Vorgabe | Fundstelle |
| --- | --- | --- |
| Wahltermin bekanntgeben | **spätestens 7 Tage vor der Wahl** | § 3 Abs. 2 SchulGWahlO |
| Schul-Wahlen generell durchführen | **sollen innerhalb von 6 Wochen** nach Unterrichtsbeginn im neuen Schuljahr (OSZ/berufl. Schulen: ab 1. September) | § 9 SchulGWahlO |
| Wahltermin spätestens festsetzen | wenn nicht selbst festgelegt: **Schulleitung setzt Termin, spätestens 6 Wochen** nach Schuljahresbeginn | § 3 Abs. 1 SchulGWahlO |
| Schulkonferenz-Mitglieder wählen | **innerhalb 2 Monate** nach Schuljahresbeginn | § 77 SchulG |
| Nachfolgerwahl-Funktion endet spätestens | **2 Monate** nach Unterrichtsbeginn im neuen Schuljahr | § 8 Abs. 3 SchulGWahlO |
| Wahlunterlagen (Stimmzettel) aufbewahren | bis Ablauf der **Einspruchsfrist** (Länge selbst noch zu klären, siehe 6.4) | § 7 SchulGWahlO |
| Wahl-Niederschriften (Protokolle) aufbewahren | **1 Jahr** (an Schulen) | § 7 SchulGWahlO |
| Quorum (gültige Wahl) | **≥ ⅓ der Wahlberechtigten** (nach Stimmberechtigungen, nicht Kopfzahl); bei Wiederholung nach erneuter Einladung reicht **⅕** | § 2 Abs. 2 SchulGWahlO – **gilt nicht für Elternversammlungen** (Abs. 3) |
| Abwahl Schulsprecher*in | Neukandidatur durch **⅕ der Schülerschaft**, gewählt mit **≥ 50 % aller Schüler*innenstimmen** | § 8 Abs. 2 SchulGWahlO |

### 2.3 Wahlleitung – explizit vorgeschrieben (§ 4 SchulGWahlO)

Eine der wichtigsten technischen Konsequenzen der Recherche: **jede Wahl braucht eine Wahlleitung**, und diese unterliegt strikten Regeln, die das System aktiv durchsetzen muss:

- Wahlleitung ist **weder Kandidat*in noch Mitglied** des wählenden Gremiums/der Versammlung (§ 4 Abs. 1) – eine neutrale, außenstehende Person.
- Wird von den Wahlberechtigten **in offener Abstimmung gewählt**, durchgeführt von der Person/Stelle, die den Wahltermin bekanntgegeben hat (§ 4 Abs. 2). Kommt dabei keine Wahlleitung zustande, übernimmt die Schulleitung oder eine beauftragte Lehrkraft. Bei Grundschul-Wahlen der Schüler*innen soll eine Lehrkraft unterstützen.
- Aufgaben (§ 4 Abs. 3): Wahlvorschläge entgegennehmen, passive Wahlberechtigung prüfen, Kandidatur-/Amtsannahme-Bereitschaft klären, Vorschläge bekanntmachen + Aussprache ermöglichen, geheim/offen abfragen, Stimmzettel verteilen/einsammeln/auszählen bzw. bei offener Wahl zählen.
- Darf **Helfer*innen** heranziehen (§ 4 Abs. 4) – dürfen selbst nicht im jeweiligen Wahlgang kandidieren.

**Konsequenz fürs Datenmodell:** Jede digitale Wahl braucht ein Feld „Wahlleitung" (Person, die die Wahl anlegt/verwaltet) **plus eine technische Prüfung**, dass diese Person nicht gleichzeitig als Kandidat*in in derselben Wahl geführt wird. Für die Schülerschaft passt hier eine **Ombudslehrkraft** (siehe 5.4) als typische Wahlleitung; für die Lehrerschaft eine schulfremde oder zumindest nicht-kandidierende Person.

### 2.4 Stimmzettel & Wahlprotokoll – exakte Pflichtangaben (§§ 5 f. SchulGWahlO)

Direkt relevant für Ballot-UI und Protokoll-Export in allen vier Plugins:

- **Stimmzettel:** einheitlich je Wahlgang; höchstens so viele Namen wie zu besetzende Sitze, oder „Enthaltung"; stehen **nicht mehr Kandidat*innen als Sitze** zur Wahl, muss der Stimmzettel je Kandidat*in „Ja/Nein/Enthaltung" abfragen (nicht Namen ankreuzen) – **das bildet exakt ab, wozu `ep_candidates.paper_yes/paper_no/paper_abstain` im Elternschaft-Plugin bereits da ist.**
- **Wahl-Niederschrift muss enthalten** (§ 6 Abs. 3, 8 Pflichtangaben): Ort/Zeit · Namen der **anwesenden** Wahlberechtigten · Anzahl Wahlberechtigte · Anzahl verteilter Stimmzettel · gültige Stimmen je Kandidat*in · Anzahl ungültiger Stimmen · Anzahl Enthaltungen · Reihenfolge der Stellvertretungen. **Zu prüfen:** ob der bestehende Protokoll-Export der Elternschaft (`ep_election_protocol_view`) alle 8 Punkte abdeckt – als Vorlage für die neuen Plugins 1:1 übernehmen, sonst dort nachbessern.

### 2.5 Was **nicht** gesetzlich vorgeschrieben ist

Ein schulübergreifender Beirat wie der vom Nutzer genannte **„Beirat für Nachhaltigkeit"** findet sich **nicht** als eigenes Gremium im SchulG – rechtliche Anknüpfungspunkte sind nur die generischen Ausschuss-Öffnungsklauseln (§ 79 Abs. 4, § 85, § 90 SchulG: jede Gruppe kann für sich Ausschüsse bilden). Ein **gemeinsamer, gruppenübergreifender** Beirat ist **schulautonome Selbstorganisation**, kein Pflichtgremium – die Sitzverteilung legt laut Nutzer-Entscheidung das Sekretariat manuell fest (siehe 5.5). Wichtig für die Kommunikation: kein falscher Anschein einer gesetzlichen Legitimation.

## 3. Datenschutz

### 3.1 Rechtsgrundlage der Datenverarbeitung

- **§ 64 SchulG** erlaubt Schulen die Verarbeitung personenbezogener Daten von Schüler*innen und Erziehungsberechtigten, soweit das zur Erfüllung der ihnen gesetzlich zugewiesenen Aufgaben erforderlich ist – Wahlen nach SchulG sind eine solche Aufgabe. Das entspricht DSGVO **Art. 6 Abs. 1 lit. c/e** (rechtliche Verpflichtung/öffentliche Aufgabe), nicht einer Einwilligung – Wahlteilnahme braucht also **kein** gesondertes Opt-in.
- **§ 12 Abs. 4 SchulGWahlO** stellt für die Wählerliste explizit klar: „Die Verarbeitung von Daten nach Absatz 1 ist zur Erfüllung der schulgesetzlichen Aufgaben im Sinne des § 64 Absatz 1 Satz 1 des Schulgesetzes zulässig." – eine direkte, spezialgesetzliche Rechtsgrundlage für genau diesen Anwendungsfall.
- **§ 64 SchulG** schränkt zusätzlich ein: Verarbeitung grundsätzlich nur auf schulisch kontrollierten Geräten/Systemen, nicht auf privaten Endgeräten der Datenverarbeiter – erfüllt, da die Website auf der schulisch verantworteten Infrastruktur läuft.
- **§ 19 SchuldatenV:** Kontaktdaten gewählter Vertreter*innen (Name, Telefon, E-Mail) dürfen an die jeweils relevanten Gremienmitglieder weitergegeben werden, Verarbeitung durch gewählte Vertreter*innen nur soweit für die Gremienarbeit erforderlich. **Harte Löschregel: Daten dürfen grundsätzlich nur für die Dauer der Amtszeit verarbeitet werden und sind bei Amtsende zu löschen.**

### 3.2 Besondere Kategorien (Art. 9 DSGVO)

Eine Wahlentscheidung könnte man als meinungsoffenbarend lesen – Art. 9 DSGVO erfasst aber ausdrücklich „politische Meinungen" im Sinne der Parteipolitik, nicht schulische Gremienwahlen. Nach herrschender Auslegung fällt eine Stimme für ein Schulgremium **nicht** unter Art. 9. Trotzdem sinnvoll, das Design so zu wählen, dass es unabhängig von dieser Einordnung sauber bleibt (siehe 3.3).

### 3.3 Wahlgeheimnis technisch umsetzen: Trennung von Wähleridentität und Stimme

Der etablierte Maßstab für elektronische geheime Wahlen ist die **technische Trennung von Wählerverzeichnis und Stimmabgabe** – nachvollziehbar sein darf nur, *dass* jemand gewählt hat, nicht *was*. **Das bestehende `ep_votes`-Schema der Elternschaft verknüpft `attendee_id` direkt mit `candidate_id`** – in der Datenbank ist die Verbindung also technisch (nicht nur organisatorisch/vertrauensbasiert) rekonstruierbar.

**Empfehlung für die neue, geteilte Wahl-Engine (5.2):** zweiphasiges Modell —
1. Beim Stimmabgeben wird zunächst nur geprüft/vermerkt, *dass* die anwesende Person ihre Stimme(n) für diesen Wahlgang bereits abgegeben hat (verhindert Doppelabstimmung).
2. Die eigentliche Stimme wird **ohne Rückverweis auf die Person** gespeichert (z. B. in derselben Transaktion, aber ohne `attendee_id`-Fremdschlüssel in der Stimmen-Tabelle selbst).

Für das bestehende Elternschaft-Plugin **keine rückwirkende Pflichtänderung** (läuft seit Monaten produktiv, nicht ohne Not anfassen) – aber als spätere Verbesserungsoption festgehalten.

### 3.4 Weitere Datenschutz-Prinzipien (DSGVO Art. 5/25/32)

- **Datenminimierung:** nur die für Wahl/Gremienarbeit nötigen Felder erheben (Name, ggf. Kontakt für die Amtszeit) – kein Grund, mehr zu speichern als das Elternschaft-Plugin heute schon vorführt.
- **Speicherbegrenzung:** Löschroutine für Kandidat*innen-/Mandats-Kontaktdaten nach Amtsende (§ 19 SchuldatenV, siehe 3.1), Wahl-Niederschriften 1 Jahr (§ 7 SchulGWahlO), Stimmzettel bis Einspruchsfrist-Ablauf.
- **Datenschutz durch Technikgestaltung (Art. 25):** Wahlgeheimnis-Trennung (3.3), keine IP-Adressen-Protokollierung im Wahlkontext über das für Missbrauchsschutz nötige Maß hinaus (Vorbild: sowohl Elternschaft als auch das Feedback-Plugin nutzen bereits gesalzene Hashes statt Klartext-IPs, Doku dazu im [Website-Wiki](https://steingymnasium.de/schulinterne-knowledgebase/)).
- **Sicherheit der Verarbeitung (Art. 32):** dieselben Standards wie bei den bestehenden Plugins – Nonce-Schutz, serverseitige Validierung, keine Klartext-Token in Log-Dateien.

### 3.5 Offene datenschutzrechtliche Fragen

- Genaue Länge der **Einspruchsfrist** für Wahlanfechtungen (SchulGWahlO nennt sie, definiert die Dauer aber nicht explizit an dieser Stelle) – vor Umsetzung der Löschroutine klären, ggf. bei der Schulaufsicht/im Verwaltungsverfahrensrecht nachschlagen.
- Rückversicherung der digitalen Umsetzung insgesamt mit der/dem schulischen Datenschutzbeauftragten vor Rollout (formale Prüfung, keine reine Rechtsfrage mehr).

## 4. Zielgruppen & Authentifizierung

| Gruppe | Hat WordPress-Account? | Bisheriger Zugang |
| --- | --- | --- |
| **Lehrkräfte** | Ja (Rolle `editor`, via M365-SSO) | Login, nutzen ihn bereits u. a. für den Vertretungsplan |
| **Schüler*innen** | Ja (Rolle `subscriber`, via M365-SSO) | Login, ebenfalls für den Vertretungsplan |
| **Eltern** | **Nein** – bewusst account-los | Magic-Link + QR-Code (Elternschaft-Plugin) |

Wichtig nach der Nutzer-Vorgabe: **alle drei Gruppen checken per QR-Code ein**, auch Schüler-/Lehrerschaft trotz vorhandenem Login. Login identifiziert die Person, das QR-Check-in bestätigt die **physische Anwesenheit** in der laufenden Versammlung – genau das trägt die „digitale Präsenzwahl, keine Briefwahl"-Argumentation (§ 2 Abs. 1 SchulGWahlO: „Wahlberechtigte können ihr aktives Wahlrecht nur persönlich ausüben").

## 5. Architektur: vier Plugins + eine geteilte Wahl-Engine

```
steingymnasium-elternschaft        (bestehend, strukturell unverändert)
steingymnasium-schuelerschaft      (neu, nutzt die geteilte Engine)
steingymnasium-lehrerschaft        (neu, nutzt die geteilte Engine)
steingymnasium-schulgemeinschaft   (neu, zentrale Schnittstelle)
```

### 5.1 `steingymnasium-schulgemeinschaft` – die zentrale Schnittstelle

Vom **Sekretariat** gepflegt (eigene Capability `sgg_manage`, kein `manage_options` nötig – gleiches Prinzip wie die `edit_theme_options`-Vergabe an Redaktions-Betreuer*innen).

- **Fächer-Verwaltung:** Anlegen/Pflegen der Fächer/Fachbereiche.
- **Fachgruppenleitungen:** Zuweisung einer Lehrkraft (aus per SSO vorhandenen Accounts) zu einem Fach – Zuweisung, keine Wahl.
- **Gremien-Register:** zentrale Liste aller Gremien (Pflichtgremien nach SchulG + freiwillige Beiräte), inkl. Kennzeichnung „gesetzlich" vs. „schulautonom" (2.5).
- **Besetzungs-Übersicht:** wer sitzt aktuell in welchem Gremium, mit Amtszeit – gespeist aus den drei Gruppen-Plugins.
- **Freiwillige, gruppenübergreifende Beiräte:** Sekretariat legt Gremium **und Sitzverteilung je Gruppe manuell** an (Nutzer-Entscheidung: kein automatischer Verteilungsschlüssel, sondern direkt vom Sekretariat vorgegeben, z. B. „2 Eltern, 2 Schüler*innen, 2 Lehrkräfte" beim Nachhaltigkeitsbeirat).
- **Manuelle Bestandspflege:** Ämter, Mandate und Legislaturperioden lassen sich **jederzeit direkt eintragen** (nicht nur über eine digitale Wahl) – für die Übergangsphase beim Rollout (bestehende Elternschaft-Ämter mit laufender Amtszeit übernehmen) ebenso wie für alle künftigen Sonderfälle. Genau das bewährte Muster des Elternschaft-Plugins (`ep_mandates` direkt beschreibbar), auf alle vier Plugins verallgemeinert.

### 5.2 Geteilte Wahl-Engine (neu, zentraler Baustein dieser Überarbeitung)

Der Nutzer hat präzisiert: Schüler-, Lehrer- und (perspektivisch) Elternschaft sollen **dieselbe Logik** für Versammlungsverwaltung/Einladungen, QR-Check-in, Kandidatensammlung und Stimmabgabe nutzen – nicht nur dieselben Gremien-Stammdaten. Gleichzeitig soll das bestehende Elternschaft-Plugin **strukturell unangetastet** bleiben.

**Auflösung:** Eine gemeinsame, eigenständige **Wahl-Engine-Bibliothek** (`steingymnasium-versammlungen-core`, technisch ein eigenständiges „Utility"-Plugin ohne eigenes Frontend) implementiert das komplette, aus der Elternschaft bekannte und jetzt SchulGWahlO-konform geschärfte Muster:

- Versammlung/Konferenz anlegen, Tagesordnung, Einladungsversand
- **QR-Code-Check-in + PIN** (für Eltern wie bisher magic-link-basiert; für Schüler-/Lehrerschaft zusätzlich an den bestehenden Login gekoppelt)
- **Online-Kandidatensammlung** über einen Kandidatur-Link/QR-Code (wie bisher bei Elternschaft)
- Digitale Stimmabgabe nach dem in 3.3 beschriebenen, Wahlgeheimnis-wahrenden Muster
- **Offline-/Papierstimmen-Nacherfassung** durch die Wahlleitung – verallgemeinert aus `ep_candidates.paper_yes/paper_no/paper_abstain`: nicht nur Ja/Nein/Enthaltung bei Einzelkandidaturen, sondern auch **eine oder mehrere Papier-Stimmen je Kandidat*in bei Mehrfachwahlen** nachtragbar (Erweiterung ggü. dem heutigen Elternschaft-Stand)
- **Wahlleitungs-Rolle je Wahl** mit der in 2.3 beschriebenen Prüfung (nicht Kandidat*in/Mitglied)
- Wahlprotokoll-Export nach dem in 2.4 genannten 8-Punkte-Schema
- Quorum-Prüfung (§ 2 Abs. 2 SchulGWahlO) inkl. Wiederholungs-Modus mit gesenktem Quorum

`steingymnasium-schuelerschaft` und `steingymnasium-lehrerschaft` **binden diese Engine ein** (Composer-Abhängigkeit oder als aktivierungspflichtiges Utility-Plugin). `steingymnasium-elternschaft` bleibt **wie es ist** – kein Zwang zur Migration. Eine spätere, risikoarme Migration der Elternschaft auf dieselbe Engine bleibt eine Option, ist aber nicht Teil dieses Rollouts.

### 5.3 Integrations-Prinzip: Gremien zentral, Ergebnis-Meldung per Hook

```php
// Schulgemeinschaft-Plugin stellt bereit (von allen 3 Gruppen-Plugins lesbar):
sgg_get_gremien( $gruppe = 'eltern' );      // Gremien mit offenen Sitzen für diese Gruppe
sgg_get_faecher();                          // Fächer inkl. zugewiesener Fachleitung

// Gruppen-Plugin meldet nach Wahlabschluss (digital oder manuell erfasst):
do_action( 'sgg_mandat_melden', [
    'gremium_id'  => 42,                    // Sitz in der Fachkonferenz Mathematik
    'gruppe'      => 'schueler',
    'person_name' => 'Max Mustermann',
    'term_start'  => '2026-09-01',
    'term_end'    => '2027-08-31',
] );
```

Elternschaft bekommt **einen** neuen, optionalen Hook-Aufruf am Ende einer abgeschlossenen Wahl – ist `steingymnasium-schulgemeinschaft` nicht aktiv, läuft Elternschaft exakt wie heute weiter.

### 5.4 `steingymnasium-schuelerschaft` (neu)

- Login-basiert + QR-Check-in (4).
- **Schulsprecher*in-Wahl** durch die gesamte Schülerschaft, über die geteilte Engine (5.2).
- **Klassen-/Jahrgangssprecher*innen werden nicht digital gewählt**, sondern klassenintern auf klassischem Weg bestimmt (Nutzer-Vorgabe). Das Plugin bildet dafür eine **Erfassungsseite**: berechtigt sind die amtierende Schulsprecher*in sowie eigens benannte **Ombudslehrkräfte** (neue, gezielt vergebene Capability, analog zum Betreuer*innen-Muster des Redaktions-Plugins, Doku im [Website-Wiki](https://steingymnasium.de/schulinterne-knowledgebase/)). Dort lässt sich je Klasse die gewählte Person aus einer **vorselektierten Liste der Schüler*innen dieser Klasse** eintragen – die Klassen-Zuordnung soll aus den M365-SSO-synchronisierten Nutzerdaten kommen (`position`-Meta, siehe die SSO-Doku im Website-Wiki). **Offene Frage (6.1):** ob dieses Feld tatsächlich die volle Klasse inkl. Buchstabe (z. B. „10a") liefert oder nur die Jahrgangsstufe – vor dem Bau an echten Syncdaten verifizieren.
- Meldet gewählte Vertreter*innen für Fachkonferenz-Beiratssitze und Schulkonferenz an `schulgemeinschaft`.

### 5.5 `steingymnasium-lehrerschaft` (neu)

- Login-basiert + QR-Check-in, Zielgruppe = alle Konten mit Redakteur*in-Rolle.
- Gesamtkonferenz-Wahlen: Vertretung für Schulkonferenz, erweiterte Schulleitung, Bezirksausschüsse.
- Meldet Ergebnisse an `schulgemeinschaft`.

## 6. Fachkonferenzen im Detail

1. Sekretariat legt im Schulgemeinschafts-Plugin ein Fach an (z. B. „Mathematik") und weist eine Lehrkraft als Fachleitung zu.
2. Automatisch entsteht ein Gremium „Fachkonferenz Mathematik" mit 2 reservierten Sitzen für die Schülerschaft und 2 für die Elternschaft (§ 82 SchulG).
3. Diese vier Sitze erscheinen als offene Wahlämter in den jeweiligen Gruppen-Pluginen – Schülerschaft über `steingymnasium-schuelerschaft`, Elternschaft über das bestehende `steingymnasium-elternschaft` (dort als zusätzliche „Ämter"-Kategorie, analog zu den bestehenden GEV-Ämtern).
4. Die gewählten Personen erscheinen zentral in der Fachkonferenz-Übersicht des Schulgemeinschafts-Plugins.

## 7. Rollen & Rechte

| Aufgabe | Capability |
| --- | --- |
| Fächer/Fachleitungen/Gremien pflegen | `sgg_manage` – **Sekretariat**, keine Admin-Rechte nötig |
| Klassensprecher*innen eintragen | `sgg_ombudslehrkraft` bzw. Schulsprecher*in-Account |
| Besetzungsübersicht einsehen | Alle mit `edit_posts` – rein lesend |
| Wahl anlegen/leiten | Beliebige berechtigte Person je Gruppe, mit Wahlleitungs-Prüfung (2.3) |
| Wahlergebnisse melden | Nur die jeweiligen Gruppen-Plugins selbst (interner Hook) |

## 8. Verbleibende offene Fragen

1. **M365-Sync-Granularität** (5.4): liefert `position` wirklich Klasse+Buchstabe oder nur Jahrgangsstufe? Vor Bau der Klassensprecher*innen-Erfassung mit echten Testdaten verifizieren.
2. **Einspruchsfrist-Länge** für die Aufbewahrung der Stimmzettel (3.5) – noch nicht gefunden, ggf. bei der Schulaufsicht erfragen.
3. Formale Rückversicherung der digitalen Präsenzwahl-Auslegung und der technischen Wahlgeheimnis-Trennung (3.3) mit Schulleitung/Datenschutzbeauftragter vor Rollout.
4. Wie die geteilte Wahl-Engine technisch eingebunden wird – eigenständiges Utility-Plugin (Composer-artige Abhängigkeit über PUC) vs. Code-Duplikation mit strikt synchron gehaltenen Versionen. Tendenz: eigenständiges Plugin, siehe 5.2.
5. **(Ergänzt 2026-09-18, Team-Kandidatur Schülerschaftsvorsitz)** § 2 Abs. 1 SchulGWahlO verlangt „persönliche" Ausübung des Wahlrechts. Die bisherige Argumentation stützt sich auf den physischen QR/PIN-Check-in bei einer Versammlung. Die neue **Online-Stimmabgabe ohne Check-in** (Login allein als Anwesenheitsnachweis) und insbesondere die **stellvertretende Stimmabgabe durch Klassenlehrkraft/Wahlvorstand** (für Schüler*innen ohne eigenständigen Online-Zugang) sind dadurch nicht in gleicher Weise rechtlich abgesichert wie das bisherige Verfahren – vor dem ersten echten Einsatz mit Schulleitung/Datenschutzbeauftragter klären. Technische Doku: [[Plugin-Suite-Schulgemeinschaftswahlen]], Abschnitt „Team-Kandidatur zum Schülerschaftsvorsitz".

## 9. Vorschlag für die Umsetzungsreihenfolge

1. `steingymnasium-schulgemeinschaft`: Fächer- und Gremien-Verwaltung fürs Sekretariat (ohne Wahlmechanik) – schafft die Datenbasis, inkl. manueller Mandats-Eintragung für die Übergangsphase.
2. `steingymnasium-versammlungen-core`: die geteilte Wahl-Engine (Versammlung, QR-Check-in, Kandidatur, Stimmabgabe inkl. Wahlgeheimnis-Trennung, Papierstimmen-Nacherfassung, Wahlleitungs-Prüfung, Protokoll-Export nach § 6 Abs. 3 SchulGWahlO).
3. Elternschaft-Plugin um den einen Melde-Hook (5.3) erweitern, bestehende Ämter/Mandate rückwirkend ins zentrale Register spiegeln.
4. `steingymnasium-schuelerschaft` auf Basis der Engine – inkl. Klassensprecher*innen-Erfassungsseite.
5. `steingymnasium-lehrerschaft` nach demselben Muster.
6. Fachkonferenz- und Schulkonferenz-Sitze als gremienübergreifendes Feature, sobald alle drei Gruppen-Plugins stehen.

---
> ✅ Freigegeben und umgesetzt (v1.0.0, 13.09.2026). Technische Referenz der vier gebauten Plugins:
> [[Technik-Doku: Plugin-Suite Schulgemeinschaftswahlen|Plugin-Suite-Schulgemeinschaftswahlen]].
