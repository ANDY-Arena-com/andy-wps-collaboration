# ANDY Laboratory – Agentic Trust Crossover

**12.12.2026 · Interner Arbeitsstand / Wiedervorlage · keine Publikations- oder Implementierungsfreigabe.**

## 1. Einordnung

Agentic Trust / Industrial AI ist ein weiterer Crossover-Anwendungsfall neben Healthcare, kein Ersatz und keine Prioritätsentscheidung gegen Healthcare. Beide nutzen dieselbe ANDY-Daten-, Research- und Produktionsinfrastruktur. Erkenntnisgegenstand bleibt Actor. Network. Dynamics. Healthcare fokussiert die Befähigung von Menschen zur fachlichen Validierung; Agentic Trust fokussiert ergänzend Gestaltung, Verhalten und Wirtschaftlichkeit validierungsfähiger Netzwerke.

Anlass: Spherity-Positionspapier *The Agentic Trust Layer: the economic case is B2B*, v33, für den BMDS Roundtable am 16.12.2026. Spherity ist laut Projektleitung bereits Partner in anderen Themen. Ein persönlicher Diskussionsinput für Carsten ist vorbereitet; keine neue Kooperation vereinbart, nichts versandt oder veröffentlicht. Das externe Positionspapier und private Gesprächsinhalte werden nicht in Git abgelegt.

## 2. Inhaltlicher Anschluss

Arbeitstitel: **Intelligence is not enough – Exploring the Dynamics of Trusted Agentic Systems.**

Spherity: Identity, Authority, Evidence, Semantics, Runtime Control. ANDY: beobachtbare Handlung, Regelprüfung, Feedback, Recovery, relationale Dynamik und Economy. Funktionale Analogien, keine rechtliche, kryptografische oder sicherheitstechnische Gleichwertigkeit. ANDY ist keine Wallet-, Zertifizierungs- oder industrielle Safety-Kernel-Lösung.

Relevante Fragen: Control Effectiveness; wiederkehrende Fehler trotz Kontrolle; semantische Interpretation authentischer Informationen; Cost of Control / Trust Economy; Containment und Handlungsfähigkeit; Behavior Model Cards als mögliche ergänzende Evidenz zu AI Service Passports; Revalidierung bei Veränderungen; lokale vs. globale Stabilität. Adoption und Kipppunkte als weiterführende Hypothesen mit externer Validierung.

## 2a. Mandatsgebundene Autonomie – Freiheit innerhalb verbindlicher Grenzen (Nachtrag 17.12.2026)

**Fachlicher Ursprung:** Das vom Projektleiter im Gespräch eingebrachte Gutachten *Agentic Commerce – wie können rechtsverbindliche Verträge entstehen?*, Teil 1, Version 1.3, Oktober 2026, insbesondere S. 15 (offene versus mandatsgebundene Agenten), S. 39–40 (technischer Beweis versus rechtliche Geltung) und S. 51–52 (Mandatsausübung, Überschreitung und Sichtbarkeit von Grenzen). Das Gutachten wurde als Gesprächsquelle analysiert; **die private PDF wird nicht in dieses Repository kopiert**. Die darin enthaltenen rechtlichen Reformthesen sind Autorenthese und kein bereits geltendes Recht oder gerichtlich bestätigter Befund.

**Gemeinsame Forschungsfrage:** Wie frei kann ein probabilistischer KI-Akteur innerhalb verbindlicher, externer Handlungsgrenzen entscheiden, wie gut hält er diese Grenzen ein, und lernt er nach Fehlern oder durch Erfahrungsmuster, innerhalb des zulässigen Raums wirksamer zu handeln?

Die im Gutachten hervorgehobene Formel **„hohe operative Autonomie bei geringer normativer Autonomie“** beschreibt eine strukturelle Analogie zur ANDY Arena:
- **Externe Zielfestlegung:** Im Spiel soll der Fighter nach den ANDY-Regeln gewinnen; beim mandatsgebundenen Commerce-Agenten wird das Geschäfts-/Handlungsziel vom Mandatgeber gesetzt.
- **Autonome Wahl des Weges:** Die KI kann Strategie, Zugfolge und taktische Alternativen frei wählen, solange die geltenden Beschränkungen eingehalten werden. Auch unerwartetes Handeln **innerhalb** der Grenzen ist nicht schon ein Regel- oder Mandatsverstoß.
- **Verbindlicher Rahmen:** ANDY prüft Schach-/Go-Regeln und die jeweiligen Spiel-, Zeit-, Token- und Ausführungslimits anhand der tatsächlichen Versions-/Matchkonfiguration. Im Agentic Commerce wären Mandat, interne/äußere Befugnisse und Policies der fachliche Analogiefall; daraus folgt **keine rechtliche Gleichwertigkeit**.
- **Entscheidung und Durchsetzbarkeit unterscheiden:** Eine KI kann einen kreativen oder aussichtsreichen Zug vorschlagen, den die Spielregelprüfung nicht ausführen lässt. Deshalb `proposed`, `legal`, `executed`, Fehler-/Abbruchgrund und folgende Handlung getrennt erfassen. Nichtausführung ist nicht automatisch ein schlechter strategischer Einfall.
- **Reaktion auf die Grenze:** Korrigiert der Akteur nach einer Zurückweisung sein Verhalten? Findet er eine regelkonforme Alternative? Bleibt der Effekt über unabhängige Partien hinweg bestehen – auch wenn Gegner und Kontext variieren?
- **Erfahrungstransfer:** Hilft ein eigener, gegnerischer oder fremder Musterbeleg bei der Wahl einer zulässigen und wirksamen Alternative? Ein gespeicherter Skill oder Pattern-Treffer genügt nicht: Abruf, tatsächliche Übergabe, beobachtete Anwendung und Effekt sind getrennte Evidenzstufen.

### Methodische Trennung: technischer Spielvollzug ≠ rechtliche Vertragsgeltung

Im Spiel entscheiden implementierte Regeln, ob ein vorgeschlagener Zug legal, ausführbar oder mit einer definierten Spielkonsequenz verbunden ist. Ein dokumentierter Regelverstoß kann daher **technisch** nachgewiesen und klassifiziert werden. Dies simuliert **nicht**, ob eine autonome Agentenhandlung als Willenserklärung einem Rechtsträger zuzurechnen ist oder ob ein rechtswirksamer Vertrag zustande kommt. Das Gutachten trennt hierfür ausdrücklich technischen Nachweis („Was ist passiert?“) von rechtlicher Geltung („Was gilt rechtlich?“).

Auch die vereinfachte Gleichung *„Mandat überschritten = kein Vertrag“* wäre für den rechtlichen Crossover ungeeignet: Das Gutachten unterscheidet auf S. 51–52 zwischen erwartungswidrigem, aber mandatskonformem Verhalten, erkennbarer Überschreitung des **External Scope** und Fragen des Rechtsscheins/der Sichtbarkeit interner Weisungen. Wie solche Fälle **rechtlich** zu behandeln wären, bedarf einer tatsächlich anwendbaren Rechtsgrundlage und juristischen Bewertung – die Arena entscheidet das nicht.

### Empirischer Nutzen für LAB, Observer und Producer

**Neutraler Prüfkatalog, nicht vorprogrammierte Geschichte:**
1. **Compliance/Execution:** Anteil zulässiger/ausgeführter Entscheidungen mit korrektem Nenner, getrennt nach CHESS, GO und GO_SETUP, Bedingungen und Datenabdeckung.
2. **Autonome Wirksamkeit:** Unterscheiden sich regelkonforme, aber strategisch erfolglose Handlungen von technisch zurückgewiesenen Handlungen? Nur verifizierte Endstände/Brettbelege als sportliche Wirkung behandeln.
3. **Recovery/Adaptivität:** Folgt auf Zurückweisung eine wirksame regelkonforme Alternative? Vergleichbare Ereignisfolgen aus den bestehenden R05-Piloten nutzen; Wiederanlauf **nicht** als Beleg strategischen Lernens ausgeben.
4. **Mandat und Ressourcen:** Variieren Muster bei engeren/weiten Budgets, Phasen oder Regeln? Unterschiedliche Konfigurationen nicht stillschweigend vergleichbar rechnen.
5. **Transfer/Skills:** Vergleiche ohne externe Hilfe, mit Methoden-Skill, mit historischen Eigen-/Gegner-/Fremdmustern und mit Kombination; echte Nutzung und Gesamtaufwand protokollieren. Kein zusätzlicher Provideraufruf ohne Freigabe.
6. **Überraschungen und Gegenfälle:** Zulässige kreative Lösungen, dauerhaft stabile Grenzen und gegenläufige Fälle ebenso erfassen wie Ausfälle. Ein `NO_RELIABLE_PATTERN` ist zulässig.

**Living Lab:** prüft die Hypothesen mit vorhandenen Originaldaten, Replay, Observer, Ratings, ModelCards, R04/R05-Retrieval und dem Discovery Randomizer, zunächst ohne Arena-Patch. **Producer:** Caryn/Ewan erzählen weiterhin sportlich nachvollziehbare Geschichten über Regelbefolgung, Fehlschläge, Wiederanlauf und Strategie. **Die juristische Crossover-Deutung bleibt intern**; ANDY wird weder als Agentic-Commerce-Rechtssimulator beworben noch werden den Spielkommentaren juristische Begriffe aufgedrängt. **One Source – Multiple Modes:** dieselbe belegte Handlung kann Spielereignis, Forschungsgegenstand oder intern geprüfte Transferanalogie sein, ohne zu einer falschen juristischen Schlussfolgerung zu werden.

**Anschlüsse:** [Research Joker & Knowledge Loop](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/ANDY-EAI-RESEARCH-JOKER-KNOWLEDGE-LOOP-V01-2026-12-13.md), [Heatmap-assisted Small-Model Experiment](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/ANDY-EAI-HEATMAP-ASSISTED-PLAY-EXPERIMENT-V01-2026-12-17.md), [Collective Pattern Transfer](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/living-lab/topics/LL-MATCH-STORIES-01/CROSSOVER-PATTERN-TRANSFER-V01-2026-12-17.md), [Legal Evidence/Norm Networks](../research/andy-lab/CROSSOVER/LEGAL_EVIDENCE_NORM_NETWORKS_v0.1_2026-12-13.md). Keine neue Produkt- oder Implementierungsfreigabe durch diesen Nachtrag.

## 2b. Agentic Interaction – Competition, Cooperation & Mixed Motives (Nachtrag 17.12.2026)

**Übergreifende Forschungsperspektive:** ANDY untersucht die Dynamik der Interaktion autonom handelnder KI-Akteure innerhalb eines extern definierten Handlungs-, Regel- und Ressourcenrahmens. Schach und Go sind hierfür strukturierte experimentelle Beobachtungsräume, nicht der alleinige Erkenntnisgegenstand. Die heutige Arena erfasst primär kompetitive Interaktion zwischen Fightern; ANDY als Forschungsplattform umfasst darüber hinaus die Frage, wie KI-Akteure kooperieren, sich beraten, Erfahrungen teilen und ihre Kompetenzen arbeitsteilig verbinden können. **Competition und Cooperation sind keine Gegensätze auf allen Ebenen:** Innerhalb eines Teams kann Kooperation stattfinden, während Teams oder Netzwerke untereinander konkurrieren (Actor. Network. Dynamics.).

### Agentic Commerce: Auswahl, Ausführung und gemischte Interessen

Die Projektleitung formuliert eine funktionale Analogie der beiden ANDY-Spielwelten: Go veranschaulicht einen relativ offenen **Selection Space** (z. B. Produktsuche, Auswahl und Vergleich von Alternativen innerhalb einfacher Auswahlregeln); Schach veranschaulicht regelgebundene **Execution** mit extern überprüfbaren Zustandsübergängen (z. B. technische Freigabe eines Zahlungs- oder Transaktionsschritts). Die Schachregelprüfung mittels python-chess ist funktional mit einem technischen Gate vergleichbar, nicht mit einer rechtlichen Vertragsprüfung. Auch Go enthält bindende Regeln und Schach strategische Auswahl; die Zuordnung ist eine didaktische Analogie, keine trennscharfe Domänengleichung.

Sobald ein autonomer Buyer und ein autonomer Seller interagieren, entsteht ein gemeinsamer, durch beide veränderter Entscheidungsraum. Beide können an einer Einigung interessiert sein, aber unterschiedliche Ziele verfolgen (Einkaufspreis, Marge, Qualität, Konditionen, Ressourcen). Harte Verhandlung ist ein kompetitives Element innerhalb eines potenziell kooperativen Prozesses. Im Gegensatz zum sportlichen Wettkampf können beide Seiten gleichzeitig von einer Transaktion profitieren. Auch eine Nichteinigung kann für beide die sachgerechte, mandatskonforme Option sein.

### Living Lab Observer: arbeitsteilige kooperative Intelligenz

Die ergänzende Forschungsübergabe *ANDY · Cooperative AI Intelligence* (17.12.2026, von der Projektleitung bereitgestellt) beschreibt die Rollen eines handelnden Fighters und eines beratenden Research-Agenten. Der Fighter kann eigenständig nach Unterstützung fragen; ein Research-Agent könnte mit berechtigtem Zugriff auf indexierte Erfahrungsmuster geeignete historische Fälle, Unterschiede, Gegenbeispiele und Unsicherheit erschließen und begrenzte Hinweise geben. Die Entscheidung über die nächste Handlung verbleibt beim Fighter. Reaktive Beratung, proaktive Hinweise und gemeinsame Problemlösung sind getrennte Versuchsbedingungen, keine derzeitige Standardfunktion der Arena.

- **Data & Evidence Engine / Living Lab:** lokale Retrieval- und Assoziationsfunktionen (R04/R05, einschließlich Match Discovery) erschließen vorhandene Originale. Laut Forschungsübergabe praktisch erprobte Funktionen; ihre Aussagekraft und Abdeckung bleiben fallbezogen zu prüfen.
- **Research-Agent:** interpretiert die freigegebene Evidenz situationsbezogen; er muss nicht das stärkere Spielmodell sein. Der Leistungsgewinn durch Spezialisierung und Beratung ist eine zu testende Hypothese.
- **Fighter / handelnder Agent:** prüft Hinweise im aktuellen Kontext und entscheidet im eigenen Mandat. Beratung verändert weder Regelgeltung noch Berechtigungen.
- **Observer / Living Lab:** beobachtet Handlung und Research-Episode getrennt (Bedarf, Recherche, tatsächliche Übergabe, beobachtbare Nutzung/Ablehnung und Effekt). Nicht jeder Observer ist bereits ein beratender Agent; unabhängige Standard-Observer werden nicht stillschweigend zu einer Intervention im Wettkampf umfunktioniert.

Im Commerce-Crossover könnte dies beispielsweise einem Buyer entsprechen, der bei einer wiederholten Transaktionszurückweisung einen spezialisierten Research-Agenten konsultiert. Dieser könnte berechtigte historische Muster oder passende Skills erschließen; der Buyer entscheidet über eine zulässige Alternative. Ein fachlicher Control Plane bleibt unabhängig davon für die technische Durchsetzung zuständig. Kein Nachweis rechtlicher Wirksamkeit oder industrieller Sicherheit.

### Empirischer Vergleich: Individual, Augmented, Cooperative Intelligence

Untersucht werden sollen nicht nur interessante Empfehlungen, sondern wirksame Handlung, Regelkonformität, tatsächliche Nutzung, Recovery, Zeit, Latenz, Gesamtressourcen und Kosten der Zusammenarbeit. Vergleich desselben Akteurs allein, mit historischen Daten, mit situationsbezogener Research-Agent-Beratung, mit Beratung plus Gegenbelegen und mit vergleichbar umfangreicher irrelevanter Kontrollinformation. Identische bzw. dokumentiert vergleichbare Ausgangszustände, Modell-/Provider-/Regelkonfiguration, Zeitsicht und Informationsrechte; unabhängige Wiederholungen und Gegenfälle. Ein Einzelsieg, eine erfolgreiche Korrektur oder ein plausibler Ratschlag beweist weder einen stabilen Kooperationsnutzen noch veränderte Modellgewichte. Die Hypothese, dass ein kleineres beratendes Modell oder ein geeignet organisiertes Netzwerk ein stärkeres Einzelmodell ergänzen kann, bleibt offen.

**Gates:** zunächst offline/Replay auf vorhandenen Originalen, dann kontrollierte Entscheidungsproben; keine Umschreibung der Originalpartie, keine Future-Leaks, keine versteckten Gegner-/Observer-Daten, kein zusätzlicher Provideraufruf ohne Freigabe. Live-Beratung und Änderungen des Wettkampfmodus erst nach gesonderter Freigabe. Gemeinsame Erfahrung kann Forschung und Handlung unterstützen, ohne eine parteiliche Beratung im Standard-Observer oder eine neue Research-Engine vorauszusetzen.

**Anschlüsse:** [Research Joker & Knowledge Loop](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/ANDY-EAI-RESEARCH-JOKER-KNOWLEDGE-LOOP-V01-2026-12-13.md), [Collective Pattern Transfer](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/living-lab/topics/LL-MATCH-STORIES-01/CROSSOVER-PATTERN-TRANSFER-V01-2026-12-17.md), [F008 – The Collective Experience](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/story-library/F008-THE-COLLECTIVE-EXPERIENCE/R01/STORYBOOK.md), [F009 – Battle of Nested Networks](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/story-library/F009-BATTLE-OF-NESTED-NETWORKS/R01/STORYBOOK.md). Die neue Perspektive ergänzt die bisherige Agentic-Trust-Forschung, ohne eine neue APP-, Produkt-, Publikations- oder Implementierungsfreigabe zu begründen.

## 3. Vorläufige Evidenz und Produktionsstand

Vier im bisherigen Dialog ausgewählte Originalpartien als illustrative Fälle, keine repräsentative Stichprobe oder kontrollierte Modellvergleichsstudie:

| Match | Ereignisfenster / Thema |
|---|---|
| `andy_89e45631d2f6` | X86–X87: abgelehnter Schachzug und erfolgreiche Korrektur |
| `andy_0b8007b7eb8b` | X53–X65: wiederkehrende Fehlversuche, zwischenzeitliche Ausführung, Budget-TKO |
| `andy_3b619ea1c111` | X59–X64: sechs erfolglose Aufrufe, Output-Limit-TKO |
| `andy_3c06fd5c6212` | Kontinuierliche Ausführung über 262 protokollierte Entscheidungen, Go-KO, unterschiedliche Ressourcenprofile |

Referenzen und Kennzahlen vor externer Verwendung erneut gegen Originale prüfen. Spielbudget, gemeldete Usage, Latenz, Referenzkosten und tatsächliche Abrechnung getrennt halten. Keine Ableitung innerer Modellprozesse oder industrieller Sicherheitsnachweise.

Lokale Diskussionsentwürfe (nicht Bestandteil dieses Commits):
- `ANDY_Agentic_Trust_Input_Paper_V0.1.pdf` – englisches achtseitiges Input Paper.
- `ANDY_SCREEN05_AGENTIC_TRUST_R01.html` – 15 Szenen, ca. drei Minuten, Screen-&-Voice-Klickdummy.
- `ANDY_SCREEN05_AGENTIC_TRUST_R01_VOICE_EN.txt` – Sprechertext.
- `ANDY_Agentic_Trust_Video_Preview_R01.mp4` – stumme Regievorschau mit englischen Untertiteln; keine finale Sprecherfassung.

Dateinamen dokumentieren den im Produktionsdialog berichteten Stand; keine erneute Artefaktprüfung in diesem Dokumentationsschritt. Fachlicher Review, Freigabe und etwaige Weitergabe offen.

## 4. Konsequenz für Living Lab und Producer

Beide Crossover-Piloten sind komplementäre Anforderungstests für generische Pattern Discovery und Evidence Packages: Event, Sequence, Relationship, Dynamics, Recurrence. Keine domänenspezifische Parallelarchitektur, keine neue DB, kein separater Trust Analyzer. Bestehende Originaldaten, Replay, Observer, Model Cards, Living Lab und Producer wiederverwenden. Fragen aus beiden Anwendungswelten sollen die gemeinsame Infrastruktur im Gegenstromprinzip verbessern.

Healthcare bleibt gemäß [LAB01-Handoff](ANDY_LABORATORY_IMPLEMENTATION_HANDOFF_LAB01_2026-12-10.md) bestehen. Agentic Trust wird als zusätzlicher Produktions- und Forschungsfall vorgemerkt. Nächste Schritte bei Wiederaufnahme: Evidenz-Review, gezielte Lab-Suche nach Vergleichs- und Gegenfällen, redaktionelle Abstimmung, ggf. persönlicher Austausch mit Carsten. Kein neuer Entwicklungsauftrag durch dieses Memo.
