---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: code
prePushFailures: 5
failedChecks: { checks-pass: 5, usable-at-360px: 4 }
---

# Plan: geschichte-zwei-deutsche-staaten, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-21. Explore, Plan, Code, Commit.*

## Goal

<!-- 1–2 sentences: what learners do, what they learn. -->

Lernende (Sekundarstufe I, Geschichte) vergleichen die Bundesrepublik und die DDR 1949–1990 und erklären, wie die Friedliche Revolution 1989 zur Einheit führte. Sie ordnen Quellen ein, vergleichen Ost- und Westsicht und führen am Ende ein Zeitzeugeninterview.


## Key decisions

<!-- One line each: decision and reason. Archetype first. Your own choice without the creator: mark "(guess)". -->

- Archetyp `explainer` (guess): Seiten mit Erklärung, Quellen und Übungen; kein Spiel.
- Strang `geschichte/nachkriegszeit`, 12 Seiten für 12 Kompetenzen, 3 Kapitel + je 1 Sammel-Wiederholung (guess).
- Komponenten nur G-01 (Zeitstrahl je Kapitel), G-02 (Karte Deutschland, Europa) und G-04 (Spannungskurve Ost-West); G-03 nicht, weil das Issue keinen Staatsaufbau verlangt (guess).
- Deutsch und Englisch; Ost- und Westsicht stehen nebeneinander; SED-/Stasi-Quellen mit Kärtchen.
- Kein `scope` in app.yaml (guess): die App hat keine `open-task`, sie folgt keinem fremden Material.


## Notes

<!-- Strand or subject, competencies by chapter (ids), didactic approach, scope, sources and licences, open questions. -->

Strang geschichte/nachkriegszeit. Kompetenzen: Kap. 1 marktwirtschaft-und-planwirtschaft, wirtschaftswunder, aufarbeitung-der-ns-zeit, 68er-bewegung; Kap. 2 sed-diktatur, aufstand-17-juni-1953, mauerbau-1961, alltag-in-der-ddr; Kap. 3 entspannungspolitik, umbruch-in-osteuropa, friedliche-revolution, wiedervereinigung. Recap: doppelte-staatsgruendung, nachkriegsalltag, entnazifizierung, erinnerung-an-den-ns (Kap. 1); totalitaere-diktatur (Kap. 2); kuba-krise (Kap. 3).
Didaktik: Doppelbiografie zweier erfundener Cousinen (Ost/West), Vergleichstabelle Ost-West wächst, Zeitzeugeninterviews als Leitquelle. Quellen: Bilder und Wortlaute über die Bilder-Session (Branch bilder/geschichte); nichts aus dem Gedächtnis zitieren. Umfang: Deutschland 1949–1990; Staatsgründung (#524) und Weltpolitik (#525) nur als Wiederholung. Sprachen: de, en.
Belege: Zahlen und Zitate nur mit Nachweis; sonst weglassen.


## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Auftrag des Orchestrators: autonom bis zum Vorschau-PR, Checkpoints melden statt warten (Bericht gesendet).

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: what learners do in the app, what they learn.
- Learners: subject, school year, prior knowledge.
- Model and focus: an app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
- Hurdles: misconceptions and mistakes of the learners; the creator's examples and experiments.
- Content: who writes it (creator, you, from sources); own material (worksheets, tests).
- Amount: how much content in the first version; what comes later.
- Languages: German only, or German and English. Never English only.
- Look and feel: calm like a worksheet, or like a game (colours, praise, effects); dark mode.
- Terms: the creator's words for the main things in the app, used everywhere.
- Finding the app: what teachers and parents would search for.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Antwort des Orchestrators (Auftraggeber, per send_message, wörtlich): Plan passt. Zwei Punkte: (1) Zeitzeugeninterview am Schluss echt, veröffentlicht, im Wortlaut mit Nachweis; bis zur Lieferung Aufgabe Fragen an Zeitzeugen entwickeln. (2) Erfundene Cousinen sichtbar als erfunden gekennzeichnet.

### Content method

<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->

- Muster je Seite: Szene der Cousine (erfunden) → Leitfrage → Quelle mit Kärtchen → Erklärung → Übungen (Quelle einordnen, Grund nennen, Ost/West-Sicht unterscheiden, `ordering` ohne Zahlen, `matching`).
- Zeitstrahl `ZeitstrahlAnzeige` (Maßstab gross) am Anfang jedes Kapitels; Karte Deutschland (Zonen, Grenze) auf der Mauerseite und der Einheitsseite; Spannungskurve G-04 auf der Entspannungsseite.
- Vergleichstabelle als `table` auf mehreren Seiten (Wirtschaft, Politik, Alltag, Jugend), am Ende Rückblick.
- Bilder aus `src/images/` mit Nachweis (aus nachweis.yaml); Zitate aus texte.yaml.
- Weitere Kapitel: neue Seite in chapter.yaml, gleiche Abschnitts-Ids (einstieg, quelle, erklaerung, uebung).
- Engagement je Seite: Einstieg mit einer Frage zur Szene der Cousine (erfunden) oder zur Quelle; Wechsel Szene, Quelle, Erklärung, Übung; Belohnung: die Vergleichstabelle Ost–West wächst, jedes Kapitel endet mit Rückblick und Urteil zur Leitfrage; Geschichte: Katrin (West) und Anke (Ost), beide erfunden, gestützt auf Quellen.

<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [x] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [x] Load skill `lernapps-explainer`.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Gerüst: app.yaml (strand geschichte/nachkriegszeit, de/en), Komponenten G-01 und G-02 kopieren, Kapitel 1 mit Sammel-Wiederholung und Musterseite Marktwirtschaft und Planwirtschaft (Zeitstrahl, Cousine, Quelle mit Kärtchen, Vergleichstabelle, Übungen).
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [x] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [x] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [ ] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
- [ ] Kapitel 1: Seiten Wirtschaftswunder, Umgang mit der NS-Vergangenheit, 68er-Bewegung.
- [ ] Kapitel 2: Wiederholung und Seiten SED-Diktatur, Aufstand 17. Juni 1953.
- [ ] Kapitel 2: Seiten Mauerbau 1961 (mit Karte) und Alltag in der DDR.
- [ ] Kapitel 3: Wiederholung und Seiten Entspannungspolitik (G-04) und Umbruch in Osteuropa (Karte Europa).
- [ ] Kapitel 3: Seiten Friedliche Revolution, Deutsche Wiedervereinigung mit Rückblick und Zeitzeugeninterview.
- [ ] Glossar, Selbsteinschätzung, Quellen und Bildnachweise, Gegenwartsbezug; Bilder und Wortlaute der Bilder-Session einbauen.
<!-- tasks: pages (6 added): the other pages or screens, after the pattern -->
- [ ] Update the content guide so that it describes the app as built (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [ ] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [ ] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [ ] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
