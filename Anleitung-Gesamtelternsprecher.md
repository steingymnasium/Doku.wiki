# 👪 Anleitung für die Gesamtelternsprecher

Diese Seite beschreibt das Schuljahr aus Sicht des **Gesamtelternvorstands**: vom ersten
Elternabend über die Gesamtelternversammlung bis zur Wahl. Sie ist bewusst ohne Technik-Vorwissen
geschrieben. Die technische Beschreibung des Plugins steht unter
[[Elternschafts-Organisator|Plugin-Elternschaft]].

Alles läuft über **Links und QR-Codes**. Weder Eltern noch Elternsprecher brauchen ein Konto auf
der Schulwebsite – niemand muss sich etwas merken oder ein Passwort verwalten.

---

## 🗺 Das Jahr auf einen Blick

| Wann | Was Sie tun | Wo im Backend |
|---|---|---|
| Einmalig | Seite `/elternschaft/` einrichten, Klassen anlegen | Einstellungen, Klassen |
| Schuljahresbeginn | QR-Aushänge drucken, Elternsprecher benachrichtigen | QR-Codes, Benachrichtigen |
| Laufend | Klassenlisten und Elternsprecher-Meldungen prüfen | Übersicht |
| Vor der GEV | Termin anlegen, Einladungen mit Kalendereintrag senden | Versammlungen |
| Am Abend der GEV | Versammlung auf „Findet statt“ setzen, Saal-Aushang zeigen | Versammlungen, QR-Codes |
| Bei Wahlen | Ämter festlegen, Kandidaturen sammeln, abstimmen, Protokoll | Ämter & Mandate, Wahlen |
| Schuljahresende | Klassenstufen hochrotieren | Schuljahreswechsel |

Ins Backend kommen Sie über **wordpress-Anmeldung → linke Menüleiste → „Elternschaft“**.

---

## 1️⃣ Einmalig einrichten

1. Es muss eine Seite mit dem Shortcode `[ep_frontend]` geben – empfohlener Slug `/elternschaft/`.
   Diese eine Seite bedient **alle** Links und QR-Codes.
2. Unter **Elternschaft → Einstellungen** die genaue Adresse dieser Seite eintragen
   (Feld „Frontend-Seiten-URL“). Steht hier etwas Falsches, zeigen alle QR-Codes ins Leere.
3. Absendername und Absender-E-Mail eintragen – damit verschickt das Plugin alle Mails.
4. Unter **Elternschaft → Klassen** die Klassen anlegen. Gibt es das Schulfest-Plugin, können die
   Klassen mit einem Klick übernommen werden.

> 💡 Elternsprecher-Adressen müssen Sie hier **nicht** von Hand pflegen. Es reicht, wenn sich die
> Elternsprecher selbst in die Klassenliste eintragen (siehe Schritt 3).

---

## 2️⃣ Schuljahresbeginn: QR-Codes verteilen

**Elternschaft → QR-Codes** ist Ihre Druckerei:

* **Aushang je Klasse** – ein A4-Blatt mit großem QR-Code, kurzer Anleitung und Datenschutzhinweis.
  Ideal zum Auslegen oder Anpinnen am Elternabend.
* **Sammelblatt aller Klassen** – ein Kärtchen je Klasse auf wenigen Seiten. Ausdrucken,
  zerschneiden, den Elternsprechern in die Hand geben.

Zusätzlich verschicken Sie unter **Elternschaft → Benachrichtigen** die Links per E-Mail an die
Elternsprecher, deren Adresse Sie schon kennen. Die Mail enthält beides:

* den **Eltern-Link** zum Weiterleiten an die Klasse (derselbe Ziel-Link wie im QR-Code),
* den **Elternsprecher-Link** zur eigenen Klassenliste.

> ⚠️ Der Elternsprecher-Link zeigt die vollständige Klassenliste mit Kontaktdaten. Er gehört
> ausschließlich in die Hand der Elternsprecher – nie in einen Aushang oder einen offenen Chat.
> Der Eltern-Link/QR-Code darf dagegen offen verteilt werden.

---

## 3️⃣ Was die Eltern erleben

1. QR-Code mit der Handy-Kamera scannen (oder Link antippen).
2. Name und E-Mail eintragen, Telefonnummer freiwillig.
3. Angeben, **ob sie ein Amt haben**:
   * Elternteil der Klasse
   * Klassenelternsprecher*in
   * Stellvertretende*r Klassenelternsprecher*in
4. Sie bekommen sofort eine Bestätigungsmail mit ihrem **persönlichen Link** – und sehen ihn
   direkt auf dem Bildschirm auch als QR-Code, um ihn aufs eigene Handy zu übertragen.

Wer sich als Elternsprecher*in oder Stellvertretung meldet, wird ab diesem Moment **automatisch zu
jeder Gesamtelternversammlung eingeladen**. Sie müssen diese Adresse nirgends nachtragen. Zur
Kontrolle bekommt der Vorstand jede Meldung als kurze E-Mail, und in der Übersicht steht je Klasse
eine Spalte „Selbst gemeldet“.

### Eltern pflegen ihre Daten selbst

Über den persönlichen Link ändern Eltern Name, Mail, Telefon und Funktion – oder tragen sich wieder
aus. Sie als Vorstand müssen dafür nichts tun.

**Link verloren?** Kein Problem und kein Anruf bei Ihnen: Wer den Klassen-QR-Code noch einmal
scannt, findet unten den Punkt **„Schon eingetragen?“**. Dort die eigene E-Mail-Adresse eingeben –
der persönliche Link kommt erneut per Mail. Aus Datenschutzgründen antwortet die Seite dabei immer
gleich, egal ob die Adresse in der Liste steht oder nicht.

---

## 4️⃣ Gesamtelternversammlung vorbereiten

**Elternschaft → Versammlungen → Neue Versammlung**: Titel, Ort, Beginn/Ende und Tagesordnung
eintragen. Mit dem Speichern entsteht automatisch der **Check-in-Code für den Saal** samt
sechsstelliger **Saal-PIN**.

Dann im Kasten der Versammlung **„Einladungen an alle Elternvertreter senden“** aufklappen und
verschicken. Die Mail geht an alle hinterlegten *und* alle selbst gemeldeten Elternsprecher,
enthält die Tagesordnung, einen Kalendereintrag (.ics) und einen persönlichen Link zum Zu- oder
Absagen.

---

## 5️⃣ Am Abend der Versammlung: Check-in per QR-Code

1. Versammlung auf **„Findet statt“** setzen. Erst dann ist der Check-in offen.
2. Den **Saal-Aushang** öffnen (**QR-Codes → Saal-Aushang öffnen**, oder direkt im Kasten der
   Versammlung). Ausdrucken und an den Eingang hängen **oder** per Beamer zeigen (F11 = Vollbild).
3. Die PIN erst zu Beginn der Versammlung einblenden – auf dem Aushang gibt es dafür den Knopf
   **„PIN ein-/ausblenden“**. Die PIN ist der Nachweis, dass jemand wirklich im Saal sitzt.
4. Die Anwesenden scannen, geben die PIN ein und melden sich mit **der E-Mail-Adresse an, an die
   die Einladung ging**. Fertig – die Anwesenheit ist erfasst.

Wer heute jemanden vertritt und nicht eingeladen war, kann sich mit der eigenen Adresse anmelden,
solange **„Selbst-Check-in im Saal erlauben“** angehakt ist. Diese Personen erscheinen in der
Anwesenheitsliste mit dem Vermerk *(Selbst-Check-in)*, damit die Versammlungsleitung sie prüfen kann.

Sie behalten trotzdem das Papier in der Hand: **„Anwesenheitsliste drucken“** erzeugt die Liste mit
digitalem Status und einer Spalte für Unterschriften.

> 🔁 Sind Aushänge in falsche Hände geraten oder wurde ein Termin verschoben, erzeugt der Knopf
> **„Neue PIN“** einen frischen Code – alte Ausdrucke werden damit ungültig.

---

## 6️⃣ Wahlen

**Vorbereitung (einmal je Amt):** Unter **Ämter & Mandate** die Ämter mit Sitzen und Amtsdauer
anlegen (z. B. „Gesamtelternsprecher*in“, 1 Sitz, 2 Jahre). Ämter, deren Amtszeit ausläuft, werden
automatisch rot markiert.

**Wahl anlegen:** Unter **Wahlen** eine Wahl anlegen und der Versammlung zuordnen – nur wer bei
dieser Versammlung anwesend gemeldet ist, darf abstimmen. Dann die zu besetzenden Ämter zuordnen.

**Kandidaturen sammeln:** Im Kasten „Kandidatur-Link“ liegt ein Link **und ein QR-Code**. Vorab per
Mail verschicken oder im Saal auf die Leinwand werfen – Kandidatinnen und Kandidaten stellen sich
selbst auf, mit kurzer Vorstellung.

**Abstimmen:** Wahlphase auf **„Abstimmung läuft“** stellen. Alle, die sich eingecheckt haben, sehen
den Wahlzettel **auf demselben Bildschirm**, auf dem sie sich gerade angemeldet haben – niemand muss
im Postfach nach der Einladung suchen. Es zählt eine Stimme je Amt und Sitz, doppelt abstimmen ist
nicht möglich.

**Abschließen:** **„Protokoll“** erzeugt ein druckfertiges Wahlprotokoll. Mit **„Wahl abschließen“**
werden die Gewinner automatisch als Mandate mit Amtszeit eingetragen und erscheinen – wenn Sie den
Shortcode `[ep_gremium]` auf einer Seite eingebunden haben – öffentlich als aktuelle
Elternvertretung.

---

## 7️⃣ Schuljahreswechsel

**Elternschaft → Schuljahreswechsel** erhöht alle Klassenstufen um 1 (5a → 6a), archiviert die
Abschlussklassen und meldet deren Eltern ab. **Die Magic-Links und damit auch alle gedruckten
QR-Codes bleiben gültig** – aus dem Aushang der 7b wird der Aushang der 8b. Neu anlegen müssen Sie
nur die Eingangsklassen (Stufe 5) samt frischer Aushänge.

---

## 🔒 Datenschutz in zwei Sätzen

Die QR-Codes werden auf dem Schulserver selbst erzeugt; es wird kein externer QR-Dienst aufgerufen,
die Links verlassen die Schulseite also nicht. Die Kontaktdaten sehen ausschließlich die
Elternsprecher der jeweiligen Klasse und der Gesamtelternvorstand; jedes Elternteil kann sich
jederzeit über den eigenen Link austragen.

---

## ❓ Wenn etwas klemmt

| Beobachtung | Ursache und Lösung |
|---|---|
| QR-Code führt auf eine Fehlerseite | „Frontend-Seiten-URL“ unter Einstellungen stimmt nicht, oder die Seite mit `[ep_frontend]` fehlt. |
| „Der Link ist ungültig oder abgelaufen“ | Die Klasse wurde archiviert (Schuljahreswechsel) oder gelöscht. Neuen Aushang aus der aktuellen Klasse drucken. |
| Check-in sagt „Der Check-in ist derzeit nicht geöffnet“ | Die Versammlung steht noch auf „Geplant“ – auf **„Findet statt“** setzen. |
| Check-in sagt „nicht eingeladen“ | Die Person nutzt eine andere Adresse als die eingeladene. Entweder mit der eingeladenen Adresse anmelden oder **Selbst-Check-in** in der Versammlung erlauben. |
| Elternsprecher steht nicht in der Einladung | Er hat sich weder selbst als Elternsprecher*in eingetragen, noch ist seine Adresse unter **Klassen** hinterlegt. Beides ist im Backend in einer Minute nachgeholt. |
| Eltern bekommen keine Mail | Zuerst den Spam-Ordner prüfen lassen. Sonst Absenderadresse unter **Einstellungen** kontrollieren. |
| Jemand hat den Aushang abfotografiert und weitergeschickt | Die PIN erst im Saal einblenden; im Zweifel **„Neue PIN“** erzeugen und die Anwesenheitsliste mit dem Saal abgleichen. |

---

> 📄 Technische Details, Datenbanktabellen und Shortcodes: [[Elternschafts-Organisator|Plugin-Elternschaft]]
