# 🔌 Stein-Gymnasium Elternschaft

Dieses WordPress-Plugin unterstützt den Gesamtelternvorstand bei der Organisation der Elternschaft. Es deckt drei große Bereiche ab:
1. **Klassenlisten** – Erfassung der Eltern je Klasse über Magic-Links und **QR-Codes**, inklusive Selbstauskunft „Ich bin Elternsprecher*in" und Selbstpflege der eigenen Daten.
2. **Gesamtelternversammlung** – Termine mit Tagesordnung, Einladung mit Kalendereintrag, digitale Anwesenheit, **Saal-Check-in per QR-Code** und Anwesenheitsliste.
3. **Wahlen** – Ämter mit Legislaturperioden, Kandidaturen per Link oder QR-Code, digitale Stimmabgabe, Wahlprotokoll und eine öffentliche Übersicht der gewählten Rollen.

> 👉 Schritt-für-Schritt-Anleitung für den Vorstand: [[Anleitung für die Gesamtelternsprecher|Anleitung-Gesamtelternsprecher]]

Das Plugin kann die Klassen und Elternsprecher-Konfiguration aus dem **Schoolfest-Plugin** übernehmen (Import-Funktion mit Fehlerprotokoll).

> **Neu in 1.2.0:** keine Stufe 13 mehr (5–12), Willkommensklassen WK1/WK2, Schuljahreswechsel führt Klasse 10 zum gemeinsamen Jahrgang 11 zusammen, Ein-Klick-Zu-/Absage per Link, Archiv-Tab, Datei-Anhänge in Mails, Papierstimmen-Erfassung, Multi-Amt-Kandidatur, Doku-Link-Banner. Details unten und in [`docs/`](https://github.com/steingymnasium/webiste/tree/main/steingymnasium-elternschaft/docs).
>
> **Neu in 1.3.0:** Magic-Links sind domain-unabhängig – der Host folgt immer der ausgelieferten Adresse (`home_url()`), aus „Frontend-Seiten-URL" zählt nur der Pfad; `?ep_token=…` auf einer beliebigen Seite wird auf die `[ep_frontend]`-Seite umgeleitet. So funktionieren die Links auch nach dem Domain-Wechsel weiter (siehe [[Go-Live-Automat#magic-links--domain-wechsel]]).
>
> **Neu in 1.4.0:** Das Frontend (`[ep_frontend]`, `[ep_gremium]`) unterstützt **Dark-/Light-Mode**. Karten, Formulare, Hinweise, Tabellen und Buttons übernehmen das Theme (MetroStyle-Umschalter `data-theme` bzw. `prefers-color-scheme`); QR-Codes bleiben zur Scanbarkeit auf hellem Grund.

## 🛠 Installation & Aktivierung

1. Lade den Plugin-Ordner `steingymnasium-elternschaft` in das Verzeichnis `wp-content/plugins/` hoch.
2. Aktiviere das Plugin im WordPress-Backend unter **Plugins**.
3. Beim erstmaligen Aktivieren werden automatisch alle benötigten Datenbanktabellen sowie Standard-E-Mail-Vorlagen angelegt.
4. Lege eine WordPress-Seite an (empfohlener Slug `/elternschaft/`) und füge dort den Shortcode `[ep_frontend]` ein. Über diese Seite laufen **alle** Magic-Links.
5. Trage unter **Elternschaft → Einstellungen** die genaue URL dieser Seite ein (Feld „Frontend-Seiten-URL“).

## 📋 Funktionsbereiche

### 1. Klassenlisten (Eltern erfassen)
* **Klassen:** Jahrgangsstufe 5–12 **oder** Willkommensklasse (Kürzel `WK1`/`WK2`). **Stufe 11 und 12** werden jahrgangsweise geführt – das Buchstabenfeld leer lassen, die Klasse heißt dann „11" bzw. „12" (gleiche Form wie das Ergebnis des Schuljahreswechsels). Willkommensklassen erscheinen ohne Jahrgangszahl und werden vom Schuljahreswechsel nicht angefasst.
* **Schoolfest-Import:** bricht bei fehlerhaften Zeilen nicht ab, sondern meldet jede übersprungene Zeile mit Klassenname + Grund (und schreibt Details ins Error-Log); bestehende Klassen bekommen fehlende Adressen ergänzt.
* **Quicklinks:** In der Klassen-Detailansicht sind die Elternsprecher*innen direkt verlinkt (Anker, `mailto:`/`tel:`); in der Übersicht führen die selbst gemeldeten Sprecher*innen zur Klassenliste.
* **Benachrichtigen:** Der Gesamtelternvorstand verschickt an die Elternsprecher ausgewählter Klassen eine E-Mail mit den Links.
* **Datei-Anhänge:** Die Mailformulare *Eltern anschreiben*, *Benachrichtigen* und *Einladungen* haben ein Upload-Feld (PDF/JPG/PNG/DOCX, ≤ 8 MB); die Dateien werden nach dem Versand gelöscht.
* Die Elternsprecher leiten den **Eltern-Registrierungslink** weiter oder zeigen den **QR-Code** ihrer Klasse (auch in ihrer eigenen Frontend-Ansicht enthalten).
* Eltern tragen sich über das Formular ein, geben dabei ihre **Funktion** an (Elternteil / Klassenelternsprecher*in / Stellvertretung) und erhalten einen persönlichen Bearbeitungs-Link – als Link und als QR-Code.
* **Selbst gemeldete Elternsprecher** werden automatisch zu Gesamtelternversammlungen eingeladen; der Vorstand bekommt jede Meldung per E-Mail und kann die Funktion im Backend korrigieren.
* **Selbstpflege:** Über den persönlichen Link ändern Eltern ihre Daten oder tragen sich aus. Verlorene Links lassen sie sich über den Klassen-QR-Code („Schon eingetragen?") erneut zusenden – mit neutraler Antwort, damit sich die Liste nicht abfragen lässt.
* Im **Dashboard** sieht der Vorstand je Klasse die Anmeldungszahlen, die selbst gemeldeten Elternsprecher und kann Listen auslesen.

### 1b. QR-Codes & Aushänge
Unter **Elternschaft → QR-Codes**:
* **Aushang je Klasse** (A4, großer Code, Kurzanleitung, Datenschutzhinweis),
* **Sammelblatt aller Klassen** zum Zerschneiden,
* **Saal-Aushang** für den Check-in zur Gesamtelternversammlung.

Die Codes werden vollständig serverseitig erzeugt (`includes/qr.php`, reines PHP, kein externer Dienst, kein GD/Imagick nötig) – die Magic-Links verlassen die Schulseite nicht. Sie zeigen auf die **bestehenden** Tokens, ein Schuljahreswechsel macht gedruckte Aushänge daher nicht ungültig.

### 2. Gesamtelternversammlung
* **Versammlung anlegen:** Titel, Ort, Beginn/Ende (Uhrzeit im **24-Stunden-Format**) und Tagesordnung. Checkbox **„Wahlen finden statt"** fügt über `{elections}` automatisch die Ämterliste + Kandidatur-Link in die Einladung ein.
* Status: *Geplant* -> *Findet statt* (am Versammlungstag) -> *Abgeschlossen*. Vergangene Versammlungen wandern automatisch in den **Archiv-Tab**.
* **Einladungen versenden:** Einladungen mit Tagesordnung, **persönlichem Magic-Link** und **Ein-Klick-Links zum Zu-/Absagen** (`{accept_link}`/`{decline_link}`, ohne Login, gleicher Link zum Umentscheiden) an alle Elternsprecher – dazu die in den Einstellungen hinterlegten **Zusatz-Gäste**. `.ics`-Kalendereintrag und optionale Datei-Anhänge inklusive.
* **Anwesenheit:** Elternsprecher bestätigen ihre Anwesenheit vorab oder digital am Tag der Versammlung. Die druckfertige Anwesenheitsliste ist **primär nach Klasse/Jahrgang, sekundär nach Nachname** sortiert.
* **Saal-Check-in per QR-Code:** Jede Versammlung hat einen öffentlichen Check-in-Code und eine sechsstellige **Saal-PIN**. Ablauf: Code scannen → PIN eingeben (wird im Saal genannt/eingeblendet) → mit der eingeladenen E-Mail-Adresse anmelden → anwesend gemeldet, Wahlzettel erscheint sofort auf demselben Bildschirm. Der Check-in funktioniert nur, solange die Versammlung auf *Findet statt* steht.
* **Vertretungen:** Mit der Option *Selbst-Check-in im Saal erlauben* können sich auch nicht eingeladene Vertretungen anmelden; sie sind in der Anwesenheitsliste als *(Selbst-Check-in)* gekennzeichnet. Der Knopf *Neue PIN* entwertet alte Aushänge.

### 3. Wahlen
* **Ämter & Mandate:** Ämter mit Sitzen und Legislaturdauer. Standard-Amtszeitende = **31.07. am Schuljahresende** nach der Legislaturdauer. Das Plugin markiert Ämter, die neu besetzt werden müssen; die Sortierung ist deterministisch (`sort_order`, dann Titel, dann ID). Ein Button **„Soll-Besetzung nach Berliner Schulgesetz"** öffnet ein Popup mit Richtwerten (Ämter, Amtszeit, Sitze) und Direktlinks auf die Paragraphen (§ 89, § 90 Abs. 2, § 77, § 110, § 117 SchulG) sowie den SenBJF-Leitfaden. **Zweijährige Amtszeit nur für die Schulkonferenz- und die BEA-Vertretung** (§ 77 Abs. 4 / § 90 Abs. 2 Nr. 3); alle anderen Ämter werden jährlich gewählt.
* **Wahlen organisieren:** Wahl anlegen – auslaufende Ämter werden **automatisch vorbelegt**. Zu besetzende Ämter per Mehrfachauswahl hinzufügen. Phasen: *Vorbereitung* -> *Kandidatur läuft* -> *Stimmenerfassung läuft* -> *Abgeschlossen*. Ein **Admin-Bar-Quicklink** führt zur aktiven Wahl.
* **Kandidaturen:** Kandidaten stellen sich über Link/**QR-Code** für **ein oder mehrere Ämter gleichzeitig** auf (Checkboxen).
* **Stimmabgabe:** Am Wahltag geben bestätigte anwesende Elternvertreter ihre Stimmen digital ab (1 Stimme pro Amt/Sitz). Die Wahlleitung kann zusätzlich **Papierstimmen** (Ja/Nein/Enthaltung) je Kandidat*in erfassen; Ja-Stimmen zählen zum Ergebnis.
* **Protokoll & Abschluss:** Druckfertiges Wahlprotokoll (mit Nein/Enthaltung, falls erfasst). Beim Abschließen werden Gewinner automatisch als aktive Mandate eingetragen.

## 🧪 Tests

Im CI laufen (`node --test`, siehe [[Plugin- & Theme-Updates|Plugin-Updates]]):
* `tests/qr.test.mjs` – prüft den QR-Encoder gegen feste Referenzmatrizen aus einer unabhängigen Implementierung (verifiziert über 500 Zufallsfälle in allen Versionen, Fehlerkorrektur-Stufen und Masken).
* `tests/frontend.test.mjs` + `tests/frontend-smoke.php` – rendert alle Magic-Link-Ansichten gegen eine WordPress-Attrappe und prüft die Abweisungsfälle des Check-ins (falsche PIN, gesperrter Walk-in, geschlossene Versammlung, fehlende Nonce).

## 🗃 Datenbank-Schema

Schema-Änderungen laufen über `ep_maybe_upgrade()` (Option `ep_db_version`), weil der Aktivierungs-Hook bei einem reinen Plugin-Update nicht feuert. Seit Version 1.1.0: `ep_parents.role`, `ep_assemblies.checkin_token/checkin_pin/allow_walkin`, `ep_attendees.is_walkin`. Seit **1.2.0** (`ep_db_version = 3`): `ep_assemblies.has_elections`, `ep_candidates.paper_yes/paper_no/paper_abstain`.

### 🔄 Schuljahreswechsel
Unter **Elternschaft → Schuljahreswechsel** (Abschlussjahrgang wählen, Standard 12):
* Mittelstufe 5–9 rückt eine Stufe auf, der Buchstabe bleibt.
* **Klasse 10 (10a–e) wird zum gemeinsamen Jahrgang 11 ohne Buchstaben zusammengeführt** – die Eltern wandern mit, die alten 10er-Klassen werden deaktiviert.
* Oberstufe rückt jahrgangsweise auf (11 → 12); die Abschlussklassen werden archiviert.
* **Willkommensklassen (WK1/WK2) bleiben unverändert.**
* Die Magic-Links aller verbleibenden Klassen behalten ihre Gültigkeit.

### 🛠 Entwickler-Doku
* [`docs/Sortierung-und-Amtszeiten.md`](https://github.com/steingymnasium/webiste/blob/main/steingymnasium-elternschaft/docs/Sortierung-und-Amtszeiten.md) – `ORDER BY`-Regeln & 31.07.-Amtszeitlogik.
* [`docs/Mail-In-Verteiler.md`](https://github.com/steingymnasium/webiste/blob/main/steingymnasium-elternschaft/docs/Mail-In-Verteiler.md) – Konzept dynamischer `klasse-x@`/`eltern-id@`-Verteiler (noch nicht umgesetzt).
