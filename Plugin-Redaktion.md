# ✍️ Plugin: Steingymnasium Redaktion

Erlaubt einer Gruppe von Schüler*innen, gemeinsam mit 1-2 begleitenden
Lehrkräften Beiträge für die Website zu erstellen und zu pflegen.
Schüler*innen schreiben Beiträge (inkl. eigener Bilder) und reichen sie zur
Freigabe ein, veröffentlichen dürfen sie sie nicht selbst.

Repo: [`steingymnasium-redaktion/` im Website-Repo](https://github.com/steingymnasium/webiste/tree/main/steingymnasium-redaktion)

## Warum kein Aufsatz auf einer fremden Lösung, sondern ein eigenes Plugin?

WordPress bringt den Grund-Workflow (Entwurf einreichen → Redakteur*in gibt
frei) über die Rolle **„Mitwirkende*r" (Contributor)** bereits nativ mit.
Drei praktische Lücken hat das Plugin geschlossen, ohne den nativen Ablauf zu
ersetzen:

1. **Bild-Upload:** Die Standardrolle „Mitwirkende*r" darf keine
   Mediendateien hochladen. Die eigene Rolle **`sgr_schueler`** (Kopie von
   Contributor) bekommt zusätzlich `upload_files` – nur für
   Redaktionsmitglieder, nicht für jeden künftigen Contributor sitesweit.
2. **Keine Benachrichtigung:** WordPress-Core verschickt anders als bei
   Kommentaren **keine Mail**, wenn ein Beitrag zur Prüfung eingereicht wird.
   Das Plugin schickt den Betreuer*innen bei Einreichung eine Mail mit
   direktem Bearbeiten-Link, und der Autor*in eine Mail, sobald ihr Beitrag
   veröffentlicht wurde.
3. **Freigabe-Kreis:** Ohne Einschränkung dürfte *jede* Lehrkraft mit der
   (sitesweiten) Redakteur*in-Rolle jeden Redaktionsbeitrag freigeben – laut
   [[M365 Single Sign-On|Plugin-SSO]]s Rollen-Logik bekommt praktisch jede Lehrkraft
   beim ersten Login automatisch diese Rolle. Redaktionsbeiträge (erkannt an
   der eigenen Kategorie **„Schülerredaktion"**) dürfen deshalb nur von den
   unter *Einstellungen → Redaktion* eingetragenen Betreuer*innen (oder
   Administrator*innen) bearbeitet/veröffentlicht werden. Andere
   Redakteur*innen sehen die Beiträge weiterhin in der Beitragsliste
   (lesbar), können sie aber nicht bearbeiten oder freigeben. Alles
   außerhalb dieser Kategorie ist von der Einschränkung komplett unberührt –
   die sonstigen Rechte aller Lehrkräfte bleiben unverändert.

## Für Administrator*innen: Redaktion einrichten

Unter **Einstellungen → Redaktion** (nur für Administrator*innen sichtbar):

1. **Betreuende Lehrkräfte** per Dropdown aus bestehenden Redakteur*in-/
   Administrator*in-Konten auswählen (oder per E-Mail-Adresse, falls jemand
   in der Liste fehlt). Bekommen damit automatisch zusätzlich die
   Capability `edit_theme_options` – dürfen also auch die Website-Menüs
   (Design → Menüs, sowie Customizer/Widgets) anpassen, ohne
   Administrator*in zu werden (kein Zugriff auf Theme-Wechsel, den
   Theme-Datei-Editor, Plugins, Benutzer oder Website-Einstellungen).
2. **Redaktionsmitglieder (Schüler*innen)** ebenso per Dropdown – zeigt alle
   über M365-SSO importierten Accounts mit Abonnent*in-Rolle (siehe
   [[M365 Single Sign-On|Plugin-SSO]] – bei Bedarf hilft dort der Knopf „Jetzt
   Nutzer aus M365 synchronisieren", um Accounts vorab anzulegen, statt auf
   den ersten Login zu warten). Setzt die Rolle automatisch auf
   `sgr_schueler`. Ist die gesuchte Person noch nicht in der Liste, per
   E-Mail-Adresse eintragen.

Jemanden aus der Redaktion entfernen: „Entfernen" neben dem Namen – die
Person fällt zurück auf die Rolle „Abonnent*in" (Schüler*innen) bzw. verliert
nur den Betreuer*innen-Status inklusive der Menü-Capability, ihre
Redakteur*in-Rolle bleibt bestehen.

Diese Seite ist bewusst nur für die **Verwaltung** da (wer darf was). Die
offenen Einreichungen selbst stehen an einer eigenen, leichter zu findenden
Stelle – siehe nächster Abschnitt.

## Eigenes Dashboard: offene Einreichungen

Eigener Menüpunkt **„Redaktion"** direkt unter „Beiträge" im Backend-Menü
(mit Zähler-Badge, sobald etwas offen ist) – bewusst getrennt von
*Einstellungen → Redaktion*: hier ist die eigentliche Arbeit der Gruppe, dort
deren Konfiguration.

- **Betreuer*innen/Administrator*innen** sehen dort alle offenen
  Redaktionsbeiträge (mit Autor*in), Klick auf den Titel öffnet den Editor
  zum Redigieren + Veröffentlichen.
- **Redaktions-Schüler*innen** sehen dort nur die eigenen offenen
  Einreichungen (rein informativ, kein Freigabe-Recht – siehe
  „Bekannte Grenze" unten für das Gegenstück: was *andere* Redakteur*innen
  von fremden Einreichungen sehen können).

## Für Redaktions-Schüler*innen: einen Beitrag schreiben

1. Neuer Beitrag wie gewohnt im Backend anlegen (Bilder können normal
   eingebunden werden).
2. Beim ersten Speichern wird automatisch die Kategorie „Schülerredaktion"
   gesetzt – solange noch keine andere Kategorie gewählt wurde. Wird später
   bewusst eine andere Kategorie eingestellt, bleibt das unangetastet.
3. Statt „Veröffentlichen" steht nur „Zur Revision einreichen" zur
   Verfügung. Die Betreuung bekommt dann automatisch eine Mail.

## Für Betreuer*innen: einen Beitrag freigeben

Mail abwarten (oder direkt im Menüpunkt „Redaktion" nachsehen), Beitrag
öffnen, bei Bedarf redigieren, **Veröffentlichen**. Die Autor*in bekommt
danach automatisch eine Mail mit dem Link zum veröffentlichten Beitrag.

## Technik

| | |
| --- | --- |
| Rolle | `sgr_schueler` – Kopie von `contributor` + `upload_files` |
| Kategorie | „Schülerredaktion" (Slug `schuelerredaktion`), Term-ID in der Option `sgr_category_id` gespeichert – überlebt eine spätere Umbenennung |
| Freigabe-Einschränkung | `map_meta_cap`-Filter auf `edit_post`/`publish_post`/`delete_post`, greift nur für Beiträge in der Redaktionskategorie und nur für andere als die eigenen; Administrator*innen sind immer ausgenommen |
| Betreuer*innen-Liste | Option `sgr_betreuer_ids` (Array von User-IDs), verwaltet über *Einstellungen → Redaktion* |
| Menü-Capability | `edit_theme_options` wird Betreuer*innen per `WP_User::add_cap()` individuell gegeben (nicht sitesweit auf die Editor-Rolle) und beim Entfernen per `remove_cap()` wieder entzogen |
| Mail-Versand | `wp_mail()` bei Statuswechsel „pending" (an Betreuung) und „publish" (an Autor*in), via `transition_post_status` |

## Bekannte Grenze

Die Zugriffs-Einschränkung gilt fürs **Bearbeiten/Freigeben/Löschen**, nicht
fürs Lesen: Andere Lehrkräfte mit Redakteur*in-Rolle können einen
eingereichten (noch nicht veröffentlichten) Redaktionsbeitrag in der
Beitragsliste weiterhin sehen und als Vorschau öffnen – sie können ihn nur
nicht bearbeiten oder veröffentlichen. War für den ursprünglichen Bedarf
(Freigabe auf 1-2 Personen begrenzen) nicht relevant, aber gut zu wissen.
