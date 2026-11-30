# ANDY CORE – Observer 2.0 interface handoff
Stand: 29.11.2026 | Architekturziel, keine vorgezogene Implementierung

## Verbindliche Reihenfolge
CORE 05A lokal abgenommen; CORE 05B/C, CORE 06, DeepSeek All-inclusive-E2E, danach Observer 2.0. Keine DeepSeek-spezifische Vorab-Anpassung. CORE 01–04 produktiv bzw. Kernprüfungen bestanden. CORE 04ABC: 10/10 Release-Prüfungen, 13/13 ursprüngliche Referenztests, 145 logische Partien, 9.549 unveränderte historische Kostenresultate.

## Gemeinsamer Kern
Eine Model Registry, Tariff Registry, Provider Bridge, Cost Engine, Research Data Core und Transfermechanismus. Arena, Observer und später Supervising Intelligence sind Produzenten und Konsumenten. Keine zweite Observer-Kernarchitektur, keine festgelegten Ports oder Instanzrollen. Keine automatische Synchronisation zwischen Installationen.

## Schnittstellenanforderungen
- Match/Replay: match/root/parent/segment/event IDs, X (Entscheidungsindex), Z (ausgeführte Aktionen), T (ursprüngliche aktive Spielzeit), Zeitstempel, Ruleset/Engine-Version, Zustandshash, Rekonstruktionsstatus, Evidenzrevision; ursprüngliche und zeitpunktbezogene effektive Konfiguration einschließlich Budget, Awareness, Strategy, Call-/Retry-/Output-Limits, Cache und Refund/Resume.
- Actor: Participant-ID, Seite, Entwickler, Modell und Version, Access-ID/Revision, Gateway, tatsächlicher Inferenzanbieter soweit bekannt, requested/returned model, Reasoning Effort und gemeinsame Logo-Referenz.
- Domain: Schach FEN, Zugseite, Zugfolge, Material, Legalität/Matt; Go Brett, Steine, Kontrolle, KO-Schwelle, Zugfolge und verfügbare Gefangene. Keine Gleichsetzung von Zustandsmetrik und Qualität.
- Decision: eigene ID, event/match/participant, X, Phase, vorgeschlagene/ausgeführte Aktion, Legalität, Fehler/Retry/Output-Limit, tatsächliche Begründung, API-Observation-ID, state_before/after. Auch nicht ausgeführte Entscheidungen.
- Resources/Agency: je Actor und Checkpoint initiales/effektives/verbleibendes Budget, Überschreitung, Refund, eigene Versuche/gültige Aktionen/Fehlversuche, Input/Output/Reasoning/Cache, Latenz und kumulative Zeit, Kostenprovenienz. Spielkonto, Usage und Kosten strikt getrennt; unbekannt nicht Null. Versionierte Research Metrics: Restbudget / mittlerer Verbrauch letzter N eigener Versuche (mit Coverage, Fenster, Limits), Execution Rate, Ressourcenverlust, Phasenvergleich und Trends. Keine automatische Siegwahrscheinlichkeit.
- Adaptive Behavior: Fenstervergleiche, Ressourcenverteilung Chess/Go, Fehler, Warnungen und Refund; Conservation, Reallocation, Investment, Recovery, Escalation. Keine universelle Adaptivity-Skala; beobachtete Änderung ist kein Intelligenznachweis.
- Victory Paths: TKO, Chess KO, Go KO und weitere Regeln getrennt; Fable/Astra Original TKO versus eigenständiges Refund-KO-Experiment.
- View State: eigenständige NiceGUI-Route /observer, kein Modal/iframe/Server. Follow, Linked, Independent; match/segment/event, X/Z/T, live/replay, sync_mode, state_revision, origin. Navigation verändert nie Game State. View State getrennt von Forschungspersistenz.

## Zukünftige persistente Forschungstypen
Session: session_id, match_id, origin_installation_id, Name, Zeitpunkte, Status, Kontext Snapshot/History/Reflective, Wissen Blind/Reference/Profile, Checkpoint-Policy, Module, Protokollversion, Slot-Konfiguration, Referenzdatensatzversion, Forschungszweck.
Checkpoint: checkpoint_id, session_id, match/segment/event, X/Z/T, mehrere Trigger, state_hash, Evidenzreferenz, created_at, Rekonstruktionsstatus, data_revision. Identischer eingefrorener Informationsumfang je Vergleich, kein Zukunftswissen.
Assessment: assessment_id, session/checkpoint, Typ/Modul, method_id/version, schema_version, Slot und Access-Revision bei KI, prompt_version, tatsächlich verwendeter Prompt und Input oder unveränderliche Evidenzreferenz, Fingerprint, strukturiertes Ergebnis, Originalantwort soweit vorhanden, Begründung, Evidenz, Unsicherheit, Horizont, Execution/Parsing/Validation-Status, created_at. Auch mathematische/Engine-Befunde dauerhaft speichern (P1).
Attempt: attempt_id, Assessment/Auftrag, requested/returned model, API Observation ID, Start/Ende, Latenz, Usage, Cost Result, Fehler/Timeout/Retry. Verspätete Antworten bleiben am ursprünglichen Checkpoint.
Validation: eigene ID, assessment_id, Methode/Version, Referenztyp/ID/Revision, Zeitpunkt, Ergebnis/Abweichung/Unsicherheit/Evidenz/Status. Ursprüngliche Bewertung nie überschreiben. Refund ist nicht das tatsächliche spätere Ergebnis der Ausgangspartie.
Methoden IAP-S/A/Q/D/F werden separat entwickelt; keine heute festgeschriebene Skala. API Observation speichert derzeit keine vollständigen Prompts/Originalantworten; spätere Assessment-Persistenz ergänzt das.

## CORE 05 Transfervertrag
Erweiterbares versioniertes Format für Originale, Registry/Access, Tarifrevisionen, API Observations, Usage/Cost, Sessions, Checkpoints, Attempts, Assessments, Validations, Methoden/Prompts und Evidenzreferenzen. Gleiche ID+Inhalt deduplizieren; gleiche ID+abweichender Inhalt als Konflikt melden; neue Untersuchung ergänzen; fehlende Referenzen mitimportieren oder abhängige Objekte zurückstellen. Keine Credentials, keine API-Aufrufe beim Import/Anzeigen. Historische Lücken erhalten und transparent kennzeichnen, nicht reparieren oder löschen. Transferintegrität getrennt von Evidenzvollständigkeit. Fable Refund parent andy_9cefa30004b6 und child andy_5c6dfd0af579 als Pflichtfall (203 Entscheidungen, 23 zusätzlich). CORE 05A: 147 DB-Partien, 55 Tarife, 58 Dateipaare, 91 Review-Gruppen, 9 offene Abhängigkeiten, Refund exact_pair; keine vollständige Closure-Zertifizierung. Neue Datentypen nicht stillschweigend verwerfen; keine vorgezogenen Observer-Tabellen erforderlich.

## CORE 06 / Observer-Readiness: 12 Prüffragen
1. Zustände eindeutig zu X rekonstruierbar?
2. Konsistente Match/Actor/Model/Access IDs?
3. Originale und effektive Konfiguration nachvollziehbar?
4. Spielkonto, Usage, Kosten getrennt?
5. API-Aufrufe außerhalb von Spielentscheidungen speicherbar?
6. Mehrere unabhängige Untersuchungen möglich?
7. Frühere Befunde unverändert?
8. Gespeicherte Bewertungen ohne API erneut anzeigen?
9. Verspätete Antwort am ursprünglichen Checkpoint?
10. Unabhängige View States?
11. Transfer für weitere Datentypen erweiterbar?
12. Behavior/Observer Cards auf gemeinsamem Forschungsbestand?
Status: 1–5 teilweise bis weitgehend durch CORE vorbereitet, nicht vollständig Ende-zu-Ende abgenommen; 6–10 spätere Observer-Implementierung, in CORE nur Verträge/Erweiterbarkeit prüfen; 11 CORE 05/06; 12 gemeinsame Query-Infrastruktur vorhanden, spätere Anwendung. Kein PASS für noch nicht implementierte Funktionen.

## Prioritäten nach E2E
P1: eigenständige Ansicht, bestehende Funktionen erhalten, Replay State, Resources/Agency, Restreichweite, Adaptive Behavior, bestehende KI-Assessments, dauerhafte versionierte Befunde, gemeinsame Registry/Provider. P2: erweiterte Victory Paths, Critical Events, Serien, Validierung, Engines und vollständige Observer-Transferintegration. P3: Multi-Observer, Observer Cards, Methodenvergleiche. Supervisor später. Interne Python-Services ausreichend; keine zwingende REST-API. UI stellt Evidenz dar, erzeugt keine fachlichen Wahrheiten; Grau = fehlende Bewertung, Ampelschwellen versionieren.

## Verbindlicher Nachtrag 30.11.2026 — Identität und Reihenfolge
[CORE-IDENTITY01-Abnahme und Entwicklungsprotokoll](ANDY_CORE_IDENTITY01_ABNAHME_20261130.md) präzisiert den Actor-Vertrag: dieselbe konkrete Modellkennung/Version über denselben API-Zugang bildet einen Teilnehmer, unabhängig von historischer, konfigurierter oder protokollierter Evidenz. Evidenzqualität und tatsächlicher Inferenzanbieter bleiben beobachtungsbezogene Metadaten; unbekannt bleibt unbekannt. Keine Aggregation nach bloßem Anzeigenamen. Hersteller, Produktfamilie, Anzeigename und Logo sind Darstellung/Gruppierung, keine neuen wissenschaftlichen IDs. Registry, Cards, Leaderboard, Compare, Lab und Observer verwenden die gemeinsame Auflösung. Der produktive Audit meldet 298 Teilnahmen ohne unaufgelöste Zuordnung, unveränderte Messwerte, Sporttotals und Kostendeckung; keine vollständige Observer-Abnahme.
Vor Observer nun ausdrücklich kumulatives source-only Release und produktive Mac/Windows-Transferprüfung sowie noch offene DeepSeek-E2E-Nachweise. Keine parallele zweite CORE-Architektur; kein erneuter Architekturzyklus nur wegen Darstellung. Frühere Anforderungen an Checkpoints, Sessions, Assessments und Validations bleiben unverändert.

## Operative Übergabe 30.11.2026
Die [operative Übergabe mit V7-Zielbild und OBS/RES-Roadmap](ANDY_OBSERVER20_OPERATIVE_HANDOFF_20261130.md) ist der aktuelle Einstieg für neue Threads. Sie präzisiert die Reihenfolge und UI-Abnahme; die Schnittstellen oben bleiben verbindlich. REPLAY-ERROR02/02A ist im Mac-Replay installiert und der Arena-Detailklick vom Nutzer bestätigt. Noch keine produktive Observer-Implementierung oder Windows-Abnahme.

## Nachtrag — gemeinsamer Checkpoint für Observer und Doctor
[Doctor / Recovery-Vertrag](ANDY_DOCTOR_RECOVERY01_HANDOFF.md): CORE-CHECKPOINT01 ist dasselbe Paket wie OBS-01; keine getrennte Zustandsarchitektur. Interventionen sind versionierte, separat freigegebene Forschungsartefakte mit Lineage und Wertungsentscheidung; keine Game-State-Mutation durch Observer. Technische Störung, offene API-Usage und Modellverhalten trennen. Lesende CORE-RECOVERY01-Diagnose vor Release; vollständiger Doctor erst nach gemeinsamem Checkpoint.

## Prioritätsentscheidung — 30.11.2026
Der Betreiber priorisiert die vollständige Umsetzung des Observer 2.0 vor der Doctor-Implementierung. Die bisherige Doctor-Diagnose dient ausschließlich der Architekturvorbereitung; keine vorgezogene Umsetzung von CORE-RECOVERY02 / ARP Information Integrity oder DOCTOR01. Die bisherige reale Case-Evidenz bleibt erhalten; keine erneute Fortsetzung oder Intervention als Voraussetzung für Observer. Die bisher vorgesehenen gemeinsamen Schnittstellen berücksichtigen technische Störungen, Interventionen, Lineage, eingefrorene Checkpoints und unbekannte Usage, ohne spekulative Doctor-Infrastruktur vorab zu implementieren. Reihenfolge: aktuelle Mac-Basis inventarisieren, RELEASE01 mit Windows- und bilateralem Transfer sowie offenen E2E-Prüfungen; dann CORE-CHECKPOINT01 (= OBS-01), OBS-02 Sessions, OBS-03 Research Export, OBS-04 V7 Workspace, OBS-05/06 Methoden und Validation. Doctor danach auf derselben Infrastruktur. Parallel RES-Forschung bleibt unverändert. Dieser Nachtrag ersetzt frühere Aussagen zur parallelen DOCTOR01-Implementierung und zur Priorität von CORE-RECOVERY02. Die technische Diagnose ist ein vorbereitender Teilschritt, keine Recovery-Freigabe. Keine APP-Änderung in diesem Schritt.
