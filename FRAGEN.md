# FRAGEN — Entscheidungen, die nur der Auftraggeber treffen kann

Offene Punkte werden hier gesammelt, dann geht die Arbeit weiter. Keine Rückfragen im Chat.

## Offen

### F-01 — Soll der Branch `nacht` auf GitHub gesichert werden?
**Sachlage:** Die Sitzungsvorgabe erlaubt das Hochladen nur auf den Branch
`claude/tender-sagan-9uz3gu`. Gearbeitet wird auftragsgemäß auf `nacht`. Der Container dieser
Sitzung wird nach Inaktivität gelöscht; nur Hochgeladenes bleibt erhalten.
**Zwischenlösung, die ich ohne Rückfrage anwende:** Ich lade dieselben Commits zusätzlich auf
`claude/tender-sagan-9uz3gu` hoch, damit die Nachtarbeit nicht verloren geht. `nacht` bleibt der
Arbeitsbranch. Es wird kein Pull Request geöffnet, nichts veröffentlicht.
**Deine Entscheidung:** Soll `nacht` direkt hochgeladen werden? Dann bitte einmal freigeben.

### F-02 — Welches Repository ist das richtige?
**Sachlage:** Die Arbeit liegt in `philippstaufen-arch/Game`. Auf Zuruf wurde zusätzlich
`philippstaufen-arch/hallo` angehängt und geklont (nach `/home/user/hallo`, enthält nur eine
README). Beide Namen passen nicht zum Thema.
**Was ich tue:** Ich arbeite in `Game` weiter, weil das Arbeitsverzeichnis dieser Sitzung dort
liegt und die App nur Dateien von dort anzeigen kann. `hallo` bleibt unberührt.
**Deine Entscheidung:** Soll die Analyse nach `hallo` oder in ein neues Repository mit passendem
Namen umziehen?

### F-03 — Zugang zu Volltexten
**Sachlage:** Geprüft werden kann derzeit, was PubMed, Europe PMC, Crossref, OpenAlex und
ClinicalTrials.gov frei liefern — also Abstracts und Open-Access-Volltexte (PMC). Für
zahlungspflichtige Volltexte habe ich keinen Zugang. Mehrere zentrale Arbeiten sind davon
betroffen, darunter der BMJ-Übersichtsartikel von 2017 (PMID 28336554), der in PubMed nicht
einmal einen Abstract hat.
**Folge:** Aussagen aus solchen Arbeiten bleiben als "Prüfung offen" stehen und werden nicht
zitiert. In QUELLEN.md steht bei jeder Quelle, ob nur der Abstract gelesen wurde.
**Deine Entscheidung:** Hast du über eine Hochschule, eine Bibliothek oder einen Verlag Zugang,
den du bereitstellen möchtest? Ohne Zugang bleibt ein Teil der Literatur ungeprüft.
**Was ich ohne Antwort tue:** Ich nutze konsequent PMC-Volltexte, wo vorhanden, und kennzeichne
den Rest.

### F-04 — Wie weit sollen deutschsprachige und nicht-englische Arbeiten einbezogen werden?
**Sachlage:** Zum Thema liegen russische, japanische und französische Arbeiten vor
(z. B. PMID 33459539, 38127703, 8829288). Ich kann Titel und Abstract lesen, wo einer auf
Englisch vorliegt, aber die Volltexte nicht prüfen.
**Was ich tue:** Ich führe sie nur, wenn ein englischer oder deutscher Abstract vorliegt, und
kennzeichne die Sprache.

### F-05 — Soll die Analyse auf eine bestimmte Situation zugeschnitten werden?
**Sachlage:** Die Grundregeln verbieten einen Behandlungsplan für eine bestimmte Person, und
daran halte ich mich ausnahmslos. Es macht aber einen Unterschied, ob die Analyse eher für
Betroffene, für behandelnde Ärztinnen und Ärzte oder für Forschung geschrieben wird.
**Was ich tue:** Ich schreibe für eine informierte Leserin ohne Fachstudium und halte Teil 6
(PRAXIS.md) ausdrücklich praxisnah, ohne individuelle Empfehlungen.

### F-06 — Unveröffentlichte rTMS-Studie mit 81 Teilnehmenden: nachfragen?
**Sachlage:** Die Registerstudie NCT02476435 (Centre Hospitalier Sainte-Anne, Paris) ist eine
randomisierte, scheinkontrollierte, dreifach verblindete rTMS-Studie am rechten Gyrus angularis
mit **81 tatsächlich eingeschlossenen Personen**, abgeschlossen am 2022-10-10. Es sind **keine
Ergebnisse** im Register hinterlegt, und in PubMed und Europe PMC ist keine Veröffentlichung
auffindbar (Suche nach Zielort, Registernummer und Einrichtung, 2026-12-30). Damit ist die größte
und methodisch beste Behandlungsstudie der gesamten DPDR-Forschung seit über vier Jahren nicht
zugänglich. Zum Vergleich: Die gesamte veröffentlichte Behandlungsliteratur umfasst 300
Teilnehmende (PMID 37431255).
**Was ich nicht tue:** Die Grundregeln verbieten Nachrichten an Forschende oder Kliniken. Ich
schreibe die Studienleitung nicht an.
**Deine Entscheidung:** Möchtest du selbst bei der Studienleitung nach dem Stand der
Veröffentlichung fragen? Das wäre der mit Abstand wirksamste einzelne Schritt, den dieses Projekt
anstoßen kann — mehr als jede weitere Recherche von mir.
**Was ich ohne Antwort tue:** Ich suche in größeren Abständen erneut nach einer Veröffentlichung
und führe den Punkt als Lücke in Teil 3.

## Erledigt
(noch keine)

---

## F-07 — Sekundärauswertung vorhandener Kohortendaten anfragen?

**Worum es geht.** Drei abgeschlossene prospektive Kohorten haben Depersonalisation und
Derealisation über 5 bis 20 Jahre wiederholt erhoben, ohne sie je als Zielgröße auszuwerten:
Chicago Follow-up Study (n = 555, sechs Zeitpunkte über 20 Jahre), McLean-Borderline-Kohorte
(n = 290, zehn Nacherhebungen) und Gutenberg-Gesundheitsstudie (n = 10 422, 5 Jahre). Siehe
LUECKEN L-01.

**Warum das die wichtigste offene Frage nach F-06 ist.** Die Lücke, die dieses Projekt als
gravierendste benannt hat — niemand weiß, wie viele Menschen mit chronischer DPDR wieder gesund
werden —, ließe sich hier **ohne eine einzige neue Teilnehmerin** zumindest teilweise angehen. Eine
neue Inzeptionskohorte bräuchte mindestens fünf Jahre.

**Was geprüft ist.** Die Gutenberg-Arbeit erklärt ausdrücklich, dass der Zugang zur lokalen
Datenbank jederzeit auf Anfrage möglich ist, nach einem mit Ethikkommission und
Datenschutzbeauftragtem abgestimmten Verfahren, und nennt eine Kontaktadresse des Steering
Committee. Bei den beiden anderen Kohorten ist die Angabe mangels freiem Volltext nicht prüfbar.

**Was ich nicht darf.** Nach Regel 12 dieses Projekts sende ich keine Nachrichten an Forschende
oder Einrichtungen. Die Anfrage kann nur der Auftraggeber stellen oder ausdrücklich beauftragen.

**Was ich vorbereiten könnte, wenn gewünscht.** Einen Entwurf der Anfrage samt präziser
Fragestellung, Zielgrößen und der Begründung, warum die Auswertung lohnt — ohne ihn zu versenden.

**Offene Entscheidung:** Soll ich einen solchen Entwurf vorbereiten, und soll die Anfrage gestellt
werden?

---

## F-08 — Sollen die restlichen PsyArXiv-Hosts freigegeben werden?

**Worum es geht.** Für eine einzige fehlende Fallzahl (PMID 38839602) wurden bereits zwei Hosts
freigegeben; die Umleitungskette des Downloads läuft auf einen dritten (`www.psyarxiv.org`, danach
vermutlich `osf.io`). Ich habe dort abgebrochen, statt ein drittes Mal um eine Freigabe zu bitten.

**Warum es über diesen einen Fall hinausgeht.** PsyArXiv ist der zentrale Preprint-Server der
Psychologie. Eine Freigabe würde diese Art von Nachschlagen dauerhaft ermöglichen — allerdings mit
begrenztem Nutzen, weil Preprints in diesem Projekt ohnehin **nicht als Beleg zitiert** werden
(vermerkt bei PPR1074775). Der Nutzen liegt allein im Nachschlagen von Tatsachen wie Fallzahlen zu
Arbeiten, die in ihrer veröffentlichten Fassung kostenpflichtig sind.

**Entscheidung nötig:** freigeben (`www.psyarxiv.org` und `osf.io`) oder dabei belassen, dass solche
Fallzahlen als nicht ermittelbar vermerkt werden. Ohne Entscheidung bleibt es beim Vermerk.