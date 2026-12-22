---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer "Zwei deutsche Staaten und die Einheit" (lernapps/apps#527), Strang `geschichte/nachkriegszeit`, Deutschland 1949–1990. Sprachen de und en, beide vollständig. Anrede „du“ / „you“. Keine Klassenstufe in Texten.

## Curriculum

Gemeinsame Inhaltsbereiche der Länder, Grundlage Kerncurriculum Hessen Sek I Geschichte (mit LehrplanPLUS Bayern, Kernlehrplan NRW), laut Lernlandkarte https://lernapps.net/apps/map/geschichte.json. Die Lernlandkarte wird hier nicht geändert.

## Competencies

Je Seite eine Kompetenz der Karte (`competencies` in der Seitendatei). Kapitel `westen`: marktwirtschaft-und-planwirtschaft (`markt-plan`), wirtschaftswunder, aufarbeitung-der-ns-zeit, 68er-bewegung. Kapitel `ddr`: sed-diktatur, aufstand-17-juni-1953, mauerbau-1961, alltag-in-der-ddr. Kapitel `einheit`: entspannungspolitik, umbruch-in-osteuropa, friedliche-revolution, wiedervereinigung. Jedes Kapitel beginnt mit einer Sammel-Wiederholung `das-brauchst-du` (`recap`) der Kompetenzen aus anderen Explainern.

## Content structure

Seite: Abschnitte mit festen Ids `einstieg` (Leitfrage und Szene der erfundenen Cousinen), `quelle` (Quelle als `figure` oder `quote` mit Quellenkärtchen als `table` Frage/Antwort: Was? Wer? Wann? Für wen? Warum? Überrest oder Tradition?), `erklaerung`, `uebung` (mindestens vier Übungen verschiedener Art, die letzte beantwortet die Leitfrage). Ost- und Westsicht stehen nebeneinander; SED- und Stasi-Quellen haben ihr eigenes Kärtchen. Die Vergleichstabelle Ost – West wächst von Seite zu Seite (Wirtschaft, Politik, Alltag, Jugend).
Dateien: `src/app.yaml`, `src/<kapitel>/chapter.yaml`, `src/<kapitel>/<seite>.yaml`. Kartendaten in `src/data/`. Bilder in `src/images/`.

## Terminology

Katrin (Westen) und Anke (Osten) sind erfundene Cousinen und werden im Text so genannt. Echte Menschen sprechen nur mit Worten aus Quellen. Begriffe: Bundesrepublik, DDR, SED, Stasi (Ministerium für Staatssicherheit), Friedliche Revolution. „Mauer“ steht in Anführungszeichen nie als SED-Wort; „antifaschistischer Schutzwall“ nur als Zitat der SED und erklärt. Ein Glossarbegriff (`definition`) steht in der App nur einmal.

## Exercise patterns

Keine trivialen Übungen: Falsche Optionen sind typische Fehlvorstellungen und gleich lang. `ordering` ohne Zahlen in den Optionen. Muster: (1) Quelle einordnen (`single-choice`, Quelle im Text), (2) Aussagen zum Begriff (`multiple-choice`), (3) Begriffe zuordnen (`matching`), (4) Urteil zur Leitfrage (`single-choice`). Beispiel: `src/westen/markt-plan.yaml`, Ids `plakat-einordnen`, `planwirtschaft-folgen`, `begriffe-zuordnen`, `urteil`. Am Ende jedes Kapitels stehen offene Aufgaben (`open-task`) zu Lage und Motiven und dazu, was sich von außen hätte ändern müssen, mit Punkten und Musterantwort. Die App mischt Einfach- und Mehrfachwahl nicht: Die richtigen Optionen stehen auf wechselnden Plätzen, nie alle oben. Wegen der offenen Aufgaben hat jede Seite ein `scope` (de, en), `src/app.yaml` ein `scope` mit `text` und `out`.

## Language

Kurze Sätze, klare Zusammenhänge (weil, deshalb, trotzdem), Motive aller Beteiligten. Tabellen, Karten und Zeitstrahl bekommen einen Satz Kontext. „Darstellung“ steht nur neben einer Quelle. Gleich heißen: „D-Mark“, „Warschauer Pakt“ (Bündnis) und „Warschauer Vertrag“ (1970, mit Polen).

## Figures

Fotos und Dokumente im Original, Nachweis aus der Bilder-Session (Branch `bilder/geschichte`, `geschichte-zwei-deutsche-staaten/nachweis.yaml`) im `figure` mit `source`, `author`, `licence`. Keine Fotos von Maueropfern im Sterben. Komponenten: `ZeitstrahlAnzeige` (G-01) am Kapitelanfang, `KarteAnzeige` (G-02, Daten `deutschland-*`, `osteuropa-*`), `VerlaufskurveAnzeige` (G-04). Kopien aus lernapps/app-templates, Branch `konzepte/geschichte`, mit Herkunft im Dateikopf.

## Component uses

Die erste Seite einer Komponente erklärt in einer kleinen Szene, was man sieht und was man bedienen kann; spätere Seiten nennen nur die Aufgabe. Legende, Orte und Markierungen zeigen nur, was die Seite braucht. Quellenkärtchen: letzte Zeile immer „Überrest oder Tradition?“. Vergleichstabellen heißen „Vergleichstabelle Ost – West: <Thema>“.

| Name | Einführung | Bedienung | Begriffe | Beschriftungen |
|---|---|---|---|---|
| Zeitstrahl (`ZeitstrahlAnzeige`) | `westen/das-brauchst-du` | nur ablesen | Zeitstrahl, Ausschnitt | „Maßstab: großer Zeitstrahl“, „Kapitel n: …“, „Ausschnitt“, „Eingetragen:“, „Davor schon eingetragen:“ |
| Karte (`KarteAnzeige`) | `ddr/mauerbau` (dicker Rand „neu“: `einheit/umbruch-osteuropa`) | Knöpfe wählen den Stand | Karte, Gebiete, Orte | „Stand der Karte“, „Gebiete:“, „Orte:“, „neu“; „Bundesrepublik“, „DDR“ mit je gleicher Farbe, gleichem Muster und Buchstaben (B, D) |
| Kurve (`VerlaufskurveAnzeige`) | `einheit/entspannung` | nur ablesen | Kurve, Einschätzung; Stufen Entspannung, Annäherung, Misstrauen, Krise, Kriegsgefahr | Titel mit „(Einschätzung)“, „Dein Urteil fehlt noch:“ |

## Sources

Wortlaute aus `texte.yaml` der Bilder-Session, genau zitiert und mit Nachweis; keine Zitate aus dem Gedächtnis. Brandts Satz „was zusammengehört“ stammt aus dem SFB-Interview vom 10.11.1989, nicht aus der Rede am Rathaus Schöneberg. „Wer zu spät kommt …“ ist nicht belegt und steht nicht in der App. Ein echtes Zeitzeugeninterview im Wortlaut wurde nicht geliefert; die App lässt Fragen an Zeitzeugen entwickeln.

## Adding a chapter or round

1. Seitendatei `src/<kapitel>/<seite>.yaml` mit `competencies` anlegen, in `pages` der `chapter.yaml` eintragen (neues Kapitel in `chapters` von `src/app.yaml`). 2. Nach dem Muster der Abschnitte Quelle mit Kärtchen, Erklärung, Übungen schreiben, de und en. 3. Bilder und Wortlaute nur mit Nachweis. 4. `npx vp check --fix`, `npx --no -- lernapps check`.

## Rules learned from mistakes

- Ein Text mit „, “ oder „: “ in einer Flow-Map `{ de: …, en: … }` steht in Anführungszeichen.
- Eine Datendatei in `src/data/`, die keine Seite nutzt, lässt den Build scheitern.
- Tabellen mit drei Spalten laufen bei 360 px seitlich über; Quellenkärtchen als zwei Tabellen mit zwei Spalten.
