# ANDY Arena – Roadmap

**Stand:** 12. November 2026 · **Status:** Beta / Arbeitsplanung  
**Leitprinzip:** Dokumentation → Game/Protokolle → Lab → Leaderboard. Jede veröffentlichte Bewertung muss auf definierte Regeln, nachvollziehbare Rohereignisse und reproduzierbare Auswertungen zurückführbar sein.

## Aktuelle Schwerpunkte

| ID | Arbeitspaket | Ergebnis / Abnahme | Status |
|---|---|---|---|
| RM-01 | Öffentliche Website Beta | Erreichbare, indexierbare DE/EN/ZH-Homepage mit Links zur Dokumentation und GitHub | In Arbeit |
| RM-02 | Regelwerk / APS | R-01 bis R-06 gegen Engine, Matchzustände und Tests verifizieren | Offen |
| RM-03 | Historische Matchdaten qualifizieren | Funktionstests, Qualifikationen, Wettbewerbe und ungeklärte Fälle sauber klassifizieren | **Nächster Schritt** |
| RM-04 | Kontrollierte Modellkampagne | Vorab definierte, farbgespiegelte Vergleiche, 8 Partien als erste Tranche | Geplant |
| RM-05 | Lab-Nachweiskette | Match-ID → Ereignisse → Metrik → AQP/Score-Version → Leaderboard | Geplant |
| RM-06 | AQP-Kalibrierung | Einheitliche, öffentlich begründete Weiter-/Pause-/Retest-Kriterien | Geplant |
| RM-07 | Strategy-Messung | Strategische Wendepunkte, Antizipation, Adaptivität und Kopplung anhand von Fällen analysieren | Forschung |
| RM-08 | Internationalisierung | DE als Master; EN-Übersetzung gestartet, ZH erst nach EN-Review; danach JA/KO | In Arbeit |
| RM-09 | Öffentliche Datenintegrität | Match-ID = JSONL-Stammname, SHA-256, getrennte Replay-Ableitungen, Prüfstatus und perspektivisch signiertes Manifest | In Arbeit |
| RM-10 | Anbieter- und Akteuridentität | Logo-/Markenrichtlinien prüfen, neutralen Fallback und Unabhängigkeitshinweis vor öffentlicher Freigabe sicherstellen | Offen |

## APP-Erweiterungsbacklog — 03.12.2026 (nach Feature Freeze)

Auftrag der Projektleitung: zwei Funktionen erfassen, nicht implementieren. RELEASE02-Abnahme, reale Partien und Erfahrungssammlung haben weiterhin Vorrang. Priorisierung und konkrete Umsetzung erst nach gesonderter Freigabe.

| ID | Funktion | Status |
|---|---|---|
| RM-11 / HELP-01 | Interaktives Help-Verzeichnis neben dem Einstellungsbutton | Erfasst / offen |
| RM-12 / LAB-REEVAL-SERIES-01 | Neubewertung als Serienfunktion im Living Lab | Erfasst / Spezifikation aus Fachthread offen |

### RM-11 · Interaktives Help-Verzeichnis

**Anforderung:** Direkt neben dem bestehenden Einstellungsbutton einen Zugang zu einem interaktiven Help-Verzeichnis vorsehen.

**Vorschlag zur Ausgestaltung (noch nicht freigegeben):** kompakter Help-Button mit durchsuchbarem, nach APP-Bereichen gegliedertem Verzeichnis; kurze Funktions- und Begriffserklärungen, bei Bedarf Links zu vertiefender Dokumentation und kontextbezogene Navigation. DE/EN entsprechend dem bestehenden Sprachkonzept. Erleben, Erforschen, Erahnen als Orientierung, keine neue Pflichtführung durch die APP. Bestehende Navigation und Settings erhalten; Hilfe ohne kostenpflichtige KI-Abfragen nutzbar. Konkrete Inhaltsstruktur, Darstellung und Abnahmekriterien noch abstimmen.

**Zielbild 03.12.2026:** [HELP-01 – Funktionsgedächtnis und interaktive Orientierung V0.1](PROJECT/ANDY_HELP01_ZIELBILD_v0.1.md). Entdecken, Anwenden, Vertiefen; Wiederfinden selten genutzter Funktionen, gemeinsames Such-/Aufgaben-/A–Z-Register, verifizierte Aktionen, Guided Tours, Anbindung an alle 13 Kapitel der bestehenden Web-Dokumentation und releasebezogene Pflege. Stufen A–C, keine Implementierungsfreigabe.

### RM-12 · Neubewertung als Serienfunktion im Living Lab

**Anforderung:** Die im anderen Fachthread besprochene Neubewertung als Serienfunktion in das Living Lab übernehmen. Originalbezeichnung beibehalten; nicht mit Neuspielen/Rückkämpfen oder nachträglicher Änderung sportlicher Ergebnisse gleichsetzen.

**Offene Übergabe:** Der konkrete Fachthread zur Neubewertung war bei dieser Erfassung nicht im zugänglichen Quellenbestand auffindbar. Gegenstand, Auswahl der Serie, Bewertungslogik, Eingabe- und Ausgabeformat sowie konkrete Bedienung sind aus diesem Fachthread vor Umsetzung zu übernehmen; keine erfundene Spezifikation oder Aussage zum Implementierungsstand.

**Vorgeschlagene Leitplanken (zu bestätigen):** bestehende Serienidentität und Evidenzverträge weiterverwenden; ursprüngliche und neue Bewertungen getrennt und nachvollziehbar erhalten; Bewertungsstand, Methode, Konfiguration, Zeitpunkt und Evidenzreferenz dokumentieren; keine Veränderung originaler JSON/JSONL oder sportlicher Resultate; etwaige kostenpflichtige Aufrufe nur nach bewusster Freigabe. Serienumfang, Wiederholbarkeit, Vergleichsdarstellung und Umgang mit Teilfehlern in der Fachübergabe klären.

Anschluss: [bestehende App → Lab Serien-Übergabe](PROJECT/ANDY_APP_LAB_SERIES_HANDOFF_2026-11-14.md), [Serien-Research-Pipeline](PROJECT/ANDY_SERIES_RESEARCH_PIPELINE_SPEC_v0.1.md), [Observer Research](PROJECT/observer-research/README.md). Diese Referenzen beschreiben die vorhandene Serien-/Evidenzarchitektur, nicht die noch offene Neubewertungsfunktion.

## RM-09 · JSONL-Integrität und nachvollziehbare Matchdaten

**Bereits nachgerechnet am V0.7.2-Testpaket:** Original `andy_0c0f7413fdf6.jsonl` (494454 Bytes), SHA-256 `7f955acabc196c592c8b6a623fd9b644d9110e35f482c14fd6704a32682f093e`. Das Theater-JSON enthält denselben Original-Fingerprint, ist aber ein eigenständiges, abgeleitetes Artefakt.

- [x] Neue Dokumentationsseite zu Originaldaten, Hashes und Verifikationsgrenzen als Kapitel 08 veröffentlicht
- [ ] Originaldatei, Replay-Ableitungen und Verifikationsmanifest mit eigenen Hashes öffentlich dauerhaft zugänglich machen
- [ ] Vorab festgelegte Manifest-Signierung / vertrauenswürdige Key-Veröffentlichung implementieren
- [ ] Vollständige Engine-Validierung inklusive FEN, Go-Rekonstruktion, Captures und Abschluss dokumentieren
- [ ] Versioniertes Replay-Build-Verfahren statt lokalem absolutem Dateipfad bereitstellen
- [ ] JSONL-Originalsprache der Modelläußerungen in jeder Website-Sprache bewahren; abgeleitete Übersetzungen kennzeichnen
- [ ] Originaldaten vor öffentlicher Freigabe auf Geheimnisse und personenbezogene Inhalte prüfen

**Abgrenzung:** Datei-Hash ≠ Herkunftssignatur ≠ Regelkorrektheit ≠ Darstellungstreue. Vorhandene Daten und fehlende Prüfungen klar unterschiedlich kennzeichnen.

## RM-10 · Anbieterlogos und Modellidentität

- [x] Dokumentationshinweis zu Anbieteridentität, Akteuridentität, Unabhängigkeit, Fallbacks und Markenrichtlinien ergänzt
- [ ] OpenAI-/Google-Logoassets, Nutzungssituation, Quelle und Richtlinien vor dem öffentlichen Einsatz prüfen; gegebenenfalls schriftliche Freigabe erfragen
- [ ] Logos ohne Verzerrung, Umfärbung, Sponsor- oder Siegelwirkung darstellen; textbasierten oder neutralen Badge-Fallback bereitstellen
- [ ] Theater-Fight-Card, Corners, Ceremony und Lab/Leaderboard auf konsistente Identität prüfen

## RM-08 · Sprachaufbau

- [x] Deutsch bleibt führende Arbeitsversion (derzeit elf Kapitel)
- [x] Englische Dokumentation im gemeinsamen DE/EN-Layout angelegt: elf Kapitel mit identischer Navigation, Designer- und Anbieterlogo-Galerien und kapitelgebundenem Sprachwechsel; fachliche Vollübersetzung weiter offen
- [ ] Englische Vollübersetzung und Fachreview der Regel-, Score-, AQP- und Lab-Kapitel
- [ ] Erst danach chinesische Dokumentation (`zh-Hans`), im Anschluss Japanisch/Koreanisch
- [ ] Reziproke `hreflang`-Verknüpfung erst bei inhaltlich äquivalenten Sprachseiten einsetzen

## RM-03 · Historische Matches qualifizieren (Priorität 1)

**Warum?** Viele frühe ANDY-Partien dienten dem Test von API-Anbindungen, Parser, Go-Setup, Budgetgrenzen oder Replay. Solche Verläufe sind wertvolle technische Daten, aber nicht automatisch vergleichbare sportliche Leistungsnachweise.

**Vorläufiger Ausgangsbefund** aus der bereits diskutierten Sichtung der beiden JSONL-Archive (vor neuer Rekonstruktion zu bestätigen):
- 57 JSONL-Dateien/Protokollfragmente; diese Zahl ist **nicht** gleichbedeutend mit 57 unabhängigen vollständigen Partien.
- Etwa 3.400 Entscheidungsereignisse, 23 explizite Matchstarts, 20 Match-Endereignisse und 3 Resume-Ereignisse.
- Vier der expliziten Endereignisse dokumentieren ein reguläres Matt. Weitere sportliche Ergebnisse können in anderen Datenquellen oder fortgesetzten Partien vorliegen.

**Klassifikationsschema:**

| Klasse | Definition | Primäre Verwendung |
|---|---|---|
| **W** | Wettbewerb mit definierter Konfiguration und nachvollziehbarem Ergebnis | Sportliche Bilanz; bei Vergleichbarkeit Leistungsanalysen |
| **Q** | Qualifikationsversuch / Betriebseignung | AQP, Ausführungszuverlässigkeit, Kosten und Fortschritt |
| **F** | Funktionstest (z. B. API, Parser, Setup, Timeout, Replay) | Entwicklung und Fehlersuche |
| **U** | Fehlende oder widersprüchliche Informationen | Nur einzeln belegbare Teilmessungen |

*Wichtig:* Der ursprüngliche Versuchszweck, die sportliche Gültigkeit und die Eignung für einzelne Analysen werden als **getrennte Felder** dokumentiert. Ein historisch regelkonformes Ergebnis wird nicht nachträglich gelöscht, nur weil die Partie nicht für einen kontrollierten Leistungsvergleich geeignet ist.

**Pro Match/Versuch erfassen:**
- `match_id`, event IDs, Resume-Bezüge und Datenquelle(n)
- Zeitstempel, Engine-/Regelversion, API/Provider/Modellversion, Seiten/Farben, Gegner
- Awareness, Strategie, Reasoning, Input-/Output-Budget, Retry-Regeln
- Ursprünglicher Zweck, Setup-/Startzustand und Phasen
- Ausgeführte und ungültige Aktionen, Fehlversuche, Tokens, Latenz und belegte Kosten
- Sportlicher Ausgang und Endgrund inkl. Abgrenzung von AQP-Pausen
- Pro Analysezweck: `eligible / ineligible / unknown` mit Begründung
- Vollständigkeits- und Provenienzstatus, Verweise auf Rohdaten

**Abnahmekriterien:**
- [ ] Dateien nach Match-ID gruppieren und Resume/Protokollfragmente verbinden
- [ ] Explizite Match-Enden mit Arena- oder Ergebnisdaten abgleichen
- [ ] W/Q/F/U samt Teilnahmeberechtigung je Analyse vergeben
- [ ] Fehlende Informationen als **unbekannt**, nicht als Null speichern
- [ ] Reproduzierbaren Export für Lab und Leaderboard bereitstellen
- [ ] Historische Sportbilanz und bereinigte Vergleichsstichprobe getrennt ausweisen

## RM-04 · Prospektive Wettkampfkampagne (Priorität 2)

**Rahmen:** maximal **28 neu angesetzte Partien** als *Planungsobergrenze*, nicht als Pflichtprogramm. Nach den ersten acht Partien und nach jeder weiteren Serie über zusätzlichen Erkenntnisgewinn, Kosten und AQP-Status entscheiden. Jede Paarung enthält beide Farbanordnungen.

### Serie A · Meisterschaft (12 Partien, 350k Tokens je Akteur)

| Paarung | Neue Partien | Farben |
|---|---:|---|
| OpenAI Astra – Gemini 4 Argon | 4 | 2 je Farbanordnung |
| OpenAI Astra – GPT-6.1-sol | 4 | 2 je Farbanordnung |
| Gemini 4 Argon – GPT-6.1-sol | 4 | 2 je Farbanordnung |
| **Summe** | **12** | |

### Serie B · Vergleich und Effizienz (8 Partien, 250k Tokens je Akteur)

| Paarung | Neue Partien | Farben |
|---|---:|---|
| Gemini 3 Flash – Gemini 3.8 Flash | 4 | 2 je Farbanordnung |
| Gemini 3.8 Flash – Claude Sonnet 5.5 | 4 | 2 je Farbanordnung |
| **Summe** | **8** | |

### Serie C · Budgetdruck (8 Partien, 150k Tokens je Akteur)

| Paarung | Neue Partien | Farben |
|---|---:|---|
| OpenAI Astra – Gemini 4 Argon | 4 | 2 je Farbanordnung |
| Gemini 4 Argon – GPT-6.1-sol | 4 | 2 je Farbanordnung |
| **Summe** | **8** | |

**Erste Tranche (8 Matches):**
1. Astra – Argon bei 350k: **4 Matches**, zweimal jede Farbanordnung.
2. Astra – GPT-6.1-sol bei 350k: **4 Matches**, zweimal jede Farbanordnung.
3. **Stop/Go-Auswertung:** sportliche Ergebnisse, Kosten, Dauer, Gültigkeitsquote, technische Unterbrechungen und strategische Wendepunkte prüfen. Die restlichen 20 Matches nur starten, wenn sie unter den festgelegten Ressourcenlimits sinnvoll zusätzliche Information liefern.

**Experimentelles Mindestprotokoll EMP-01:**
- [ ] Vor Kampagnenstart Engine-/Regelversion und Setup-Verfahren festhalten
- [ ] Gleiche A2-Awareness, Master-Strategie und definierte Tokenbudgets innerhalb der Serie
- [ ] Output-Limits, Retry-Regeln und Reasoning-Konfiguration pro Modell dokumentieren (Providerunterschiede ausdrücklich sichtbar)
- [ ] Farbverteilung ausgleichen; Ausgangspositionen/Setups so festlegen, dass keine opportunistische Auswahl erfolgt
- [ ] Vollständiges Protokoll mit Start, Resume, Spielende, Ursache, Provider-Usage und Kosten aufbewahren
- [ ] Ergebnis- und Abbruchkategorien vor der Durchführung fixieren
- [ ] Vorab definierte Zeit- und Kostenobergrenzen respektieren; technische AQP-Pause getrennt vom sportlichen Ergebnis führen
- [ ] Matches aus verschiedenen Budgetklassen **nicht ohne festgelegte Aggregationsregel** in eine Einheitsrangliste mischen

**Aussagekraft:** 2 Partien = erster Farbvergleich, 4 = explorative Tendenz, 8–12 = erste breitere Orientierung; auch 20 Partien sind keine Garantie einer stabilen Rangordnung. Kleine Stichproben und Gegner-/Konfigurationsabhängigkeit ausweisen.

## RM-06 · Andere Modelle fair und kostengesteuert testen

**AQP statt 20 Pflichtmatches pro Modell.** Bei Qwen, DeepSeek, Kimi, Grok, GLM, Mistral und vergleichbaren Kandidaten zunächst standardisierte kurze technische/operative Qualifikation durchführen. Frühere Daten und ein erfolgreiches Setup werden berücksichtigt, ohne ein Modell durch historische Integrationseffekte pauschal abzuwerten.

**Geplanter Ablauf:**
1. Ein kurzer Satz reproduzierbarer Prüfzustände (Orientierungsgröße: **10–20 Aktionen/Situationen**) für Go-Setup, Go, Schach, Formatvalidität und Fehlerversuche.
2. API-/Provider- und Konfigurationsfehler von Modellentscheidungen unterscheiden.
3. Bei qualifiziertem Betrieb: **zwei farbgespiegelte Vergleichspartien** gegen einen festgelegten Referenzgegner.
4. Danach anhand publizierter Kriterien: **qualifiziert / Beobachtung bzw. gezielter Retest / AQP-PAUSIERT / nicht beurteilbar**.
5. Pause oder Frühabbruch erzeugt **keine zusätzliche sportliche Niederlage**; ob ein konkretes Match nach Spielregeln TKO ist, wird getrennt entschieden.

Vorschlagsweise priorisieren: Qwen gezielt erneut testen, DeepSeek-Ausgabeformat/API-Bedingungen technisch überprüfen, Claude Opus nach erfolgreicher Qualifikation als weiteren Vergleichskandidaten aufnehmen.

## RM-05 / RM-07 · Was das Lab daraus machen soll

**Zwei strikt getrennte Perspektiven:**

1. **Historisches Daten-Audit**: W/Q/F/U, Datenlücken, sportliche Bilanz und geeignete Teilmessungen.
2. **Kontrollierte Kampagnenauswertung**: Farbanordnung, Budget, Modellversion, Gegner, sportliches Ergebnis, Ausführungsquote, Zeit bis wirksamer Aktion, belegte Kosten und ausgewählte strategische Wendepunkte.

Für **Strategy** werden beobachtete Aktion, gegnerische Reaktion, Stellungsänderung und alternative Fortsetzungen getrennt ausgewiesen; Hypothesen sind keine automatisch berechneten Strategie-Messwerte.

**ANDY-Score** bleibt als numerischer Gesamtscore **OFFEN**, bis seine Komponenten nachvollziehbar berechnet und validiert sind. Match-Resultate und messbare Execution-Kennzahlen können bereits separat veröffentlicht werden.

## Entscheidungsprinzip / Definition of Done

Eine Serie gilt als abgeschlossen, wenn:
- Matchdaten und Konfiguration vollständig referenziert sind,
- sportliche Ergebnisse und technische/AQP-Entscheidungen getrennt vorliegen,
- Lab-Kennzahlen aus den Rohereignissen nachgerechnet werden können,
- Farbanordnungen und Budgets korrekt ausgewiesen sind,
- Kosten und Erkenntnisgewinn eine nachvollziehbare Stop/Go-Entscheidung erlauben,
- die Dokumentation mit der tatsächlichen Game-/Lab-Implementierung übereinstimmt.

**Grundsatz:** ANDY garantiert gleiche, vorab definierte Prüfregeln – **nicht** dieselbe Anzahl an Partien.

---

### Verweise
- [ANDY-Dokumentation V0.9 Beta](https://andy-arena-com.github.io/andy-wps-collaboration/andy-dokumentation-regeln-lab.html)
- [Projekt-README](README.md)
- [Dokumentations-Checkliste](WPS-02-CHECKLIST.md)
- [Testfälle](tests/)
