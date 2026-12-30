# DPDR-Forschungsanalyse — Arbeitsanweisung

## Ziel
Gründliche Forschungsanalyse zur chronischen Depersonalisations- und Derealisationsstörung (DPDR),
mit Schwerpunkt auf Verläufen über 5 Jahre.

**Leitfrage:** Was müsste man verstehen, testen oder kombinieren, damit mehr Betroffene eine deutliche
Besserung oder vollständige Remission erreichen?

Kein Heilversprechen. Erwartet wird die bestmögliche Analyse und mutige, aber überprüfbare Ideen.

## Begriffe, einmal erklärt
- **DPDR** = Depersonalisations-/Derealisationsstörung. Depersonalisation: Gefühl, von sich selbst
  abgetrennt zu sein (eigener Körper, Gefühle, Gedanken wirken fremd oder nicht zugehörig).
  Derealisation: Umwelt wirkt unwirklich, flach, wie hinter Glas oder Nebel.
- **Chronisch** heißt hier: Beschwerden bestehen seit mindestens 2 Jahren weitgehend durchgehend.
  Der Schwerpunkt liegt auf Verläufen ab 5 Jahren.
- **Remission** = weitgehendes Verschwinden der Symptome, nicht nur eine Besserung um einige Punkte
  auf einer Skala. Wo eine Arbeit "Response" (Ansprechen, meist 30 oder 50 Prozent Besserung) meint,
  steht das ausdrücklich dabei.

## Grundregeln, die immer gelten
1. **Keine erfundenen Quellen.** Jede zentrale Aussage bekommt eine Quelle mit DOI oder PMID.
2. **Jede Quelle wird vor dem Zitieren geprüft** (siehe unten). Eine ungeprüfte Quelle wird nicht
   verwendet, auch nicht "vorläufig".
3. **Kennzeichnung jeder zentralen Aussage** mit genau einem der vier Label:
   - `[gut belegt]` — mehrere unabhängige Arbeiten, darunter kontrollierte Studien oder große
     Stichproben, mit übereinstimmendem Ergebnis.
   - `[vorläufig]` — eine Arbeit, kleine Stichprobe, unkontrolliert, oder nur indirekte Hinweise.
   - `[widersprüchlich]` — Arbeiten vergleichbarer Güte kommen zu gegenteiligen Ergebnissen.
   - `[eigene Hypothese]` — Überlegung dieses Projekts, nicht belegt.
   Lieber "unklar" als eine glatte Antwort.
4. **Negative Ergebnisse, Abbruchquoten und methodische Schwächen werden genannt.** Bei kleinen
   Fallserien steht die Fallzahl immer dabei (z. B. "Fallserie, n = 7").
5. **Keine Dosierungen, keine Bezugsquellen, kein Behandlungsplan für eine bestimmte Person.**
   Alles Medizinische steht in BEHANDLUNG.md in der Spalte "nur mit ärztlicher Begleitung".
6. **Deutsch, klare Sprache.** Fachbegriffe werden beim ersten Vorkommen einmal erklärt.
7. **Nie sicherer schreiben, als die Quellen hergeben**, nur damit ein Abschnitt rund klingt.
   Lücken bleiben als Lücke stehen.

## Wie Quellen geprüft werden
Eine Quelle gilt als **geprüft (ja)**, wenn alle fünf Punkte erfüllt sind:
1. **Existenz:** Der Eintrag wurde über PubMed (E-utilities), Europe PMC, Crossref oder OpenAlex
   abgerufen; PMID oder DOI stammen aus dieser Abfrage, nicht aus dem Gedächtnis.
2. **Übereinstimmung:** Die Aussage, für die zitiert wird, steht so im Abstract oder im Volltext.
   Wo nur der Abstract gelesen wurde, steht in QUELLEN.md `Abstract`.
3. **Metadaten:** Jahr, Zeitschrift, Studientyp und Fallzahl stimmen mit dem Datensatz überein.
   Die Fallzahl stammt aus der Arbeit selbst, nicht aus einer Zitierung durch Dritte.
4. **Status:** Kein Retraction-, Erratum- oder Expression-of-Concern-Vermerk, der die zitierte
   Aussage betrifft. Zurückgezogene Arbeiten werden nur als zurückgezogen erwähnt, nie als Beleg.
5. **Reichweite:** Die Aussage geht nicht über das hinaus, was Design und Stichprobe tragen
   (eine Querschnittsstudie belegt keine Ursache, eine Fallserie keine Wirksamkeit).

Scheitert einer der Punkte, steht in QUELLEN.md `nein` mit Grund, und die Quelle wird nicht zitiert.

## Aufbau
| Datei | Inhalt |
|---|---|
| CLAUDE.md | Ziel, Grundregeln, Aufbau, Quellenprüfung (diese Datei) |
| QUELLEN.md | eine Zeile je Quelle: PMID/DOI, Studientyp, Fallzahl, Jahr, Abstract oder Volltext, Prüfung bestanden |
| WISSEN.md | Teil 1 — Stand des Wissens |
| BEHANDLUNG.md | Teil 2 — Übersicht der Behandlungen |
| LUECKEN.md | Teil 3 — Forschungslücken |
| IDEEN.md | Teil 4 — neue Hypothesen und Konzepte |
| KRITIK.md | Teil 5 — Gutachterurteil zu jeder Idee |
| PRAXIS.md | Teil 6 — praktischer Nutzen |
| BACKLOG.md | kleine Rechercheaufgaben mit prüfbarem Kriterium für "fertig" |
| STATUS.md | Morgenbericht und aktueller Stand |
| FRAGEN.md | Entscheidungen, die nur der Auftraggeber treffen kann |
| SICHERHEIT.md | Ansätze mit bekanntem Risiko einer Verschlechterung, Vorgehen in einer Krise |

## Arbeitsweise in der Nacht
1. Zuerst CLAUDE.md, STATUS.md, FRAGEN.md, QUELLEN.md, BACKLOG.md lesen.
2. Reihenfolge: (1) falsche oder ungeprüfte Quellen, (2) widerlegte oder überholte Aussagen,
   (3) oberste offene Aufgabe im BACKLOG.
3. Reihenfolge der Teile: Teil 2 vollständig, dann Teil 3, dann Teil 4, dann Teil 6.
   Teil 5 läuft bei jeder Idee mit: eine Idee ohne Gutachterurteil gilt als nicht fertig.
4. Nach jeder Aufgabe: Quellen prüfen, QUELLEN.md und betroffene Datei aktualisieren, committen,
   oben in STATUS.md den Morgenbericht (höchstens 10 Zeilen) schreiben, darin immer, was ungeprüft ist.
5. Schritte so klein halten, dass bei einem Abbruch höchstens eine Aufgabe verloren geht.
   Vor jeder Aufgabe in STATUS.md notieren, woran gearbeitet wird.
6. Unter 10 offenen Aufgaben im BACKLOG: neue ergänzen. Nach 3 vergeblichen Versuchen:
   als blockiert markieren und weiter.
7. Keine Rückfragen, keine neuen Konten, keine Veröffentlichungen, keine Nachrichten an Forschende
   oder Kliniken, keine Ausgaben, keine Dateien löschen. Offene Entscheidungen nach FRAGEN.md.

## Werkzeuge
Abfragen laufen über die Skripte in `werkzeuge/` gegen PubMed E-utilities, Europe PMC, Crossref,
OpenAlex und ClinicalTrials.gov. Zwischenstände der Abfragen liegen außerhalb des Repositorys im
Scratchpad; was zitiert wird, steht in QUELLEN.md.
