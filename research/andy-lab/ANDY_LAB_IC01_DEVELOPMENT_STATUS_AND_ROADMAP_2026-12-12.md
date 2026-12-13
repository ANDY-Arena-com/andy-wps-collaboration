# ANDY Living Lab — LAB-IC01: Ist-Stand und Entwicklungsfahrplan
**Stand: 13.12.2026 · v1.7 · Arbeitsstand, keine APP- oder Publikationsfreigabe.**

Operativer Auftrag: [LAB-IC01 #24](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24). Übergeordnete [Roadmap #13](https://github.com/OliverMerx/cair4_andy_game_v3/issues/13). Methodisches Fundament und Forschungsfragen Q01–Q32/T01–T07: [IC01-Konzept v0.2](ANDY_LAB_INTELLIGENCE_CONTINUITY_RESOURCE_DYNAMICS_01_2026-12-12.md). Dieser Status konkretisiert die dortigen Arbeitspakete; die bisherigen Methoden- und Evidenzregeln gelten weiter.

## 1. Auftrag und Leitentscheidung
Maximaler Erkenntnisgewinn bei minimalem Ressourcenaufwand. Vorhandenes Living Lab und seine RFI-Funktionen erweitern, nicht durch eine neue Research-Engine ersetzen. Gegenstromprinzip: Forschungsfragen bestimmen generische Retrieval-Fähigkeiten; neue Fähigkeiten eröffnen weitere Fragen. Ziel: mehrstufige Forschungsdialoge, matchübergreifende Muster, kontrollierte Modell-/Provider-/Observer-Zeitvergleiche und nachvollziehbare Evidence Packages für den Producer.

Keine neue operative Forschungsdatenbank, keine Änderung von Originaldaten, Regeln, Arena-Konten, TKO oder historischer Wertung. Lokale deterministische Vorselektion und Berechnung vor KI-Interpretation; unbekannte Werte nicht zu Null machen. Keine kostenpflichtigen Experimente ohne ausdrückliche Freigabe.

Zuständigkeiten: LAB-IC01 verantwortet lokale Indexierung, Retrieval, Research-Performance und Methodik. VPS und Mehrrechner-Sync sind ausschließlich Aufgabe des anderen Threads; Producer verantwortet Redaktion, Regie, Rendering, Publishing. Serverfähigkeit nur als Architekturziel: konfigurierbare Datenpfade, regenerierbare Indizes, klarer Zugriffskontrakt. Kein Server-/Deployment-Auftrag. Spätere Indexintegration mit Sync hinsichtlich Revisionen, Import, Snapshot-Konsistenz und Freigabe abstimmen.

## 2. Nachgewiesener Ist-Zustand
### Code- und Dateninventur
Übermitteltes Code-/Schema-Inventar stammt trotz Label MAC1 von MAC2 (Projektleitung korrigierte die Provenienz); Benchmark02 auf MAC1 bestätigt identische SHA-256 der sieben erfassten Module queries/replay/board/rfi/observer/inventory/crossover. Keine Aussage über den gesamten Build. Tatsächlicher Code enthält lokale RFI-DSL, lokale Aggregation, kompakte KI-Ergebnisse, logische Archivprojektion. Katalog und Population werden pro Abfrage erneut aufgebaut; Katalog dekodiert Replay-Payloads. Mehrstufiges investigate() sendet bisherigen Dialog/Ergebnisse erneut; Match-Compare überträgt ausgewählte, aber umfangreiche Entscheidungstabellen.

MAC1-Benchmark02 bestätigte den Engpass; der frühere TypeError unter Python 3.9.6 verschwand beim Wechsel auf den ANDY-Interpreter Python 3.12.13. Native Befunde siehe [Quellaudit](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7651288932), [Benchmark01](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7651670966), [Benchmark02](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7655876316). Private Originaldaten, vollständige Berichte und Screenshots bleiben lokal.

### R01 / Benchmark01 — gezielte SQL-Indizes
Native MAC1-Testkopien, ARM64, SQLite 3.54.0, 20 Warm-Cache-Wiederholungen (execute + fetchall), beide quick_check ok, 10/10 Resultate identisch. Kandidaten als Gruppe, keine isolierte Einzelindexwirkung.

| Abfrage | Baseline Median ms | Kandidaten + ANALYZE ms | Faktor |
|---|---:|---:|---:|
| Bestimmter Schachzug | 4.484 | 0.261 | 17.19 |
| Latenz >60 s | 6.394 | 1.982 | 3.23 |
| Nicht ausgeführte Entscheidungen | 7.687 | 4.652 | 1.65 |
| Illegale Schachzüge | 5.363 | 3.491 | 1.54 |
| Alle Entscheidungsmetriken | 23.012 | 17.987 | 1.28 |
| Zwei aufeinanderfolgende eigene Fehlversuche | 16.303 | 15.317 | 1.06 |
| Phasenaggregation | 8.138 | 8.043 | 1.01 |
| Observer identischer Evidenzhash | 0.046 | 0.011 | 4.15 |
| Observer Modellzeitreihe | 0.072 | 0.060 | 1.22 |
| Observer Abdeckung | 0.089 | 0.086 | 1.03 |

Dezimalpunkt. Arena-Speicher +6.58%, Observer +1.89%. Ohne ANALYZE Sequenzabfrage langsamer (26.323 ms), Zugfilter dagegen 18.9x schneller als Baseline. Nicht blind alle Indizes installieren. Physische aktuelle Revisionen, keine vollständige logische Resume-/Refund-/Doctor-Kohorte.

Projektionsvergleich: 493 Kandidaten; volle Replay-Payloads 2,005,935 UTF-8-Bytes vs kompakte positionsbezogene JSON-Projektion 107,278 Bytes (94.65% kleiner, 18.7x Verhältnis). Unterschiedliche Evidenztiefe; Originalkontext nach Bedarf nachladen. Kein gemessener API-Transfer, Token-, Kosten- oder End-to-End-Vorteil.

### R02 / Benchmark02 — echte Research-Pipeline
Native MAC1, ARM64, Python 3.12.13, SQLite 3.53.2; tatsächliches RFI execute(automatic=True), offline, drei Baseline-Wiederholungen je Fall, ein Cache-Paar je Population. 6/6 stabile Abfragen, 3/3 Wiederverwendungsgruppen; Full-/Compact-Hashes und Snapshot gleich, auch bei anschließenden frischen Kontrollen.

| Population | Folgeabfrage bisher Median | Folgeabfrage im experimentellen Cache | Faktor | Zwei Abfragen inkl. Aufbau bisher → experimentell |
|---|---:|---:|---:|---|
| Schach | 2851.79 ms | 7.45 ms | ~383x | 5.733 → 2.859 s (~2.00x) |
| Go | 2857.98 ms | 5.09 ms | ~561x | 5.708 → 2.892 s (~1.97x) |
| Observer | 29.84 ms | 5.37 ms | ~5.56x | 65.80 → 41.79 ms (~1.57x) |

Pro Arena-Abfrage: 88,472 JSON-Dekodierungen, 2 Kataloge, 198 Replay-Ladevorgänge, 199 Revisionsaufrufe. Population/Aufbereitung beansprucht im profilierten Lauf rund 99.7% der Zeit; Aggregation etwa 4.8–7.8 ms. Profiling-Overhead vorhanden. Keine API-/UI-End-to-End-Messung, keine garantierte gemeinsame globale Snapshot-Konsistenz. Folgeabfrage-Faktoren schließen Erstaufbereitung aus; nicht mit Index- oder Projektionsfaktoren multiplizieren. Wiederverwendung ist noch experimentell, nicht produktiv.

### Methodischer Befund für R06
Observer-Research-Population dedupliziert derzeit nach (match_id,event_index,origin,evidence_sha256,model). Für reguläre Statistik sinnvoll; für longitudinale Observer-Drift müssen wiederholte Einzelaufrufe mit Zeit, technischer Modellidentität, Provider, Prompt-/Konfigurationsprovenienz und Originalreferenz erhalten bleiben. Separater read-only Call-Abfragezugang, bestehende Statistik unverändert. V7-Adaptivity-Projektion ist rollierender Mittelwert des Spielkonto-Inkrements über zehn eigene Versuche inklusive Nichtausführung, mit Reset bei Resume/Refund; keine direkte Messung strategischer Adaptivität oder physischen Computes. Ressourcen-Responsivität, operative Korrektur, strategische Anpassung und Wirkung auseinanderhalten. Silent Update, effizientere Inferenz, Routing, Reporting, Glättung, Cache, Preisstrategie/Quersubventionierung sind zu unterscheidende Hypothesen.

## 3. Operativer Fahrplan (Reihenfolge festgelegt)
| Paket | Status 13.12.2026 | Ziel / nächstes Gate |
|---|---|---|
| R01 | Native Ersttests abgeschlossen, T01-Teilscope | Gezielte Indizes belegt; Einzelindex-/Import-/Skalierungstests offen |
| R02 | Native Pipeline-Messung abgeschlossen | Experimentelle Wiederverwendung belegt, kein Release |
| R03 | R03.1–4 native Offline-Gates bestanden; R03.5 nicht integriert | Gemeinsamer Generation-/Lifecycle-Vertrag, freigegebene Basis, Integration und Regression offen |
| R04 | R04.1–4 native Offline-Teilgates bestanden, Integration/Qualität offen | Local Research Retrieval: schmale SQL-Projektionen, gezielte Indizes, FTS5-Benchmark, Treffer/Abdeckung/negative Kontrollen, Originalevidenz bei Bedarf |
| R05 | R05.1–2 native Teilgates bestanden; R05.3 Ressourcenprofil vorbereitet | Pattern Discovery: Event, Sequence, Relationship, Dynamics, Recurrence; lokale Kandidaten, Vergleichs-/Gegenfälle, semantische Prüfung nur gezielt |
| R06 | geplant | Intelligence Continuity: RP-02-Erweiterung, Level/Variability/Responsiveness, Fehler-/Recovery-Kosten, Model/Provider/Observer Drift; kontrollierte Experimente separat freigeben |
| R07 | geplant | Evidence to Production: revisionsgebundene Evidence Packages und Kontextfenster, kein Producer-Rendering im Lab |

R-Nummern bezeichnen Entwicklungsreihenfolge, T-Nummern die Benchmark-Methodik, Q-Nummern Forschungsabfragen. Nicht mit vorhandenen Capability-/Forschungsregister-IDs verwechseln. T02 FTS, T03 Selektions-/Sequenzvergleich, T04 reale API-/Kostenmessung, T05 Wachstum, T06 Import-/Write-/Locklast, T07 Resource Dynamics sind noch nicht vollständig abgenommen. R05.3 ist nächster konkreter Schritt; R03.5 bleibt ein separates gemeinsames Integrationsgate. R05–R07 werden anhand der Ergebnisse präzisiert. Optionale lokale Embeddings erst nach belegtem Bedarf und Qualitätstest.

## 4. R03 — aktuelles Arbeitspaket und Abnahme
Entscheidung: expliziter Cache pro Forschungsauftrag; kein globaler Cache, keine dauerhafte zweite DB. Kompatible Populationen innerhalb des Auftrags einmal laden; neue Aufträge beginnen frisch. Getrennte Populationstypen, getrennte Observer-Provenienz. Datenstand im Ergebnis sichtbar; bei Änderung keine stille Vermischung. Vorhandene Snapshot-ID deckt noch nicht alle Änderungen/Doctor-/Eligibility-/Workspace-Provenienzen ab. Kein Claim einer bereits implementierten vollständigen Invalidierung.

**Historischer erster Testbatch:** ANDY_IC01_R03_VALIDATE.py, SHA256 6b12b8352e0a0c8fbc63cbfb7ca8c56918edd9903b42d72fee8d99908ea9749a (laut [R03-Handoff](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7655972160)). Lokale Arbeitsdatei im Entwicklungsdialog, nicht im Repository. 5/5 synthetische Scope-Selbsttests und Compile-/synthetische Zweifach-Äquivalenz mit Original-execute bestanden. Keine APP-Datei geändert; minimal erweiterte execute-Funktion ausschließlich im Prozessspeicher, sieben bekannte Modulhashes werden geprüft. Zwei gemischte 12-Abfrage-Folgen, Baseline/Kandidat in alternierender Reihenfolge, ohne verschachtelten Profiler, execute+compact, Ergebnis-/Mutationsprüfung außerhalb Timer. Größenproxy kein RAM-Messwert.

Auf ruhender lokaler ANDY-Kopie, außerhalb Spiel/Sync:
```bash
/opt/anaconda3/envs/cair4_env/bin/python ~/Downloads/ANDY_IC01_R03_VALIDATE.py "$PWD" --label MAC1
```
Ergebnis: ANDY_IC01_R03_MAC1_....json in Downloads. **Nativer R03-0.1-Bericht eingegangen: Performance-/Äquivalenz-Gate bestanden.**

Gates vor Integration:
1. Native gemischte Folgen: 100% deterministische Ergebnisgleichheit (Full/Compact, Referenzen, Abdeckung), >=2x lokale Gesamtbeschleunigung als Ziel, nicht als schon erreichter Wert; Baseline und Erstaufbereitung einrechnen.
2. Fehler/Abbruch, neue Aufträge, Parallelität, mutierbare Resultate, Cache-Lebensdauer und realer Speicherbedarf prüfen. Kein unbemerkter Zustandstransfer zwischen Aufträgen.
3. Neue Revisionen, Doctor-/Resume-/Refund-/Eligibility-Änderungen, Observer-Aufrufe, Archiv-/Workspace-Wechsel und Sync/Import auf isolierter Kopie prüfen. Bei nicht verlässlich vergleichbarem Datenstand Cache verwerfen, neu laden oder Untersuchung transparent abbrechen; keine scheinbare globale Snapshot-Garantie.
4. Kleiner reversibler APP-Patch erst nach Tests: bestehende RFI-Verträge erhalten, Fallback zur bisherigen Berechnung, keine Producer-/Sync-/VPS-Änderung. Native Regression, Freigabe und regulärer Sync separat.
5. Keine Originaldatenmutation, keine neuen Provider-Aufrufe oder Kosten. Reale API-/Token-Ersparnis und End-to-End-Geschwindigkeit erst in separatem freigegebenem Vergleich.

## 5. Statusgrenzen
Dokumentation und lokale Testbatches vorhanden. Keine produktiven Indizes installiert, kein produktiver Population Cache integriert, keine neue APP-Release- oder wissenschaftliche Publikationsfreigabe. Keine empirische Silent-Update-/Provider-Manipulationsdiagnose. Kein privater Rohdatenbestand oder ausführbarer Patch in GitHub veröffentlicht. Aktueller nächster Schritt ist R05.3 auf der ruhenden MAC1-Testkopie. R03.5 erst nach gemeinsamer Freigabe und verbindlichem Lifecycle-Vertrag. Weitere Entwicklung nach Prinzip: messen → gezielt optimieren → erneut messen → Qualität und neue Forschungsfähigkeit prüfen.

## 6. Nachtrag R03-0.1 / R03-0.2 (12.12.2026)
Native R03-0.1 auf MAC1: zwei alternierende 12-Abfrage-Folgen, 24/24 Ergebnispaare (Full/Compact/Snapshot/Größe) gleich, 5/5 Scope-Selbsttests, je Auftrag 3 Populationen geladen und 9 Cache-Treffer. Median 23.200,06 → 5.832,38 ms (3,978x, 74,86% lokale Ersparnis einschließlich Erstaufbereitung). Ziel >=2x erfüllt. Serialisierter Umfang 8.047.918 Bytes, kein RAM-Wert. Nur ruhende Kopie, keine produktive Invalidierung, keine API-/UI-Messung.

R03-0.2 Preflight vorbereitet: beobachtete Dateizugriffe und SQLite-Sidecars kategorisiert, Metadatenänderungen als diagnostischer Hinweis, separat Python-Allokationen und Wiederholbarkeit gemessen. 11/11 isolierte Scope-/Fixture-Tests und synthetischer Test mit Original-execute bestanden; keine reale Mutation des Archivs, keine vollständige Abhängigkeits- oder Snapshot-Garantie. Native Preflight-Ausführung inzwischen bestanden (siehe Abschnitt 7). Details und Batch-SHA in [Issue #24](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7656333980). Kein APP-Commit oder VPS-/Sync-/Producer-Eingriff.

## 7. Native Nachweise 13.12.2026 – R03.2 bis R04.1

Alle folgenden Berichte wurden vom Betreiber als JSON aus der ruhenden MAC1-Testkopie übermittelt. Python 3.12.13, SQLite 3.53.2, ARM64. Kein produktiver APP-Patch, keine DB-Schemamigration, kein realer Provider-Aufruf in diesen Tests. Die nachfolgenden Teilnachweise sind keine kumulierte Release-Abnahme.

| Stufe / Bericht (lokal) | Befund | Abnahmegrenze |
|---|---|---|
| R03.2 `ANDY_IC01_R03_PREFLIGHT_MAC1_20261213_093020_896275Z.json` | 11/11 Fixtures/Selbsttests, 6/6 stabile Vergleiche, 7/7 Modulhashes; 532 beobachtete lokale Pfade, 98 externe nur gezählt, keine beobachteten Metadatenänderungen oder Beobachtungsfehler | Beobachtungsabdeckung unvollständig, keine Inhalts-/Multi-Store-Snapshot-Garantie |
| R03.3 `ANDY_IC01_R03_LIFECYCLE_MAC1_20261213_093620_572791Z.json` | 22/22 Lifecycle-Fixtures, 6/6 native RFI-Vergleiche, 3 Hits/3 Misses, 7/7 Modulhashes; Generationswechsel abgewiesen, neuer Scope lädt frisch | Temporäre SQLite-/Eligibility-Änderungen mit simuliertem koordiniertem Signal; kein realer Generation-Service, keine Erkennung unkoordinierter Writer |
| R03.4 `ANDY_IC01_R03_CROSSOVER_MAC1_20261213_102059_350967Z.json` | 22/22 Lifecycle-Fixtures, 13/13 Protokolltests, native_equivalence=true, 8/8 Modulhashes inkl. attachments | Original vs In-Memory-Kandidat, deterministischer Provider-Stub, Testgeneration; kein RAG-/Attachment-/Real-Provider-Test, kein atomarer Handoff, keine Timingmessung |
| R04.1 `ANDY_IC01_R04_FTS01_MAC1_20261213_104409_725781Z.json` | 8/8 Lexical-Fixtures, 12/12 exakt gleiche Treffermengen, 9 Probes mit Treffern, Negativkontrolle 0, quick_check=true | Physische aktuelle vollständige Entscheidungsrevisionen, normalisierte Thought/Error-Felder, keine semantische Suche oder logische Eligibility-Abnahme |

### R03.2 – Ressourcen und Abhängigkeitsbefund
532 lokale Pfade: 208 JSONL und 193 JSON im runs-Bereich, 13 Doctor/Resume/Refund (Metadaten **oder** Quellcode), 97 APP-Quellen/Assets, 21 sonstige lokale Pfade inkl. DB/Sidecars. Die Zählung umfasst beobachtete Pfade, auch Existenzprüfungen fehlender Dateien; keine Aussage über 532 unabhängige fachliche Datenquellen. Native Zugriffe und unentdeckte Abhängigkeiten möglich.
Serialisierte Cache-Größe 8.047.918 B. Separater tracemalloc-Lauf: vor Close +16.413.309 B, Peak +33.213.467 B, nach Close +58.782 B gegenüber Messbeginn (99,64 % der vor Close zusätzlich erfassten Allokationen verschwunden). Enthält APP-Caches und Messaufwand; weder isolierter Cache-RAM noch RSS, keine Langzeit-/Parallel-Leak-Garantie. Keine Timing-Aussage.
[Preflight-Nachweis](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7669823169).

### R03.3/4 – vom Cache zum Auftragsvertrag
Separater Scope je investigate()-Aufruf, nicht je Dialog/SESSION; explizite Identitäten für Workspace, Archiv, monotone aktive Generation, Evidenz, Berechnung. Prüfung vor/nach Loader/Auswertung, Provider, Synthese und Handoff; bei Änderung/Abbruch/Fehler kontrolliert schließen, keine weitere Synthese oder Provider-Anfrage. Bereits abgesandte Calls lassen sich dadurch nicht zurücknehmen. Neue Turns laden frisch, ältere Ergebnisse bleiben als historisch markierte Provenienz erhalten. Testfälle: ABA, Workspace-/Archivwechsel, getrennte Observer-Snapshots, mutierbare Resultate, unabhängige Worker, Cancel, Providerfehler, Early Finish und Synthesis-only. Bewusste Kandidatenentscheidung: lokale Fehler terminal, statt wie bisher generisch fortsetzbar; später korrigierbare DSL-Fehler gesondert beurteilen.
Ein SQLite-Änderungszähler oder Datei-Stat allein reicht nicht. Core/HUB müssen den autoritativen Lifecycle-Vertrag bereitstellen; relevante Writer, Aktivierung, Reindex, atomarer oder lease-gesicherter Handoff und Abbruchsemantik gemeinsam klären. Keine langen DB-Transaktionen über KI-Dialoge. Kein produktiver Cache, solange das Signal nicht verlässlich ist. R03.1 Timing (3,978x) bleibt ein eigener Messnachweis und wurde in R03.3/4 nicht neu gemessen.
[Lifecycle und Integrationsentwurf](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7669879170), [Crossover PASS](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7670490911), [HUB-Vertragsübergabe](https://github.com/OliverMerx/cair4_andy_game_v3/issues/25#issuecomment-7669879490).

### R04.1 – Volltextindex als lexikalische Vorselektion (T02-Teilscope)
14.007 physische Entscheidungsereignisse, 12.748 Thought nichtleer, 1.829 Error nichtleer, 14.004 mindestens eines; Felder überschneiden sich. Raw UTF-8 1.436.492 B, normalisiert 1.402.997 B. Python casefold + Unicode-alphanumerische Tokens, Akzente erhalten; SQL instr vs contentless FTS5 ASCII-Tokenizer auf identischer normalisierter Projektion. Je 20 warme alternierende execute+fetchall-Wiederholungen, nicht gesamte RFI-Pipeline.

| Probe | Treffer | Scan ms (Median) | FTS ms (Median) | Faktor |
|---|---:|---:|---:|---:|
| king | 22 | 3.575104 | 0.011208 | 318.96 |
| capture | 23 | 3.396729 | 0.010167 | 334.11 |
| territory | 83 | 3.381646 | 0.019292 | 175.29 |
| illegal | 43 | 3.405209 | 0.012937 | 263.20 |
| timeout | 0 | 3.337562 | 0.007041 | 473.98 |
| checkmate | 0 | 3.288625 | 0.006730 | 488.69 |
| ko | 252 | 3.596500 | 0.042521 | 84.58 |
| king AND check | 10 | 3.518959 | 0.010813 | 325.44 |
| go_board_phrase | 1 | 3.338125 | 0.016854 | 198.06 |
| illegal_move_phrase | 1 | 3.300208 | 0.010021 | 329.33 |
| german_koenig | 669 | 3.409750 | 0.100812 | 33.82 |
| negative_control | 0 | 2.981603 | 0.006271 | 475.50 |

Alle Trefferlisten identisch. Schnellster Faktor **mit Treffern** 334,11x, Nulltreffer separat berichten. Projektionsaufbau 236,13 ms, Indexaufbau 16,74 ms, zusammen 252,87 ms; Projektion 1.581.056 B, zusätzlicher Index 950.272 B, zusammen 2.531.328 B. Erstaufbau bei Gesamtleistung mitrechnen. Textabdeckung ist nicht semantische Recall-Qualität; ein nicht gefundenes Wort beweist nicht das Fehlen des entsprechenden Ereignisses. Thought = protokollierte Äußerung, nicht Zugang zum internen Denkprozess. Keine API-/Tokenersparnis gemessen.
[R04.1 PASS und R04.2 Handoff](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7670801001).

## 8. R04.2 Logical Evidence Retrieval – ursprünglicher Handoff
Vorbereiteter lokaler Batch `ANDY_IC01_R04_LOGICAL01.py`, dokumentierter SHA256 d797b4d09c1d1a774ead524192a3ee599110a1031f1cda1949a6844e6edfb201. 8/8 Such-Fixtures und synthetischer Bridge-Roundtrip laut Handoff bestanden; native Ausführung inzwischen bestanden (Abschnitt 10). Bestehende Workspace Bridge (match_catalog, read_match, event_by_reference) statt paralleler Evidenzschnittstelle; eligible logische Projektion, temporärer In-Memory-FTS5-Index, physischer Vergleich beschreibend, kanonische vs source_only Referenzen, begrenzte deterministische Stichprobe, Revision-Pin und stale-revision-Ablehnung, Katalog vor/nach. Keine vollständige Byteprüfung sämtlicher Originale und keine globale Snapshot-Garantie. Physische/logische Differenz nicht als Fehler oder Korrektur vorwegnehmen.
Auf ruhender bisheriger MAC1-Testkopie:
```bash
/opt/anaconda3/envs/cair4_env/bin/python ~/Downloads/ANDY_IC01_R04_LOGICAL01.py "$PWD" --label MAC1
```
Danach R04 gezielter Kontextzugriff/Abdeckung/strukturiert+lexikalisch kombinieren, R05 Sequenz-/Mustervergleich, R06 Ressourcen- und Kontinuitätsforschung, R07 Evidenzübergabe. Reihenfolge kann durch Befunde angepasst werden; R03.5 unabhängig als gemeinsames Release-Gate.

## 9. Architektur- und Lernstand
[Master Architecture V01](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/ANDY-MASTER-ARCHITECTURE-V01-2026-12-12.md) ist gemeinsame Arbeitsreferenz; HUB koordiniert CODE-SYNC/Release. [COMMON-RC01 SOURCE R01](https://github.com/OliverMerx/cair4_andy_game_v3/issues/25#issuecomment-7669708912) dokumentiert einen konsolidierten Source-Kandidaten, keine allgemeine Release-Freigabe. RESULT01 bleibt separat offen; ein nachgewiesener gemeinsamer Ergebnisprojektionsfehler wäre auch für Lab-Auswertungen zu prüfen. Keine eigenmächtige Korrektur historischer Resultate.
Wesentliche Lernschritte: vom schnellen SQL zum tatsächlich dominanten Aufbereitungsengpass; von Wiederverwendung zur Auftragskonsistenz; von Beobachtung der Abhängigkeiten zum gemeinsamen Lifecycle-Vertrag; vom einzelnen Query-Test zum kontrollierten Forschungsdialog; von lexikalischem Finden zum revisionsgebundenen Belegen. Getrennte Evidenz- und Berechnungsidentität, Messdefinitionen/Metric Registry als gemeinsame semantische Referenzen. Keine Addition oder Multiplikation isolierter Beschleunigungsfaktoren. Lernfortschritt ist hier beobachtete Veränderung von Arbeitshypothesen, Entscheidungen und Testdesign, kein Nachweis von Modelltraining oder gemessener Entwicklungsproduktivität.

## 10. R04.2 Native PASS und R04.3 Handoff (13.12.2026)
Bericht ANDY_IC01_R04_LOGICAL01_MAC1_20261213_111305_847986Z.json: 199 logische Partien, davon 1 logical_resume mit 79 Entscheidungen. 13.780 logische Entscheidungen, davon 13.748 canonical und 32 source_only. Physischer Vergleich 14.007; 13.748 eindeutig vertreten, alle verglichenen normalisierten Thought/Error-Texte gleich; 259 physische Ereignisse nicht zugeordnet. Diese Differenzen sind keine Verlust-/Fehlerdiagnose; genaue Zuordnungs-/Eligibility-/Revisionsgründe offen. 12.540 Thought, 1.808 Error, 13.777 mindestens eines. 12/12 lexikalische Suchprobes gleich; 10/10 begrenzte Referenz-Roundtrips aus 7 Partien, 7/7 künstlich ungültige Revisionen abgelehnt; Katalogmanifest stabil, quick_check=true. Collection 2.999,21 ms, FTS-Aufbau 14,13 ms, Stichproben-Reload 1.502,38 ms; warme In-Memory-Suchmediane bis 568,52x bei Treffern (illegal_move_phrase, 1 Treffer), 536,29x king (22). Kein neuer E2E-Faktor, keine vollständige Originalbyte-/Snapshot-/Referenzabnahme. Aufbereitung und Kontextauflösung weiterhin getrennt messen. Kein produktiver Index.

R04.3 ANDY_IC01_R04_HYBRID01.py (SHA256 b0fc9f78a69732932aa4df3ae3227fa9c2f67d7d990b932179bad4d1014253ad) erstellt und kompiliert. 8/8 Lexical-Fixtures, 13/13 Hybrid-Fixtures und synthetischer Bridge-Roundtrip bestanden; native Ausführung offen. Feste Kombinationen aus Phase, recorded executed/legal, Latenz und Text; unbekannt nicht false/zero. Python-Referenz gegen SQL instr und FTS5-Schnittmenge bei gleichen Strukturindizes; jeweils 20 warme Wiederholungen, Feldabdeckung, Aufbau-/Reload-Zeit separat. Keine neue öffentliche DSL, kein produktiver Patch. Auf ruhender MAC1-Kopie: `/opt/anaconda3/envs/cair4_env/bin/python ~/Downloads/ANDY_IC01_R04_HYBRID01.py "$PWD" --label MAC1`. Danach Context Retrieval (R04.4), Pattern Discovery R05. [Messnachweis und Handoff #24](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7671229823). R03.5 gemeinsames Gate unverändert.

## 11. R04.3 Native PASS und R04.4 Handoff (13.12.2026)
13/13 Probes identisch zwischen Python-Referenz, SQL instr und FTS5-Schnittmenge auf identischer logischer Projektion mit gleichen Strukturindizes. 8/8 Lexical-/13/13 Hybrid-Fixtures, 12/12 Referenz-Roundtrips, 9/9 künstlich ungültige Revisionen abgelehnt. Population weiterhin 13.780 logische Entscheidungen, 13.748 canonical/32 source_only; 259 physische Ereignisse nicht zugeordnet. Strukturfelder vollständig in der Projektion, nicht unabhängig in Originalen validiert. 1.836 nicht ausgeführt, davon 329 mit protokollierter API-Latenz >60 s (17,92 %); 492 nicht ausgeführte Schachentscheidungen. Illegal-Flag plus Wort illegal: 20; nicht ausgeführt plus timeout: 0. Kein Beweis fehlender Timeouts. Bei tatsächlichen Treffern Faktor 3,38–116,67x gegenüber strukturell gefiltertem Textscan; reine Strukturqueries ~1x. Collection 2.985,45ms, FTS 14,10ms, Strukturindex 8,26ms, begrenzter Reload 1.498,04ms. Entscheidung: passenden Suchweg nach Prädikaten wählen; kein pauschaler FTS-Einsatz. Keine neue Gesamtpipeline-/API-Aussage.
R04.4 vorbereitet: ANDY_IC01_R04_CONTEXT01.py, SHA256 7fe2a1ec9da4ccfdafee717d5ddcd2abbb1cefac1d0cc1a98ce4a06a1165ad2c. Lokal Python compile, 10/10 Kontext-Fixtures und synthetischer Context-Bridge-Roundtrip, 8/8 Lexical-/13/13 Hybrid-Fixtures erfolgreich. Nativ offen. Stichprobe erster Treffer je Probe + Referenzklassen, Gruppierung nach logischer Match-/Revision, einmaliger Reload je Gruppe, +/-3 Ereignispositionen (alle Ereignistypen), Überlappungen deduplizieren, exakte Übereinstimmung mit geladener Projektion prüfen, Revision-Pin und stale Negativtests. Volle versus gezielte Event-/Ref-Projektion in gleicher Hülle als lokaler Bytevergleich, kein API-/Token- oder Suffizienznachweis, keine Originalbyte-/Frame-/globale Snapshot-Abnahme. Auf ruhender MAC1-Kopie: `/opt/anaconda3/envs/cair4_env/bin/python ~/Downloads/ANDY_IC01_R04_CONTEXT01.py "$PWD" --label MAC1`. [R04.3 Nachweis und Handoff #24](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7671356371). Keine APP-/DB-/VPS-Änderung; R03.5 gemeinsames Gate unverändert.

## 12. R04.4 Native PASS – Übergang zu R05 Pattern Discovery (13.12.2026)
12 Anker (11 canonical, 1 source_only) aus 9 Partien, 12/12 Referenz-Roundtrips, 9/9 künstlich ungültige Revisionen abgelehnt, 13/13 Probes gleich, 10/10 Kontext-Fixtures sowie 21 bisherige Such-Fixtures erneut bestanden. ±3 logische Ereignispositionen: 77 von 969 Ereignissen, 403.593 statt 5.128.913 JSON-UTF8-Bytes (92,13 % weniger; Verhältnis 12,71x). Gleiche Event-/Ref-Projektionshülle, kein API-/Token- oder Suffizienznachweis. Drei links/ein rechts abgeschnittenes Fenster; keine native Überlappung, Deduplizierung synthetisch belegt. Collection 2.988,16ms, FTS 14,13ms, Selection 37,53ms, Reload 647,55ms, Extract/Check/Serialize 25,20ms. Katalogmanifest stabil, quick_check=true. Keine vollständige Originalbyte-/Frame-/Multi-Store-Snapshot-Garantie. R04.1–4 Offline-Teilgates bestanden; keine produktive Integration. 
R05.1: ANDY_IC01_R05_SEQUENCE01.py, SHA256 1d0a933c1f338a4f89b3faf040511a96b5171bc292d21eb70a5c1466985cf1da. Compile, 16/16 Sequenz-Fixtures, synthetischer 2-Partien-Bridge-Roundtrip mit 8/8 Eventreferenzen, 2/2 stale revision abgelehnt. Sechs feste Muster, Python-Referenz vs SQLite lag; gleiche logische Projektion, konservative Blöcke gleicher Phase/Quellsegment, eigene Entscheidungen (player ±1), unbekannte oder nichtdecision-Ereignisse unterbrechen; Gegnerentscheidungen können dazwischenliegen. Überlappende Fenster, keine unabhängigen Fälle. Ausführung nach Nichtausführung ist Wiederanlaufkandidat, keine belegte strategische Korrektur. Zugtextgleichheit nicht Brettzustandsgleichheit. Strikt >60s, unknown bleibt unknown. Einzelzeiten diagnostisch, kein Speedup-Nachweis. Native Prüfung offen: `/opt/anaconda3/envs/cair4_env/bin/python ~/Downloads/ANDY_IC01_R05_SEQUENCE01.py "$PWD" --label MAC1`. [R04.4 Nachweis / R05.1 Handoff](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7671613340). Keine APP-/DB-/VPS-/Sync-/Producer-Änderung; R03.5 gemeinsames Gate unverändert.

## 13. R05.1 Native PASS / R05.2 Episodenbildung (13.12.2026)
199 logische Partien, 13.780 eingeschlossene Entscheidungen, 323 Nichtentscheidungs-Barrieren, 12.543 bekannte Zugtexte. 16/16 Sequenz-Fixtures; Python/SQL exakt gleich. Fenster/Partien: zwei eigene Nichtausführungen 655/113, drei 341/88, nächste eigene Ausführung nach einer Nichtausführung 1.041/152, nach zwei 232/85, gleicher aufgezeichneter Zugtext bei zwei Nichtausführungen 23/9, zwei Nichtausführungen jeweils >60s API-Latenz 95/16. Keine source_only-Fenster unter diesen Regeln, kein Nachweis genereller Nichtrelevanz der source_only-Ereignisse. 12/12 Referenz-Roundtrips, 4/4 künstlich ungültige Revisionen abgelehnt; Manifest stabil, quick_check=true. Keine unabhängigen Fälle oder Kausalität. Diagnostische Einzelzeiten: Erschließung 2.471,49ms, Projektion/Index 17,49ms, Python 3,00ms, SQL Window 92,73ms, Reload 10,42ms. Kein allgemeiner Performance-Vergleich (ein Scan vs sechs SQL-Abfragen, keine Wiederholungen/optimierte Alternativen); Python hier schneller. Methode nach Fragestellung wählen.
R05.2 ANDY_IC01_R05_EPISODE01.py (SHA256 e9e3bd0af0f40e7b4e302828dce05625c2d7b444f2ba7ce1f2ee97c52c8c6f36): compile, 16/16 bestehende Sequenz- plus 16/16 neue Episoden-Fixtures; synthetischer 2-Partien-Bridge-Test 8/8 Referenz-Roundtrips, 2/2 stale revision abgelehnt. Disjunkte maximale Nichtausführungsfolgen je Akteur innerhalb der bestehenden konservativen Grenzen, Python vs SQL-Gruppierung, vollständige Partition der eingeschlossenen Nichtausführungen, Rekonstruktion vier früherer Fensterzahlen. Längen, Phasen, nächste eigene Ausführung beobachtet vs am Blockende offen, aufgezeichnete Latenz der Nichtausführungen; unbekannte Dauer nicht Null, beobachtete Summe ist weder Wall Time noch Rechnung/Compute. Keine Diagnose strategischen Lernens oder dauerhaft gescheiterter Episoden. Native Prüfung offen: `/opt/anaconda3/envs/cair4_env/bin/python ~/Downloads/ANDY_IC01_R05_EPISODE01.py "$PWD" --label MAC1`. [R05.1 Nachweis / R05.2 Handoff #24](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7671667695). Keine APP-/DB-/VPS-Änderung; R03.5 gemeinsames Gate unverändert.

## 14. R05.2 Native PASS / R05.3 Ressourcenprofil (13.12.2026)
32/32 Fixtures, exakte Python-/SQL-Episodengleichheit, 4/4 R05.1-Fensterzahlen rekonstruiert, 10/10 Referenz-Roundtrips, 3/3 künstlich falsche Revisionen abgelehnt. 199 logische Partien, 13.780 Entscheidungen; 1.836 Nichtausführungen in 1.181 disjunkten maximalen Episoden, 1.041 mit nachfolgender eigener Ausführung im Block (88,14 %), 140 offen. >=2 Nichtausführungen: 314 Episoden, 232 mit beobachtetem Wiederanlauf (73,89 %); >=3: 156; vier Episoden mit elf Nichtausführungen. Keine unabhängigen Beobachtungen, keine Lern-/Kausaldiagnose. CHESS 269 Episoden/492 Nichtausführungen/231 Wiederanläufe/38 offen; GO 614/893/558/56; GO_SETUP 298/451/252/46. Ohne Expositionsnenner keine Fehlerquoten nach Phase. Aufsummierte aufgezeichnete API-Latenz der Nichtausführungen 77.979.354ms (21,66h), Median vollständiger Episoden 28.145ms, alle 1.836 Dauern in Projektion bekannt. Keine Wall-Time-/Compute-/Rechnungsmessung. Katalogmanifest stabil, quick_check=true, 0 blockierte Python-Audit-Operationen; kein Originalbyte-/globaler Snapshot-Nachweis.
R05.3 ANDY_IC01_R05_RESOURCE01.py, SHA256 a26731573159bdeaa257692ac24cb5a3a9c57bda2bf3b40a41d038fbf1cf01fd: compile und 42/42 lokale Fixtures (16+16+10) bestanden; native Prüfung offen. Phasenexposition, Nichtausführungsanteil, bekannte/unbekannte aufgezeichnete API-Latenz, getrennte Wiederanlauf-Ausführung und übrige Ausführungen, Episoden nach Phase und realisierter Länge 1/2/3+, Matchanzahl, offene Enden, vollständige Episodenlatenz. Python vs SQL unabhängige Expositions-/Kohortenzählungen und Latenzsummen nach Phase/Ausführung, weiterhin Episodenmitgliedschaft und begrenzte Referenzstichprobe. Keine gematchte Kontrollgruppe, kein prospektiver Prädiktor, keine Modell-/Provider-Kausalität oder Kostenmessung. Auf ruhender MAC1-Kopie: `/opt/anaconda3/envs/cair4_env/bin/python ~/Downloads/ANDY_IC01_R05_RESOURCE01.py "$PWD" --label MAC1`. [R05.2 Nachweis / R05.3 Handoff #24](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7672015078). Keine APP-/DB-/VPS-/Sync-/Producer-Änderung; R03.5 gemeinsames Gate unverändert.
