# ANDY – START HIER (für neue Threads und beteiligte KI-Systeme)

> **Aktueller V1-Fortsetzungsstand 06.12.2026 (maßgeblich für APP-/Architektur-Threads):** [V1 Thread-Übergabe / Fortsetzungsstand](ANDY_V1_THREAD_HANDOFF_2026-12-06.md). Vor weiteren Codeänderungen tatsächlichen aktuellen MAC1-Quellstand erfassen. Arbeitsbasis 8080, jedoch verbindliche Portneutralität; gezielte UI-Prüfung/Korrektur, dann Physical Data Separation → Multi-Workspace → Living-Lab-Separation, finale UI und gemeinsamer V1-Release. R10/R11-Lieferkette, native Befunde, erste Quell-Audit-Hinweise und offene Abnahmen im Handoff. Diese Reihenfolge ersetzt widersprechende ältere operative App-Reihenfolgen, nicht die Evidenz- und Bestandsschutzprinzipien. [Agile Mona Lisa / Friktion / Error Intelligence](../research/andy-lab/CROSSOVER/AGILE_MONA_LISA_EVOLVING_INTELLIGENCE_v0.1_2026-12-06.md) als redaktioneller Kontext, kein zusätzlicher Implementierungsauftrag. Handoff laufend fortschreiben, bevor Threadwechsel nötig wird.



> **Ein Entwicklungs-Master / Rollout 04.12.2026 (Projektleitungsentscheidung):** MAC1 ist alleiniger Entwicklungs- und Release-Master. Auf MAC2 beobachtete Fehler sind nach Anwenderangabe fast alle auch auf MAC1 vorhanden; keine separaten MAC2-Fixes oder Codezweige. Aktuellen tatsächlichen MAC1-Code und bereits installierte Patches inventarisieren, fehlende Funktionen aus MAC2 nur nach Quellstandvergleich gezielt in MAC1 integrieren, gemeinsame Fehler dort reproduzieren und generisch beheben. Reihenfolge: regulärer Transfer inkl. Reparatur-/Freigabe-Resolver (#22) und lesende Bestands-/Belegprüfung; Hard-Stop/Attempt-Evidenz (#21); Replay/Observer-Stabilität (#19); Sidebar-Parität (#18); Research-Export aus Settings lösen (#20, eigenständiges Living Lab). Bestehende offene Resume-/Doctor-/Economy-/Observer-Prüfungen nach Ist-Stand einordnen, keine Doppelarbeit. MAC2 liefert Reproduktionsfälle und Evidenz, bleibt bis zum kumulativen Release als Spiel-/Testinstanz unverändert. Nach MAC1-Abnahme ein versioniertes kumulatives, codebezogenes Update mit Vorprüfung, Backup, Rollback und nativer Regression auf MAC2 überinstallieren (bei gestoppten Zielprozessen); lokale Konfiguration, Schlüssel, Modellregister, Datenbanken, Match-Originale, Observer-/Doctor-Evidenz und lokale Designwerte erhalten. Notwendige Schemaänderungen nur explizit geprüft und reversibel, kein Kopieren der MAC1-Datenbank oder pauschaler Ordnerersatz. Danach dieselben Kernfälle auf MAC2 abnehmen, Windows später aus derselben freigegebenen Codebasis. Keine maschinenbezogenen Sonderpfade außer sachlich erforderlicher Plattformkonfiguration. Feature Freeze bleibt, Research-Transfer und Lab-Features separat. Reihenfolge ist Arbeitsvorschlag, noch kein Fix oder Rollout erfolgt.

> **Fixliste und Architektur-Klarstellung 04.12.2026 (Projektleitung):** Regulärer Partientransfer bleibt APP/Settings; vollständiger bzw. selektiver Research-Export gehört ausschließlich als geschlossene Funktion ins abtrennbare Living Lab. Kein Research-Archive als notwendige APP-Abhängigkeit, kein vollständiger v2-Research-Import als Voraussetzung für normalen Partientransfer. [LAB-RESEARCH-EXPORT-SELECT01 (#20)](https://github.com/OliverMerx/cair4_andy_game_v3/issues/20) aktualisiert; vorhandene Funktion beim späteren Herauslösen erhalten. **P0:** [TRANSFER-REPAIR01 (#22)](https://github.com/OliverMerx/cair4_andy_game_v3/issues/22) – MAC2 exportierte laut Projektleitung drei unreparierte JSONLs statt einer erwarteten reparierten Partie; konkrete ZIP/IDs/Freigabe/Resolver prüfen, Originale erhalten, keine drei unabhängigen Matches aus Quellen erzeugen; danach regulären MAC2→MAC1-Transfer einschließlich Reimport abnehmen. [HARD-STOP-EVIDENCE01 (#21)](https://github.com/OliverMerx/cair4_andy_game_v3/issues/21) – MiMo nach ca. 800 s ohne Antwort gestoppt; Wartezeit und Abbruchgrund fehlen im sichtbaren Replay; Stop/Fencing, Attempt-Evidenz, lokale vs. upstream Cancellation und nicht-sportlichen Abbruch getrennt prüfen. [REPLAY-OBSERVER-STABILITY01 (#19)](https://github.com/OliverMerx/cair4_andy_game_v3/issues/19) – Absturz bei schnellem Replay großer Partien in beiden Observer-Modi. **P1:** [SIDEBAR-PARITY01 (#18)](https://github.com/OliverMerx/cair4_andy_game_v3/issues/18) sowie Research-Export aus Settings lösen (Architekturkorrektur, Teil von #20); selektiver Forschungsexport danach als Lab-Backlog. Prioritäten Vorschlag des Assistenten. Vor Abschluss offene Bestandsprüfungen aus [MAC1-Übergabe 03.12.](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/MAC1-UEBERGABE-2026-12-03.md) abgleichen: logische Resume-Projektion, Observer-Evidence-Zuordnung, Economy-Zeitachse, generische Doctor-Freigaben, R05w/x/y native Abnahme, Carbon-Usage-Audit (Forschung, keine Regeländerung). Keine doppelte Umsetzung bereits behobener Fälle. MAC2-Forschungsarchiv laut UI 5103 Dateien, 78 Spielprotokolle, 210 Observer-Zeilen; ZIP und Import nicht unabhängig geprüft. Ursachen offen, keine Code-/Datenänderung, Feature Freeze bleibt.

> **Prüfauftrag 04.12.2026 – SIDEBAR-PARITY01:** [APP Issue #18](https://github.com/OliverMerx/cair4_andy_game_v3/issues/18) – beim Start einer weiteren Instanz (z. B. 8081) aus 8080 erscheint laut Projektleitung eine abweichende Sidebar mit Leaderboard statt Rating-Board und Observer. Morgen auf der tatsächlichen Installation reproduzieren, Laufzeitrolle, Startargumente, Quellstand und Feature-Gates prüfen; nur den reproduzierbaren Navigationsfehler beheben, laufende Partien und Feature Freeze respektieren. Ursache offen, noch keine Implementierung. [Fable/Carbon – Forschungsstand 22:30 und bedingtes Kostenszenario](https://github.com/ANDY-Arena-com/andy-working-papers/blob/db8da1eb40e66c88d2f352ae7ac33834ef7af8ff/CROSSOVER-THE-TOKEN-ILLUSION-ECONOMIC-BLACKBOX-v0.1-2026-12-03.md): laufende 700k-Partie, möglicher Budget-TKO nur Prognose, ca. 21,16 EUR für Fable allein bei vollständigem nominellem Verbrauch und konstantem Input-/Output-Mix nach Referenztarif, keine Rechnung. Forschungsdaten unverändert.

> **Wissenschaftliches Fundament / Sonderauftrag 03.12.2026:** [ANDY Methodenfundament und Design Rationale v1.0](ANDY_METHODENFUNDAMENT_DESIGN_RATIONALE_v1.0_2026-12-03.md) bei neuen Research-, Journal-, Academy- und Strategie-Threads zusammen mit dem Masterplan lesen. [WPS-05: Games as a Laboratory of Network Dynamics](https://github.com/ANDY-Arena-com/andy-working-papers/blob/c2c99bd26195a7c5fa7fd6f6f1bcb32ac77dfd40/WPS-05/ANDY-GAMES-AS-CROSSOVER-RESEARCH-v0.1-2026-12-03.md) ist der ausführliche wissenschaftliche Anschluss mit Literatur, RQ-CROSS-01–05 und Flash–Sol-Fallbeobachtung. Hohe Ereignisdichte strukturell wiederkehrender Abläufe unter Gegenwirkung, Adaptivität, Störung und Ressourcenlimits ist die Forschungsthese, keine nachgewiesene Fraktalität oder universelle Übertragbarkeit. Design Science verbindet Konstruktion, Anwendung, Evaluation und wissenschaftliche Reflexion; Entstehung aus Erfahrungswissen und nachträgliche Fundierung ausdrücklich getrennt. DR-01–12 dienen als gemeinsame Design-Begründung. Kein neuer Softwareauftrag, kein Eingriff in Spielregeln, Feature Freeze oder Publikationsfreigabe.

> **Erweiterungsbacklog 03.12.2026:** [RM-11 / HELP-01 und RM-12 / LAB-REEVAL-SERIES-01](../ROADMAP.md#app-erweiterungsbacklog--03122026-nach-feature-freeze): interaktives Help-Verzeichnis neben Settings; Neubewertung als Serienfunktion im Living Lab (Fachthread-Spezifikation noch zu übernehmen). Erfasst, nicht implementiert; Feature Freeze bleibt bestehen.

> **Operative Priorität 01.12.2026:** RELEASE02-Testdistribution für Windows und weiteren Mac bereitgestellt, native Abnahme läuft an. Feature Freeze: reale Spiele, Provider- und Modelltests, Observer-Autosave, Partien-/Observer-Transfer und Erfahrungssammlung; parallel Journal/Web. Nur reproduzierbare Fehler korrigieren. [Incident #004 — externer Mensch-KI-Sonderfall](observer-research/experiments/ANDY_INCIDENT_004_2026-12-01.md) dokumentiert Task Emergence, Execution Gap und Start-/Stop-Kontrolle als explorative Forschungsfragen; kein Auftrag zum Refactoring und kein Nachweis einer allgemeinen Modellschwäche. Bekannter Doctor-Fall bleibt offen und blockiert die Tests nicht.

> **Observer-Update 30.11.2026 (V703A):** [ANDY Research Machine — Ist-Stand V701–V703A, Economy02, Autosave und offene Grenzen](ANDY_OBSERVER_V703A_RESEARCH_MACHINE_HANDOFF_20261130.md). V702E am Mac praktisch demonstriert; V703A ausgeliefert, lokale Speicherabnahme offen. Aktueller Pilot mit Browser-Tab/iframe-Brücke, drei KI-Observern und separatem lokalen Call-Journal; native Route, vollständiger CORE-Vertrag, Abruf/Transfer und Doctor bleiben separate Arbeitspakete. Dieser Ist-Stand ersetzt widersprechende frühere Aussagen über noch nicht begonnene Observer-Implementierung, nicht die fachlichen Zielverträge.

**Stand:** 15.11.2026 · **Status:** gemeinsames Kurzbriefing; Masterplan hat Vorrang

> **Aktueller App-Betriebsstand (15.11.2026):** [SYNC-05 / gemeinsamer Code und Drei-Instanzen-Betrieb V0.2](ANDY_SYNC05_RELEASE_AND_OPERATING_MODEL_v0.2.md). STUDIO (8080) und SANDBOX (8082) starten laut Projektleitung nach gestuftem Rollout. 252 manifestierte Kandidatendateien, 546 bestandene Tests, 44 identische Altfehler, 1 Skip; keine beobachtete neue Regression, absolutes Testgate weiterhin rot. VS-Code-Start mit expliziter Rolle/ID. Produktiver gemeinsamer Hashnachweis und vollständige Funktionsabnahme offen; kein formaler Git-Code-Release nachgewiesen. Nächster fachlicher Schritt **RESULT-SEMANTICS-02**, danach **FACTORY-01** (8083), Archivimport, Queue, Autoplay und Wiederanlauf. V0.2 aktualisiert den Betriebsstand älterer Übergaben; Masterplan bleibt übergeordnet.
>
> **Neue Architekturentscheidung (15.11.2026):** [ANDY Factory – Drei-Instanzen-Architektur V0.1](ANDY_FACTORY_THREE_INSTANCE_ARCHITECTURE_v0.1.md). Ziel: 8080 STUDIO (Arena/Designer), 8082 SANDBOX (technische Experimente), 8083 FACTORY (freigegebener autonomer Forschungsbetrieb). Zuerst **SYNC-05**: vollständiger beidseitiger Funktionsabgleich, gemeinsamer geprüfter Release; danach getrennte 8083-Instanz, kontrollierte Datenmigration, persistente Match Queue und begrenztes Autoplay auf der bestehenden Serial-Engine. SYNC-04 technisch bestätigt (201 Tests, 30/30 Zieldateien), OUTPUT-LIMIT-01 auf 8080 grün gemeldet. 8083 und Autoplay noch nicht implementiert. Dieses Memo aktualisiert die operativen Rollen und den nächsten App-Arbeitsschritt gegenüber den älteren Übergaben.
>
> **Aktuelle App → Lab Übergabe (14.11.2026):** [Serienbetrieb, Evidence Builder und Experiment-Profile](ANDY_APP_LAB_SERIES_HANDOFF_2026-11-14.md). Operativ bestätigter Live-Resume-Referenzfall, logischer Match-Resolver, zwei verifizierte Exportpakete (7 logische Partien / 8 Segmente im Mehrserienexport), Kategorie 2, Serienprofile und kompakter Serien-Manager; historischer Rückkampf erfolgreich bestätigt; SYNC-02 technisch abgeschlossen (8080: 60 Regressionstests im letzten Installer, 32/32 Patch-Dateien bestätigt), Browser-Abnahme offen. 8082 Forschungsbetrieb, 8080 Arena-Entwicklung. Vor neuen App- oder Lab-Aufgaben lesen. Enthält tatsächliches Exportformat, Bedienwege, Analysegrenzen und Abnahme-Gates.
>
> **Historische App-/Serien-Übergabe (13.11.2026):** [8082 RESULT-02 / SERIES-02 Fixstand und SERIES-03-Folgearbeiten](ANDY_APP_8082_SERIES_HANDOFF_2026-11-13.md). Drei Regressionstests auf 8082 bestanden; Live-Abnahme und 8080-Sync noch offen. Diese Übergabe vor App-Arbeiten lesen.

## 1. Zuerst lesen

1. **[ANDY 2.0 – Masterplan v1.0](ANDY_GESAMTKONZEPT_MASTERPLAN_v1.0.md)** – zentrale Vision, verbindliche Prinzipien, Forschungsarchitektur und Roadmap.
2. Je nach Aufgabe: [Lab-Memo zu Intention, Antizipation und Responsivität](../research/andy-lab/ANDY_LAB_MEMO_Intentions_Antizipation_Responsivitaet_v0.1.md).
3. Bei Matcharchiv, Replay, Rückkämpfen, Lab-Import und Ergebnissen: [Match-Evidenzvertrag JSONL + JSON → SQLite v1.0](ANDY_MATCH_EVIDENCE_JSONL_JSON_SQLITE_v1.0.md).
4. Anschließend den tatsächlich vorhandenen Code, Branch, Commit, Original-JSONL und – soweit vorhanden – den originalen Matchbericht JSON oder letzten nachweislich funktionierenden Release untersuchen. **Nicht** auf Basis einer Chat-Zusammenfassung behaupten, dass eine Funktion existiert oder getestet ist.

## 2. ANDY in 30 Sekunden

**ANDY (Actor. Network. Dynamics.)** kombiniert Schach und Go auf einem gemeinsamen 13×13-Brett. KI-Modelle treten unter regelgebundenen Bedingungen und Token-Budgets gegeneinander an. Original-Spielereignisse werden protokolliert.

**Leitmotiv:** *Erleben. Erforschen. Erahnen.*

- Arena: Fight Night / Replay / Erlebnis.
- App & Designer: Engine, Spielbetrieb, UI.
- Lab: reproduzierbare individuelle und vergleichende Matchanalysen.
- Journal: Geschichten, Forschungskommunikation und Making-of.
- Open Research Corpus: originale JSONL, geprüfte Zustände, Claims, Forschungsberichte, mögliche spätere Training-/Evaluations-Releases.

**Öffentliches Marketing:** Nicht primär mit dem Begriff „Benchmark“ auftreten; Datenvergleiche und wissenschaftliche Einschränkungen trotzdem klar benennen.

## 3. Sofort verbindliche Forschungsdisziplin

- **Aussagen eines Modells sind beobachtete Texte, keine inneren Gedanken.**
- Unterschied zwischen Zugversuch, tatsächlich ausgeführtem Zug, Regelfehler, Antwortformatfehler und API-Fehler.
- „Diese Folge geschah“ ist nicht dasselbe wie „diese Folge war erzwungen“.
- Originaldaten unverändert; abgeleitete Daten mit Quelle/Hash/Version.
- PDF für Menschen und JSON/JSONL für Maschinen aus derselben Datenbasis.
- E3: Effektivität und Effizienz bekannt; dritte Komponente **vor Publikation anhand der ursprünglichen Primärdokumente klären**.
- Bei Trainingsdatennutzung: Lizenz-/Providerbedingungen, Datenschutz, Datenqualität, Leakage und unabhängige Evaluation beachten.

## 4. Bekannte Ausgangslage (immer aktualisieren)

- Arena: Website `andy-arena.com` mit DE/EN/ZH und Replay; aktuelle Designreferenz V0.8.4.2 ([Release-Nachweis](WEB/WEBSITE_RELEASE_V0842_2026-11-14.md)), lokal visuell freigegeben, produktiver Stand und vollständige Plattformabnahme offen.
- Blog: `blog.andy-arena.com`, öffentliche Coming-Soon-`index.html`; WordPress dahinter; Blog wird separat entwickelt.
- GitHub: `ANDY-Arena-com/andy-wps-collaboration`.
- Pilot: sechsseitiges PDF zu Astra/Gemini 4 Argon; Forschungsausbau auf 18–24 Seiten und vergleichende Ausgabe vorgesehen.
- Frühe dokumentierte Matches: `andy_0c0f7413fdf6`, `andy_64c8f95436d1`, `andy_1c77f49b3e17` (letzteres Go-Ende noch nicht unabh. geprüft).

## 5. Vorgehen bei jeder neuen Aufgabe

1. Auftrag und Arbeitsbereich benennen; existierende Dateien und Abhängigkeiten prüfen.
2. Bestätigten **Ist-Zustand** von Ideen und Hypothesen trennen.
3. Kleine, testbare Lösung entwerfen; bestehende Funktionen schützen.
4. Bei Veröffentlichungen Quellen/Validierungsstatus angeben.
5. Ergebnis liefern (Code/PDF/Daten/Issue) **im aktuellen Arbeitsdurchgang**, nicht nur ankündigen.
6. Testnachweis und offenen Rest klar dokumentieren.
7. Bei strategisch relevanten Entscheidungen Masterplan als versionierte Folgefassung/Commit fortschreiben.

## 6. Vorlage für eine konkrete Thread-Übergabe

```markdown
# ANDY Fachthread-Übergabe
Arbeitsstrang / Ziel:
Masterplan-Version und Link:
Repository / Branch / Commit oder letzter ZIP-Release:
Verfügbare Originaldaten, Regelschema, Engine-Version:
Bereits implementiert und tatsächlich getestet:
Nur geplant / nicht geprüft:
Jüngste Entscheidungen:
Offene Bugs / Unsicherheiten:
Konkreter nächster Schritt:
Abnahmekriterien und Rückfallversion:
```

**Regel bei Konflikten:** Aktuelle Primärdaten und geprüfter Code schlagen ältere Chat-Erinnerungen. Strategische Abweichungen gegenüber dem Masterplan bewusst dokumentieren, nicht stillschweigend einführen.


## Aktueller Website-Release-Stand (14.11.2026)

**V0.8.4.2 – Final Polish** ist die jüngste vollständige Website-Entwicklungsreferenz, lokal visuell vom Projektleiter freigegeben. [Release-Nachweis, Prüfsumme und ANDY Player Identity Module](WEB/WEBSITE_RELEASE_V0842_2026-11-14.md). V0.8.3.6 bleibt historisch dokumentiert. Hostinger-Deployment, vollständige plattformübergreifende Abnahme und GitHub-Binärarchivierung bleiben offen; Windows-TLS ist separat zu behandeln.


## ANDY Lab – Analysekompass V0.1 (14.11.2026)

[Freigegebene Arbeitsgrundlage für die weitere Datensammlung](../research/andy-lab/ANALYSEKOMPASS/v0.1/README.md): Erleben (Rot), Erforschen (Grün), Erahnen (Blau); drei Stabilitätsstufen, Sweet Spot? (interpretiert/unkalibriert), Antizipation und Reaktion, Spielreihen, Model Behavior Cards und Challenger-Zusammenarbeit. Datensammlung vor Kalibrierung; keine endgültige Modellklassifikation. Ausgangstabelle und sechs SVG-Grafiken liegen im selben Verzeichnis.


## ANDY Lab – Gemeinsamer Erkenntniskern (14.11.2026)

[CORE V0.1](../research/andy-lab/CORE/v0.1/README.md) ist von Projektleitung, ChatGPT, DeepSeek und Qwen im Dialog freigegeben. Erkenntnis als adaptive Stabilisierung ist die verbindende Mitte des Labs; Sweet Spot?, Competitive Mirroring, Dynamic Bonoma und Nested Competitive Networks bleiben konzeptionell. [Konsensmatrix](../research/andy-lab/CORE/v0.1/02_KONSENSMATRIX.md), [Mensch × KI](../research/andy-lab/CORE/v0.1/08_MENSCH_KI.md). Keine Änderung der bestehenden Messverfahren/Hypothesen-IDs; Datensammlung vor Kalibrierung.


## Strategisches Memo – Dezentrale Erkenntnisökonomie (14.11.2026)

[GAME 4 LAB → LAB 4 AI → AI 4 GAME · Memo V0.1](ANDY_MEMO_DECENTRALIZED_RESEARCH_ECONOMY_v0.1.md): freiwillig weltweit gespielte Matches als mögliche Quelle zusätzlicher API-Nachfrage und eines gemeinsamen, kuratierten Open Research Corpus; potenzieller Wert für Evaluation und Trainingsdaten, Anbieterförderung unter Wahrung der wissenschaftlichen Unabhängigkeit. Erfahrungswert 2–5 EUR je Partie, illustrative Skalierung, keine Preis-/Umsatzprognose. Strategische Perspektive, kein Implementierungsauftrag und keine Trainingsfreigabe.


## App → Lab – CACHE-01 / Usage Audit & Cache Control (14.11.2026)

[Technisches Memo V0.1](ANDY_CACHE_01_IMPLEMENTATION_MEMO_v0.1.md) konsolidiert die Briefings von Gemini, Claude, DeepSeek und Qwen mit GPT-Review. **SYNC-03 (8082 → 8080) erfolgreich laut Projektleitung. Nächster Schritt: CACHE-01A, read-only/offline auf 8080.** Danach Usage Normalizer (korrigierter Testvertrag UN-01–17), versionierte Kosten, Cache Control, Prompt-Experimente und Lab-Integration. Historische Budgetlogik und Originaldaten unverändert; kein API-Aufruf ohne Freigabe. Provider-Mappings sind bis zum konkreten Endpoint-Audit vorläufig. [Tarif-Snapshot](../research/andy-lab/REQUIREMENTS/v0.1/API_COSTS_CACHE_2026-11.md).


## Nächster App-Meilenstein – SYNC-05 / ANDY Factory (15.11.2026)

[Architektur- und Entwicklungsauftrag V0.1](ANDY_FACTORY_THREE_INSTANCE_ARCHITECTURE_v0.1.md). Die bisherige Trennung in Arena-Entwicklung und Forschungsbetrieb wird zum Drei-Instanzen-Zielbild erweitert. Code-Sync und Archivmigration strikt trennen. Originaldaten und logische Match-IDs erhalten; keine neue Serial-Engine. Autoplay nur mit freigegebener Queue, Ressourcenlimits und sicherem Stopp. Historischer Ausgangsauftrag: lesender Audit. Update: [SYNC-05 Betriebsstand V0.2](ANDY_SYNC05_RELEASE_AND_OPERATING_MODEL_v0.2.md). Nächster Schritt RESULT-SEMANTICS-02 und verbleibende Release-Gates, anschließend FACTORY-01. Keine kostenpflichtigen API-Aufrufe ohne Freigabe und keine Unterbrechung laufender Partien.
