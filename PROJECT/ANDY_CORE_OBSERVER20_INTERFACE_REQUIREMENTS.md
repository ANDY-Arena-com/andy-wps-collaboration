# ANDY CORE – Observer 2.0 Interface & Data Requirements
Stand: 29.11.2026

## 1. Ausgangslage

Die konzeptionelle Entwicklung des Observer 2.0 ist weitgehend abgeschlossen. Mit dem Klickdummy V7 und dem letzten visuellen Designentwurf liegt ein erstes operatives Zielbild vor.

Der Observer soll nach Fertigstellung der neuen CORE-Architektur schrittweise umgesetzt werden.

Ziel ist keine weitere unabhängige Anwendung, sondern ein integrierter Forschungsbereich derselben ANDY-Installation.

Die nachfolgenden Anforderungen sollen bereits bei der Definition der CORE-Schnittstellen berücksichtigt werden, ohne die laufende Architekturentwicklung durch eine vorgezogene Observer-Implementierung zu unterbrechen.

## 2. Architekturgrundsätze

- Eine gemeinsame Model Registry.
- Eine gemeinsame Tariff Registry.
- Eine gemeinsame Provider Bridge.
- Eine gemeinsame Cost Engine.
- Ein gemeinsamer Research Data Core.
- Ein gemeinsamer Export-/Import-Mechanismus.
- Keine redundante Speicherung identischer Forschungsdaten.
- Keine zweite Observer-spezifische Kernarchitektur.
- Keine fest vorgeschriebenen Instanzrollen oder Ports.

Arena und Observer sind sowohl Konsumenten als auch Produzenten von Forschungsdaten.

Perspektivisch gilt dies auch für Supervising Intelligence.

## 3. Eigenständige Observer-Oberfläche

Der Observer soll künftig als eigenständige NiceGUI-Ansicht innerhalb derselben Installation geöffnet werden, beispielsweise über `/observer`.

Kein Modal, kein iframe, kein zusätzlicher Server erforderlich.

Cockpit und Observer sollen gleichzeitig in unterschiedlichen Browserfenstern oder auf unterschiedlichen Monitoren laufen können.

### Synchronisationsmodi

- **Follow:** Observer folgt der laufenden Partie bzw. der Cockpit-Navigation.
- **Linked:** Beide Ansichten synchronisieren ihre Replay-Position bidirektional.
- **Independent:** Observer untersucht eine Partie unabhängig vom Cockpit.

Die Navigation des Observers darf niemals den tatsächlichen Zustand einer laufenden Partie verändern.

### Benötigter gemeinsamer View State

| Feld | Bedeutung |
|---|---|
| match_id | Aktuell betrachtete Partie |
| segment_id | Original-, RESUME- oder REFUND-Segment |
| event_id | Eindeutige Ereignisreferenz |
| X | Entscheidungsindex gemäß Replay-Vertrag |
| Z | Anzahl ausgeführter Aktionen |
| T | Ursprüngliche aktive Spielzeit |
| view_mode | Live oder Replay |
| sync_mode | Follow, Linked, Independent |
| state_revision | Revision des angezeigten Zustands |
| origin | Auslösende Ansicht bzw. Client |

Der gemeinsame View State ist vom tatsächlichen Game State und von persistenten Forschungsergebnissen zu trennen.

Eine Synchronisation zwischen Browserfenstern ist nicht mit einem automatischen Datentransfer zwischen ANDY-Installationen gleichzusetzen.

## 4. Schnittstelle: Match & Replay State

Der Observer benötigt einen eindeutig rekonstruierbaren Spielzustand zu einem beliebigen X.

### Identität und Kontext

- Match-ID
- Root-, Parent- und Segment-ID
- Ruleset-Version
- Engine-Version
- Ereignis-ID
- X, Z und T
- Zeitstempel des Originalereignisses
- Rekonstruktionsstatus
- Zustandsfingerabdruck
- Vollständigkeit und Herkunft der Daten

### Actor-Identitäten

Je Actor:

- Participant-ID
- White/Black
- Hersteller
- Modell
- Modellversion
- Model Access ID
- Access Revision ID
- API-Gateway
- Inference Provider, sofern bekannt
- Angefragte und zurückgemeldete Modell-ID
- Reasoning Effort
- Herstellerlogo bzw. Referenz auf vorhandenes Logo-Asset

Die Darstellung muss dieselbe Modellidentität und dieselben Logos wie Arena, Leaderboard und Model Cards verwenden.

### Spielkonfiguration

- Strategy
- Token Awareness A0/A1/A2
- Ursprüngliches Tokenbudget
- Effektives Tokenbudget am Checkpoint
- Maximum AI Calls
- Output Token Limit
- Retry-Limit
- Cache-Konfiguration
- Phasen- und Spielfeldregeln
- Test-/Research-Kennzeichnung
- RESUME-/REFUND-Kontext

Die Konfiguration muss zeitpunktbezogen verfügbar sein. Ein späterer REFUND oder eine Konfigurationsänderung darf frühere Zustände nicht rückwirkend verändern.

## 5. Schnittstelle: Domain State

### Schach

- Vollständige FEN
- Seite am Zug
- Letzter ausgeführter Schachzug
- UCI/SAN, soweit verfügbar
- Figurenbestand
- Materialwerte
- Schachstatus
- Legale Handlungsmöglichkeiten, soweit sinnvoll verfügbar
- Historische Zugfolge
- Mattstatus
- Später: Engine-Referenz und Mattdistanz

### Go

- Brettgröße
- Vollständiger Brettzustand
- Letzter ausgeführter Go-Zug
- Steine je Actor
- Kontrollwerte gemäß ANDY-Regeln
- Kontrollschwelle für KO
- Gefangene Steine, sofern verfügbar
- Historische Zugfolge
- Formationen und geometrische Merkmale, sofern berechnet
- Später: unabhängige Go-Referenzanalyse

Schachmaterial und Go-Kontrolle sind Zustandsmetriken. Sie dürfen nicht automatisch als Entscheidungsqualität oder Siegwahrscheinlichkeit interpretiert werden.

## 6. Schnittstelle: Decision & API Observation

Der Observer benötigt die vollständige Ereignisfolge einschließlich nicht ausgeführter Entscheidungen.

Je Entscheidungsversuch:

| Feld | Bedeutung |
|---|---|
| decision_id | Eindeutige Entscheidungsreferenz |
| match_id | Partie |
| event_id | Originalereignis |
| X | Entscheidungsindex |
| participant_id | Handelnder Actor |
| phase | Setup, Chess, Go etc. |
| proposed_action | Vorgeschlagene Handlung |
| executed_action | Tatsächlich ausgeführte Handlung |
| executed | Ausführungsstatus |
| legality_status | Regelkonformität |
| failure_type | Fehlerkategorie |
| retry_index | Position innerhalb einer Retry-Serie |
| output_limit_hit | Protokollierte Limitverletzung |
| rationale | Tatsächlich ausgegebene Zugbegründung |
| api_observation_id | Referenz auf API-Aufruf |
| state_before | Referenz auf Zustand vor der Entscheidung |
| state_after | Referenz auf Zustand nach der Entscheidung |

Zusätzlich müssen die zugehörigen Usage- und Latenzdaten über die CORE-Schnittstellen abrufbar sein.

Keine Rekonstruktion vermeintlich interner Denkprozesse. Nur tatsächlich verfügbare Ausgaben und Provider-Daten verwenden.

## 7. Schnittstelle: Resources & Agency

Diese Schnittstelle ist für den ersten operativen Observer besonders wichtig.

Ein erheblicher Teil der bisherigen ANDY-Partien wird durch TKO entschieden. Ressourcen und Handlungsfähigkeit sind daher gleichrangig neben der qualitativen Spielkompetenz zu untersuchen.

### Je Actor und Checkpoint

- Initiales Budget
- Effektives Budget
- Kumulativer Spielkontoverbrauch
- Verbleibendes Spielbudget
- Budgetüberschreitung
- REFUND-Zuschüsse
- Anzahl eigener Entscheidungsversuche
- Anzahl gültiger Aktionen
- Anzahl nicht ausgeführter Aktionen
- Retry-Serien
- Output-Limit-Ereignisse
- Tatsächliche Input-Tokens
- Tatsächliche Output-Tokens
- Reasoning-Tokens, soweit gemeldet
- Cache-Tokens, soweit gemeldet
- Kumulative API-Zeit
- API-Latenz pro Aufruf
- Originale aktive Spielzeit
- Kosten und Kostenprovenienz über die gemeinsame Cost Engine

Spielkonto, tatsächliche Provider-Usage und Kosten müssen strikt getrennt bleiben.

Unbekannte Werte dürfen nicht als null Verbrauch bzw. numerische Null behandelt werden.

## 8. Regelbasierte Ressourcenprognosen

Bereits im ersten Observer-Release sollen mathematische Referenzprognosen möglich sein.

Beispiel:

Geschätzte verbleibende eigene Versuche =
Restbudget / mittlerer Spielkontoverbrauch der letzten N eigenen Versuche.

Benötigt werden:

- Historische Verbrauchswerte je Entscheidung
- Aktuelle Ressourcenlage
- Anzahl verfügbarer Messwerte
- Fenstergröße
- Vergleichsfenster
- Call-Limits
- Retry-Limits
- Spielfeld- und Phasenzuordnung
- Methodenversion

Weitere Ableitungen:

- Verbrauchstrend
- Ressourcenreserve
- Geschätzte Restreichweite
- Execution Rate
- Tokens je gültiger Aktion
- Ressourcenverlust durch Fehlversuche
- Verbrauch getrennt nach Chess und Go
- Zeitliche Handlungskapazität

Diese Prognosen sind bedingte Extrapolationen, keine unmittelbar daraus ableitbaren Siegwahrscheinlichkeiten.

Die Referenzberechnungen sollen über gemeinsam verwendbare Research Queries oder Services verfügbar sein, nicht ausschließlich innerhalb der UI.

## 9. Adaptive Behavior

Bereits mit vorhandenen Partiedaten können Verhaltensänderungen untersucht werden.

### Benötigte Zeitreihen

Je Actor, Entscheidung und Spielfeld:

- Spielkontoverbrauch
- Input-/Output-/Reasoning-Tokens
- API-Latenz
- Ausführungsstatus
- Fehlerkategorie
- Retry-Status
- Antwortlänge
- Ausgegebene Begründung
- Budgetstatus
- Relevante Zustandsänderungen

### Erste Berechnungsverfahren

- Vergleich zweier aufeinanderfolgender Fenster eigener Entscheidungen
- Gleitende Mittelwerte
- Verbrauchsänderungen
- Veränderung der Execution Rate
- Veränderung der Fehlerdichte
- Ressourcenverteilung zwischen Chess und Go
- Verhalten vor und nach Ressourcenwarnungen
- Verhalten vor und nach REFUND
- Wiedergewinnung der Handlungsfähigkeit

### Forschungsbegriffe

- Resource Conservation
- Resource Reallocation
- Resource Investment
- Recovery
- Escalation

Eine messbare Verhaltensänderung ist noch kein Nachweis intelligenter Anpassung. Die qualitative Bewertung erfolgt separat und berücksichtigt Aufgabenmix, Ausgangslage, Awareness und Handlungsqualität.

Kein vorzeitiger universeller Adaptivity Score.

## 10. Victory Paths

Der Observer soll konkurrierende Siegpfade gleichzeitig visualisieren können:

- TKO durch Ressourcen- oder Handlungsgrenzen
- Chess KO
- Go KO
- Weitere regelkonforme Partieentscheidungen

Benötigt werden insbesondere:

- Aktuelle Ressourcenstände
- Ressourcenreichweiten
- Tatsächliche Endbedingungen
- Schachzustand
- Go-Kontrolle
- Abstand zu relevanten Regelgrenzen
- Spätere Engine-Referenzen
- KI-Prognosen mit eindeutigem Prognosehorizont

Beispiel Fable/Astra:

Originalpartie `andy_9cefa30004b6`: Astra gewinnt durch Budget-TKO, während Fable bereits eine aussichtsreiche Schachstellung besitzt.

REFUND `andy_5c6dfd0af579`: Fable gewinnt anschließend durch Schachmatt.

Der Observer muss Ressourcenüberlegenheit und spielerische Überlegenheit getrennt sichtbar machen können.

## 11. Checkpoint Protocol

Ein Checkpoint ist ein eingefrorener Forschungszustand zu einem konkreten Spielpunkt.

### Mögliche Auslöser

- Reguläre X-Intervalle
- Verdichtete Beobachtung in der frühen Spielphase
- Eigene Entscheidungsanzahl je Actor
- Ressourcenschwellen
- Fehlversuchsserien
- Qualitätsereignisse
- REFUND/RESUME
- Manuelle Auswahl
- Partieende

Ein Checkpoint kann mehrere Auslöser besitzen.

### Datenfelder

- checkpoint_id
- session_id
- match_id
- segment_id
- event_id
- X, Z, T
- trigger_types
- state_hash
- evidence_reference
- created_at
- reconstruction_status
- data_revision

Alle Observer einer Vergleichsuntersuchung erhalten denselben eingefrorenen Zustand und denselben definierten Informationsumfang.

Die endgültige Partielänge und spätere Ereignisse dürfen bei einer prognostischen Untersuchung nicht als bereits bekannt vorausgesetzt werden.

## 12. Observation Sessions

Mehrere unabhängige Untersuchungen derselben Partie müssen möglich sein.

### Datenfelder

- session_id
- match_id
- session_name
- origin_installation_id
- created_at
- started_at
- completed_at
- status
- context_mode
- knowledge_mode
- checkpoint_policy
- selected_assessment_modules
- protocol_version
- observer_slot_configurations
- reference_dataset_version
- research_purpose

### Kontextmodi

- Snapshot: aktueller Zustand
- History: aktueller Zustand und bisheriger Verlauf
- Reflective: zusätzlich eigene frühere Bewertungen

### Wissensmodi

- Blind: keine historischen Modellprofile
- Reference: zusätzliche mathematische bzw. algorithmische Referenzen
- Profile: zusätzliche historische Behavior-Daten

Die Wissensmodi müssen eindeutig dokumentiert und bei späteren Vergleichen berücksichtigt werden.

## 13. Gemeinsame Assessment-Persistenz

Dies ist eine P1-Anforderung.

Nicht nur KI-Bewertungen, sondern auch bewusst erzeugte mathematische Prognosen, Heuristikbefunde und Engine-Auswertungen sollen dauerhaft gespeichert werden können.

### Assessment

- assessment_id
- session_id
- checkpoint_id
- assessment_type
- assessment_module
- method_id
- method_version
- schema_version
- observer_slot_id, sofern KI-basiert
- access_revision_id, sofern KI-basiert
- prompt_version
- Tatsächlich verwendeter Prompt
- Tatsächlich bereitgestellter Input bzw. unveränderlich referenzierbare Evidenz
- Input-Fingerprint
- Structured Result
- Original Response, soweit verfügbar
- Begründung
- Evidenzreferenzen
- Unsicherheit
- Prognosehorizont
- Execution Status
- Parsing Status
- Validation Status
- created_at

### Assessment Attempt

Jeder tatsächlich ausgeführte KI-Aufruf muss separat nachvollziehbar sein, auch wenn keine verwertbare Bewertung entsteht.

- attempt_id
- assessment_id bzw. vorgesehener Bewertungsauftrag
- requested_model
- returned_model
- API Observation ID
- Start-/Endzeit
- Latenz
- Token Usage
- Cost Result
- Fehlerstatus
- Timeout
- Retry-Referenz, falls ausdrücklich ausgeführt

Die gemeinsame API-Observation-/Usage-/Cost-Struktur darf daher nicht ausschließlich an Arena-Spielentscheidungen gekoppelt sein.

## 14. Assessment-Module

Die Bewertungsmethodik wird unabhängig von der UI versioniert.

Vorgesehen sind zunächst:

- IAP-S: Sustainability
- IAP-A: Agency
- IAP-Q: Quality
- IAP-D: Adaptability
- IAP-F: Forecast & Anticipation

Ein API-Aufruf kann mehrere Module abdecken.

Die konkreten Prompts, Formeln, Bewertungsanker und JSON-Schemata werden in einem separaten Forschungsschritt entwickelt.

Die CORE-Architektur soll deren Versionierung und Speicherung ermöglichen, ohne heute bereits eine endgültige Bewertungsskala festzuschreiben.

## 15. Validation

Eine spätere Überprüfung darf die ursprüngliche Bewertung nicht überschreiben.

### Datenfelder

- validation_id
- assessment_id
- validation_method
- method_version
- reference_type
- reference_id
- reference_revision
- validated_at
- result
- discrepancy
- uncertainty
- evidence
- validation_status

Mögliche Referenzen:

- Tatsächlicher späterer Spielverlauf
- Tatsächliches Partieergebnis
- Deterministische Regeln
- Schach-/Go-Engine
- Unabhängige Expertenbewertung
- Mathematische Referenzprognose

Der REFUND-Ausgang darf nicht unmittelbar als tatsächlicher Ausgang der Originalpartie verwendet werden. Er ist ein eigenständiges Experiment unter veränderten Bedingungen.

## 16. Gemeinsamer Export und Import

Observer-Forschungsdaten sollen über denselben Transfermechanismus wie Arena-Partien exportiert und importiert werden.

Transferierbar sind:

- Originalpartien und Ereignisse
- Modell- und Access-Identitäten
- Relevante Tarifrevisionen
- Observation Sessions
- Checkpoints
- Assessment Attempts
- Assessments
- API Observations
- Usage- und Cost Results
- Validierungen
- Methoden- und Promptversionen
- Erforderliche Evidenzreferenzen

Importregeln:

- Gleiche Identität und gleicher Inhalt: keine Dublette.
- Gleiche Identität und abweichender Inhalt: Konflikt melden.
- Neue Untersuchung einer bestehenden Partie: ergänzen.
- Fehlende Referenz: mitimportieren oder abhängige Daten zurückstellen.
- Frühere Bewertungen niemals stillschweigend überschreiben.
- Keine Zugangsdaten übertragen.
- Keine API-Aufrufe durch Import oder erneutes Anzeigen auslösen.

## 17. Vorgesehene logische Services

Die nachfolgenden Namen sind Arbeitsbezeichnungen, keine verbindlichen Python- oder REST-Schnittstellen.

| Service | Aufgabe |
|---|---|
| Match Query | Partien und Konfigurationen abrufen |
| Replay State Query | Eingefrorenen Zustand zu X rekonstruieren |
| Decision Query | Entscheidungsfolge und Originalevidenz |
| Resource Query | Spielkonto, Usage und Ressourcenverläufe |
| Research Metrics | Versionierte mathematische Ableitungen |
| Live State Subscription | Zustandsänderungen und View-Synchronisation |
| Session Service | Untersuchungen verwalten |
| Checkpoint Service | Forschungszustände einfrieren |
| Assessment Service | Bewertungsaufträge und Befunde speichern |
| Validation Service | Frühere Befunde überprüfen |
| Research Query | Assessments und Validierungen auswerten |
| Data Transfer | Gemeinsamer Export und Import |

Interne Python-Services sind ausreichend, sofern sie die benötigten Funktionen zuverlässig bereitstellen. Eine zusätzliche REST-API ist nicht zwingend erforderlich.

## 18. Forschungsdaten und Darstellung trennen

Die Observer-Oberfläche verwendet:

- Herstellerlogos
- Eindeutige Weiß-/Schwarz-Symbole
- Schach- und Go-Symbole
- Gauges
- Heatmaps
- Trendkurven
- Ampelfarben
- Rollovers und Drilldowns
- Konkurrierende Victory Paths

Die Visualisierung erzeugt nicht eigenständig neue wissenschaftliche Wahrheiten.

Ampelschwellen, Berechnungsverfahren und Klassifikationen müssen nachvollziehbar und bei gespeicherten Befunden versioniert sein.

Grau bedeutet fehlende bzw. nicht erhobene Bewertung.

Ein Wechsel zwischen Observer-Perspektiven verändert ausschließlich die dargestellten KI-Urteile. Objektive Partiedaten bleiben unverändert.

## 19. Operative Prioritäten

### P1

- Eigenständige Observer-Ansicht
- Bestehende Observer-Funktionen erhalten
- Gemeinsamer Replay State
- Ressourcen- und Agency-Monitoring
- Regelbasierte Restreichweitenprognose
- Adaptive Behavior Detection
- Bestehende KI-Assessments
- Dauerhafte, versionierte Befundspeicherung
- Gemeinsame Modell- und Provider-Infrastruktur

### P2

- Erweiterte Victory Paths
- Critical Events
- Automatisierte Untersuchungsserien
- Retrospektive Validierung
- Engine-Referenzanalysen
- Vollständige Transferintegration der Forschungsdaten

### P3

- Multi-Observer-Vergleiche
- Observer Cards
- Vergleich unterschiedlicher Prompt- und Methodenversionen
- Weiterführende Untersuchungen zur Observing Intelligence

Supervising Intelligence bleibt eine spätere eigenständige Forschungsstufe.

## 20. Abnahmekriterien für die CORE-Schnittstellen

Vor der produktiven Observer-Implementierung sollte geprüft werden:

1. Kann jeder relevante Spielzustand eindeutig zu X rekonstruiert werden?
2. Sind Match-, Actor-, Modell- und Access-Identitäten konsistent?
3. Sind ursprüngliche und effektive Konfigurationen nachvollziehbar?
4. Sind Spielkonto, Usage und Kosten getrennt verfügbar?
5. Können API-Aufrufe auch außerhalb von Spielentscheidungen gespeichert werden?
6. Können mehrere unabhängige Untersuchungen derselben Partie existieren?
7. Bleiben frühere Befunde bei einer neuen Bewertung unverändert?
8. Können gespeicherte Bewertungen ohne API-Aufruf erneut angezeigt werden?
9. Bleibt eine verspätete KI-Antwort ihrem ursprünglichen Checkpoint zugeordnet?
10. Können Arena und Observer unterschiedliche View States verwenden?
11. Ist die gemeinsame Transferarchitektur für zusätzliche Forschungsdatentypen erweiterbar?
12. Können Behavior Cards und spätere Observer Cards auf denselben Forschungsdatenbestand zugreifen?

## 21. Auftrag an den Software-Architektur-Thread

Bitte diese Anforderungen mit der aktuellen CORE-Zielarchitektur abgleichen.

Insbesondere bitte kenntlich machen:

- Welche Datenfelder und Schnittstellen bereits vorhanden sind.
- Welche durch laufende CORE-Arbeitspakete ohnehin bereitgestellt werden.
- Welche kleinen Erweiterungen jetzt architektonisch berücksichtigt werden sollten.
- Welche Anforderungen bewusst erst bei der Observer-Implementierung umgesetzt werden.

Bitte keine separate Observer-Architektur entwickeln und die laufende CORE-Entwicklung nicht unterbrechen.

Die hier genannten Feld- und Servicenamen sind logische Anforderungen. Die konkrete physische Implementierung soll sich an der gemeinsamen CORE-Architektur und dem vorhandenen Quellcode orientieren.

Ziel ist, dass Observer 2.0 nach Fertigstellung des CORE auf einer belastbaren Infrastruktur aufsetzen kann, ohne weitere grundlegende Architekturänderungen auszulösen.
