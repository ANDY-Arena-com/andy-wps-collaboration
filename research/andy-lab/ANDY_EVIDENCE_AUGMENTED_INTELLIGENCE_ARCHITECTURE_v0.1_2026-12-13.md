# Evidence-Augmented Intelligence (EAI) – Architekturprinzip

**13.12.2026 · v0.1 · interner Konzeptstand.** Arbeitsbezeichnung im LAB-IC01-Dialog vorgeschlagen und vom Initiator zur Dokumentation bestätigt. Keine Produkt-, Implementierungs- oder Publikationsfreigabe. Bisherige Begriffsverwendung, Namenskonflikte, Stand der Forschung und Schutzrechte noch nicht recherchiert; kein Neuheits-, Exklusivitäts- oder Markenanspruch.

## 1. Definition und Ziel

Evidence-Augmented Intelligence (EAI) bezeichnet hier die Kombination von Sprachmodellen mit gezieltem Informationsabruf, lokal überprüfbaren Berechnungen, relationaler und zeitlicher Musteranalyse, auftragsgebundener Wiederverwendung und nachvollziehbarer Evidenzprovenienz. Ein Modell entwickelt Untersuchungsfragen und interpretiert Ergebnisse; geeignete klassische Software ermittelt Fakten, Kandidaten und Messgrößen. Resultate bleiben auf Quellen, Versionen, Populationen und Berechnungsmethoden rückführbar. Das Ziel ist höherer Erkenntnisgewinn bei geringerem unnötigem Ressourcenaufwand, nicht eine behauptete Steigerung der Modellintelligenz oder automatisch richtige Schlussfolgerung.

## 2. Begriffsebenen

- **EAI Architecture:** generisches, domänenübergreifendes Architekturprinzip.
- **ANDY EAI Engine:** konzeptionelle Bezeichnung der konkreten Umsetzung durch bestehende ANDY Data & Evidence Engine, Workspace Bridge, Living-Lab-RFI/Crossover sowie die LAB-IC01-Erweiterungen. Keine neue parallele Engine, kein neuer Dienst, keine Umbenennung von Modulen, kein neuer Datenbestand.
- **ANDY Living Lab:** Forschungs-, Entwicklungs- und Evaluationsumgebung.

## 3. Sechs funktionale Bausteine

| Baustein | Funktion | ANDY-Bezug |
|---|---|---|
| Retrieval | Relevante Informationen finden | SQL, FTS5, hybride Filter, Kontextfenster R01/R04 |
| Continuity | Erschlossene Populationen auftragsgebunden wiederverwenden | R03, expliziter Scope, Lebenszyklus und Revisionsbindung |
| Computation | Reproduzierbar zählen, messen und vergleichen | RFI, lokale Python-/SQL-Auswertung |
| Relationships | Beziehungen zwischen Akteuren, Ereignissen, Quellen und Versionen erschließen | Workspace Bridge, Call-ID, logische Evidenz; keine implementierte GraphRAG-Architektur |
| Pattern Discovery | Zeitliche und relationale Muster, Episoden, Ressourcenprofile entdecken | R05, weitere Adaptivitäts-/Drift-Forschung |
| Evidence | Provenienz, Abdeckung, Unsicherheit und Berechnung nachvollziehbar halten | Revisionsgebundene Referenzen, Evidence Packages, explizite Unknown-Werte |

AI Reasoning & Synthesis verbindet diese Bausteine: Frage → lokale Recherche/Berechnung → referenzierte Evidenz → Interpretation → Folgefrage. Der iterative Pfad kann bei unzureichender Evidenz abbrechen oder erweitern. Deterministische Auswertung ist nicht gleich inhaltliche Wahrheit; Modellinterpretation ist nicht gleich Messung. Grenzen, Ausschlüsse, Gegenbeispiele und offene Fragen gehören zur Ausgabe.

## 4. Verhältnis zu RAG und anderen Verfahren

RAG ergänzt generative Modelle durch abgerufene externe Informationen. EAI ist unsere Bezeichnung für eine breitere Kombination bereits bekannter Methoden und eigener fachlicher Verfahren, keine behauptete Erfindung eines neuen KI-Paradigmas. Agentic RAG, Tool Calling, Text-to-SQL, analytische Systeme, Wissensgraphen und Evidence Grounding können Teil einer solchen Architektur sein. Embeddings oder GraphRAG sind optional nach kontrollierter Qualitätsprüfung; eine Vektordatenbank oder ein spezialisiertes RAG-Framework ist für die aktuellen Offline-Kandidaten nicht erforderlich. Daraus folgt keine Aussage über alle Abhängigkeiten der bestehenden APP. Kein Fine-Tuning und keine Änderung von Modellgewichten.

## 5. Bisheriger empirischer Stand

R03: 24/24 getestete Full-/Compact-Ergebnisse identisch, lokaler Ablauf 3,978x Median-Beschleunigung in zwei gemischten 12-Abfrage-Folgen auf stabiler Testkopie. R04.2: bis 568,52x für eine warme lexikalische Suche mit einem Treffer auf derselben In-Memory-Projektion, kein Gesamtfaktor. R04.4: 92,13 % weniger JSON-UTF8-Bytes in neun ausgewählten Partien mit zwölf Ankern (403.593 statt 5.128.913), keine gemessene API-/Tokenersparnis oder semantische Suffizienz. R05: exakte Python-/SQL-Ergebnisgleichheit für definierte Sequenzen/Episoden und geprüfte Ressourcenaggregate; die Ergebnisse sind deskriptiv, keine Kausal- oder Adaptivitätsdiagnose. R05.5 zeigt zudem die Notwendigkeit expliziter Evidenzabdeckung: nur 4.536/13.780 logische Entscheidungen sind eindeutig mit dem separaten SDK-Aufrufjournal verknüpft; tatsächlicher Inferenzprovider in 63 der 4.536 verknüpften Fälle dokumentiert. Keine unabhängige Provider-Abrechnung oder Backend-Identitätsvalidierung. Details und Grenzen im [LAB-IC01 Entwicklungsstand](ANDY_LAB_IC01_DEVELOPMENT_STATUS_AND_ROADMAP_2026-12-12.md).

Produktive Integration, Konsistenz-/Generationsvertrag, reale End-to-End-/API-Qualitäts- und Kostenmessung sowie semantische Recall-Prüfung offen. Faktoren nicht multiplizieren. R03.5 gemeinsames Release-Gate bleibt bestehen.

## 6. Crossover und Actor. Network. Dynamics.

EAI unterstützt die Forschungsfrage, wie Erkenntnisleistung durch das Zusammenspiel von Akteuren, Daten, Werkzeugen und überprüfbaren Beziehungen entsteht. Die Transferideen Recht/Compliance, Healthcare, Cybersecurity, Wirtschaft und Agentic Trust sind domänenspezifisch zu validieren. Sie sind keine neuen Entwicklungsaufträge. Siehe [Legal Evidence Engine / Normennetzwerke](CROSSOVER/LEGAL_EVIDENCE_NORM_NETWORKS_v0.1_2026-12-13.md).

## 7. Making of / redaktionelle Leitidee

**From Retrieval-Augmented Generation to Evidence-Augmented Intelligence.**
*From finding information to discovering knowledge.*

Die Filmidee „Nicht mehr rechnen. Besser finden.“ erklärt Retrieval als Bibliothekskatalog, Continuity als Forschungstisch, Context Retrieval als gezielte Fundstellen und Pattern Discovery als Rekonstruktion zusammenhängender Fälle. Auch Widersprüche, Evidenzlücken und die empirische Wahl der passenden Methode gehören in die Erzählung. Redaktionelle Arbeitsidee, kein fertiges Drehbuch, kein Producer-Auftrag.

## 8. Abgrenzung

Keine neue Parallelarchitektur, keine Änderung von APP, DB, VPS, Sync oder Producer, keine zusätzlichen API-Kosten, keine Behauptung neuer Modellfähigkeiten ohne Nachweis. Die laufende LAB-IC01-Roadmap bleibt maßgeblich; EAI benennt ihren gemeinsamen methodischen Zusammenhang.

## 9. Unbekannte Research-Fälle – Validierungsergänzung 13.12.2026
Die Fähigkeit, neue Fragen durch Kombination vorhandener Operationen ohne fragebezogene Neuprogrammierung zu bearbeiten, ist ein Ziel, kein bisher nachgewiesener Generalisierungserfolg. Neue Parameter, neue Kombinationen und fehlende Fähigkeiten/Evidenz unterscheiden. Vorab eingefrorene Kandidaten gegen unabhängigen Holdout prüfen; bestehendes Living Lab als Baseline, Qualität und Ressourcen gemeinsam messen. [OPEN-RESEARCH-01](ANDY_EAI_OPEN_RESEARCH_VALIDATION_01_v0.1_2026-12-13.md).

## 10. Research-Joker und Knowledge Loop – gemeinsame Perspektive (13.12.2026)
Die Projektleitung präzisiert nach praktischer Erprobung des EAI Explorer den Zweck der Geschwindigkeit: GPAI-Akteure sollen perspektivisch während Handlung/Beobachtung selbst frei formulierte, ressourcenbegrenzte Forschungsaufträge initiieren können. Mit der Artikulation ihres Wissensbedarfs (wann, warum, welches Wissen), der Recherche und beobachtbaren Anschlusswirkung tragen sie zugleich neue Evidenz bei. Retrieval → Integration → Contribution. Drei Joker illustrieren die Idee, keine beschlossenen Regeln. Deklarierte Gründe sind Selbstauskünfte, keine gesicherten internen Denkprozesse. Gemeinsames Zielbild, Evidence-Vertrag, Research Economy, Rollen-/Zeit-/Revisionsgrenzen, Versuchsdesign und Thread-Übergabe: [Research Joker & Knowledge Loop V0.1](https://github.com/OliverMerx/cair4_andy_game_v3/blob/f7539660e45b24c1e8252afaf4516f2af67f31b9/docs/ANDY-EAI-RESEARCH-JOKER-KNOWLEDGE-LOOP-V01-2026-12-13.md). Kein bereits implementierter Live-Zugriff, kein neuer VPS-Dienst, keine Parallelarchitektur oder kollektive Lernbehauptung. OPEN-RESEARCH-01 und R03.5 unverändert.
