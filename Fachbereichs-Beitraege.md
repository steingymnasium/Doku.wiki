# Fachbereichs-Beiträge auf Fach- und Unterseiten

Fachseiten zeigen unten die neuesten Beiträge ihres Fachs. Das ersetzt den alten Shortcode `[recent_posts]`. Live seit 2026-11-01 mit Theme MetroStyle 2.6.25.

## Für Redakteur:innen

1. Beim Beitrag in der Seitenleiste das Fach als Kategorie ankreuzen, zum Beispiel „Französisch“.
2. `Aktuelles` wird automatisch ergänzt und lässt sich bei Fachbeiträgen nicht abwählen. Der Beitrag erscheint also immer auch auf der Startseite.
3. Auf einer Seite den Block **Fachbereichs-Beiträge** einfügen und in der Seitenleiste die Kategorien wählen.

Ohne Beiträge bleibt der Abschnitt auf der Seite ausgeblendet. Im Editor steht dann ein Hinweis.

## Stand

- 23 Fachkategorien (Biologie bis Sport, dazu `austausch` und `delf`).
- Block auf 42 Seiten: 22 veröffentlicht (20 Fachseiten, DELF, Austausch) und 20 ausgeblendete neue Fachseiten.
- Neue Unterseiten unter Französisch: Austausch, Gründe für Französisch, Kurs- und Klassenfahrten.
- Sechs bestehende Beiträge sind Fächern zugeordnet. Ältere Beiträge wurden nicht übernommen.

## Technik

Beschreibung und Migrationsablauf stehen im Repo: [`Doku/fach-beitraege-doku.md`](https://github.com/steingymnasium/webiste/blob/main/Doku/fach-beitraege-doku.md).

## Rollback

Die Sicherungen liegen auf dem Server in `~/.sg-archive`:

- `live-vor-portfolio-20261101-181930.sql`: Stand vor den neuen Unterseiten.
- `live-fach-beitraege-20261101-182050.sql`: Stand vor dem Einsetzen des Blocks.
- `fach-beitraege-20261101-182050.snapshot.json`: Seiteninhalte, für `content-archive/fach-beitraege.sh --rollback <datei>`.
