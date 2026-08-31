# 🔌 Steingymnasium Klartext

**Klartext** ist ein Lesbarkeits-Assistent für den WordPress-Block-Editor (Gutenberg). Er unterstützt Autorinnen und Autoren der Schulwebsite dabei, verständliche Texte zu schreiben – direkt beim Tippen, ohne externen Dienst und ohne API-Schlüssel.

Das Plugin ist die dauerhafte Antwort auf die einmalige [[Lesbarkeits-Analyse|Walkthrough-Documentation]] vor dem Go-Live: Statt Seiten nachträglich per Hand zu prüfen, sieht man die Kennzahlen künftig live im Editor.

| | |
| :--- | :--- |
| **Ort im Repo** | [`steingymnasium-klartext/`](https://github.com/steingymnasium/webiste/tree/main/steingymnasium-klartext) |
| **Aufruf** | Block-Editor → Symbol *ABC-Häkchen* oben rechts → Seitenleiste **Klartext** |
| **Einstellungen** | *Einstellungen → Klartext* |
| **Build** | keiner – reines `wp.*`-Global-Script (wie der Theme-Block *Design-Box*) |

## 🧠 Regelbasierter Kern (läuft komplett im Browser)

Kein Datenversand, keine Abhängigkeit. Basis: `assets/lib/analyze.js`.

**Kennzahlen (live):**
* Deutscher **Flesch-Reading-Ease nach Amstad** – `FRE = 180 − ASL − 58,5 × ASW`
* **Wiener Sachtextformel** (Schulstufen-Skala)
* Ø Wörter/Satz, Ø Silben/Wort, Wörter gesamt
* Einstellbarer Zielwert (Standard **55**) mit Ampel und nicht-blockierender Prüfung vor dem Veröffentlichen.

**Satzgenaue Befunde** – jeder mit konkretem Tipp:

| Befund | Auslöser (vereinfacht) |
| :--- | :--- |
| Langer Satz | ≥ 20 Wörter (schwer ab 30) |
| Passiv | „werden/wurde …" + Partizip |
| Nominalstil | ≥ 3 Substantive auf -ung/-heit/-keit/-tion je Satz |
| Umständliche Wendung | „im Rahmen von", „unter Berücksichtigung der", „aufgrund der Tatsache, dass" … |
| Schachtelsatz | ≥ 3 Kommas oder ≥ 2 Nebensatz-Einleiter |
| Füllwörter | „eigentlich", „quasi", „natürlich" … |
| Anglizismus | mit deutscher Entsprechung |
| Bandwurmwort | ≥ 18 Zeichen |
| Gleiche Satzanfänge | 3 Sätze in Folge |
| Perfekt-Häufung | ≥ 50 % der Sätze im Perfekt |

Betroffene Absätze werden im Editor **farbig hinterlegt** (gelb = auffällig, rot = schwer lesbar); ein Klick in der Seitenleiste springt zur Stelle. Jede Regel lässt sich einzeln abschalten.

## ✨ Optional: Browser-KI (Chrome / Edge)

Stellt der Browser eine eingebaute KI bereit (**Gemini Nano**, Prompt-/Rewriter-API), erscheint pro Befund ein Knopf **„✨ Vorschlag"**, der den Satz **lokal** umformuliert – kein Schlüssel, kein Datenversand. In anderen Browsern bleibt der Knopf unsichtbar. Ein-/ausschaltbar in den Einstellungen.

## 🔤 Optional: LanguageTool

Ein **manueller** Knopf in der Seitenleiste schickt den Beitragstext an eine LanguageTool-Instanz und zeigt zusätzliche Stil-/Grammatikhinweise.

* **Standard-Endpoint:** `https://api.languagetool.org/v2/check` (öffentliche API)
* **Datenschutz:** Bei der öffentlichen API sieht der LanguageTool-Server (Deutschland) den geprüften Text. Limit: 20 Anfragen/Minute pro IP, nicht für Dauerbetrieb. Die Seitenleiste zeigt bei öffentlicher API einen Warnhinweis.
* **Empfohlen für den Dauerbetrieb:** eigene LanguageTool-Instanz (Docker) hosten und deren URL im Feld *API-Endpoint* eintragen, z. B. `https://languagetool.intern.example.org/v2/check`. Dann unbegrenzt und ohne externen Datenabfluss.
* Prüftiefe *Standard* oder *picky* (mehr Stilhinweise) einstellbar.

Standardmäßig ist LanguageTool **aus**.

## ⚙️ Einstellungen (Einstellungen → Klartext)

* **Inhaltstypen** – wo die Seitenleiste erscheint (Standard: Beiträge, Seiten)
* **Ziel-Flesch-Wert** – Standard 55
* **Regeln** – zehn Einzelschalter
* **Browser-KI** – Vorschlags-Knopf an/aus
* **LanguageTool** – an/aus, Endpoint-URL, Sprache (de-DE …), Prüftiefe

## 🧪 Tests

```bash
node --test steingymnasium-klartext/tests/analyze.test.mjs
```

Prüft Silbenzählung, Satz-Trennung (Abkürzungen/Zahlen), Passiv-/Nominalstil-/Füllwort-Erkennung und die Flesch-Berechnung (Referenz: der optimierte Chemie-Text landet im verständlichen Bereich).

## 🚀 Release

Push nach `main` → Pipeline **Auto Release** baut `steingymnasium-klartext_vX.Y.Z.zip` als Artefakt. ZIP herunterladen und unter *Plugins → Installieren → Plugin hochladen* einspielen.

## 📌 Grenzen

* Die Silbenzählung ist eine Heuristik (~90 %); die Flesch-Werte weichen dadurch leicht von anderen Tools ab, die Tendenz stimmt.
* Deutscher Flesch bewertet lange Wörter streng – auch einfache Schulsätze liegen oft bei 45–60. Die **Satz-Befunde** sind der eigentliche Hebel zur Verbesserung, nicht die letzte Nachkommastelle des Scores.
