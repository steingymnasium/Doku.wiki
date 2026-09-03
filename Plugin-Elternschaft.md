# 🔌 Stein-Gymnasium Elternschaft

Dieses WordPress-Plugin unterstützt den Gesamtelternvorstand bei der Organisation der Elternschaft. Es deckt drei große Bereiche ab:
1. **Klassenlisten** – Erfassung der Eltern je Klasse über Magic-Links und **QR-Codes**, inklusive Selbstauskunft „Ich bin Elternsprecher*in" und Selbstpflege der eigenen Daten.
2. **Gesamtelternversammlung** – Termine mit Tagesordnung, Einladung mit Kalendereintrag, digitale Anwesenheit, **Saal-Check-in per QR-Code** und Anwesenheitsliste.
3. **Wahlen** – Ämter mit Legislaturperioden, Kandidaturen per Link oder QR-Code, digitale Stimmabgabe, Wahlprotokoll und eine öffentliche Übersicht der gewählten Rollen.

> 👉 Schritt-für-Schritt-Anleitung für den Vorstand: [[Anleitung für die Gesamtelternsprecher|Anleitung-Gesamtelternsprecher]]

Das Plugin kann die Klassen und Elternsprecher-Konfiguration aus dem **Schoolfest-Plugin** übernehmen (Import-Funktion).

## 🛠 Installation & Aktivierung

1. Lade den Plugin-Ordner `steingymnasium-elternschaft` in das Verzeichnis `wp-content/plugins/` hoch.
2. Aktiviere das Plugin im WordPress-Backend unter **Plugins**.
3. Beim erstmaligen Aktivieren werden automatisch alle benötigten Datenbanktabellen sowie Standard-E-Mail-Vorlagen angelegt.
4. Lege eine WordPress-Seite an (empfohlener Slug `/elternschaft/`) und füge dort den Shortcode `[ep_frontend]` ein. Über diese Seite laufen **alle** Magic-Links.
5. Trage unter **Elternschaft → Einstellungen** die genaue URL dieser Seite ein (Feld „Frontend-Seiten-URL“).

## 📋 Funktionsbereiche

### 1. Klassenlisten (Eltern erfassen)
* **Benachrichtigen:** Der Gesamtelternvorstand verschickt an die Elternsprecher ausgewählter Klassen eine E-Mail mit den Links.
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
* **Versammlung anlegen:** Erfasse Titel, Ort, Beginn/Ende und die Tagesordnung (Agenda).
* Status: *Geplant* -> *Findet statt* (am Versammlungstag) -> *Abgeschlossen*.
* **Einladungen versenden:** Verschickt die Einladungen mit Tagesordnung und **persönlichem Magic-Link** an alle Elternsprecher. Ein `.ics` Kalendereintrag ist als Anhang dabei.
* **Anwesenheit:** Elternsprecher bestätigen ihre Anwesenheit vorab oder digital am Tag der Versammlung. Eine Druckansicht für Unterschriften vor Ort ist integriert.
* **Saal-Check-in per QR-Code:** Jede Versammlung hat einen öffentlichen Check-in-Code und eine sechsstellige **Saal-PIN**. Ablauf: Code scannen → PIN eingeben (wird im Saal genannt/eingeblendet) → mit der eingeladenen E-Mail-Adresse anmelden → anwesend gemeldet, Wahlzettel erscheint sofort auf demselben Bildschirm. Der Check-in funktioniert nur, solange die Versammlung auf *Findet statt* steht.
* **Vertretungen:** Mit der Option *Selbst-Check-in im Saal erlauben* können sich auch nicht eingeladene Vertretungen anmelden; sie sind in der Anwesenheitsliste als *(Selbst-Check-in)* gekennzeichnet. Der Knopf *Neue PIN* entwertet alte Aushänge.

### 3. Wahlen
* **Ämter & Mandate:** Erfasse Ämter (z.B. "Gesamtelternsprecher*in") mit Sitzen und Legislaturdauer. Das Plugin markiert automatisch Ämter, die neu besetzt werden müssen.
* **Wahlen organisieren:** Wahl anlegen, zu besetzende Ämter wählen, Wahlphase steuern (*Einrichtung* -> *Kandidatur läuft* -> *Abstimmung läuft* -> *Abgeschlossen*).
* **Kandidaturen:** Kandidaten können sich über einen speziellen Link oder den zugehörigen **QR-Code** (z.B. auf der Leinwand) selbst aufstellen und vorstellen.
* **Stimmabgabe:** Am Wahltag geben bestätigte anwesende Elternvertreter ihre Stimmen digital ab (1 Stimme pro Amt/Sitz).
* **Protokoll & Abschluss:** Ein druckfertiges Wahlprotokoll wird erzeugt. Beim Abschließen der Wahl werden Gewinner automatisch als aktive Mandate eingetragen.

## 🧪 Tests

Im CI laufen (`node --test`, siehe [[Plugin- & Theme-Updates|Plugin-Updates]]):
* `tests/qr.test.mjs` – prüft den QR-Encoder gegen feste Referenzmatrizen aus einer unabhängigen Implementierung (verifiziert über 500 Zufallsfälle in allen Versionen, Fehlerkorrektur-Stufen und Masken).
* `tests/frontend.test.mjs` + `tests/frontend-smoke.php` – rendert alle Magic-Link-Ansichten gegen eine WordPress-Attrappe und prüft die Abweisungsfälle des Check-ins (falsche PIN, gesperrter Walk-in, geschlossene Versammlung, fehlende Nonce).

## 🗃 Datenbank-Schema

Schema-Änderungen laufen über `ep_maybe_upgrade()` (Option `ep_db_version`), weil der Aktivierungs-Hook bei einem reinen Plugin-Update nicht feuert. Seit Version 1.1.0 zusätzlich: `ep_parents.role`, `ep_assemblies.checkin_token/checkin_pin/allow_walkin`, `ep_attendees.is_walkin`.

### 🔄 Schuljahreswechsel
Unter **Elternschaft → Schuljahreswechsel** können am Ende des Schuljahres alle Klassenstufen um 1 erhöht werden. Die Abschlussklassen werden archiviert und die verbleibenden Klassen behalten ihre Magic-Links.
