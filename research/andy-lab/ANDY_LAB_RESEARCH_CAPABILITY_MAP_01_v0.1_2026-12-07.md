# ANDY Living Lab — Research Capability Map 01

Stand 07.12.2026 · V0.1 · Vorläufiges Methoden- und Infrastruktur-Audit, keine empirische Beantwortung der Fragen. Ergänzt [Gegenstromprinzip](ANDY_LAB_GEGENSTROM_RESEARCH_LANDSCAPE_v0.1_2026-12-07.md).

## 1. Methode und Vertraulichkeit

Alle 80 Einträge aus vier Originalbeiträgen (drei Modellperspektiven, Qwen zweimal) wurden einzeln manuell auf verfügbare Evidenz, methodische Lücken und wiederverwendbare Fähigkeiten abgebildet. Ähnliche Fragen bleiben separat. Die vollständige Zuordnung, Originalfragen und Herkunft wurden als private Markdown-/JSON-Arbeitsdateien erstellt, nicht auf GitHub abgelegt. Das JSON-Schema ist ein Entwurf, kein implementiertes APP-Importformat. Dieses Dokument enthält ausschließlich aggregierte Methoden- und Architekturinformationen. Keine neuen Modellaufrufe, Experimente oder Veröffentlichung von privater Evidenz.

## 2. Tatsächlicher Prüfstand

Untersucht wurden das bereitgestellte V2.7-Updatepaket und die SQLite-Kopie im Forschungs-Transfer vom 06.12.2026, lesend. SQLite integrity_check ok. Der aktuell installierte MAC1-Code und der aktuelle Workspace waren nicht direkt zugänglich; kein Live-Audit und keine vollständige native Funktionsabnahme. Datenabdeckung zunächst nur auf den verfügbaren Snapshot bezogen, vor logischer Resume-Projektion und fachlichen Ausschlüssen. Nicht-NULL ist keine Garantie für semantische Korrektheit. Roh-Evidenz, tatsächliche Spielzahlen, Fall-IDs und private Forschungsergebnisse werden hier bewusst nicht publiziert.

Beobachtete Felder umfassen Phasen, Aktionen, Ausführung, Fehler, Abschlussgründe, Zustände, protokollierte Begründungen, Budget, Token, Latenz, Modell- und Konfigurationsdaten. Reasoning- und Cache-Token sowie Zeitstempel haben lückenhafte Abdeckung. API-Observation-Dateien und Tarifkarten sind vorhanden; keine vollständige Verknüpfungs- oder Abrechnungsgarantie. Output-Token sind kein Ersatz für unbekannte Reasoning-Token.

### Bereits vorhandene Implementierungsbausteine (V2.7-Quellprüfung)

| Baustein | Funktion und Grenze |
|---|---|
| andy_research_queries | Archiv-Katalog, revisionsgebundene Replay-Lesezugriffe, logische Doctor-Projektion, Competition- und API-Observation-Zugänge |
| andy_rfi_board | Read-only räumliche DSL: Setup-Reihenfolge, Koordinaten, Farbe, Modell, Phase, aggregierte Messgrößen |
| andy_rfi_intelligence | Chart-DSL für lokale Aggregation/Scatter/Table; begrenzter Feld-/Operatorumfang; separate RFI-Telemetrie |
| andy_rfi_observer | Validierte Observer-Bewertungen mit Evidence-Hash; deduplizierte Population, keine beliebigen segmentübergreifenden Joins |
| andy_rfi_crossover | Iterativer Forschungsdialog, lokale Board-/Charts-Aufträge, Anhänge, Retrieval; Abschlussinterpretation separat; API-Schritte kostenpflichtig |
| andy_rfi_match_compare | 1–8 explizite Match-IDs, selektierte Entscheidungsevidenz, parallele unabhängige Analysen, Synthese/Visualisierung; keine SDK-Rohdaten oder Observer-Evidenz im Match-Paket |
| andy_rfi_archive | Lokale Projekte, gespeicherte Untersuchungen, Retrieval |
| Serien-/Engine-/Provider-Komponenten | Vorhandene Ausgangsbasis für kontrollierte Versuche; reproduzierbare Zustands-/Kontextvariation noch nicht als generischer Lab-Vertrag verifiziert |

Kein neuer Query-Motor neben den bestehenden Funktionen. Vor Erweiterungen tatsächliche aktuelle Implementierung inventarisieren, gemeinsame Schnittstellen nutzen.

## 3. Einordnung der 80 Frageeinträge

| Primärer Zugang | Anzahl |
|---|---:|
| L — beobachtbarer Kern lokal untersuchbar | 5 |
| P — vorhandene Evidenz trägt Teiluntersuchung; Zusatzmethodik | 29 |
| E — kontrolliertes Experiment für zentrale Fragestellung erforderlich | 39 |
| M — Meta-Forschung bzw. externe Domänen-/Vergleichsevidenz erforderlich | 7 |
| Summe | 80 |

34 Einträge mit direktem oder partiellem empirischem Zugang. 39 primär experimentell. Klassifikation eines Assistenzmodells anhand der Fragestellung und Snapshot-Inventur, keine validierte Erfolgsquote, keine Aussage über Beweisbarkeit oder statistische Signifikanz. L bezeichnet den beobachtbaren Kern, nicht notwendig sämtliche Aspekte einer Frage; auch dort können Qualitätsreferenzen oder Baselines fehlen. M ist kein Ausschluss aus dem Lab. Vier Antwortläufe sind keine vier unabhängigen Modelle. Neue Daten/Tools können die Einstufung verändern.

## 4. Wiederverwendbare Fähigkeiten (Mehrfachzuordnungen)

| Fähigkeit | Frageeinträge mit Bezug |
|---|---:|
| Generischer Experiment Designer | 63 |
| Zustand, Sequenz und Raum | 28 |
| Identität und Infrastruktur | 24 |
| Begründung, Claim und Prognose | 20 |
| Ressourcen und Profile | 18 |
| Observer und unabhängige Urteile | 16 |
| Fehler und Recovery | 13 |
| Wissens- und Quellenvergleich | 8 |
| Research Economy als expliziter Forschungsgegenstand | 2 |

Mehrfachnennungen: Summe nicht 80. Experiment Designer umfasst auch weiterführende Prüfung partiell untersuchbarer Fragen, nicht 63 sofort ausführbare Versuche. Kostenprotokoll ist für alle Untersuchungen Querschnitt, unabhängig von seiner expliziten Nennung als Forschungsgegenstand. Häufigkeit allein bestimmt keine Entwicklungspriorität.

## 5. Architekturkonsequenz und vorgeschlagene Reihenfolge

1. **LAB-LANDSCAPE-01 / LAB-EVIDENCE-01 / LAB-CROSSMAP-01:** Privates Fragenregister (stabile Herkunfts-ID, Originaltext, Verknüpfungen, Untersuchbarkeit und Erkenntnisstatus getrennt). Gemeinsames read-only Capability-Register über vorhandenen Adaptern: Feldsemantik, Quelle, Einheit, Abdeckung, unterstützte Operatoren, Voraussetzungen, Eignungsgrenzen. Bidirektionale Zuordnung und offene Lücken; keine zweite Spiele-DB, kein teurer KI-Lauf für jede Frage.
2. **LAB-ECONOMY-01:** Kosten als Querschnitt von Anfang an. Bestehende Aufruftelemetrie und Tariflogik wiederverwenden. Vor Start belastbare Schätzung oder unbekannt; danach Input/Output/Reasoning/Cache gemäß Provider-Semantik, Laufzeit, tatsächliche/gemeldete oder tarifbasierte Kosten, Fehler und Wiederholungen. Lokale und API-Arbeit trennen. Keine vermeintlichen Nullkosten bei fehlender Abrechnung. Keine neuen Pflichtfreigabeschleifen; einmalige klare Freigabe des kostenpflichtigen Schritts.
3. **LAB-GAP-01:** Gemeinsame Ereignis-/Zustands- und Sequenzabfragen statt einzelner Forschungs-Features. Drilldown zu Revision/Entscheidung, Vergleich geeigneter Kohorten, Nenner, legale Gelegenheit und Gegenbeispiele, strukturierte Claims und Prognosen. Geeignete lokale Visualisierungen aus der Frage ableiten.
4. **LAB-EXPERIMENT-01:** Generischer Experiment Designer als langfristig besonders breit nutzbares Werkzeug. Historischen oder definierten Ausgangszustand einschließlich nachweisbarer Kontext-/Konfigurationsbedingungen referenzieren. Gezielt einzelne Faktoren variieren (Budget/Effort, Prompt, Format, Provider, Feedback, Gegnerinformation, Kontext), Referenzarm und Wiederholungen, Messziel und Kosten vorab, Ergebnisse getrennt von Originalen archivieren. Zunächst vorhandene Engine-/Bridge-/Serien-Fähigkeiten nutzen; kein Umbau des regulären Spiels. Exakte Reproduktion nur soweit belegbar, sonst rekonstruierte Versuchsanordnung kennzeichnen.
5. Gepaarte Observer-/Judgment-Vergleiche mit unabhängiger Referenz, externe Domänenevidenz und Meta-Forschung über denselben Research-Zyklus. Publisher bleibt separater Prozess, privater Prototyp unverändert.

## 6. Methodische Grenzen und Abnahme

Retrospektive Muster sind keine Kausalbelege; unterschiedliche Regelversionen, Gegner, Provider, Farben, Budgets, Zustände, Unterbrechungen und Stichprobenauswahl kontrollieren. Entscheidungen derselben Partie nicht als unabhängige Stichproben behandeln. Ausführung ist keine strategische Qualität. Dokumentierte Begründung ist kein Zugang zur tatsächlichen internen Ursache. Aufmerksamkeit, Trainingsherkunft, subjektive Zustände und Antwort-Cache-Nutzung nicht aus Proxys behaupten. Nichtbeobachtung einer Fähigkeit ist kein Nachweis ihres Fehlens. Konsens ist keine Wahrheit, Crossover-Analogie keine externe Validierung.

Abnahme anhand verschiedenartiger bislang nicht fest verdrahteter Fragen: lokale räumliche Analyse, zeitliche/Recovery-Sequenz, Begründung–Aktion, kontrollierte Interventionsfrage, externe Crossover- und Meta-Frage. Sichtbare Ergebnisqualität, Evidenzherkunft, transparente Kosten, Fortsetzbarkeit und kein kostenpflichtiger Wiederholungszwang. Vor Umsetzung aktuellen MAC1-Kopie-Stand erfassen, vorhandenen Updateweg und private Workspace-Daten erhalten. Bestehende V1-Architekturfolge, offene Fehler und native Abnahmen bleiben bestehen. Keine APP-Implementierung, kein Release, keine neue empirische Studie mit diesem Dokument.
