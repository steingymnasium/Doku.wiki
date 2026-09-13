# 🗳️ Konzept: Digitale Gremienwahlen für die gesamte Schulgemeinschaft

> **Status:** Konzept / Diskussionsgrundlage, noch nicht umgesetzt.
> Baut auf dem Elternschafts-Organisator (technische Doku im [Website-Wiki](https://steingymnasium.de/schulinterne-knowledgebase/), Login als Lehrkraft erforderlich) und dessen bewährter Versammlungs-/Wahl-Logik auf.

## 1. Ausgangslage

Das bestehende `steingymnasium-elternschaft`-Plugin digitalisiert die Wahlen der **Elternvertretung** (Magic-Links, QR-Codes, digitale Stimmabgabe bei der Gesamtelternversammlung). Das Berliner Schulgesetz schreibt Wahlen aber nicht nur für die Elternschaft vor, sondern in vergleichbarer Form auch für die **Schülerschaft** und die **Lehrkräfte/pädagogischen Mitarbeiter*innen** (Gesamtkonferenz) – und für gemeinsame Gremien wie die Schulkonferenz und die Fachkonferenzen, in denen alle drei Gruppen zusammenwirken.

**Ziel:** Alle drei Wahlbereiche digitalisieren und über eine zentrale, vom Sekretariat gepflegte Schnittstelle zusammenführen – ohne das bewährte, extern (magic-link-basiert) funktionierende Elternschaft-Plugin anzufassen.

## 2. Rechtliche Grundlage (Schulgesetz für Berlin – SchulG)

Recherchiert gegen den Gesetzestext auf [schulgesetz-berlin.de](https://www.schulgesetz-berlin.de/) (inoffizielle, aber vollständige Fassung des SchulG). Vor der Umsetzung unbedingt gegen die Amtliche Fassung ([gesetze.berlin.de](https://gesetze.berlin.de/)) sowie die untergesetzlichen Regelungen (siehe 2.4) gegenprüfen – Stand dieser Recherche: 13.09.2026.

### 2.1 Die drei Teil-Gremien

| Gremium | Paragraph | Zusammensetzung | Wahl/Bestimmung | Amtszeit |
| --- | --- | --- | --- | --- |
| **Gesamtelternvertretung** | § 90 SchulG | Elternsprecher*in jeder Klasse/Jahrgangsstufe (aus § 89-Elternversammlungen) | Elternversammlung je Klasse wählt Elternsprecher*in + Vertretung | 1 Schuljahr (§ 117 Abs. 1), sofern Amt nicht anders geregelt |
| **Gesamtschülervertretung** | § 85 SchulG | Alle gewählten Klassen-/Jahrgangssprecher*innen + Schulsprecher*in + Stellvertretung | Klassen/Jahrgänge wählen ihre Sprecher*innen; Schülerschaft insgesamt wählt Schulsprecher*in (+ bis zu 3 Stellvertretungen) | 1 Schuljahr |
| **Gesamtkonferenz** | § 79 SchulG | Alle Lehrkräfte + pädagogischen Mitarbeiter*innen der Schule | Kraft Amtes (kein Wahlgremium, alle sind automatisch Mitglied) | laufend |

Jedes der drei Gremien **wählt aus seiner Mitte** Vertreter*innen in die gemeinsamen Gremien:

| Gemeinsames Gremium | Rechtsgrundlage | Sitze je Gruppe |
| --- | --- | --- |
| **Schulkonferenz** | § 77 SchulG | 1 Schulleitung + 4 Lehrkräfte (von der Gesamtkonferenz gewählt) + 4 Schüler*innen (von der GSV gewählt) + 4 Eltern (von der GEV gewählt) + 1 externe Person (von den Mitgliedern gewählt) = **14 Mitglieder**. Wahl innerhalb von 2 Monaten nach Schuljahresbeginn, **Amtszeit 2 Jahre**. |
| **Fachkonferenz** (je Fach/Fachbereich, Pflicht laut § 80) | § 82 SchulG | **Stimmberechtigt:** Fachbereichs-/Fachleitung (Vorsitz) + alle Lehrkräfte mit Lehrbefähigung/Unterricht im Fach + weiteres pädagogisches Personal des Fachs. **Beratend:** je **2 Schüler*innen** + **2 Erziehungsberechtigte**, von GSV bzw. GEV gewählt. |
| **Erweiterte Schulleitung** | § 79 Abs. 2 SchulG | Bis zu 4 von der Gesamtkonferenz gewählte Mitglieder |
| Beratende Vertretung in der Gesamtkonferenz | § 79 Abs. 2 SchulG | Je 2 Vertreter*innen der Schüler- und der Elternvertretung |

**Wichtiger Unterschied zur Fachkonferenz-Leitung:** Wer eine Fachkonferenz leitet (Fachbereichs-/Fachleitung), regelt § 80/§ 82 SchulG **nicht** über eine Wahl – das ist eine schulorganisatorische Funktionsstelle, die die Schulleitung besetzt (i. d. R. im Geschäftsverteilungsplan, teils mit Funktionszulage). Das passt genau zum gewünschten Ablauf: **Fachgruppenleitungen werden vom Sekretariat/der Schulleitung zugewiesen, nicht gewählt** – nur die beiden beratenden Schüler*innen- und Elternsitze je Fachkonferenz sind Wahlämter.

### 2.2 Allgemeine Wahlgrundsätze – § 117 SchulG

Gilt für **alle** schulischen Wahlen gleichermaßen, ist also die gemeinsame technische Grundlage aller vier Plugins:

- **Geheime Wahl** ist der Grundsatz; offen nur, wenn alle anwesenden Wahlberechtigten zustimmen.
- **„Briefwahl ist nicht zulässig"** (Abs. 1) – siehe Abschnitt 8 für die daraus folgende technische Konsequenz.
- Amtszeit beginnt mit Annahme der Wahl, endet mit Neuwahl (oder Abwahl/Niederlegung/Austritt).
- Für jedes Amt sind **Stellvertretungen** zu wählen (max. 2 je Sitz), in **getrennten Wahlgängen**.
- Gewählt ist, wer die meisten Stimmen erhält; bei Gleichstand **Stichwahl**, danach **Los**.
- Abwesende Kandidat*innen sind wählbar bei **schriftlicher oder elektronischer** Zustimmung – elektronische Kandidatur-Zustimmung ist also ausdrücklich vorgesehen (das bestehende Magic-Link-Verfahren der Elternschaft nutzt das bereits).
- Ausgewogene Repräsentation der Geschlechter ist anzustreben (Landesgleichstellungsgesetz).
- Details regelt die Senatsverwaltung per Rechtsverordnung (→ 2.4).

### 2.3 Was **nicht** gesetzlich vorgeschrieben ist

Ein schulübergreifender Beirat wie der vom Nutzer als Beispiel genannte **„Beirat für Nachhaltigkeit"**, der Mitglieder aus allen drei Gruppen gemeinsam wählt, findet sich **nicht** als eigenes Gremium im SchulG. Rechtliche Anknüpfungspunkte sind lediglich die generischen Ausschuss-Öffnungsklauseln:

- § 79 Abs. 4: „Die Gesamtkonferenz kann Ausschüsse bilden…"
- § 85: Die GSV kann Ausschüsse bilden
- § 90: Die GEV kann Ausschüsse bilden

Ein **gemeinsamer, gruppenübergreifender** Beirat ist also eine **schulautonome Selbstorganisation** in Analogie zur Schulkonferenz-Logik (proportionale Beteiligung aller drei Gruppen), kein Pflichtgremium. Das Konzept muss diesen Unterschied technisch abbilden: „Pflichtgremium nach SchulG" vs. „freiwilliges Gremium der Schule" – rechtlich unproblematisch, aber wichtig für die Kommunikation nach außen (kein falscher Anschein einer gesetzlichen Legitimation).

### 2.4 Noch zu prüfende Feinregelungen

- **SchulGWahlO** („Verordnung über die Wahlen schulischer und überschulischer Gremien", [PDF bei berlin.de](https://www.berlin.de/sen/bildung/schule/rechtsvorschriften/schulgwahlo.pdf)) – regelt Wahlvorschläge, Fristen, Wahlleitung und Nachwahl-Verfahren im Detail. Das abgerufene PDF ließ sich automatisiert nicht sauber auswerten (Kodierungsproblem) – **vor der Umsetzung von Hand nachlesen**, insbesondere zu Fristen und Wahlleitungs-Rollen.
- **Handreichung für Wahlen in schulischen und überschulischen Gremien** (SenBJF, PDF ebenfalls bei berlin.de) – Praxisleitfaden, könnte konkrete Hinweise zur Zulässigkeit digitaler Stimmabgabe enthalten.
- **§ 19 SchuldatenV** (Verordnung über die Verarbeitung personenbezogener Daten im Schulwesen) regelt eigens die Datenverarbeitung zu Eltern-/Schülervertretung – vor Umsetzung gegenprüfen, welche Daten das neue Schulgemeinschafts-Plugin verarbeiten darf.

## 3. Zielgruppen & Authentifizierung

Der entscheidende technische Unterschied zwischen den drei Gruppen, den der Nutzer richtig erkannt hat:

| Gruppe | Hat WordPress-Account? | Bisheriger Zugang |
| --- | --- | --- |
| **Lehrkräfte** | Ja (Rolle `editor`, via M365-SSO) | Login, nutzen ihn bereits u. a. für den Vertretungsplan |
| **Schüler*innen** | Ja (Rolle `subscriber`, via M365-SSO) | Login, ebenfalls für den Vertretungsplan |
| **Eltern** | **Nein** – bewusst account-los | Magic-Link + QR-Code (Elternschaft-Plugin) |

→ **Schüler- und Lehrerschaft-Plugin** können auf echtem WordPress-Login aufsetzen (`is_user_logged_in()`, Rollen-Check) – deutlich einfacher als das Magic-Link-Verfahren. **Elternschaft bleibt beim Magic-Link/QR-Ansatz**, da sich daran nichts ändert.

## 4. Architektur: vier Plugins

```
steingymnasium-elternschaft        (bestehend, unverändert)
steingymnasium-schuelerschaft      (neu)
steingymnasium-lehrerschaft        (neu)
steingymnasium-schulgemeinschaft   (neu, zentrale Schnittstelle)
```

### 4.1 `steingymnasium-schulgemeinschaft` – die zentrale Schnittstelle

Vom **Sekretariat** gepflegt (eigene Capability, kein `manage_options` nötig – siehe 9). Verantwortlich für alles, was **gruppenübergreifend** ist:

- **Fächer-Verwaltung:** Anlegen/Pflegen der Fächer/Fachbereiche der Schule.
- **Fachgruppenleitungen:** Zuweisung einer Lehrkraft (aus den per SSO vorhandenen Accounts) zu einem Fach – **Zuweisung, keine Wahl** (siehe 2.1).
- **Gremien-Register:** zentrale Liste aller Gremien (Pflichtgremien nach SchulG + freiwillige Beiräte), mit klarer Kennzeichnung, welche Gruppen wie viele Sitze stellen.
- **Besetzungs-Übersicht:** wer sitzt aktuell in welchem Gremium, mit Amtszeit – gespeist aus den drei Gruppen-Plugins (siehe 4.2).
- **Schulkonferenz** und **Fachkonferenzen** als Gremien mit den in 2.1 festgelegten Sitzzahlen je Gruppe.
- **Freiwillige, gruppenübergreifende Beiräte** (z. B. „Beirat für Nachhaltigkeit"): Sekretariat legt das Gremium mit einer Sitzverteilung an (z. B. 2 Eltern, 2 Schüler*innen, 2 Lehrkräfte), jede Gruppe füllt ihre Sitze über ihre eigene Wahl.

### 4.2 Integrations-Prinzip: Gremien zentral, Wahlmechanik lokal

Das bestehende Elternschaft-Plugin hat bereits eine **ausgereifte, getestete Wahl-Engine** (`ep_elections`, `ep_election_offices`, `ep_candidates`, `ep_votes`, `ep_mandates`). Diese komplett zu ersetzen wäre unnötig riskant. Stattdessen:

- Jedes Gruppen-Plugin (Elternschaft bestehend, Schüler-/Lehrerschaft neu) behält **seine eigene** Wahl-Logik, Datenbanktabellen und Benutzerführung – zugeschnitten auf die jeweilige Authentifizierung.
- `steingymnasium-schulgemeinschaft` ist die **einzige Quelle** für „welche Gremien/Sitze/Fächer gibt es". Gruppen-Plugins fragen das per Hook ab, statt es doppelt zu pflegen.
- Nach einer abgeschlossenen Wahl **meldet** das Gruppen-Plugin das Ergebnis (Person + Sitz + Amtszeit) an die zentrale Besetzungs-Übersicht – über einen einzigen, klar definierten Integrationspunkt, nicht über gemeinsame Datenbanktabellen.

```php
// Schulgemeinschaft-Plugin stellt bereit (von allen 3 Gruppen-Plugins lesbar):
sgg_get_gremien( $gruppe = 'eltern' );      // Gremien mit offenen Sitzen für diese Gruppe
sgg_get_faecher();                          // Fächer inkl. zugewiesener Fachleitung

// Gruppen-Plugin meldet nach Wahlabschluss zurück:
do_action( 'sgg_mandat_melden', [
    'gremium_id'  => 42,                    // Sitz in der Fachkonferenz Mathematik
    'gruppe'      => 'schueler',
    'person_name' => 'Max Mustermann',
    'term_start'  => '2026-09-01',
    'term_end'    => '2027-08-31',
] );
```

So bleibt Elternschaft **strukturell unverändert** – es kommt nur ein neuer, optionaler Hook-Aufruf am Ende einer abgeschlossenen Wahl hinzu, der (falls `steingymnasium-schulgemeinschaft` aktiv ist) das Ergebnis zentral meldet. Ist das Plugin nicht aktiv, läuft Elternschaft exakt wie heute weiter.

### 4.3 `steingymnasium-schuelerschaft` (neu)

- Login-basiert (bestehender WP-Account), keine Magic-Links nötig.
- Klassen-/Jahrgangssprecher*innen-Wahl je Klasse (§ 85).
- Schulsprecher*in-Wahl durch die gesamte Schülerschaft.
- Meldet gewählte Vertreter*innen für Fachkonferenz-Beiratssitze und Schulkonferenz an `schulgemeinschaft`.
- Wieder verwendbar: dieselbe Versammlungs-/Check-in-/Digitalwahl-Logik wie Elternschaft (siehe 8), nur eben mit Login statt Magic-Link als Identitätsnachweis.

### 4.4 `steingymnasium-lehrerschaft` (neu)

- Login-basiert, Zielgruppe = alle Konten mit Redakteur*in-Rolle (= Lehrkräfte/pädagogisches Personal – dieselbe Rollen-Logik, die auch das Redaktions-Plugin für seine Betreuer*innen nutzt, Doku dazu im [Website-Wiki](https://steingymnasium.de/schulinterne-knowledgebase/)).
- Gesamtkonferenz-Wahlen: Vertretung für Schulkonferenz, erweiterte Schulleitung, Bezirksausschüsse.
- Meldet Ergebnisse ebenso an `schulgemeinschaft`.

## 5. Fachkonferenzen im Detail (Kernstück des Nutzer-Wunsches)

1. Sekretariat legt im Schulgemeinschafts-Plugin ein Fach an (z. B. „Mathematik") und weist eine Lehrkraft als Fachleitung zu.
2. Damit entsteht automatisch ein Gremium „Fachkonferenz Mathematik" mit 2 reservierten Sitzen für die Schülerschaft und 2 für die Elternschaft (§ 82 SchulG).
3. Diese vier Sitze erscheinen in den jeweiligen Gruppen-Pluginen als offene Wahlämter – die Schülerschaft wählt ihre 2 Sitze über `steingymnasium-schuelerschaft`, die Elternschaft ihre 2 über das bestehende `steingymnasium-elternschaft` (dort als neue, zusätzliche „Ämter"-Kategorie, analog zu den bestehenden GEV-Ämtern).
4. Die gewählten Personen erscheinen zentral in der Fachkonferenz-Übersicht des Schulgemeinschafts-Plugins.

## 6. Wahlmechanik: digitale Stimmabgabe und das Briefwahl-Verbot

§ 117 Abs. 1 SchulG verbietet **Briefwahl**, nicht ausdrücklich jede Form elektronischer Stimmabgabe. Das bestehende Elternschaft-Plugin löst das bereits so, dass es rechtlich sauber bleibt, und dieses Muster sollte für Schüler- und Lehrerschaft **identisch übernommen** werden:

- Stimmabgabe ist **kein offenes Zeitfenster** (das wäre faktisch Briefwahl), sondern nur **während einer aktiv laufenden, einberufenen Versammlung/Konferenz** möglich.
- Teilnehmende müssen sich zunächst **einchecken** (Präsenznachweis – bei Eltern per Saal-QR-Code+PIN, bei Schüler-/Lehrerschaft könnte das analog über den Login + einen im Raum gezeigten Session-Code laufen).
- Erst nach dem Check-in erscheint der Wahlzettel, auf demselben Gerät, in derselben Sitzung.
- Das ist inhaltlich eine digitale Präsenzwahl, keine Briefwahl – dieselbe Argumentation, die für Elternschaft bereits gilt, überträgt sich unverändert auf Schüler- und Lehrerschaft.

**Zu klären vor dem Bau:** ob die Schulleitung/das Sekretariat diese Auslegung für alle drei Gremien mitträgt, und ob ggf. die Schulaufsicht einzubinden ist – siehe SchulGWahlO (2.4).

## 7. Rollen & Rechte im Schulgemeinschafts-Plugin

Analog zum bereits etablierten Muster des Redaktions-Plugins (Doku im [Website-Wiki](https://steingymnasium.de/schulinterne-knowledgebase/)):

| Aufgabe | Capability |
| --- | --- |
| Fächer anlegen/pflegen, Fachleitungen zuweisen, Gremien anlegen | Eigene, gezielt vergebene Capability (`sgg_manage`) – **Sekretariat**, ohne dass diese Accounts Administrator*in werden müssen (gleiches Prinzip wie die `edit_theme_options`-Vergabe für Redaktions-Betreuer*innen) |
| Besetzungsübersicht einsehen | Alle mit `edit_posts` (jede Lehrkraft, jede*r Redaktions-Schüler*in) – rein lesend |
| Wahlergebnisse melden | Nur die jeweiligen Gruppen-Plugins selbst (interner Hook, keine manuelle Nutzeroberfläche nötig) |

## 8. Offene Fragen

1. **SchulGWahlO im Detail lesen** (2.4) – insbesondere Fristen und ob eine Wahlleitungs-Rolle explizit vorgeschrieben ist.
2. Rechtliche Rückversicherung der „digitale Präsenzwahl ≠ Briefwahl"-Auslegung, ggf. mit Schulleitung/Schulaufsicht.
3. Wie werden **Klassen-/Jahrgangssprecher*innen-Wahlen** (Vorstufe zur GSV, on Klassenebene) technisch abgebildet – braucht vermutlich eine eigene, einfache Abstimmung innerhalb der Klasse, nicht nur auf Schulebene.
4. Übergangsphase: Wie werden bereits laufende Mandate (aktuelle Elternschaft-Ämter) beim Rollout mit übernommen, ohne bestehende Amtszeiten zu kappen?
5. Genaue Sitzverteilung für freiwillige, gruppenübergreifende Beiräte (z. B. Nachhaltigkeit) – Schulkonferenz-Beschluss nötig, da schulautonom (siehe 2.3)?

## 9. Vorschlag für die Umsetzungsreihenfolge

1. `steingymnasium-schulgemeinschaft`: Fächer- und Gremien-Verwaltung fürs Sekretariat (ohne Wahlmechanik) – schafft die Datenbasis.
2. Elternschaft-Plugin um den einen Melde-Hook (4.2) erweitern, bestehende Ämter/Mandate rückwirkend ins zentrale Register spiegeln.
3. `steingymnasium-schuelerschaft` (Login-basiert, dadurch technisch einfacher als Elternschaft) – guter erster Baustein, um die geteilte Versammlungs-/Check-in-Logik als wiederverwendbare Grundlage zu etablieren.
4. `steingymnasium-lehrerschaft` nach demselben Muster.
5. Fachkonferenz- und Schulkonferenz-Sitze als gremienübergreifendes Feature, sobald alle drei Gruppen-Plugins stehen.
