# ANDY Living Lab — Research Probes 01: von Beobachtungen zu generischen Instrumenten

**Stand:** 07.12.2026 · **Status:** konzeptionelle Ergänzung und operative Arbeitspriorität, noch keine fachlich validierten Studien oder APP-Freigabe.

Grundlagen: [Gegenstromprinzip](ANDY_LAB_GEGENSTROM_RESEARCH_LANDSCAPE_v0.1_2026-12-07.md), [Research Capability Map 01](ANDY_LAB_RESEARCH_CAPABILITY_MAP_01_v0.1_2026-12-07.md), [CORE/v0.1](CORE/v0.1/).

## 1. Neue Impulse aus der Arena

Die Projektleitung beobachtet im laufenden Spielbetrieb (a) erhebliche Ressourcenaufwände und strategisch selbstbewusste Begründungen bei zugleich elementaren taktischen Fehlern, auch in Paarungen zweier Instanzen derselben Modellidentität, und (b) auffällige räumliche Symmetrien bzw. territoriale Trennung in Selbstspielen und Paarungen verwandter Modelle. Diese privaten Einzelfallbeobachtungen sind Anlässe, keine bereits verallgemeinerten Befunde. Originalprotokolle, Match-IDs, Screenshots, private Fragenkataloge und Einzelbefunde bleiben lokal.

Forschungsrichtung A: **Strategic Eloquence vs. Operational Competence**. Unterscheiden: gemeldete Ressourcen, explizite Begründung/Prognose, tatsächliche Aktion, Legalität, taktische Qualität, unmittelbare und spätere Folgen. Eine erfolgreiche Ausführung ist keine Qualitätsgarantie; Textlänge oder sprachliche Sicherheit belegt weder Kompetenz noch tatsächliche innere Überzeugung. Hoher Output oder Reasoning-Usage beweist keine kausale Überlastung. Verbindungen zu Sweet Spot/Overthinking, Dynamic Bonoma, Process Safety, XAI, Fehler und Recovery sowie funktionaler Spiegelung.

Forschungsrichtung B: **Emergent Order without Explicit Coordination**. Räumliche Farbtausch-Spiegelung, Rotation, territoriale Polarisation, zeitliche Aktionsspiegelung, Entstehung und Auflösung räumlicher Ordnung unterscheiden. Gleiche Modell-ID ist nicht automatisch gleiche Version, Konfiguration oder Modellfamilie; echte Selbstspiele und Paarungen verwandter Modelle separat. Aus geometrischen Mustern folgt keine absichtliche Koordination. Alternativerklärungen: Regeln, Hubs, Startreihenfolge, Farbe, gemeinsame Informationsdarstellung und strategisch naheliegende Gebietsteilung. Kontrollgruppen mit verschiedenen Modellen, ähnlichen Spielbedingungen und passenden Spielphasen; keine unabhängigen Stichproben aus aufeinanderfolgenden Zuständen derselben Partie konstruieren.

Crossover-Potenzial: homogene Agentennetzwerke, korrelierte Fehlentscheidungen, gemeinsame räumliche/ökonomische Präferenzen, Ressourcen- und Zielkonflikte, unabhängige taktische Kontrolle, funktionale Resilienz. Externe Geltung und Kausalität benötigen gesonderte Prüfung.

## 2. Operative Konsequenz: kleine generische Research Probes

Die 80 Frageeinträge bleiben Ausgangsbasis, nicht Obergrenze; neue Fragen können aus den Ergebnissen entstehen. Erst kleine lokal ausführbare, reproduzierbare Code-Beispiele (read-only, keine API) zur methodischen Erprobung, danach gezielte Integration in vorhandene Lab-Adapter. Kein neuer paralleler Datenkern, keine fest verdrahteten Einzelstudien, kein neues vollständiges Dashboard je Fragestellung.

| Probe | Generischer Erkenntniszugang | Lokale Eingaben / Ausgabe |
|---|---|---|
| RP-01 Spatial order | Farbe/Geometrie, Polarisation, räumliche Spiegelung, Zustandsverlauf | dokumentierte Go-Belegungen, Zustands-/Ereignisindex, Modell-/Regelkontext; geometrische Kennzahlen und Zeitreihen |
| RP-02 Resource & action | Aufwand vs. realisierte Aktion, Fehler und Recovery | Input-/Output-/Reasoning-Usage (unbekannt getrennt), Latenz, Phase, Ausführung, Fehler, Retry-Folge; Verteilungen, Sequenzen, Ausreißer |
| RP-03 Claim & consequence | Begründung/Prognose vs. beobachtbare Folge, taktische Qualität | Originalbegründung, Aktion, Vorher-/Nachher-Zustand, unabhängige Referenz soweit verfügbar; nachvollziehbare Gegenbeispiele und Kalibrierung, keine erfundene Semantik |
| RP-04 Counterfactual experiment | Gezielte Variation statt retrospektiver Kausalbehauptung | historischer bzw. rekonstruierter Kontext, definierte Intervention und Kontrollarm, Wiederholungen, Messziel; Kostenfreigabe vor neuen Modellaufrufen |

RP-01/02 sind als lokale Probes zuerst geeignet; RP-03 benötigt für strategische Qualitätsurteile eine unabhängige Bewertungsgrundlage (hybride Regelumgebung beachten); RP-04 baut auf vorhandener Engine/Bridge/Series/Factory auf, ohne das reguläre Spiel umzubauen. Kein API-Aufruf für die Entwicklung der lokalen Messmethoden.

## 3. Gemeinsamer Ergebniskontrakt und Abnahme

Jede Probe liefert Messdefinition, Einheit, Population und Ausschlüsse, Abdeckung, Herkunft/Revision/Entscheidungsreferenz, reproduzierbare Parameter, strukturierte Messwerte und geeignete Visualisierung. Unbekannt nicht als Null; leere Brettposition nicht mit fehlender Zustandsinformation verwechseln. Räumliche Ähnlichkeit und territoriale Trennung sind unterschiedliche Messgrößen. Vergleichbare Stufen, gleiche Regelgeometrie und Zeit-/Phasenbezug; in historischen Spielen ungleiche Beobachtungszahl und Länge ausweisen. Bei geometrischen Maximum-Scores über mehrere Transformationen die Auswahl offenlegen und eine passende Null-/Vergleichsverteilung verwenden; leere oder triviale Zustände gesondert behandeln. Keine automatische Gleichsetzung von Symmetrie und Koordination.

Fragen-IDs/Capability-Tags lokal many-to-many verknüpfen; Messmöglichkeiten, Grenzen und neue Fragen festhalten. Allgemeiner Code und Methodik können nach Freigabe auf GitHub dokumentiert werden, die private Matrix und Resultate nicht. Keine zusätzliche Forschung allein für Publikationsdesign. Research Economy: lokale Probes ohne API-Kosten, spätere Interpretationen/Experimente transparent separat.

Die bestehenden RFI-/Replay-/Observer-Funktionen und der tatsächliche aktuelle MAC1-Code sind vor produktiver Integration zu prüfen. Nutzung des regulären Kopie-Updatewegs; keine weiteren temporären Entwicklerinstallationen. V1-Architekturfolge und offene Bugs bleiben bestehen. Whitepaper-Prototyp bleibt unverändert. 

## 4. Wiederverwendung: konkrete Quellcode-Funde im V2.7-Paket

- `andy/features/replay/views/andy_geometry_pilot01.py`: validiert 13×13-Go-Frames, beschreibt diagonale Strukturen, Dichte und bestimmte geometrische Änderungen.
- `andy/features/replay/views/andy_mirror_alert16.py`: sieben räumliche Transformationen, Vergleich mit letzter gegnerischer Go-Aktion, einzelne sichere Zelländerung, explorative Scores. Die vorhandene Nullannahme (gleichverteilt über leere Felder) ist ausdrücklich kein kalibriertes Legalitäts-/Phasenmodell; Scores nicht als Wahrscheinlichkeit absichtlicher Spiegelung verwenden.
- `andy/features/replay/controllers/andy_replay_frames.py` und `andy/application/adapters/replay_state_adapter.py`: vorhandene Replay-Rekonstruktion, belegte und rekonstruierte Zustände auseinanderhalten.

RP-01 soll diese vorhandenen Bausteine für matchübergreifende Forschung erschließen, nicht ihre Logik duplizieren. Ergänzungsbedarf: farbvertauschte Zustandsähnlichkeit (nicht dasselbe wie Aktionsspiegelung), Polarisation, phasen- und regelvergleichbare Kohorten. Quellcodebefund, keine native Ausführung oder neue Messung.

## 5. Erster lokaler Code-Probe RP-02 (07.12.2026)

Ein separater, direkt aus Downloads ausführbarer Python-Standardbibliothek-Prototyp `ANDY_RESEARCH_PROBE_02.py` wurde erstellt und lokal an vier bereitgestellten Originalaufzeichnungen (unterschiedliche Paarungen) ausgeführt. Er liest explizit ausgewählte JSONL-Segmente, erhält SHA-256 und Entscheidungsreferenzen, gruppiert nach Phase und Farbe, zählt ausgeführte/nicht ausgeführte/unbekannte Entscheidungen und berichtet bekannte Summen/Mediane sowie Abdeckung für Input, Output, gemeldetes Reasoning und Latenz. Fehlversuche werden mit Originalgrund referenziert. Keine Qualitätsbewertung, kein Kausalnachweis, keine automatische Archiv-Gesamtpopulation oder logische RESUME-Projektion. Doppelte Match-IDs werden nicht zusammengeführt, erkannte Lifecycle-Ketten und lückenhafte Starts/Indexfolgen abgewiesen. Synthetische Prüfungen zu fehlenden Werten vs. Null, Fehlversuchsreferenzen und fehlendem Start sowie reale Zählprüfung bestanden. Kein APP-Update, keine API-Aufrufe; Einzelresultate und Code-Probe als lokale Arbeitsdateien ausgeliefert, keine privaten Daten im Repository. Native Ausführung im aktuellen MAC1-Kopie-Stand und spätere Integration über die vorhandenen Research-Adapter stehen aus. Nächste Probe: RP-01 vorhandene Mirror-/Geometry-Komponenten über geeignete Kohorten erschließen.
