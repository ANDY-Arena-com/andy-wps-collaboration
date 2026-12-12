# ANDY Living Lab — LAB-IC01: Ist-Stand und Entwicklungsfahrplan
**Stand: 12.12.2026 · v1.1 · Arbeitsstand, keine APP- oder Publikationsfreigabe.**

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
| Paket | Status 12.12.2026 | Ziel / nächstes Gate |
|---|---|---|
| R01 | Native Ersttests abgeschlossen, T01-Teilscope | Gezielte Indizes belegt; Einzelindex-/Import-/Skalierungstests offen |
| R02 | Native Pipeline-Messung abgeschlossen | Experimentelle Wiederverwendung belegt, kein Release |
| R03 | Implementierungskandidat 0.1 native Performance-/Äquivalenzprüfung bestanden; Preflight und Invalidierung offen | Auftragsgebundener Population Cache; identische Ergebnisse und >=2x Gesamtbeschleunigung gemischter Abfragen als Ziel |
| R04 | geplant | Local Research Retrieval: schmale SQL-Projektionen, gezielte Indizes, FTS5-Benchmark, Treffer/Abdeckung/negative Kontrollen, Originalevidenz bei Bedarf |
| R05 | geplant | Pattern Discovery: Event, Sequence, Relationship, Dynamics, Recurrence; lokale Kandidaten, Vergleichs-/Gegenfälle, semantische Prüfung nur gezielt |
| R06 | geplant | Intelligence Continuity: RP-02-Erweiterung, Level/Variability/Responsiveness, Fehler-/Recovery-Kosten, Model/Provider/Observer Drift; kontrollierte Experimente separat freigeben |
| R07 | geplant | Evidence to Production: revisionsgebundene Evidence Packages und Kontextfenster, kein Producer-Rendering im Lab |

R-Nummern bezeichnen Entwicklungsreihenfolge, T-Nummern die Benchmark-Methodik, Q-Nummern Forschungsabfragen. Nicht mit vorhandenen Capability-/Forschungsregister-IDs verwechseln. T02 FTS, T03 Selektions-/Sequenzvergleich, T04 reale API-/Kostenmessung, T05 Wachstum, T06 Import-/Write-/Locklast, T07 Resource Dynamics sind noch nicht vollständig abgenommen. R03 ist nächster konkreter Schritt; R04–R07 werden anhand der Ergebnisse präzisiert. Optionale lokale Embeddings erst nach belegtem Bedarf und Qualitätstest.

## 4. R03 — aktuelles Arbeitspaket und Abnahme
Entscheidung: expliziter Cache pro Forschungsauftrag; kein globaler Cache, keine dauerhafte zweite DB. Kompatible Populationen innerhalb des Auftrags einmal laden; neue Aufträge beginnen frisch. Getrennte Populationstypen, getrennte Observer-Provenienz. Datenstand im Ergebnis sichtbar; bei Änderung keine stille Vermischung. Vorhandene Snapshot-ID deckt noch nicht alle Änderungen/Doctor-/Eligibility-/Workspace-Provenienzen ab. Kein Claim einer bereits implementierten vollständigen Invalidierung.

**Aktuell ausgelieferter Testbatch:** ANDY_IC01_R03_VALIDATE.py, SHA256 6b12b8352e0a0c8fbc63cbfb7ca8c56918edd9903b42d72fee8d99908ea9749a (laut [R03-Handoff](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7655972160)). Lokale Arbeitsdatei im Entwicklungsdialog, nicht im Repository. 5/5 synthetische Scope-Selbsttests und Compile-/synthetische Zweifach-Äquivalenz mit Original-execute bestanden. Keine APP-Datei geändert; minimal erweiterte execute-Funktion ausschließlich im Prozessspeicher, sieben bekannte Modulhashes werden geprüft. Zwei gemischte 12-Abfrage-Folgen, Baseline/Kandidat in alternierender Reihenfolge, ohne verschachtelten Profiler, execute+compact, Ergebnis-/Mutationsprüfung außerhalb Timer. Größenproxy kein RAM-Messwert.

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
Dokumentation und lokale Testbatches vorhanden. Keine produktiven Indizes installiert, kein produktiver Population Cache integriert, keine neue APP-Release- oder wissenschaftliche Publikationsfreigabe. Keine empirische Silent-Update-/Provider-Manipulationsdiagnose. Kein privater Rohdatenbestand oder ausführbarer Patch in GitHub veröffentlicht. Aktueller nächster Schritt ist R03-0.2 Preflight, danach gezielte Änderungskonsistenz-/Lifecycle-Tests und Integration auf Kopie. Weitere Entwicklung nach Prinzip: messen → gezielt optimieren → erneut messen → Qualität und neue Forschungsfähigkeit prüfen.

## 6. Nachtrag R03-0.1 / R03-0.2 (12.12.2026)
Native R03-0.1 auf MAC1: zwei alternierende 12-Abfrage-Folgen, 24/24 Ergebnispaare (Full/Compact/Snapshot/Größe) gleich, 5/5 Scope-Selbsttests, je Auftrag 3 Populationen geladen und 9 Cache-Treffer. Median 23.200,06 → 5.832,38 ms (3,978x, 74,86% lokale Ersparnis einschließlich Erstaufbereitung). Ziel >=2x erfüllt. Serialisierter Umfang 8.047.918 Bytes, kein RAM-Wert. Nur ruhende Kopie, keine produktive Invalidierung, keine API-/UI-Messung.

R03-0.2 Preflight vorbereitet: beobachtete Dateizugriffe und SQLite-Sidecars kategorisiert, Metadatenänderungen als diagnostischer Hinweis, separat Python-Allokationen und Wiederholbarkeit gemessen. 11/11 isolierte Scope-/Fixture-Tests und synthetischer Test mit Original-execute bestanden; keine reale Mutation des Archivs, keine vollständige Abhängigkeits- oder Snapshot-Garantie. Native Preflight-Ausführung offen. Details und Batch-SHA in [Issue #24](https://github.com/OliverMerx/cair4_andy_game_v3/issues/24#issuecomment-7656333980). Kein APP-Commit oder VPS-/Sync-/Producer-Eingriff.
