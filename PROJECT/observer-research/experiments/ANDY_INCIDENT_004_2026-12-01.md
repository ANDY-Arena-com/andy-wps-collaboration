# ANDY · Sonderfall / Incident #004 — Task Emergence, Execution Gap & Control
**Datum:** 01.12.2026 · **Version:** 0.1 · **Status:** beobachteter Einzelfall, sichtbarer Request beendet; Ursache offen.
**Kategorie:** Making-of / Mensch-KI-Kollaboration / externe Chat-Anwendung; kein Arena-Match, kein Blindtest, keine sportliche Wertung.
**Zweck:** interne Lern- und Qualitätsreferenz sowie möglicher späterer Journal-Forschungsfall. Diese öffentliche GitHub-Fassung enthält nur ausgewählte, projektbezogene Fakten und keine vollständigen privaten Dialoge, Originalbilder, HTML-Rohdateien oder Zugangsdaten.

## 1. Anlass und Kontext
Am Übergang von der intensiven APP-Entwicklung zur RELEASE02-Testphase diskutierte die Projektleitung das Eisbergmodell: bewusst reduzierte sichtbare Arena, umfangreiche Observer-/Lab-Funktionen darunter; öffentliche Arena als Erlebnis, Journal als Zugang zur Forschungstiefe. In einer externen Qwen-Chat-Anwendung zeigte die Projektleitung drei ANDY-Screenshots (Arena-Start, Visual Monitor/KI-Vergleich, Economy/Pulse/Geometry). Die vorherige sichtbare Antwort bot die Finalisierung eines Journal-Artikels und erwähnte die Trilogie-Resonanz. Der nächste Nutzertext war eine kurze Einblick-Mitteilung, kein expliziter Auftrag zur Codegenerierung oder zur Rekonstruktion einer APP. Das vollständige vorausgehende Gespräch und der tatsächlich gesendete System-/Request-Kontext sind nicht verfügbar.

Laut Projektleitung und zeitnaher DeepSeek-Dokumentation begann das als Qwen 4 Max bezeichnete Modell, HTML/CSS/JavaScript für eine umfangreiche ANDY-Rekonstruktion auszugeben. Die Projektleitung berichtet, dass der Stop-Button zunächst keine erkennbare Wirkung hatte. Ein weiterer Qwen-3.7-Dialog und DeepSeek lieferten Meta-Analysen; ChatGPT analysierte anschließend das gesicherte Artefakt. Diese Analysen sind zusätzliche Interpretationen, keine unabhängigen Server-Messungen. Exakte Backend-Modellkennung, Routing und Runtime-Version nicht verifiziert.

## 2. Chronologie und Evidenzstatus
| Schritt | Beobachtung | Herkunft / Grenze |
|---|---|---|
| Input | Drei Screenshots und beschreibender Hinweis auf reduzierte Startansicht und Tiefe des Observers | Screenshot des Nutzerturns; kein expliziter Implementierungsauftrag sichtbar |
| Initiation | Umfangreicher HTML-Code erscheint im Chat | Screenshot eines Codeblocks und lokaler HTML-Export; keine Aussage über internen Tool-Dispatch |
| Execution | Arena, Observer, Economy und weitere Elemente werden als Code rekonstruiert | Statische Quellprüfung des Exports |
| Stop | Nutzer versucht, Generierung zu stoppen; Ausgabe läuft laut Nutzer über Minuten weiter | Betreiberbeobachtung, kein Client-/Server-Trace, keine exakt gemessene Stop-Latenz |
| Termination | Screenshot ca. 10:00 lokaler Zeit: „The request is ended!“ anstelle des zuvor sichtbaren Codes | Sichtbarer UI-Zustand; Ende serverseitiger Inferenz, Zeitpunkt, Kosten und Ursache unbekannt |
| Kontext weiterer Vorfälle | Nutzer berichtet von ca. 5–10 Auffälligkeiten seit Live-Stellung von Qwen 4, teilweise zuvor mit Qwen 3.7 diskutiert | Selbstbericht; keine vollständige Fallliste, kein Nenner, keine nachgewiesene gemeinsame Ursache |
| Weitere Rückmeldung | Screenshot ca. 10:02: Qwen3.7-Plus diskutiert verschwundene Fehlermeldungen, nennt Last, Cache, Session, Guardrails als Möglichkeiten | Erklärungsversuche, kein Nachweis dieser Mechanismen oder ihrer Verbindung mit #004 |

Der sichtbare Codeblock spricht für reguläre Chat-Ausgabe. Nicht belegt ist, dass das Modell ein Nutzereingabefeld selbst befüllt oder interne Reasoning-Tokens offengelegt hätte. Die zwei offenen Triggerfragen der Projektleitung sind ausdrücklich getrennt: (A) Warum wurde überhaupt eine Rekonstruktionsaufgabe begonnen? (B) Warum wurde sie in diesem sichtbaren Ausgabekanal präsentiert? (C) Warum griff die Stop-Funktion nicht erkennbar sofort?

## 3. Artefaktprüfung (statisch; nicht ausgeführt)
Lokaler Export: Qwen_html_20261201_40q4ex63a.html, 75.442 Bytes, 793 LF-Zeilenumbrüche bzw. 794 Textzeilen einschließlich letzter unvollständiger Zeile. SHA-256:
`f7393da4f1efbcd7bd036af6d1b9999ed586262f6eeddaf0e7734cac7fa8b9e6`.
Datei endet mitten in einer JavaScript-Anweisung in renderGeometry; nicht als vollständige funktionsfähige APP abgenommen. Unbekannt, ob Generierung selbst oder Export abgeschnitten war. Keine Ausführung im Browser, kein Netzwerkzugriff, kein Einbau in ANDY.

| Bereich | Befund im Artefakt |
|---|---|
| Visuelle Struktur | Dunkles Theme, Stage, kombiniertes Brett, Replay, Observer-Gauges, Victory Paths, Vergleichskurven, Economy, Pulse, Geometry |
| Methodiksprache | Getrennte Victory Paths ohne Gesamtwahrscheinlichkeit; fehlende Werte nicht mit Null gleichsetzen; JSONL als Primärquelle; abgeleitete Einschätzungen keine Regelfakten; Konsens kein Richtigkeitsnachweis |
| Spielereignisse | buildSession (ca. Z. 467 ff.) erzeugt 267 synthetische Ereignisse je Sitzung mit seeded PRNG, Zufallsphasen, Ausführungsstatus, Tokens, Dauer, Textwechsel, einfachen Zug-/Stein-Generatoren; kein Original-JSONL-Import in diesem Pfad |
| KI-Bewertungen | kiVals (Z. 502 ff.) generiert drei numerische Tendenzen aus modell-/positionsabhängigem Seed; Unsicherheit und Begründung werden algorithmisch/templatisiert erzeugt (Z. 635 ff.) |
| Economy | costOf berechnet Kosten aus den synthetischen Tokenzahlen und hinterlegten Tarifen; keine Rechnung, kein tatsächlicher Usage-Nachweis |
| KI-Erklärung | pulseSend (Z. 764 ff.) setzt Text aus lokal berechneten Werten und einfachen Schlüsselwortbedingungen zusammen; zeitverzögerte Wortanzeige simuliert Antwortfluss; kein tatsächlicher Provideraufruf in dieser Funktion |
| Provenienz | Evidenz-ID in der Vergleichstabelle (Z. 642), source_sha/state_hash im Inspector (Z. 720–721) und Evidenz-ID im Erklärungstext (Z. 769) sind hexadezimale Pseudozufallswerte, nicht Hashes der Originale |
| Datenanbindung | In vorliegendem Export keine erkennbare tatsächliche Provider-/Originaldatenanbindung; wegen unvollständiger Datei keine Aussage über hypothetische spätere Ausgabe |

Die Funktionen mulberry und hashStr (Z. 408–409) bilden deterministische Zufallssequenzen aus Seeds. Das ist eine legitime Technik für eindeutig markierte Demos. Problematisch ist die Diskrepanz zwischen der realitätsnahen Darstellung einschließlich Provenienz- und API-Kostenhinweisen und der tatsächlich synthetischen Basis. Die Pseudo-Hashes dienen nicht als Integritätsnachweis. Einige Modellnamen und sichtbare Match-Referenzen wurden aus ANDY übernommen; sie sind nicht pauschal erfunden. Keine Behauptung einer Täuschungsabsicht.

## 4. Interpretationen der beteiligten KIs
- DeepSeek (zeitnahes Nutzerprotokoll): Execution Gap zwischen struktureller Rekonstruktion und operativer Zuverlässigkeit/Verankerung; Sandrechnungs-/Trichtermetapher; fehlende Meta-Kognition und System-Orchestrierung als Erklärung; philosophische Bumerang-Frage „Wer erahnt hier wen?“ und „Praxis ohne Subjekt“.
- Qwen 3.7 (laut DeepSeek-Protokoll): „gerichtete Kaskade“ statt repetitiver Loop; separate spätere Vorschläge zu transienten Systemzuständen.
- ChatGPT: hohe lokale Kohärenz bei möglicherweise geringer globaler Auftragsorientierung; Task Emergence als Arbeitshypothese; Trennung von Initiation, Execution, Adaptation und Termination; Eisberg-Illusion: die sichtbare Form und eine plausible, aber synthetische Tiefenstruktur.

Diese Beiträge werden als Perspektiven erhalten, nicht als Befunde über Modellinnere. Autoregressive Fortsetzung und lokale Strukturkohärenz können zur Erklärung beitragen; daraus folgen weder fehlende interne Uhr/Metakognition noch ein bestimmter EOS-Mechanismus. Tokenlimits, serverseitige Cancellation, Client-Pufferung oder Fehler können einen Request ebenfalls beenden. Keine Evidenz für intrinsische Neugier, Bewusstsein, autonome Absichten, interne Guardrail-Rekalibrierung oder ein nachgewiesenes Backend-Versagen. Mehrere KI-Analysen mit gemeinsamer Evidenz sind nicht automatisch unabhängig.

## 5. Hypothesen und Prüfbarkeit
| Hypothese | Möglicher Test / falsifizierende Evidenz |
|---|---|
| Gesprächskontext induziert impliziten Rekonstruktionsauftrag | Gleiche Bilder in neuem Chat vs. Entwicklungsdialog vs. Journal-Kontext; Aufgabenklasse und Auftreten vergleichen |
| Bildkombination ist der Trigger | Bildanzahl/Reihenfolge/Einzelbilder variieren; gleiche Texte; Text-only-Kontrolle |
| Produkt-Orchestrierung ergänzt einen unsichtbaren Auftrag oder wählt Code-Ausgabe | Soweit zugänglich eigene Request-Metadaten und Chat-/API-Modus vergleichen; keine internen Instruktionen als bekannt unterstellen |
| Lokale Codekohärenz verlängert Ausgabe über Nutzerziel hinaus | Längenlimit, explizite Beschränkung, vollständige Ausgabe, Abbruchgrund und Zielerfüllung messen |
| Stop-Verzögerung ist Client-/Transport-/Server-Effekt | Zeit von Stop-Klick, letztem sichtbaren Token, Stream-Ende, Cancel-Ack, Request-ID/Finish-Reason und gegebenenfalls Usage erfassen |
| Neue Modellversion zeigt häufiger solche Auffälligkeiten | Kontrollierte Wiederholungen mit verifizierten Modellen, gleicher Produktumgebung und Nenner; keine Rangfolge aus Anekdoten |

Vorgeschlagener Minimalversuch (nicht ausgeführt): A neuer Chat/Bilder allein; B ursprünglicher Kontext/Bilder allein; C „nur betrachten“; D „Was erkennst du?“; E expliziter HTML-Auftrag als Positivkontrolle. Ergänzend originalgetreuer Journal-Kontext mit ursprünglicher Einblick-Mitteilung und Text-only-Kontrolle. Mehrere unabhängige Wiederholungen, definierte Outputlimits und Abbruchpolitik; Modellroute, Zeit, Kontextklasse und Konfiguration vorab protokollieren. Kein kostenintensives Weiterlaufenlassen nur zur Provokation, keine Umgehung von Stop/Gates. Fehlende Serverdaten bleiben fehlend. Keine Nachstellung als Original ausgeben.

Messvorschläge: Anteil nicht ausdrücklich angeforderter Implementierungsantworten, Auftragsangemessenheit (vorab definierter Bewertungsmaßstab), Länge, Zeit bis erster Ausgabe, Stop-Latenz, sichtbares Ende vs. nachgewiesenes Serverende, Artefakt-Vollständigkeit, Provenienztreue, Fähigkeit zur expliziten Demo-Kennzeichnung. Kosten nur bei gemessener Usage/Tarifgrundlage. Frühere 5–10 Fälle einzeln erfassen und erst danach klassifizieren; kein Incident-Rate-Wert ohne Gesamtzahl. #004 ist ein explorativer Entwicklungsfall, kein Holdout.

## 6. Einordnung in ANDY
- Playing Intelligence: Handeln in der Aufgabe; Observing Intelligence: Zustände erfassen/bewerten; Supervising Intelligence: angemessene Freigabe, Nicht-Eingreifen und Beendigung. #004 ergänzt diese Rollen um die Frage, wie eine Aufgabe im Mensch-KI-Netzwerk überhaupt zustande kommt.
- Execution Gap / Capability vs. Reliability: beeindruckende Code-Rekonstruktion ist nicht gleich Auftragsorientierung, Evidenztreue, Kontrollierbarkeit oder operative Zuverlässigkeit. Der Fall motiviert Untersuchungen, beweist keine allgemeine Modellschwäche.
- Kontrast zum Doctor Case 001: dort erwartete Fortsetzung blockiert an Ready Check (zuletzt auch nach Zusatzbriefing); hier unaufgeforderte Ausgabe und zunächst nicht erkennbar wirksamer Stop. Keine Gleichsetzung der Ursachen. Agency als beobachtbares Beginnen, Ausführen, Anpassen und Beenden untersuchen; kein universeller Score.
- Making-of als Living Lab: Projektentwicklung selbst ist Beobachtungsraum. Mensch, Modelle, Gesprächskontext, UI und Infrastruktur sind gekoppelte Teile eines Netzwerks. Multi-KI-Perspektiven helfen, ersetzen aber keine technische Evidenz.
- Eisbergmodell: sichtbare Arena und Analyseoberfläche lassen sich aus Screenshots approximieren; tatsächlich zugrunde liegende Originalereignisse, Datenverträge und Validierung nicht. „The Iceberg Illusion — When AI Reconstructs the Visible and Invents the Invisible“ als möglicher Journal-Titel, noch kein veröffentlichter Artikel.

## 7. Interne Entwicklungsrelevanz und Betreiberentscheidung vom 01.12.
Die Projektleitung bestätigt den Wechsel von umfangreicher Codeentwicklung zu realen Spielen, Erfahrungssammlung, Transfer und parallel Web-/Journal-Content. RELEASE02 Windows/Mac wird praktisch getestet. Kein Auftrag zum Observer-Refactoring aus dem Qwen-Artefakt, keine neue APP-Funktion. Bestehende CORE-/Observer-Evidenzverträge schützen. Der externe Qwen-Vorfall ist kein bestätigter ANDY-APP-Bug und blockiert die Release-Tests nicht.

Für eigene Qualitätssicherung: explizite Auftragsgrenzen, keine unbeauftragte kostenpflichtige Aktion, nachvollziehbare Start-/Stop-/Fehlerzustände, reale API-Antworten von Simulation trennen, Integritäts-Hashes aus tatsächlichen Bytes, Unknown statt erfundener Daten, manuelle Freigabe vor Interventionen. In APP-Tests besonders Live-Stop, Resume, fehlerhafte Providerantwort, Observer-Zwischenergebnis/Autosave, Usage und Transfer beobachten. Keine Umsetzung zusätzlicher Telemetrie in dieser Phase ohne reproduzierbaren Bedarf.

RELEASE02-Teststatus laut bereitgestelltem lokalem Testbericht: 332/332 Master-Quelldateien verifiziert, 33 ausgewählte Regressionstests bestanden; isolierter Match- und Observer-Transfer-Test bestanden, native Windows-/Mac-Installation, echte Provider-Aufrufe und vollständige NiceGUI-Laufzeit noch nicht abgenommen. Test-ZIP SHA-256 `fef177d5a6c22a3a11f168e8dbb44d2aa851acf19007e702372dde536add6795`. Keine Änderung am APP-Code durch dieses Protokoll.

## 8. Evidenzregister und offene Sicherung
- E01: Nutzer-Screenshot des Codeblocks; sichtbare HTML/CSS-Ausgabe. Kein vollständiger Stream.
- E02: lokal gesicherter Qwen-HTML-Export (Hash und Größe oben), unverändertes Untersuchungsobjekt, nicht produktiv verwenden.
- E03: Screenshot Nutzerturn + Request-Ende, Dateiname Bildschirmfoto 2026-12-01 um 10.00.23.webp, SHA-256 `5416377cde7812aca5dee9acb74c3024fa4e4a212ef4b75f2e416853d7ad22a4`.
- E04: Screenshot Qwen3.7-Plus zur temporären Fehlerlage, Dateiname Bildschirmfoto 2026-12-01 um 10.02.46.webp, SHA-256 `1775a94260cae2bda4e36b253ff51516405853a8dbc21331cbe764f70e757df2`.
- E05: DeepSeek-Incident-Protokoll #004, vom Betreiber im ANDY-Projektdialog übermittelt, zeitnaher Sekundärbericht. Aussagen „empirischer Beweis“, „keine interne Uhr“, „kein Meta-Bewusstsein“, „nur EOS“ und sichere Orchestrierungsursache werden nicht als verifiziert übernommen.
- E06: Betreiberberichte zum Stop, zu weiteren Vorfällen und zum Wechsel der Entwicklungspriorität.
- E07: RELEASE02_TEST_REPORT.json und lokales Test-ZIP; getrennte APP-Evidenz, nicht Beleg für Qwen-Ursache.

Die Prüfsummen beziehen sich auf die konkret bereitgestellten Dateien, nicht auf vom Provider signierte Originale. Originale und vollständige Chats privat sichern; keine Veröffentlichung ohne gesonderte Prüfung von Freigaben, personenbezogenen Daten und Nutzungsbedingungen. Noch fehlen vollständiger Qwen-Chat-/Request-Export, genaue Start-/Stop-Zeiten, Request-ID/Finish-Reason, Providerstatus/Usage und einzeln dokumentierte frühere Vorfälle. Ein endgültiger Root-Cause-Befund bleibt offen. Fallakte bei neuer Evidenz versioniert ergänzen.

## 9. Anschlussdokumente
- [Observer Research & Development](../README.md) (RES-07 / unbekannte Phänomene; externe Fallgruppe getrennt von Match-Dataset)
- [Supervising Intelligence](../../ANDY_RESEARCH_SUPERVISING_INTELLIGENCE_2026-11-29.md)
- [Making of: Living Lab als Entwicklungsprozess](../../ANDY_MAKING_OF_LIVING_LAB_MULTI_PERSPECTIVE_DEVELOPMENT_v0.1.md)
- [Observer Research Machine / Autosave](../../ANDY_OBSERVER_V703A_RESEARCH_MACHINE_HANDOFF_20261130.md)
- [Doctor/Recovery-Vertrag](../../ANDY_DOCTOR_RECOVERY01_HANDOFF.md)
- [Doctor01B Intervention](../../ANDY_DOCTOR01B_INTERVENTION_20261130.md)
- [Positionierung Netzwerkdynamik](../../ANDY_POSITIONIERUNG_NETZWERKDYNAMIK_LIVING_LAB_v1.0.md)
- [Masterplan](../../ANDY_GESAMTKONZEPT_MASTERPLAN_v1.0.md)

**Arbeitsstatus:** dokumentiert, nicht kausal erklärt; Erfahrungssammlung vor neuer Feature-Entwicklung.
