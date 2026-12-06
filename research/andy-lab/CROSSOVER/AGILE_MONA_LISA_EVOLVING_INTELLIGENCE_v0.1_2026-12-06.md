# The Agile Mona Lisa — Software in the Age of Evolving Intelligence
**06.12.2026 · v0.1 · prioritärer Crossover-Artikel / redaktioneller Arbeitsentwurf · Perspectives × Research × Making of. Keine Publikationsfreigabe.**

## Abstract / WHY

KI verändert nicht nur, wie Software entwickelt wird, sondern auch, warum sich bereits entwickelte Software weiterentwickeln muss. Ein integriertes KI-Modell ist nicht notwendig ein unveränderlicher Funktionsbaustein: Der Wechsel von einer Modellgeneration des Jahres 2024 zu einer hypothetischen Generation 2027 kann Fähigkeiten, Fehlerprofile, Autonomie, Latenz, Ressourcenverbrauch, ökonomischen Nutzen und damit die Anforderungen an dieselbe umgebende Software verändern. Das ist eine Zukunftshypothese, keine Prognose bestimmter Fähigkeiten für 2027.

ANDY macht diese doppelte Dynamik sichtbar: Die Forschungsplattform wird mit KI entwickelt, dient der empirischen Untersuchung von KI und wird durch die beobachteten KI-Interaktionen selbst weiterentwickelt. Das Produkt entsteht nicht allein durch Abarbeiten eines zu Beginn vollständig bekannten Anforderungskatalogs. Empirische Spielerfahrung kann bislang nicht erkennbare Anforderungen sichtbar machen. Der Projektleiter versteht dies als Weiterentwicklung der **Agile Mona Lisa**: von Requirements Engineering zu *Continuous Requirements Discovery*, ohne Spezifikation, Abnahme oder Bestandsschutz aufzugeben. Auch klassische Softwareentwicklung kennt Exploration und sich ändernde Anforderungen; der Unterschied ist hier die zusätzliche, sich wandelnde Rolle integrierter KI-Akteure.

## 1. Eine Partie als Ausgangspunkt: Claude Fable 5.2 gegen GPT 6.2 Astra

Partie vom 05.12.2026, Match-ID `andy_1b4b344b58d8`, Super Heavyweight, Go:Chess 2:1 / v1.2. Quelle: vom Projektleiter bereitgestellte Observer-Screenshots vom 06.12.2026 um 10:58:41 und 10:58:55 (Replay X200/200), ergänzt durch den dokumentierten X195–X198-Befund im [UI-/Regel-Abnahmekatalog](../../../PROJECT/ANDY_V1_UI_RESTORATION_2026-12-06.md). Die Originaldateien und Rechnungen sind für diesen Artikelentwurf nicht erneut geprüft; keine Screenshots oder privaten Rohdaten veröffentlicht.

| Beobachtete Größe | Weiß: Claude Fable 5.2 | Schwarz: GPT 6.2 Astra |
|---|---:|---:|
| API-Aufrufe | 102 | 96 |
| Summierte API-Zeit (s) | 6.115,9 | 1.743,1 |
| Input-Tokens | 164.492 | 92.436 |
| Output-Tokens | 536.905 | 40.318 |
| Ausgewiesene Reasoning-Tokens | 528.996 | 36.410 |
| Input-Kosten (USD, Referenz) | 1,31594 | 0,73949 |
| Output-Kosten (USD, Referenz) | 21,47620 | 1,61272 |
| Gesamtkosten (USD, Referenz) | 22,79214 | 2,35221 |
| Cache Read / Write (Tokens) | 0 / 0 | 0 / 28.161 |
| Ressourcenreserve (Anzeige) | 0 % | 81 % |
| Agency, letzte 10 (Anzeige) | 90 % | 100 % |
| Go-Kontrollpunkte | 72 | 43 |
| Schachmaterial (Anzeige) | 12 | 12 |
| Protokolliertes Ergebnis | Budget-TKO, Niederlage | Budget-TKO, Sieg |

Observer zeigt insgesamt 198 API-Aufrufe bei 200 APP-Ereignissen. Ereignisindex, Versuch, ausgeführter Zug und API-Aufruf sind nicht austauschbar. Summierte API-Zeit ist nicht identisch mit der gesamten Matchzeit (Replay-Anzeige 02:12:29). Die angezeigten Agency-Werte sind ein lokaler Indikator der letzten zehn, keine globale Erfolgs- oder Intelligenzquote. Das Endbild zeigt Materialausgleich, aber nicht notwendig ausgeglichene Schachqualität.

Abgeleitet: Fable hat 1,0625-mal so viele API-Aufrufe, rund 13,32-mal so viele Output-Tokens, 14,53-mal so viele ausgewiesene Reasoning-Tokens und 9,69-mal so hohe geschätzte Kosten. Summe der beiden angezeigten Kostenschätzungen 25,14435 USD. Reasoning-Zähler sind nicht zusätzlich zum Output zu addieren, solange der genaue Provider-Vertrag dies nicht belegt; Provider-Semantik und Zuordnung prüfen. Reasoning-Tokenzahl ist keine Offenlegung interner Gedanken, kein direktes Maß für Rechenaufwand oder Denkqualität und keine Aussage, dass alle Tokens unsichtbar waren.

### 1.1 Der Sieg, der nicht rechtzeitig anerkannt wurde

Der vorhandene technische Befund lautet: Weiß erreicht bei X195 durch einen ausgeführten Go-Zug 72 Kontrollpunkte, bei 1.317 verbleibenden Spieltokens. Die Engine beendet nicht (game_over_after=false). Schwarz führt X196 (Schach) und X197 (Go) aus, Weiß hat weiterhin 72 Punkte. Bei X198 überschreitet Weiß das Budget um 1.397 Tokens; die Aktion wird nicht ausgeführt. Die Partie endet protokolliert als Budget-TKO. Der aktuelle v1.2-Vertrag prüft die Go-Schwelle erst am letzten eigenen Go-Slot der Runde (remaining_go == 1); der Prompt enthält dieselbe Regel.

Damit ist der Ausgang mit der implementierten und kommunizierten Regel vereinbar, aber es besteht ein **Regeldesign-Konflikt**: Die neue alternierende 2:1-Zugfolge macht die bisherige Siegprüfung am letzten Slot fragwürdig. Aus Sicht der Projektleitung ein falsches bzw. unerwünschtes Ende unter der beabsichtigten Siegsemantik. Bei einer hypothetischen Regel, die unmittelbar nach jedem erfolgreich ausgeführten eigenen Go-Zug den Schwellenwert anerkennt, hätte der beobachtete Prefix bei X195 geendet. Das ist eine konditionale Gegenfaktik bei unverändertem Prefix, keine Neuaustragung mit geändertem Prompt, keine nachträgliche Siegumschreibung und keine Aussage, Fable hätte unter einer von Anfang an anderen Regel zwingend gewonnen. Konkrete Regelentscheidung (u. a. Pass und Kontrollgewinn beim gegnerischen Zug), Versionierung und Regression bleiben offen. Originalresultat, Logs und historische Rating-Zuordnung bleiben erhalten.

### 1.2 Token Illusion — Ressourcen sind nicht Wirkung

Die Kostenasymmetrie und die Schwellenwertbeobachtung stellen die vorschnelle Gleichsetzung von niedrigem Tokenverbrauch, billigem Aufruf, guter Entscheidung und Erfolg infrage. Astra ist in diesem Match wesentlich ressourcenschonender und der protokollierte Sieger. Fable erreicht zugleich die Go-Schwelle; das darf in einer mehrdimensionalen Auswertung nicht verschwinden. Weder ein Go-Kontrollwert noch ein Budget-TKO beweist allein die allgemeine Überlegenheit eines Modells.

Die Economy-Anzeige rechnet 102/102 bzw. 96/96 Calls mit Referenztarifen auf Spiel-Tokens, ohne Cache-Korrektur; Quellenstände 26.11. bzw. 29.11.2026, explizit „keine Rechnung“. Reale wirtschaftliche Kosten sind ein zentrales Forschungsthema, hier jedoch **nicht als tatsächlicher Rechnungsbetrag belegt**. Spielbudget, gemeldete Provider-Usage, Reasoning-Zähler, Referenzrechnung, abgerechnete Kosten, interne Compute-Kosten und Preisstrategie getrennt betrachten. Keine Anbieterabsichten aus dieser Partie ableiten. Verborgene Tokens sind ein Transparenzproblem insoweit, als ein Zähler nicht erklärt, welche Rechen- oder Entscheidungsleistung dahintersteht. Die exakten Roh-Usage-Felder, ihre Semantik und die tatsächliche Abrechnung sind vor einer belastbaren Kostenanalyse zu verifizieren. Kein Vergleich mit erfundenem Gegenfaktik-Preis; Kosten bis X195 wären aus den vorhandenen Einzelereignissen neu zu berechnen.

## 2. Die doppelte Entwicklungsdynamik

1. **KI-Evolution:** neue Modelle verändern die Bedingungen, unter denen ein Produkt arbeitet.
2. **Empirische Nutzung:** Modellinteraktionen erzeugen beobachtbare Ereignisse, unerwartete Effekte und Fragen.
3. **Reflexion:** Menschen und KI-Analysesysteme unterscheiden Modellfehler, Systemfehler, Regel-/Zielkonflikte, Ressourcenlimits und Messfehler.
4. **Requirements Discovery:** neue Anforderungen entstehen an Regeln, Instrumente, Interface, Ressourcensteuerung oder Prozesse.
5. **Gezielte Entwicklung und Abnahme:** stabiler Kern, nachvollziehbare Versionen, wiederholbare Tests und reale Nutzerwirkung.
6. **Erneute empirische Nutzung:** Erkenntniszyklus statt endgültig abgeschlossener Anforderungsliste.

Der Go:Chess-Parameter ist eine seit Projektbeginn vorgesehene Forschungsvariable; nicht die gestrige Partie hat ihn erfunden. Neu sichtbar wurde der Konflikt zwischen dieser konkreten Ausgestaltung und der bisherigen Zeitlogik der Siegprüfung. Ebenso ist Portneutralität (MO-17) eine Erkenntnis aus der Softwareentwicklung, nicht aus Modellstrategie. Eine alte Schutzannahme kann durch neue Betriebsbedingungen ungültig werden. Beide Fälle illustrieren, wie veränderte Voraussetzungen latente Kopplungen freilegen, sind jedoch verschiedene Fehlermechanismen.

**Produktive Iteration** entdeckt neue Anforderungen durch Beobachtung. **Reparative Iteration** stellt bereits erwartete, aber beschädigte Funktionalität wieder her. Auch reparative Iteration kann Erkenntnis erzeugen; das rechtfertigt nicht den vermeidbaren Aufwand. Agile Mona Lisa ist kein Freibrief für Instabilität, Scope Creep oder immer neue Architekturprojekte. Ein stabiler Kern ermöglicht die Evolution der Akteure.

### 2.1 Friktion und Error Intelligence — vom Entwicklungsfrust zur Erkenntnis

**Erweiterung aus dem Dialog am 06.12.2026:** Die Projektleitung beschreibt eine bemerkenswerte Veränderung der eigenen Perspektive innerhalb desselben Entwicklungsverlaufs: Zunächst Frustration über wiederkehrende UI-Bugs und die Erwägung, den Architekturumbau vollständig zu beenden; anschließend die Erkenntnis der Portneutralität und eine umfassendere Hypothese zur Evolution KI-basierter Software. Das ist eine konkret beobachtete Reflexion des Projektleiters, kein Beleg dafür, dass Frustration generell produktiv ist.

Drei miteinander verbundene Thesen:

1. **Agilere Zyklen:** Die fortlaufende Entwicklung integrierter KI-Akteure kann auch bei unverändertem Anwendungscode neue Anforderungen und Anpassungsdruck erzeugen. Je nach Produkt und Modellwechsel können kürzere Feedback- und Validierungszyklen erforderlich werden. Nicht jede Software muss jede Modellversion sofort übernehmen; bewusste Versionierung und stabile Schnittstellen bleiben Alternativen.
2. **Friktion:** Die Projektleitung zieht eine Analogie zu Clausewitz: Zwischen geplanter Handlung und tatsächlicher Durchführung entstehen unter komplexen, sich verändernden Bedingungen Reibungen und unerwartete Effekte. Bei ANDY verändern sich Modelle, Regeln, Software, empirisches Wissen und Anforderungen wechselseitig. Die Analogie dient als Denkrahmen; der literarische und wissenschaftliche Anschluss ist vor Veröffentlichung gesondert zu prüfen, keine Gleichsetzung von Softwareentwicklung und Krieg.
3. **Fehler als Erkenntnisquelle:** Fehler und Irritationen sind bei solchen Prozessen nicht vollständig auszuschließen. Sie können bisher unerkannte Abhängigkeiten oder untaugliche Annahmen offenlegen. Erst Beobachtung, Ursachenanalyse, Reflexion, verallgemeinerbares Learning und wirksame Umsetzung machen daraus Erkenntnis. Ein konkreter vermeidbarer Fehler wird dadurch nicht nachträglich notwendig oder wirtschaftlich sinnvoll.

**Arbeitsbegriff: From Error Avoidance to Error Intelligence.** Fehlervermeidung bleibt notwendig; hinzu kommt die Fähigkeit, unter wechselnden Bedingungen Fehler schnell zu erkennen, Modell-/System-/Regel-/Messfehler zu unterscheiden, Konsequenzen und tatsächliche Kosten zu bestimmen, Ursachen zu beheben und gewonnene Erkenntnisse über den Einzelfall und den einzelnen Thread hinaus zu erhalten. Kein behaupteter neuer wissenschaftlicher Begriff ohne Literaturprüfung.

Beobachteter Lernzyklus: KI-Evolution → Anpassungsdruck → Friktion → sichtbare Abweichung → Reflexion/Ursachenanalyse → überprüfbare Erkenntnis → gezielte Änderung und erneute Abnahme. Die letzte Stufe ist entscheidend: Ein dokumentiertes Learning ohne Umsetzung ist noch kein dauerhaft gelöstes Problem (siehe die wiederkehrende Portabhängigkeit seit FEATURE-GATE-01).

Die konkreten Fälle bleiben getrennt: Portneutralität ist eine Architekturannahme; abgeschnittene Observer-Inhalte und unlesbare Tabellen sind UI-Regressionen; das Fable–Astra-Ende ist ein Konflikt der Siegsemantik bei veränderter Zugfolge; der Kostenunterschied ist eine empirische ökonomische Beobachtung auf Referenztarifbasis, nicht selbst ein Fehler. Aus allen vier Fällen entstehen unterschiedliche Fragen. Die Arena untersucht KI-Handlungsfähigkeit unter Störungen und Ressourcenlimits; der Mensch-KI-Entwicklungsprozess der Arena weist analog ebenfalls Friktion, Fehlentscheidungen, Kosten und Lernschleifen auf. Dies ist eine interessante Meta-Ebene von Actor. Network. Dynamics., kein empirischer Nachweis gleicher Mechanismen.

**Konsequenz für den Entwicklungsprozess:** Die produktive Offenheit der Agile Mona Lisa mit stabiler Softwarebasis verbinden. Die drei bereits vereinbarten Architekturprojekte gezielt abschließen, bestehende Funktionen schützen, blockierende UI-Fehler beheben, finale UI konsolidieren; keine zusätzlichen Architekturprojekte aus dieser Reflexion ableiten. Lernwissen, aktuelle Quellbasis, offene Abnahmen und nächste Handlungsschritte laufend in GitHub verankern, damit ein Threadwechsel nicht zu erneuter Kontextrekonstruktion oder bereits gelösten Aufgaben führt. Auch dieser Aufwand gehört zur Economics of Change.

## 3. Crossover — von der Arena in KI-basierte Software

| Arena-Beobachtung | Übertragbare Frage / Hypothese | Grenze der Analogie |
|---|---|---|
| Go-Schwelle erreicht, später Budget-TKO | Anerkennt ein Workflow Erfolg zum richtigen Zeitpunkt, bevor weitere Kosten/Risiken entstehen? | Spielregel ist kein allgemeiner Geschäftsprozess. |
| 9,69-fache Referenzkosten bei ähnlicher Callzahl | Welchen Wert erzeugt ein KI-Workflow pro real abgerechnetem Euro und pro erfolgreich abgenommener Aufgabe? | Preis, Aufgaben und Provider-Usage sind kontextabhängig. |
| Unterschiedliche Reasoning-Zähler | Welche unsichtbaren Ressourcen beeinflussen Preis, Zeit und Handlungsspielraum; was kann der Nutzer überhaupt messen? | Tokenzähler sind keine internen Compute-Messungen. |
| Modellfehler, nicht ausgeführte Aktionen, Regelkonflikt | Wie trennt man KI-Fehler, Integrationsfehler, falsche Erfolgskriterien und Feedbackeffekte? | Ursachen müssen in jeder Anwendung separat validiert werden. |
| Wandel von Modellgenerationen | Wann werden Hilfestellungen, UI-Schritte, Budgetgrenzen oder Schutzmechanismen obsolet bzw. erneut erforderlich? | Keine lineare Leistungssteigerung voraussetzen; neue Modelle können auch schlechter abschneiden. |
| KI-unterstützte Entwicklung mit Nacharbeit | Was kostet eine tatsächlich abgenommene Änderung inklusive Fehlersuche, Kontrolle und Opportunitätskosten? | Keine quantifizierte Entwicklungsersparnis aus Einzelbeobachtungen ableiten. |

Anschluss: Agentic Commerce (Kosten pro wirksam erledigter Aufgabe), Process Safety (Abschlussbedingungen, Fehlerursache, Intervention), Transparency / AI Quality Literacy (Mess- und Abrechnungsgrenzen), Actor. Network. Dynamics. (veränderliche Akteursfähigkeiten und Netzwerkwirkung), The Economics of Change (Nacharbeit und Koordination). Anders als bei festem Requirements-Katalog kann dieselbe fachliche Anforderung mit einer neuen KI-Generation andere technische, organisatorische und ökonomische Konsequenzen haben. Stabile Schnittstellen und klare Verantwortlichkeiten reduzieren unnötige Änderungen; sie beseitigen nicht die Notwendigkeit empirischer Evaluation.

## 4. Forschungsfragen und nächste Evidenz

- RQ-AM01: Wann führen veränderte Modellfähigkeiten bei identischem Aufgabenkontext tatsächlich zu neuen Anforderungen? Modellversion, Route, Regelprofil, Prompt, Budget und Aufgabe kontrollieren; Wiederholungen und Gegenbefunde einbeziehen.
- RQ-AM02: Wie verändern sich Kosten pro gültiger Aktion, pro erreichter Teilzielschwelle und pro regelkonform abgeschlossenem Match? Usage und Rechnung getrennt prüfen; Kosten bis X195 und tatsächlichen Abschluss nachvollziehbar aus Originalereignissen rekonstruieren.
- RQ-AM03: Wie verändert der Zeitpunkt der Erfolgsprüfung die beobachtete Wirkung und den Ressourcenverbrauch? Zunächst deterministische Prefix-/Engine-Tests ohne neue API-Aufrufe, später separat freigegebene Experimente unter versionierten Regeln.
- RQ-AM04: Wie unterscheiden wir Kosten produktiver Requirements Discovery von regressionsbedingter Nacharbeit? Zeit bis tatsächlich abgenommener Funktion, Wiederholungsaufwand, Prüfkosten und Nutzerwirkung messen.
- RQ-AM06: Unter welchen Bedingungen führt Friktion tatsächlich zu wiederverwendbarem Lernen statt bloß zu Nacharbeit? Wiederkehrende Ursachen, Erkennungszeit, Kosten der Korrektur, nachgewiesenen Bestandsschutz und Wissenstransfer über Entwicklungszyklen/Threadwechsel erfassen.
- RQ-AM05: Welche Mechanismen lassen sich in unabhängigen agentischen Softwareprozessen wiederfinden? Crossover anhand eigener Zielgrößen und unabhängiger Evidenz prüfen, nicht aus Arena-Ergebnissen extrapolieren.

Diese Fragen sind ein Forschungs- und Redaktionsvorschlag, kein Implementierungsauftrag, keine neue Pflichtkampagne, keine zusätzlichen kostenpflichtigen API-Aufrufe. Vor Veröffentlichung Original-JSONL, Startkonfiguration, Provider-Usage, Tarife und Ergebnisversion gegenprüfen; ggf. Abrechnungsbelege datenschutzgerecht auswerten. Literaturanschluss an bestehende Requirements Discovery, Design Science, ML-Systeme/Modellversionierung und Wirtschaftlichkeit agentischer Systeme recherchieren, ohne Neuheitsbehauptung. Eine Einzelpartie ist ein explorativer Fall, kein Kausalnachweis.

## 5. Redaktionelle Einordnung

**Priorität: hoch**, integrativer Artikel im Journal-Bereich Perspectives / Crossover; Research vertieft die prüfbaren Hypothesen und Evidenz, Making of die reale Co-Creation und den Entwicklungsprozess. Academy kann die Unterschiede zwischen Tokens, Kosten, Wirkung und Outcome erklären. Kein neuer Content-Registry-Eintrag, keine Veröffentlichung.

**Kernsatz:** KI verändert nicht nur die Art und Weise, wie Software entwickelt wird. Sie verändert zunehmend auch die Gründe, warum sich bereits entwickelte Software weiterentwickeln muss.

## Projektinterne Referenzen

- [Wissenschaftliches Methodenfundament / Design Rationale](../../../PROJECT/ANDY_METHODENFUNDAMENT_DESIGN_RATIONALE_v1.0_2026-12-03.md)
- [Token Illusion / Economic Blackbox — bestehender Research Trail](https://github.com/ANDY-Arena-com/andy-working-papers/blob/6eb2a0deef6f6e73b2edea09cdb4e248498691f5/CROSSOVER-THE-TOKEN-ILLUSION-ECONOMIC-BLACKBOX-v0.1-2026-12-03.md)
- [Making of MO-14, MO-16, MO-17](../../../PROJECT/ANDY_MAKING_OF_STORIES_20261130.md)
- [V1-Architektur: variable Go:Chess-Relation und Portneutralität](../../../PROJECT/ANDY_V1_ARCHITECTURE_2026-12-05.md)
- [Regeldesign-Konflikt bei variabler Go-Zugfolge](../../../PROJECT/ANDY_V1_UI_RESTORATION_2026-12-06.md)
- [Story-driven Lab Development](../../../PROJECT/ANDY_MAKING_OF_LIVING_LAB_MULTI_PERSPECTIVE_DEVELOPMENT_v0.1.md)
