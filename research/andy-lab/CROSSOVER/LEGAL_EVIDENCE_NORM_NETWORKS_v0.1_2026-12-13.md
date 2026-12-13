# Crossover – Legal Evidence Engine / Normennetzwerke

**13.12.2026 · v0.1 · interne Transferidee / Wiedervorlage.** Kein juristisches Gutachten, keine Implementierungs-, Produkt- oder Publikationsfreigabe. LAB-IC01 bleibt priorisiert.

## Ausgangspunkt
Im LAB-IC01-Dialog fragte der Initiator nach der Übertragbarkeit von RAG-unabhängig implementierten Retrieval- und Pattern-Discovery-Funktionen auf Gesetzesdatenbanken und die Prüfung von Sachverhalten. Besonders interessant: die Verweise zwischen Normen, etwa die KI-VO (EU 2024/1689) mit internen Artikeln/Anhängen und externen Rechtsakten. Die Crossover-Idee ergänzt Healthcare, Cybersecurity und Agentic Trust, ohne eine neue ANDY-Parallelarchitektur zu beauftragen.

## Transferhypothese
Eine evidenzbasierte Architektur verbindet Sachverhalt, Chronologie, Beweismittel, Normen, Rechtsfassungen, Rechtsprechung und juristische Argumentation. Anders als bei formalisierten Spielregeln bleiben Auslegung, Beweiswürdigung und Subsumtion fachlich offen und benötigen juristische Validierung. Eine KI kann Prüfpfade vorschlagen, Tatsachenlücken sichtbar machen, Normketten erschließen und begründete Entwürfe erstellen; sie ersetzt keine fachliche Entscheidung.

| ANDY-Prinzip | Legal/Compliance-Transfer |
|---|---|
| SQL/FTS5/Hybrid Retrieval | Exakte Normzitate, Fristen, strukturierte Filter und lexikalische Suche |
| Logische Evidence-Referenzen | Rechtsakt/Artikel/Absatz/Fassung und konkrete Fundstelle; Sachverhalt/Beweismittel getrennt |
| Context Retrieval | Relevanter Absatz, Definitionen, Ausnahmen und verknüpfte Normen |
| Sequence/Pattern Discovery | Sachverhaltschronologie, Prüfmerkmale, wiederkehrende Risikokonstellationen |
| Unknown != Zero | Nicht belegte Tatsachen bleiben offen, nicht automatisch erfüllt oder widerlegt |
| Auftragsgebundene Wiederverwendung | Fixierter Rechts- und Evidenzstand einer Prüfung |
| KI-Synthese | Prüfmatrix, Subsumtionsentwurf, Gegenargumente und offene Fragen |

## Normennetzwerk statt bloßer Textsammlung
Als erster konzeptioneller Ansatz genügen relationale Tabellen für Normidentitäten, Fassungen und gerichtete Beziehungen mit Quelle, Fundstelle, Typ, zeitlichem Geltungsbereich und Validierungsstatus. Rekursive SQL-Abfragen können Verweise mit Zyklenschutz, begrenzter Tiefe und nachvollziehbarem Pfad verfolgen. Expliziter Textverweis, abgeleitete fachliche Beziehung und tatsächlich anwendbare Pflicht sind getrennte Kategorien. Mögliche Beziehungstypen: verweist auf, definiert, konkretisiert, Ausnahme, ändert, hebt auf, Übergangsregel. Typisierung und rechtliche Wirkung fachlich prüfen; kein automatischer Schluss von Erreichbarkeit auf Anwendbarkeit. GraphRAG oder semantische Embeddings sind optionale spätere Erweiterungen, keine Voraussetzung für einen ersten Ansatz.

Beispiel für einen Pilotkorpus: KI-VO, ihre internen Verweise und ausgewählte externe Rechtsakte (Datenschutz, Produktsicherheit, Normung). Amtliche Ausgangsquelle: https://eur-lex.europa.eu/eli/reg/2024/1689/oj . Keine vollständige Verweisinventur oder Prüfung des aktuellen Anwendungsstands in diesem Memo. Historische Fassungen, Inkrafttreten, Anwendbarkeit, Übergänge, Berichtigungen, Gerichtsebene und territoriale Geltung explizit berücksichtigen. Quellenabdeckung und Nutzungsrechte prüfen.

## Compliance-Anschluss
Potenzielle Anwendung: fallbezogene Prüfung von Pflichten, Rollen, Nachweislücken und Änderungsfolgen. Actor: Anbieter, Betreiber, Behörden, Betroffene. Network: Normen, Pflichten, Zuständigkeiten und Nachweise. Dynamics: Rechtsänderungen, neue Rechtsprechung und veränderte Sachverhalte. Anwendbarkeit, Evidenzstatus, Verantwortlichkeit, Freigabe und Zeitpunkt getrennt dokumentieren. Eine Normänderung kann bisherige Bewertungen zur erneuten Prüfung markieren, ohne automatisch deren Unwirksamkeit festzustellen. Datenschutz, Vertraulichkeit, Zugriffsschutz, Quellenlizenzen, fachliche Freigabe und Auditierbarkeit sind Voraussetzungen.

## Späteres Validierungsdesign (nicht beauftragt)
- Kleiner amtlicher Korpus mit fachlich annotierten Verweisketten, Geltungszeitpunkten, Gegenbeispielen und absichtlich fehlenden Sachverhaltsangaben.
- Vergleich einfacher Volltextsuche, strukturierter Verweissuche und optional semantischer Retrieval-Methoden: Vollständigkeit, Präzision, korrekte Fassungen, belegte Pfade, fachlich relevante Auslassungen, Aufwand.
- Juristischer Review der Prüfergebnisse; kein Anspruch auf automatische Rechtsberatung oder Compliance-Zertifizierung.
- Messwerte aus ANDY sind keine Leistungsnachweise für juristische Aufgaben.

## Abgrenzung / Wiedervorlage
Keine Entwicklung eines Legal-Produkts, kein eigener Datenbestand, keine APP-Änderung, kein neuer Auftrag an HUB oder Producer. Die Idee wird bei Crossover dokumentiert und als Compliance-Transfer markiert. Bestehende LAB-IC01-Entwicklung geht unverändert weiter: nach R05.4 unabhängige Provider-Beobachtungs- und technische Modellidentitätsprüfung.

Anschluss: [LAB-IC01 Entwicklungsstand V1.9](../ANDY_LAB_IC01_DEVELOPMENT_STATUS_AND_ROADMAP_2026-12-12.md), [Agentic Trust Crossover](../../../PROJECT/ANDY_LABORATORY_AGENTIC_TRUST_CROSSOVER_2026-12-12.md).
