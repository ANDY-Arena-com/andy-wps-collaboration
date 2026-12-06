# ANDY V1 — Aktuelle Thread-Übergabe / Fortsetzungsstand
**06.12.2026 · maßgeblicher operativer Einstieg für neue App-/Architektur-Threads · bei jeder abgenommenen Lieferung fortschreiben.** Keine APP-Implementierung oder native Gesamtabnahme durch dieses Dokument.

## 1. Auftrag und aktuell gültige Reihenfolge

MAC1 alleiniger Entwicklungs-/Release-Master, MAC2 und Windows nach Abnahme aus derselben Codebasis. Der Projektleiter arbeitet vorläufig auf Port 8080. Das ist eine Arbeitskonfiguration, keine Berechtigungsregel. Ältere Reihenfolgen oder 8080/8082/8083-Rollenzuordnungen in den historischen Übergaben sind nicht mehr als absolute Portvorgaben zu interpretieren.

- Zunächst aktuelle UI auf 8080 verifizieren, nachweislich blockierende bzw. klar isolierte UI-Fehler gesammelt gezielt korrigieren. Was funktioniert, nicht erneut anfassen. Keine neue visuelle Gesamtrevision vor den Strukturprojekten.
- Danach genau drei begrenzte Architekturprojekte: **Physical Data Separation (V1-02B.2b) → Multi-Workspace (V1-02B.3) → Living-Lab-Separation (V1-03)**. Portneutralität innerhalb der ersten beiden erledigen, kein viertes Projekt.
- Dann finale UI-Konsolidierung, native Gesamtabnahme auf MAC1, gemeinsamer kumulativer Release für MAC2/Windows, stabile V1-Basis und funktionale Produktpflege. Kein genereller Refactor, keine zusätzliche Optimierungsrunde, keine neuen redundanten Guards/Caches.
- Separater fachlicher P1-Punkt: Go-Siegzeitpunkt bei variablen Profilen; vor Regeländerung explizite Entscheidung, Originalpartien nicht umwerten.

Verbindliche Referenzen: [Architektur und PORT-NEUTRALITY](ANDY_V1_ARCHITECTURE_2026-12-05.md), [UI-Abnahme einschließlich Regelkonflikt](ANDY_V1_UI_RESTORATION_2026-12-06.md), [Entwicklungsrichtlinien](ANDY_DEVELOPMENT_REGRESSION_POLICY_2026-11-21.md). Alte 04.12.-Issues (Transfer reparierter Partien, Hard-Stop/Attempt-Evidenz, Replay/Observer, Sidebar-Parität, Research-Export) gegen tatsächlichen aktuellen Stand abgleichen, keine automatische Wiedereinführung oder Doppelarbeit. [Historische Start-Hier-Übergaben](ANDY_THREAD_START_HIER.md).

## 2. Tatsächlicher Stand und Lieferkette

APP-Quellbasis: lokales Repository cair4_andy_arena_v1; MAC1 benutzt vorhandenen Python-Interpreter im Conda-Environment cair4_env, Windows Python 3.12.10 / .venv (bisheriger Arbeitsstand). Lokale Pfade und Interpreter im neuen Thread anhand des aktuellen Startprofils überprüfen. Keine API-Schlüssel, privaten Pfade, Datenbanken oder Originalprotokolle in diese öffentliche Doku übernehmen.

| Lieferobjekt | Beleg / Grenze |
|---|---|
| ANDY_V1_02B2A_WORKSPACE_PREP_INSTALL.zip | Vorbereiteter Code-/Data-Root-Vertrag und offline geprüfte Datenkopie; kein produktiv aktivierter externer Workspace. |
| ANDY_V1_R10_COMPLETE_INSTALL.zip | Variabler Go:Chess-Parameter und Downstream-Integration. MAC1 meldete zuvor R10d-Pilot 97 Offline + 19 native + 2 historische Tests bestanden; 145 historische 1:1-Partien mit 10.937 identischen Replay-Frames, 2 rekonstruierte Doctor-Freigaben. Native vollständige APP-/Transferabnahme nach Installation weiterhin separat. |
| ANDY_V1_R11_UI_RESTORE_INSTALL.zip | 18 Code-/Testdateien, 43 selektierte Tests und isolierte Chromium-Layoutfixtures; kein vollständiger nativer NiceGUI-Test. Native Rückmeldungen weisen weitere Clipping-Fehler nach. |
| ANDY_V1_R11_MODEL_DETAILS_INSTALL.zip | 3 Programmdateien + Test: Settings-Tarife, gemeinsame Partienübersicht; 31 selektierte Tests und Browserfixture. Native Ansicht der History bestätigt eingebettete Tabelle, aber unlesbaren weißen Hintergrund. Tariftabelle und alle Bedienfunktionen nicht vollständig abgenommen. |

SHA-256 der in diesem Arbeitskontext erneut vorhandenen ZIPs (kein Nachweis der auf MAC1 installierten Dateihashes):
- R10_COMPLETE: 5ab855a1592e599b5fdbe551f80b520476fbfd585d0b34f6187cb9b472bb2f6e
- R11_UI_RESTORE: 4b41bce2cb1da7eec2d619bd92b7ba138247d84969cacc5435e560f8e19023d3
- R11_MODEL_DETAILS: bd156ed79dec84c00735adf891ae5efb1570a450cb7ed280995b8a643671b304

Die letzten beiden ZIPs enthalten Installer, Patch und README; vorherige Nutzung: ZIP nach Downloads entpacken, jeweiliges Python-Installerskript mit --check bzw. --apply im Projektverzeichnis ausführen. Lokale Patches/Änderungen können vom rekonstruierten Kandidaten abweichen. Die ursprüngliche bereitgestellte Quellbasis war ANDY_MAC1_SLIM_20261205_000325_522153.zip, danach mehrere Inkremente. Ein neuer Thread darf nicht einfach eine ältere ZIP als aktuellen Master behandeln. **Vor der nächsten produktiven Änderung den tatsächlichen jetzigen MAC1-Quellstand erneut als Code-only-Snapshot bereitstellen und mit den gelieferten Patches vergleichen.** ZIPs lokal aufbewahren und bei Bedarf neu anhängen; diese öffentliche Dokumentation archiviert sie nicht. Keine Schlüssel, Logs, Matchdaten oder lokale Geheimkonfiguration exportieren. Keine alten Installationen wiederholen nur weil sie im Register stehen.

## 3. UI: bestätigte Befunde und Prüfaufträge

| Bereich | Aktueller Befund / Aufgabe |
|---|---|
| Replay Delete | Auf 8084 nicht sichtbar, auf 8080 sichtbar (native Screenshots 06.12. 10:35/10:45). Keine echte Löschung getestet. Ursache in andy/infrastructure/archives/andy_match_purge.py: replay_delete_allowed verlangt Studio-Port 8080. Nicht bloß weiteren Port freischalten. |
| Observer Clipping | Auf 8084 und nochmals auf 8080 sichtbar (Screenshots 10:31, 10:58). Monitor/Intelligence Timeline, KI-Vergleich/Charts und Economy unten abgeschnitten, nach Entfernung innerer Scroller. Ein gemeinsamer vertikaler Scrollbereich, vollständige Inhalte auch nach Datenupdates/Expanderwechsel; keine Portannahme. |
| Settings History | Auf 8084 weiße Filter-/Tabellenflächen mit fast weißer Schrift im DARK-Design (10:27). Auf 8080 noch zu prüfen. Bestehende gemeinsame Model-Matches-Tabelle beibehalten, nur Darstellung reparieren. |
| Settings Tarife | Freigegebene Versionen oben als Tabelle, Gültigkeit getrennt vom Freigabestatus, Eingabe darunter; median Input/Output-Vergleich TBD, nicht implementieren ohne Definition vergleichbarer Routen/Zeiträume. Historie enthält Modellpartien, technische Zuordnung nachrangiger Expander. |
| Settings Bedienung | Kompakter Kopf, alle Modellzeilen/Tabs erreichbar, Bearbeitbarkeit und Speichern, Tarife/Import/Export, Theme-Kontrast und Loader auf 8080 prüfen. |
| Arena | Brett + Cockpit nebeneinander, dynamische Skalierung, Header ohne Überlagerungen, Split-Screen, Info-Button für tatsächliche Matchparameter, Gewicht und Go:Chess sichtbar. Go-Selector-Feinschliff offen. |
| Observer weitere | Drei KI-Spalten und drei Charts nebeneinander, Model Cards aus exakter API-Route, In-App/Detach, Live-/Replay-Sync, NiceGUI-Timer-Kontext, keine ungefragte Navigation. |
| Replay/Cards/Ratings/Data | Gewicht und Go:Chess in Anzeige/Filtern, Sortierung über Spalten vor Paging, Originalinformationen, gemeinsame Match-History, Profile getrennt, einheitliche externe Tab-Buttons, Sprache und Theme. |
| Transfer/Loader | BROWN-Theme, alle Inhalte erreichbar, Auswahl/Filter/Sortierung/Preview, reale Fortschrittsanzeige, regulärer Partientransfer inkl. Observer/Resume/Refund; native Cross-Device-Abnahme offen. Zentral sichtbare Loader, keine simulierten Fortschritte. |

Die vollständigen Einzelanforderungen verbleiben im UI-Abnahmekatalog. Nicht pauschal als behoben markieren, wenn ein Installer geliefert wurde. Native Befunde schlagen isolierte Fixtures.

## 4. Erster technischer Quell-Audit (06.12., lesend)

Untersucht wurden **rekonstruierte Kandidaten aus den vorhandenen R10/R11-Paketen**, nicht der derzeit laufende MAC1-Code. Noch keine neuen Patches.

- Observer: andy/features/replay/views/andy_observer_v7_host.py, fit_views / _FIT_JS / fitDocument: erzwingt overflow:hidden in den eingebetteten Dokumenten; watchHeight übernimmt per postMessage gemessene Höhen aus ausgewählten DOM-Elementen (V7 header/main/sideNav, GI #app, Economy main). Startwerte 520/520/420 px. Genau prüfen, ob Messung, Dokumentstruktur, postMessage oder CSS/Containerhöhe den realen Clipping-Befund verursacht; kein weiterer Fix allein auf Basis einer synthetischen Testseite.
- Model history: andy/presentation/shared/components/andy_model_matches.py / .js, model_matches_document; iframe-Dokument setzt --amm-text/--amm-surface/--amm-border aus Parent-CSS, html/body ohne ausdrücklich gesetzte Hintergrundfarbe. Tatsächliche Designer-Variablen, Vererbung und berechnete Farben im nativen eingebetteten Dokument prüfen; gemeinsame Modal- und Embed-Funktion erhalten. Änderungen aus R11_MODEL_DETAILS betreffen außerdem andy/presentation/shared/shell/andy_settings.py und tests/test_v1_r11_model_details.py.
- Port/Workspace: andy/application/andy_instance.py trennt code_root und data_root als Properties, aber root-Auswahl für allgemeine Workspaces ist noch nicht produktiv aktiviert. ROLES enthält legitime Defaults; separater Factory-Zweig verlangt unter bestimmten Umständen explizit Port 8083. andy/infrastructure/models/andy_model_registry.py enthält eine Factory-Rollen/Port/Pfad-Bedingung. andy/features/factory/queue_ui.py hat feste Links zu 8082. andy/presentation/shared/shell/andy_parallel_ui.py bietet feste Portvorschläge plus frei wählbarem Port; Vorschläge sind nicht automatisch Fehler. andy_runtime_processes.py verwendet 8080 als Fallback. Das sind Audit-Kandidaten, keine nachgewiesenen Fehler außer Replay Delete.
- Replay Delete: delete_match prüft zusätzlich einen festen Datenordnervertrag (lokales Root oder spezieller ANDY_8082-Testordner), Archiv-/DB-Zuordnung, Locks und aktive lokale Arena. Deshalb reicht das Entfernen der Portbedingung allein für neue Workspaces nicht. Richtige Löschsemantik anhand aktueller Quellen und vorhandener Rollen/Workspace-/Lifecycle-Verträge prüfen, echte Schutzfunktionen nicht pauschal abschaffen. Keine destruktiven Tests auf Forschungsdaten.
- Physical Separation: andy/application/andy_workspace.py enthält bereits prepare_copy und inventory für gestoppte Offline-Datenkopien inklusive Hash- und SQLite-Integritätsvergleich. Vorhandenes nutzen, nicht parallelen Datenmanager erfinden. Prüfen, welche Root-Verbraucher noch auf Installationspfade angewiesen sind. Quell-/Datenbesitz, echte Leserechte und Datenstandort sind unabhängig.

## 5. Architektur-Abnahme je Projekt

**Physical Data Separation:** echte externe lokale Data Root aktivieren, keine reine Kopie; bestehende Pfadadapter nutzen. Stop/Start/Resume/Refund, Replay/Doctor/Observer, Registry/Tarife, Transfer/Export, Settings und relative Ressourcen prüfen. Originale, SQLite-Zählungen und logische Matchidentität vor/nach Vergleich. Lokale Konfiguration/Secrets nicht im Workspace verteilen. Rollback zum ursprünglichen Datenbestand vorhalten, nicht überschreiben.

**Multi-Workspace:** ein Code, mehrere unabhängige Datenbestände, Auswahl zunächst beim Start. Gleicher Workspace mit parallelen Prozessen vs. getrennte Workspaces klar unterscheiden. Gleichwertige Studio-Rolle und Berechtigungen auf 8080/8081/8084 → gleiche Funktionen. Abweichende Rolle/echtes Read-only bleibt wirksam. Kein Port-Registry-System, keine ungewollte Kopplung an Nummer oder Abweichung vom Startport. Native macOS/Windows-Abnahme und disposable Delete-Test.

**Living-Lab-Separation:** optionaler Lab-/Research-Bereich auf gemeinsamem Core, kein Fork. Normaler Partientransfer bleibt APP/Settings; vollständiger/selektiver Research-Export gehört ins Lab. Arena, Replay, Observer, Cards/Ratings und Data Core nicht an optionale Lab-Installation binden. Bestehende Forschungsfunktionen und Datenverträge bewahren, kein neues Forschungsprogramm.

**Final UI:** gemeinsamer Katalog, Native Browser/Theme/Sprachen, Fenstergrößen, live/replay/extern, alle Tabellen/Funktionen. Danach kumulativer codebezogener Rollout auf MAC2 und Windows, lokale Daten/Config erhalten. Keine bezahlten KI-Partien allein für UI-/Architekturabnahme.

## 6. Fachlicher Go-KO-Fall und redaktionelles Learning

Fable (Weiß) vs. Astra (Schwarz), Match vom 05.12., 2:1/v1.2: X195 72 Go-Kontrollpunkte bei 1.317 Resttokens; keine Beendigung, später nicht ausgeführte Budget-Überschreitung und TKO. Engine und Prompt prüfen derzeit am letzten eigenen Go-Slot. Sofortige Prüfung nach jedem ausgeführten eigenen Go-Zug ist Vorschlag, Regel-/Versionsentscheidung offen, Originalresultat bleibt. Kostenanzeige 22,79214 vs. 2,35221 USD Referenztarife, keine Rechnung; Reasoning-Zähler sind keine offengelegten inneren Gedanken oder direkter Compute-Nachweis.

[Agile Mona Lisa – Software in the Age of Evolving Intelligence](../research/andy-lab/CROSSOVER/AGILE_MONA_LISA_EVOLVING_INTELLIGENCE_v0.1_2026-12-06.md): prioritärer Crossover, jetzt mit Friktion (Clausewitz-Analogie) und Error Intelligence. Produktive Requirements Discovery vs. vermeidbare Regression; Erkenntnis muss durch Ursachenanalyse und wirksame Umsetzung erhalten bleiben. [Making-of MO-16–18](ANDY_MAKING_OF_STORIES_20261130.md). Kein technischer Auftrag aus Artikel oder Publikationsfreigabe. Die drei Projekte bleiben begrenzt.

## 7. Fortsetzung ohne Kontextverlust

**Nächster konkreter Schritt:** aktuellen MAC1-Code-only-Snapshot beschaffen; parallel native 8080-Befunde gegen Abschnitt 3 abgleichen. Observer-Clipping ist auf 8080 bereits nachgewiesen; History-Kontrast erneut prüfen. Kleine zusammengehörige Fixes gesammelt ausliefern, keine rekonstruierte Zwischenbasis als sicheren Produktionsstand ausgeben. Danach Physical Data Separation mit vorhandenem Root-Vertrag. Keine neue generelle Architektur-Debatte.

Bei jedem neuen Lieferstand hier **Datum, Paketname/Hash, tatsächliche Quellbasis, geänderte Dateien, wirklich ausgeführte Tests, native Rückmeldungen, verbleibende Fehler, nächste Aktion** ergänzen. Erfolgreicher Installer ≠ native Funktionsabnahme. Bei Threadwechsel: dieses Dokument, Architektur, UI-Katalog und aktuellen tatsächlichen Code lesen; neue ZIPs/Screenshots bei Bedarf anhängen. Keine bloßen Chat-Zusammenfassungen als Beleg. Kein Code im Hintergrund versprechen, keine unaufgeforderten Änderungen. Aktueller Blocker: exakter nach R11 lokal installierter MAC1-Quellstand ist in dieser Arbeitsumgebung noch nicht neu erhoben.
