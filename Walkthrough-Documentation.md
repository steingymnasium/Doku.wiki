# 📋 Go-Live Walkthrough & Checkliste

> ✅ **Archiviert – erledigt.** Go-Live war am **12.09.2026**, alle Punkte
> unten sind abgearbeitet. Bleibt als Referenz stehen (u.a. Ausgangspunkt
> für das Klartext-Plugin, siehe unten), ist aber kein aktives To-Do mehr.

Diese Checkliste listet alle inhaltlichen und strukturellen Mängel auf, die **vor** dem Livegang behoben werden mussten. Die Mängel wurden bei einem automatisierten HTTPS- und Datenbank-Scan ermittelt.

## 🔍 Offene inhaltliche Aufgaben

### 1. Trassierte Menüeinträge reparieren (Dringend)
* [x] **Musik-Seite reparieren (ID 74):** Diese Seite ist im Hauptmenü (Hauptmenü) aktiv verlinkt, ihr Slug in der Datenbank lautet jedoch `__trashed` (obwohl sie veröffentlicht ist).
  * **Aktion:** Den Slug der Seite mit ID 74 im WordPress-Backend von `__trashed` wieder in `musik` ändern.

### 2. Doppelte und verwaiste Seiten konsolidieren (Dringend)
Durch den Import existieren einige Seiten mehrfach. Oft zeigt das Menü auf eine leere Seite, während die Seite mit Inhalt nicht im Menü ist.
* [x] **Latein-Seiten (ID 138 & ID 933):**
  * Das Menü zeigt auf ID 138 (liegt unter Lehrkräfte/kollegium, hat **0 Zeichen Inhalt**).
  * Es existiert ID 933 (liegt im Root, hat **2457 Zeichen Inhalt**).
  * **Aktion:** Den Inhalt von ID 933 kopieren oder das Menü auf ID 933 umstellen. Die leere Seite ID 138 löschen.
* [x] **Spanisch-Seiten (ID 150, ID 962 & ID 976):**
  * Das Menü zeigt auf ID 150 (liegt unter Lehrkräfte/kollegium, hat **0 Zeichen Inhalt**).
  * Es existieren ID 962 (**1985 Zeichen**) und ID 976 (**1942 Zeichen** mit Slug `spanisch-2`).
  * **Aktion:** Inhalte sichten, konsolidieren und das Menü auf die richtige Seite mit Inhalt umstellen. Verwaiste leere Seiten löschen.
* [x] **Ethik-Seiten (ID 95 & ID 928):**
  * ID 95 (in Menü unter Lehrkräfte, **2304 Zeichen**).
  * ID 928 (nicht in Menü, **3931 Zeichen**).
  * **Aktion:** Inhalte vergleichen, den aktuelleren Inhalt (wahrscheinlich ID 928) auf die im Menü verlinkte Seite übertragen.
* [x] **Hausordnung-Seiten (ID 147 & ID 919):**
  * ID 147 (in Menü unter Über die Schule, **2192 Zeichen** - enthält Hausordnungs-PDF + Notfallordner).
  * ID 919 (nicht in Menü, enthält nur Hausordnungs-PDF).
  * **Aktion:** ID 919 löschen/weiterleiten, da ID 147 bereits die vollständigere Version ist.

### 3. Leere Seiten befüllen (Inhalt fehlt vollständig)
Folgende Seiten existieren und sind teilweise im Menü, haben jedoch **keinen** Inhalt (0 Zeichen):
* [x] **Lehrkräfte** (ID 222, `/ueber-die-schule/kollegium/`) — *In Hauptmenü verlinkt!*
* [x] **Abitur** (ID 174, `/organisatorisches/abitur/`) — *In Hauptmenü verlinkt!*
* [x] **Bücherliste** (ID 178, `/organisatorisches/buecherliste/`) — *In Hauptmenü verlinkt!*
* [X] **Klausurplan Q1/Q2** (ID 297, `/organisatorisches/abitur/klausurplan-q1-q2/`) — *In Hauptmenü verlinkt!*
* [x] **Abiturplan** (ID 301, `/organisatorisches/abitur/abiturplan/`) — *In Hauptmenü verlinkt!*
* [x] **Geschichte** (ID 331, `/kollegium/geschichte/`) — *In Hauptmenü verlinkt!*
* [x] **Über die Schule** (ID 97, `/ueber-die-schule/`) — Elternseite ohne direkten Inhalt.
* [x] **Organisatorisches** (ID 106, `/organisatorisches/`) — Elternseite ohne direkten Inhalt.
* [x] **Gesellschaftswissenschaften** (ID 121, `/gesellschaftswissenschaften/`) — Elternseite ohne direkten Inhalt.
* [x] **Naturwissenschaftlich-mathematisches Profil** (ID 347, `/naturwissenschaftlich-mathematisches-profil/`)
* [x] **Wissensdatenbank** (ID 866, `/knowledge-base/`)

### 4. Seiten mit extrem wenig Inhalt (Prüfen & Erweitern)
Diese Seiten enthalten weniger als 150 Zeichen (oft nur Platzhalter oder Shortcodes):
* [x] **Aktuelles** (ID 33, `/aktuelles/` - 16 Chars) - Prüfen, ob hier ein Blog-Feed o.ä. angezeigt wird.
* [x] **Neuigkeiten** (ID 85, `/neuigkeiten/` - 75 Chars) - In Hauptmenü!
* [x] **Termine** (ID 252, `/aktuelles/termine/` - 42 Chars) - Enthält vermutlich nur den ICS-Shortcode. Korrektheit der Terminanzeige prüfen.
* [x] **Schulprogramm** (ID 263, `/schulprofil/schulprogramm/` - 35 Chars)
* [x] **Schulfest** (ID 703, `/schulfest/` - 90 Chars)
* [x] **Schulinterne Knowledgebase** (ID 890, `/schulinterne-knowledgebase/` - 22 Chars)
* [x] **Projekttageübersicht** (ID 1003, `/projekttageuebersicht/` - 22 Chars)

### 5. Fehlende Seitenbilder (Beitragsbilder/Header)
Folgende Seiten auf der neuen Website haben aktuell kein Beitragsbild. Sofern auf der alten Website ein passendes Bild existierte, ist dieses verlinkt, damit die Bearbeiter es herunterladen und in der neuen Seite einpflegen können.

* [x] **AGs & Projekte** (ID 153) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=153&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/ags/)
  * ℹ️ *Ähnliche alte Seite gefunden (Arbeitsgemeinschaften & Projekte), hatte aber auch kein Beitragsbild.*
* [x] **Abitur** (ID 174) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=174&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/organisatorisches/abitur/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [x] **Abiturplan** (ID 301) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=301&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/organisatorisches/abitur/abiturplan/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [x] **Aktuelles** (ID 33) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=33&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/aktuelles/)
  * ℹ️ *Ähnliche alte Seite gefunden (Aktuelles), hatte aber auch kein Beitragsbild.*
* [x] **Bildende Kunst** (ID 96) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=96&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/fachbereich/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2023/01/Briefmarke_03.jpg)
* [x] **Biologie** (ID 267) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=267&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/biologie/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2021/01/Biologie.jpg)
* [x] **Bücherliste** (ID 178) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=178&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/organisatorisches/buecherliste/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [x] **Datenschutzerklärung** (ID 3) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=3&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/datenschutz/)
  * ℹ️ *Ähnliche alte Seite gefunden (Datenschutzerklärung MS Forms), hatte aber auch kein Beitragsbild.*
* [x] **Diversity & Gender** (ID 149) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=149&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/diversity-gender/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2024/09/VivecaLaaser.png)
* [x] **Ethik** (ID 95) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=95&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/ethik/)
  * ℹ️ *Ähnliche alte Seite gefunden (Ethik), hatte aber auch kein Beitragsbild.*
* [x] **FAQ‘s** (ID 670) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=670&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/faqs/)
  * ℹ️ *Ähnliche alte Seite gefunden (FAQs), hatte aber auch kein Beitragsbild.*
* [x] **Förderverein** (ID 514) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=514&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/foerderverein/)
  * ℹ️ *Ähnliche alte Seite gefunden (Förderverein), hatte aber auch kein Beitragsbild.*
* [x] **Gesellschaftswissenschaften** (ID 121) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=121&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/gesellschaftswissenschaften/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [x] **Hausordnung** (ID 147) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=147&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/hausordnung/)
  * ℹ️ *Ähnliche alte Seite gefunden (Hausordnung), hatte aber auch kein Beitragsbild.*
* [x] **Impressum** (ID 1034) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=1034&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/impressum/)
  * ℹ️ *Ähnliche alte Seite gefunden (Impressum), hatte aber auch kein Beitragsbild.*
* [x] **Informatik** (ID 790) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=790&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/informatik/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2021/01/image-2.png)
* [x] **Klausurplan Q1/Q2** (ID 297) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=297&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/organisatorisches/abitur/klausurplan-q1-q2/)
  * ℹ️ *Ähnliche alte Seite gefunden (Klausur- und Abiturplanung), hatte aber auch kein Beitragsbild.*
* [x] **Kooperationen** (ID 269) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=269&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/schulprofil/kooperationen/)
  * ℹ️ *Ähnliche alte Seite gefunden (Kooperationen), hatte aber auch kein Beitragsbild.*
* [x] **Latein** (ID 138) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=138&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/latein/)
  * ℹ️ *Ähnliche alte Seite gefunden (Latein), hatte aber auch kein Beitragsbild.*
* [x] **Lehrkräfte** (ID 222) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=222&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2020/12/Kollegium-gesamt-2.jpg)
* [x] **Musik** (ID 74) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=74&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/musik/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2026/06/Plakat-Sommerkonzert-2026-1-1.jpg)
* [x] **Naturwissenschaftlich-mathematisches Profil** (ID 347) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=347&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/naturwissenschaftlich-mathematisches-profil/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [x] **Neuigkeiten** (ID 85) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=85&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/neuigkeiten/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [x] **Organisatorisches** (ID 106) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=106&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/organisatorisches/)
  * ℹ️ *Ähnliche alte Seite gefunden (Organisatorisches), hatte aber auch kein Beitragsbild.*
* [x] **Politik** (ID 157) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=157&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/politik/)
  * ℹ️ *Ähnliche alte Seite gefunden (Geschichte &amp; Politik), hatte aber auch kein Beitragsbild.*
* [x] **Projekttageübersicht** (ID 1003) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=1003&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/projekttageuebersicht/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [x] **Religion** (ID 604) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=604&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/religion/)
  * ℹ️ *Ähnliche alte Seite gefunden (Religion), hatte aber auch kein Beitragsbild.*
* [x] **Schulfest** (ID 703) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=703&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/schulfest/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [x] **Schulinspektion** (ID 274) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=274&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/schulprofil/schulinspektion/)
  * ℹ️ *Ähnliche alte Seite gefunden (Schulinspektion), hatte aber auch kein Beitragsbild.*
* [x] **Schulinterne Knowledgebase** (ID 890) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=890&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/schulinterne-knowledgebase/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [x] **Schulprofil** (ID 235) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=235&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/schulprofil/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2020/12/schule-im-sommer.jpg)
* [x] **Schulprogramm** (ID 263) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=263&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/schulprofil/schulprogramm/)
  * ℹ️ *Ähnliche alte Seite gefunden (Schulprogramm), hatte aber auch kein Beitragsbild.*
* [x] **Schulseelsorge** (ID 278) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=278&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/schulprofil/schulseelsorge/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2022/05/export_schulseelsorge.jpg)
* [x] **Spanisch** (ID 150) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=150&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/spanisch/)
  * ℹ️ *Ähnliche alte Seite gefunden (Spanisch), hatte aber auch kein Beitragsbild.*
* [x] **Sport** (ID 114) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=114&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/kollegium/sport/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2020/12/7M6A6172-1.jpeg)
* [-] **Termine** (ID 252) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=252&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/aktuelles/termine/)
  * ℹ️ *Ähnliche alte Seite gefunden (Termine), hatte aber auch kein Beitragsbild.*
* [-] **Umweltschule** (ID 265) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=265&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/schulprofil/umweltschule/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2021/01/Umweltschule.png)
* [x] **Unser Sekretariat** (ID 314) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=314&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/unser-sekretariat/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [-] **Wissensdatenbank** (ID 866) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=866&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/knowledge-base/)
  * ❌ *Keine passende Seite auf der alten Website gefunden.*
* [-] **Über die Schule** (ID 97) — [Edit-Link](https://freiherr-vom-stein-spandau.de/wp-admin/post.php?post=97&action=edit) | [Vorschau](https://freiherr-vom-stein-spandau.de/ueber-die-schule/)
  * 🖼️ **Altes Bild vorhanden:** [Bild-Link (steingymnasium.de)](https://steingymnasium.de/wp-content/uploads/2020/12/aufkleber.png)

### 6. Lesbarkeits-Analyse & Textoptimierung

✅ **Abgeschlossen.** Alle Seiten mit relevantem Textinhalt wurden vor dem Go-Live nach der deutschen Anpassung des **Flesch-Reading-Ease-Index (FRE nach Amstad)** geprüft und sprachlich vereinfacht. Die frühere Fundliste samt Textvorschlags-Unterseiten wurde nach Abarbeitung entfernt.

> 🛠️ **Für zukünftige Autorinnen und Autoren:** Das eigens entwickelte Plugin **Klartext** zeigt den deutschen Flesch-Wert und die Wiener Sachtextformel jetzt live im Editor an, markiert schwer lesbare Sätze farbig und macht Verbesserungsvorschläge – ohne externen Dienst. Damit prüft man Lesbarkeit künftig direkt beim Schreiben. Doku dazu jetzt im schulinternen Wiki (`/schulinterne-knowledgebase/`, Login erforderlich).

### 7. Designaufgaben
* [x] **FachbereisTemplate** bei den aggregationsseiten Lehrkräfte und AGs sind die Excerpts der Unterseiten unformatiert. Das ist schlecht lesbar
