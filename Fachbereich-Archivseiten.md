# 🗂️ Fachbereichsseiten: alte Inhalte als Archiv-Seiten übernehmen

> **Status: UMGESETZT (2026-09-10).** 19 Archiv-Seiten (`<fach>01`) angelegt, die
> 20 Hauptmenü-Einträge zeigen darauf; **15 verlinkte Portfolio-Einträge** als
> Unterseiten der jeweiligen `<fach>01`-Seite übernommen und die Links umgebogen;
> die 20 neuen „leicht lesbaren" Seiten stehen jetzt auf **Entwurf**.
> Entscheidungen D1–D9 wie in der Empfehlung (D6 nachträglich: Entwurf statt
> `noindex`). Werkzeug:
> [`content-archive/` im Website-Repo](https://github.com/steingymnasium/webiste/tree/main/content-archive).
> Details unter **§12 Umsetzungs-Log**, **§13 Portfolio-Unterseiten** und
> **§14 Nachkontrolle (2026-09-11, alles ok)**.
>
> Gehört zum [[Go-Live Day To-Do-Liste|Go-Live-Day-Todo]] / [[Go-Live-Automat]].

## 1. Kurzfassung

Am Tag der Veröffentlichung sollen die Besucher über das Menü **weiterhin die
alten** Fachbereichs-Texte, ‑Bilder und ‑Infos sehen. Die neu geschriebenen
„leicht lesbaren" Fachbereichsseiten sollen **nicht verloren gehen**, sondern
weiter direkt aufrufbar bleiben (um sie den Fachbereichen zu zeigen).

Lösung pro Fachbereich (Beispiel Biologie):

| Seite | Slug / URL | Inhalt | Im Menü? |
| --- | --- | --- | --- |
| **bleibt** `Biologie` (ID 267) | `/…/kollegium/biologie/` | **neuer** leicht-lesbarer Text | ❌ nein (nur Direktlink) |
| **neu** `Biologie` (Archiv) | `/…/kollegium/biologie01/` | **kompletter alter Inhalt** von `steingymnasium.de` inkl. Bilder | ✅ ja – Menüeintrag „Biologie" zeigt künftig hierauf |

Das Gleiche für **alle 20 Fachbereichs-Menüeinträge** im Hauptmenü.

---

## 2. Ausgangslage (Technik)

| | heute | nach Go-Live |
| --- | --- | --- |
| **Alte Seite** = WordPress `wordpress_01` (DB-Präfix `yi6o_`) | `steingymnasium.de` | wird `freiherr-vom-stein-spandau.de` (Archiv, eingefroren) |
| **Neue Seite** = WordPress `wordpress_02` (DB-Präfix `wdyz_`) | `freiherr-vom-stein-spandau.de` | wird `steingymnasium.de` |

* Beide Installationen liegen auf demselben Strato-Webspace, WP-CLI (`/bin/wp`,
  v2.8.1) ist per SSH auf beiden nutzbar, das `wp-content/uploads/`-Verzeichnis
  ist bei beiden nach `JJJJ/MM` gegliedert.
* Beide Seiten sind **Gutenberg/Block-Inhalte** (WP 7.1). Kein alter Page-Builder,
  keinen theme-eigenen Shortcodes in den Fachbereichsseiten – die Migration ist
  reines Block-HTML + Medien.
* Theme ist auf beiden Seiten `MetroStyle` (neu 2.6.13). Die alten Fachbereichs­
  seiten nutzen das Seitentemplate `template-full-width.php`, das es auf der
  neuen Seite ebenfalls gibt.
* **Der Go-Live-Automat rührt Seiten & Menüs nicht an** – er tauscht nur die
  Verzeichnis­inhalte und schreibt `siteurl`/Domain-URLs um. Die hier
  beschriebenen Archiv-Seiten + der umgestellte Menüeintrag „reisen" also
  unverändert durch den Domain-Swap mit. Deshalb wird **alles vorab auf der
  neuen Seite** erledigt (noch unter `freiherr-vom-stein-spandau.de`) und dort
  getestet.

---

## 3. Mapping-Tabelle – was wohin

Menüeinträge aus dem **Hauptmenü** (`hauptmenue`). Das **Header-Menü** enthält
keine Fachbereiche → dort ist nichts zu tun. Die grauen „#"-Sammelpunkte
(Naturwissenschaften, Sprachen …) bleiben unverändert.

| # | Menü-Label | Menü-Item (db_id) | Neue Seite bleibt (ID / Slug) | Quelle: alte Seite wp01 (ID / Titel) | Neue Archiv-Seite (Slug) |
| --- | --- | --- | --- | --- | --- |
| **Naturwissenschaften** | | | | | |
| 1 | Mathematik | 209 | 172 / `mathematik` | 14123 / Mathematik | `mathematik01` |
| 2 | Physik | 210 | 165 / `physik` | 14131 / Physik | `physik01` |
| 3 | Biologie | 440 | 267 / `biologie` | 14054 / Biologie | `biologie01` |
| 4 | Chemie | 207 | 168 / `chemie` | 14048 / Chemie | `chemie01` |
| 5 | Informatik | 793 | 790 / `informatik` | 14119 / Informatik/ITG | `informatik01` |
| **Sprachen** | | | | | |
| 6 | Deutsch | 200 | 132 / `deutsch` | 14109 / Deutsch | `deutsch01` |
| 7 | Englisch | 201 | 136 / `englisch` | 14111 / Englisch | `englisch01` |
| 8 | Latein | 203 | 138 / `latein` | 14121 / Latein | `latein01` |
| 9 | Französisch | 685 | 550 / `franzoesisch` | 1599 / Französisch | `franzoesisch01` |
| 10 | Spanisch | 204 | 150 / `spanisch` | 14135 / Spanisch | `spanisch01` |
| **Gesellschaftswissenschaften** | | | | | |
| 11 | Geschichte | 423 | 331 / `geschichte` | 14117 / Geschichte & Politik | `geschichte01` |
| 12 | Geografie | 511 | 489 / `geografie` | 14115 / Geografie (`geografie-2`) | `geografie01` |
| 13 | Geschichte und Politik | 321 | 157 / `politik` | **14117** (dieselbe Quelle wie #11) | → siehe **Entscheidung D1** |
| 14 | Wirtschaft | 432 | 163 / `wirtschaft` | 14139 / Wirtschaft | `wirtschaft01` |
| 15 | Philosophie | 320 | 161 / `philosophie` | 14127 / Philosophie | `philosophie01` |
| 16 | Religion | 609 | 604 / `religion` | 14133 / Religion | `religion01` |
| **Gestalterische Fächer** | | | | | |
| 17 | Musik | 375 | 74 / `musik` | 14194 / Musik | `musik01` |
| 18 | Bildende Kunst | 378 | 96 / `fachbereich` | 14064 / Bildende Kunst | `bildende-kunst01` |
| 19 | Darstellendes Spiel | 830 | 825 / `darstellendes-spiel-2` | 14107 / Darstellendes Spiel | `darstellendes-spiel01` |
| **direkt** | | | | | |
| 20 | Sport | 198 | 114 / `sport` | 14137 / Sport | `sport01` |

**Medien-Umfang je Quelle** (im Seiteninhalt referenzierte Bilder/PDFs, ohne die
nur „angehängten", aber ungenutzten Uploads):

| Fachbereich | referenzierte Dateien | ~Größe | Besonderheit |
| --- | --- | --- | --- |
| Englisch | 6 | ~53 MB | große Original-Fotos |
| Chemie | 7 | ~15 MB | |
| Bildende Kunst | 7 | ~12 MB | 1 `/portfolio/`-Link |
| Geschichte & Politik | 2 + Bild-Map | ~5 MB | **9 `/portfolio/`-Links** in einer HTML-Image-Map |
| Sport | 2 | ~2 MB | |
| Französisch | 8 | ~1,4 MB | 1 `/portfolio/`-Link |
| Informatik | 4 | ~0,8 MB | 2 `/portfolio/`-Links |
| Deutsch | 1 | ~0,7 MB | |
| Mathematik | 4 | ~0,4 MB | 2 `/portfolio/`-Links |
| Darstellendes Spiel | 4 (Galerie) | ~0,4 MB | |
| Philosophie / Biologie / Geografie / Musik / Latein | 1–4 | < 0,3 MB | |
| Physik, Spanisch, Ethik, Religion, Wirtschaft | 0 | – | reine Textseiten |

Summe grob **~95 MB** referenzierte Dateien (mit allen Zwischengrößen ~150 MB).

---

## 4. Offene Entscheidungen (bitte hier entscheiden)

| ID | Frage | Empfehlung | Alternative |
| --- | --- | --- | --- |
| **D1** | „Geschichte" (#11) **und** „Geschichte und Politik" (#13) haben auf der alten Seite **nur eine** gemeinsame Quelle (14117). | **Eine** Archiv-Seite `geschichte01`; **beide** Menüeinträge zeigen darauf. | Zwei identische Kopien `geschichte01` + `politik01`. |
| **D2** | Die alte Landing-Seite „Fachbereich Naturwissenschaften" (14125, verweist auf `/faecher/physik/` …) hat **keinen** Menüeintrag. | **Weglassen.** | Als `naturwissenschaften01` (unverlinkt) archivieren, interne Links auf die Archiv-Domain umschreiben. |
| **D3** | Seitentemplate der Archiv-Seiten. | `template-full-width.php` (wie die alten Seiten gebaut waren). | `default` (wie die aktuellen neuen Fachbereichsseiten). |
| **D4** | Einordnung der Archiv-Seiten in der Seitenhierarchie. | **Geschwister** unter „Lehrkräfte" (222) → `/…/kollegium/biologie01/`. | Unterseite der jeweils neuen Seite → `/…/biologie/biologie01/`. |
| **D5** | Interne Links in den Archiv-Inhalten (z. B. `steingymnasium.de/besondere-staerken/…`, `/portfolio/…`, verlinkte PDFs, Bild-Maps). | Auf `https://freiherr-vom-stein-spandau.de/…` (= eingefrorene alte Seite) umschreiben, damit sie dauerhaft funktionieren. Bild-/Datei-URLs dagegen **wurzel-relativ** (`/wp-content/uploads/…`). | So lassen → zeigen nach Go-Live auf die neue Seite und laufen bei `/portfolio/…` ins Leere. |
| **D6** | Die neuen „leicht lesbaren" Seiten (267 usw.). | ~~Veröffentlicht lassen + `noindex`~~ → **auf Entwurf** (Entscheidung vom 2026-09-10). Öffentlich nicht erreichbar, Redakteure über WP-Vorschau; kein Duplicate-Content. | (ursprünglich: publish + `noindex`) |
| **D7** | Beitragsbild (Featured Image) der alten Seiten mitnehmen? | **Ja**, wo vorhanden (13 von 20 haben eins) – schadet nicht. | Weglassen (full-width-Template zeigt es i. d. R. nicht). |
| **D8** | Zeitpunkt der Umsetzung. | **2–3 Tage vor Go-Live** auf der neuen Seite, dort testen; läuft beim Domain-Swap unverändert mit. | Am Go-Live-Tag selbst (mehr Stress, kein Puffer). |
| **D9** | Menü-Label nach der Umstellung. | Label **explizit** am Menü-Item setzen (aktueller Text, z. B. „Biologie") – unabhängig vom Seitentitel. | Label vom Seitentitel erben lassen (dann muss der Archiv-Seitentitel exakt stimmen). |

---

## 5. Übertragungsweg (technisch, pro Fachbereich)

Alles per **WP-CLI über SSH**, gesteuert von **einer Mapping-Datei** und **einem
idempotenten Skript** (siehe §7). Kein Plugin, kein manuelles Copy-&-Paste im
Editor (das zerstört Block-Kommentare und Medien-IDs).

### Schritt A – Alte Seite auslesen (`wordpress_01`, nur lesend)
1. `wp post get <altID> --field=post_content` → roher Block-HTML.
2. Titel (→ Menü-Label, siehe D9), `post_excerpt`, `_wp_page_template`,
   `_thumbnail_id` (Beitragsbild).
3. **Alle** `wp-content/uploads/…`-Pfade aus dem Inhalt herausziehen
   (Bilder inkl. `-1024x768`-Größen, PDFs, sonstige Dateien) + Beitragsbild-Datei.
   → das ist die tatsächliche Medienliste (nicht die „angehängten" Uploads,
   die enthalten viel ungenutzten Altbestand).

### Schritt B – Medien kopieren (Datei-Ebene, gleicher Server)
Für jeden Pfad `JJJJ/MM/name.ext`:
`cp -a --parents` von `wordpress_01/app/wp-content/uploads/<pfad>` nach
`wordpress_02/app/wp-content/uploads/<pfad>`, **plus** alle Größen-Varianten
(`name*.ext`) aus demselben Monatsordner. Existiert die Datei drüben schon
(Name-Kollision, anderer Inhalt): mit Suffix `-alt01` anlegen und in Schritt D
mit umbiegen. Pfadstruktur bleibt 1:1 erhalten.

### Schritt C – Medien in der neuen DB registrieren
`wp media import <uploads-pfad> --skip-copy --porcelain --title="…" --alt="…"`
→ liefert die **neue Attachment-ID**. `--skip-copy` = Datei bleibt liegen, es
wird nur der Mediathek-Eintrag + `srcset`/Größen erzeugt. Ergebnis: Map
`alte URL / alte ID → neue ID / neue URL`.

### Schritt D – Inhalt umschreiben (auf der Kopie, nicht am Original)
1. Bild-`src` → **wurzel-relativ**: `https://steingymnasium.de/wp-content/uploads/…`
   → `/wp-content/uploads/…` (domain-unabhängig, übersteht den Go-Live).
2. `class="wp-image-<alteID>"` → `wp-image-<neueID>`, und im Block-JSON
   `"id":<alteID>` / `"mediaId":<alteID>` → neue ID (sonst meldet der Editor
   „ungültiger Block" und `srcset` bricht).
3. Galerie-Blöcke (`wp:gallery` → verschachtelte `wp:image`): jede ID einzeln.
4. Übrige interne Links `https?://(www\.)?steingymnasium.de/<kein uploads>` und
   `/portfolio/…` → gemäß **D5** (Empfehlung: Archiv-Domain).
5. HTML-Image-Maps (`wp:html`-Block, nur „Geschichte & Politik"): Bild-`src` +
   alle `<area href>` nach denselben Regeln.

### Schritt E – Archiv-Seite in der neuen DB anlegen (`wordpress_02`)
`wp post create --post_type=page --post_status=publish --post_name="biologie01"
--post_title="Biologie" --post_parent=222 --page_template="template-full-width.php"
--post_content=<umgeschriebene Datei> --porcelain`
→ danach Beitragsbild (`wp post meta update <neuePageID> _thumbnail_id <neueThumbID>`),
kopierte Attachments auf die neue Seite umhängen (`post_parent`), optional
`noindex` (D6) über das SEO-Feld / eine Seiten-Meta.

### Schritt F – Menüeintrag umbiegen
Pro Menü-Item aus der Tabelle in §3:
`wp post meta update <db_id> _menu_item_object_id <neuePageID>`
(`_menu_item_object=page`, `_menu_item_type=post_type` bleiben). Zusätzlich
**Label explizit setzen** (D9): `wp post update <db_id> --post_title="Biologie"`.
Die im Menü-Item gecachte URL wird beim Rendern neu erzeugt – nichts weiter nötig.

### Schritt G – Prüfen
`/…/kollegium/biologie01/` auf `freiherr-vom-stein-spandau.de` aufrufen: Bilder
laden, Layout ok, Block-Editor meldet keine Fehler. Menü „Biologie" führt auf
`…/biologie01/`. Die neue Seite `…/biologie/` ist per Direktlink weiter erreichbar.

---

## 6. Sonderfälle

| Fall | Umgang |
| --- | --- |
| **Geschichte & Politik doppelt** (D1) | Empf.: eine Quelle 14117 → `geschichte01`, Menü-Items 423 **und** 321 zeigen darauf. |
| **Bild-Map „Geschichte & Politik"** (9 `/portfolio/`-Links + PDF) | `wp:html`-Block wörtlich übernehmen, nur URLs auf Archiv-Domain (D5). Portfolio-CPT existiert auf der neuen Seite nicht – auf der eingefrorenen alten Seite schon. |
| **Reine Textseiten** (Physik, Spanisch, Ethik, Religion, Wirtschaft) | Nur Schritt A/D/E/F – keine Medien. Schnell. |
| **Große Original-Fotos** (Englisch ~53 MB, Chemie, Kunst) | 1:1 kopieren; optional später `wp media regenerate` + WebP über das bestehende Optimierungs-Setup. Kein Blocker. |
| **`Bildende Kunst` Slug** (neue Seite 96 hat Slug `fachbereich`) | Bleibt unangetastet. Archiv wird `bildende-kunst01`. |
| **Ungenutzte „angehängte" Uploads** (z. B. Darst. Spiel: 28 angehängt / 4 genutzt) | Werden **nicht** migriert – nur was im Inhalt vorkommt. |
| **`Fachbereich Naturwissenschaften` (14125)** | Gemäß D2 (Empf.: weglassen). |

---

## 7. Werkzeug

Kommt als eigenes, versioniertes Set ins Repo `steingymnasium/webiste`
(analog zu `golive/`):

```
content-archive/
  mapping.json          # die Tabelle aus §3, maschinenlesbar
  archive-fachbereiche.sh   # Schritte A–F, --dry-run, pro Fachbereich oder alle
  rollback.sh           # Archiv-Seiten löschen + Menü-Items zurücksetzen
  README.md
```

Eigenschaften:
* **Idempotent** – existiert `biologie01` schon, wird aktualisiert statt doppelt angelegt.
* **`--dry-run`** – zeigt Medienliste + geplante Umschreibungen, ändert nichts.
* Schreibt **nur** auf `wordpress_02`; `wordpress_01` wird ausschließlich gelesen.
* Legt vorab an: `wp db export` (wp02) + Dump aller Menü-Items je Menü.

---

## 8. Einordnung in den Go-Live

1. **T‑3 bis T‑2:** Skript auf der neuen Seite laufen lassen (noch
   `freiherr-vom-stein-spandau.de`). Alle 20 (bzw. 21) Archiv-Seiten + Menü-Umstellung.
2. **T‑2 bis T‑1:** Abnahme durch Daniel / Stichproben je Fachbereich, Editoren
   ggf. den Unterschied zeigen.
3. **Go-Live-Tag:** nichts Extra – der [[Go-Live-Automat]] tauscht Domains,
   die Archiv-Seiten & Menülinks laufen unverändert mit (Bild-URLs sind
   wurzel-relativ).
4. **Nach Go-Live:** Fachbereiche überarbeiten nach und nach die neuen Seiten
   (`…/biologie/`); sobald eine fertig ist, wird ihr Menü-Item wieder auf die
   neue Seite zurückgestellt und die `…/biologie01/`-Archivseite kann bleiben
   oder gelöscht werden.

---

## 9. Risiken & Rollback

| Risiko | Gegenmaßnahme |
| --- | --- |
| Falsche Medien-ID-Umschreibung → „ungültiger Block" | `--dry-run`-Diff prüfen; Block-Editor-Check in Schritt G; nur additive Änderungen. |
| Menü zeigt ins Leere | Menü-Item-Dump vor der Änderung; `rollback.sh` setzt `_menu_item_object_id` zurück. |
| Doppelter Inhalt in Google | `noindex` auf den neuen „leicht lesbaren" **oder** den Archiv-Seiten (D6). |
| Versehentliche Änderung an der alten Live-Seite | Skript hat für `wordpress_01` **kein** Schreibkommando – rein lesend. |
| Platz im Webspace (~150 MB) | Vorab `df` prüfen; unkritisch. |

**Rollback gesamt:** `rollback.sh` → Archiv-Seiten in den Papierkorb, Menü-Items
auf die alten `object_id` zurück, bei Bedarf `wp db import` des Snapshots.

---

## 10. Abnahme-Checkliste (nach Umsetzung)

* [ ] 20 Menüeinträge zeigen auf `…01`-Seiten, Labels unverändert
* [ ] Jede `…01`-Seite: alter Text vollständig, alle Bilder laden, keine Block-Fehler
* [ ] Jede neue „leicht lesbare" Seite weiter per Direktlink erreichbar
* [ ] `/portfolio/…`- und interne Links in den Archiv-Seiten funktionieren (D5)
* [ ] Bild-URLs wurzel-relativ (Test: Seite über beide Domains aufrufen)
* [ ] Header-Menü unverändert (enthält keine Fachbereiche)
* [ ] KG-Fakten + Wiki-Querlinks gesetzt (`documented_in` auf `WordPress Theme` /
      Go-Live-Entitäten, `repo_url` auf `content-archive/`)

---

## 11. Aufwand (Schätzung)

| Posten | Aufwand |
| --- | --- |
| Skript + `mapping.json` + Rollback | ~0,5 Tag |
| Lauf + Medien (~150 MB) + Verifikation | ~1–2 h |
| Abnahme mit Fachbereichen | separat, nicht auf dem kritischen Pfad |

---

---

## 12. Umsetzungs-Log (2026-09-10)

Ausgeführt mit `content-archive/archive-fachbereiche.sh --all` gegen die neue
Seite (`wordpress_02`, noch unter `freiherr-vom-stein-spandau.de`).

### Ergebnis

| Punkt | Stand |
| --- | --- |
| 19 Archiv-Seiten `<fach>01` (publish, unter „Lehrkräfte" 222, Template `template-full-width.php`) | ✅ |
| 20 Hauptmenü-Einträge → `<fach>01` (Label explizit gesetzt, Reihenfolge unverändert) | ✅ |
| „Geschichte" **und** „Geschichte und Politik" → gemeinsame `geschichte01` (D1) | ✅ |
| 20 neue „leicht lesbare" Seiten: **auf Entwurf** (D6 nachträglich geändert – vorher publish + `noindex`). WP leitet Direktaufrufe per 301-Rateweiterleitung auf die `…01`-Seite; Redakteure sehen sie weiter über die WP-Vorschau. mu-plugin bleibt inert (Option leer). | ✅ |
| Bilder/PDFs in isoliertem Ordner `wp-content/uploads/fachbereich-archiv/…` (keine Kollision mit echten Uploads), Bild-URLs wurzel­relativ (D5) | ✅ |
| Block-IDs (`id` / `mediaId` / `ids[]` / `wp-image-` / `data-id`) auf die neuen Attachments umgeschrieben | ✅ |
| interne Links / `/portfolio/`-Links / Bild-Map „Geschichte" → `freiherr-vom-stein-spandau.de` (D5) | ✅ |
| `[recent_portfolios …]` → Link auf die alte Seite; leere `[recent_posts …]` entfernt | ✅ |
| Alle 19 Seiten liefern HTTP 200, alle `fachbereich-archiv/`-Medien 200, Image-Map von „Geschichte" intakt | ✅ |
| Snapshot vor dem Lauf: `wp db export` + Menü-Dump (`~/.sg-archive/` auf dem Server, `content-archive/state/` lokal) | ✅ |
| Rückbau: `content-archive/rollback.sh` (Menü zuerst zurück, dann Seiten + Ordner) | ✅ getestet |

### Bekannte Kleinigkeiten (unkritisch, spiegeln den Zustand der alten Seite)

* **Physik / Spanisch / Wirtschaft / Religion**: die alten Seiten bestehen nur
  aus einem „Aktuelle Beiträge"-Feed (`[recent_posts]`, auf der alten Seite meist
  leer) → die Archiv-Seiten sind entsprechend dünn. Die Fachbereiche füllen sie
  ohnehin neu.
* `franzoesisch01`: ein Deko-Bild (`…/2019/09/Fb-Französisch-…jpg`) fehlt schon
  auf der alten Seite → Platzhalter.
* `englisch01`: ein PDF-Link (`…/2017/04/Plakat-2-Sprachverstärkung.pdf`) fehlt
  schon auf der alten Seite.
* `geschichte01`: das Skript `imageMapResizer.min.js` lädt aus dem alten Theme-
  Ordner – greift erst nach dem Go-Live (dann liegt die Archiv-Seite im alten
  Theme). Die Image-Map funktioniert auch ohne das Skript (feste Koordinaten).
* `/faecher/…`- und `/portfolio/…`-Links zeigen auf `freiherr-vom-stein-spandau.de`
  – **vor** dem Go-Live 404, **nach** dem Go-Live korrekt (D5).

### Am Go-Live-Tag

Nichts Zusätzliches – Archiv-Seiten, Portfolio-Unterseiten und Menü reisen durch
den Verzeichnis-Swap mit (Bild-URLs sind wurzelrelativ; grosse Videos verweisen
bewusst auf `freiherr-vom-stein-spandau.de`, das nach dem Swap die alte Seite
ausliefert). Nach dem Go-Live: sobald ein Fachbereich seine neue Seite
überarbeitet hat, dessen Menü-Eintrag wieder auf die neue Seite zurückstellen und
die neue Seite wieder auf „veröffentlicht" setzen.

---

## 13. Portfolio-Unterseiten (2026-09-10)

Die neue Website unterstützt den alten **Portfolio**-Post-Typ nicht. Die aus den
`<fach>01`-Seiten verlinkten Portfolio-Einträge wurden deshalb als **Unterseiten
der jeweiligen `<fach>01`-Seite** übernommen (`portfolio-archiv.sh --all`,
`lib/*-portfolio.php`, `portfolio-mapping.json`).

| Fach (Elternseite) | Portfolio-Unterseiten |
| --- | --- |
| `mathematik01` | concept-map-zur-sprachbildung-im-mathematikunterricht, lotse-fuer-textaufgaben |
| `informatik01` | it-ag |
| `franzoesisch01` | sprachzertifikat-delf |
| `geschichte01` | ausstellung-die-mauer-in-spandau, beitraege-zum-geschichtswettbewerb-des-bundespraesidenten, ich-bin-ein-denkmal-holt-mich-hier-raus, jahreschroniken-des-nationalsozialismus-auf-seite-1, lese-ag-klassische-texte-der-politischen-bildung, report-aus-der-steinzeit, schulinternes-curriculum-stufen-des-leseverstehens-im-geschichtsunterricht, teilnahme-europa-wettbewerb, wir-in-europa-wahlpflichtkurs-klassen-8-und-9, lebenswelten-im-mittelalter |
| `bildende-kunst01` | wahlpflichtfach-kunst |

**Umfang (Antwort auf die Rückfrage):** nur die **direkt** verlinkten (15). In den
Portfolio-Seiten selbst weiterführende `/portfolio/…`-Links zeigen auf
`freiherr-vom-stein-spandau.de` (nach Go-Live die alte Seite).

**Wie übertragen:**
* `[custom_gallery id="N"]` → gegen die `galleries`-CPT (Meta `om_gallery`) in einen
  `wp:gallery`-Block mit den echten Bildern aufgelöst.
* `[button href="…pdf"]Text[/button]` → einfacher Link; die PDFs sind mitkopiert.
* `[video mp4="…"]` bleibt; **grosse Videos** (`/tobig/`, `> 20 MB`, `video/*`) werden
  **nicht** kopiert, sondern auf `freiherr-vom-stein-spandau.de` verlinkt (die
  `tobig/`-Videos der alten Seite sind bis 0,5 GB gross).
* Bilder/PDFs in `wp-content/uploads/fachbereich-archiv/portfolio/…`; Bild-URLs
  wurzelrelativ; Attachment-IDs im Markup umgeschrieben.
* Der `/portfolio/<slug>/`-Link in der `<fach>01`-Seite wird auf die neue
  Unterseite umgebogen – auch die kaputte Image-Map-Variante bei „Geschichte".

**Ergebnis:** 15 Unterseiten, alle HTTP 200, Bilder laden, Galerien gerendert,
Elternseiten-Links lokal.

**Bekannte Kleinigkeiten:**
* Grosse Videos + wenige `/portfolio/`-Weiterleitungen sind vor dem Go-Live 404,
  danach korrekt.
* `it-ag` existiert auch als reguläre Seite (ID 1038, anderer Ort) – die
  Portfolio-Unterseite liegt unter `informatik01/it-ag/`, kein Konflikt.

**Rückbau:** `content-archive/rollback.sh` entfernt erst die Portfolio-Unterseiten,
dann das Fachbereichs-Archiv (Menü zuerst, dann Seiten).

---

## 14. Nachkontrolle (2026-09-11)

Einen Tag nach der Umsetzung erneut vollständig gegen die Live-Seite geprüft
(WP-CLI-Abfrage aller Datensätze + HTTP-Stichproben) – alles unverändert und
korrekt, nichts ist zwischenzeitlich zurückgesprungen (Cache, anderer Lauf o. Ä.):

| Prüfung | Ergebnis |
| --- | --- |
| 19 `<fach>01`-Seiten: publish, Parent 222, Template `template-full-width.php` | ✅ alle |
| 20 Hauptmenü-Einträge → korrekte `<fach>01`-ID, Label wie vorgesehen (inkl. neu angelegtem Biologie-Eintrag) | ✅ alle, 0 Fehler |
| Hauptmenü-Gesamtzahl (Sammelpunkte + Fächer + Rest) | 64 (unverändert zum Ausgangszustand) |
| 20 „leicht lesbare" Seiten: Status Entwurf, `sg_archive_noindex_ids`-Option leer | ✅ alle |
| 15 Portfolio-Unterseiten: publish, richtige Elternseite | ✅ alle |
| HTTP-Stichprobe (4× `<fach>01`, 4× Portfolio-Unterseite) | alle 200 |
| Direktaufruf einer „leicht lesbaren" Seite (z. B. `/…/biologie/`) | 301 → zugehörige `…01`-Seite (WPs Rate-Weiterleitung für Entwürfe) |
| Live-Menü der Startseite: 19 unterschiedliche `…01`-Links | ✅ |

Keine Nacharbeit nötig. `content-archive/README.md` zusätzlich aktualisiert, damit
Benutzung + Ablauf dem tatsächlichen Stand entsprechen (Portfolio-Skript, isolierter
Medien-Unterordner, Entwurf statt `noindex`).

## 15. Admin-Vorschauseite "Fachbereichsübersicht" (2026-09-11)

Die 20 „leicht lesbaren" Entwurfsseiten hingen strukturell als Kind-Seiten der
echten **Lehrkräfte**-Seite (ID 222) – unschön vermischt mit deren echten
Unterseiten (Sekretariat, Schulseelsorge, Schulleitung). Saubere Trennung:

* Neue Seite **„Fachbereichsübersicht"** (ID 1653, Slug `fachbereichsuebersicht`,
  unter „Über die Schule"), Template `template-fachbereiche.php` (dieselbe
  Karten-Grid-Vorlage wie die Lehrkräfte-Seite selbst nutzt).
* Zugriff auf **nur Administratoren** beschränkt (Meta `sg_allowed_roles`,
  siehe `MetroStyle/functions/page-access.php`) – andere Besucher sehen einen
  „geschützt"-Hinweis, keine Inhalte.
* Alle 20 Entwurfsseiten von Parent 222 auf Parent 1653 umgehängt – die echte
  Lehrkräfte-Seite hat jetzt wieder nur ihre echten Kinder.
* `template-fachbereiche.php` zeigt Kind-Seiten jetzt auch im Entwurfsstatus,
  wenn der Betrachter `edit_pages` darf (rotes „Entwurf"-Badge auf der Karte,
  Link führt auf die Preview statt den Permalink) – für normale Besucher
  unverändert nur veröffentlichte Kinder.
* Hauptmenü-Eintrag „Fachbereichsübersicht (Entwurf)" unter „Über die Schule"
  (db_id 1654), damit ein Administrator beim Durchklicken der Seite darauf
  stößt, ohne die URL zu kennen.

Verifiziert: anonym → 200 mit „Dieser Bereich ist geschützt", keine Karten.
Als Administrator (per `wp eval --user=`) → alle 20 Karten + Entwurf-Badges
korrekt gerendert.
