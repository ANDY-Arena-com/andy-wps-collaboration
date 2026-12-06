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

## 8. R12 — actual MAC1 snapshot and two targeted UI fixes (06.12.2026)

**Latest source basis:** user-provided ANDY_MAC1_CODE_CURRENT_20261206_113829_751567.zip, exported at 11:38:29 local time with Python 3.12.13. ZIP SHA-256 d5729424fecb208b8fa6f8dcdf31c1cc4c0a3f9260fe287a7865540addbf1e0f; all 444 manifest file hashes verified. This resolves the prior missing-current-source blocker in section 7. Preserve this local ZIP for thread handoff, not uploaded to public GitHub.

**R12 candidate:** ANDY_V1_R12_UI_FIX_INSTALL.zip, SHA-256 e32bc5042c1b8e3f5581a6a661a4f9632f85550c6fed4f6ee48d6acee72daa2f. Two program files plus one optional development browser test. No rule/data/port/architecture change. Installation check, apply and repeat apply verified on an extracted copy of the exact snapshot; only two existing files changed, new test added. Exact changed-file hash check protects subsequent local edits during installation; no new APP-side runtime guards. Native MAC1 installation/acceptance open.

- Observer: andy/features/replay/views/andy_observer_v7_host.py, tab_host. Full composed browser host on unmodified source reproduced JS SyntaxError: String.replace with replacement string andyFormalFrameTail expands literal dollar replacement patterns in the localizer (dollar-ampersand and dollar-apostrophe). The injected scripts become invalid and script text leaks into the DOM; height script never executes. All three fitted frames stay at initial 520/520/420 px. Correct the three insertion sites by using a replacement callback (fitted V7/GI/Economy, Pulse, lazy Geometry). Existing height algorithm, scroll geometry, language bridge contract, sandbox and data transport unchanged.
- Model history: andy/presentation/shared/components/andy_model_matches.py, model_matches_document. Embedded HTML/body had no opaque background; foreground from parent theme was already applied, leaving the body transparent and rendered white in native DARK screenshot. Apply the existing --amm-surface and --amm-text to the document background/foreground. Shared table and Cards/Ratings standalone modal unchanged.
- tests/test_v1_r12_ui_browser.py: six optional Chromium tests use actual composed Observer HTML, actual localizer and synthetic match/economy payload, plus 30-row shared history. Before patch two targeted cases failed as expected; after patch 42 selected tests passed (including 6 browser cases), and 6 browser cases passed again. 1440x820 in-app composition and 800x690 detached-layout composition with width change, language switch, hidden/reopened GI, Pulse and lazy Geometry; explicit polling avoids RAF throttling of offscreen frame in browser test. DARK/BROWN/LIGHT/PINK palette pairs, computed contrast, filter/height, existing standalone modal. No NiceGUI server or real detached window synchronization test; no original match replay engine acceptance claimed. Native full UI and full archive query remain pending.

**Next action:** install R12 on MAC1, restart on 8080, verify actual existing match Replay Observer (Visual Monitor / Intelligence Timeline / GI / Economy, end of content reachable) and Model Settings History (DARK and BROWN), including detached tab where relevant. Check remaining UI issues in the existing catalog without changing accepted functions. Then Physical Data Separation using current source and existing workspace path/copy contract, followed by Multi-Workspace and Living-Lab-Separation. Go-KO rule remains separately open. No reinstallation of R11 after R12. Update current source baseline after confirmed installation.

## 9. R13 — Cards and Ratings V2 external tabs (06.12.2026)

MAC1 user reports R12 Observer looks excellent, but has not checked all details yet. This is provisional visual feedback, not final acceptance. The user requests the same default in-app navigation and explicit external-tab arrow for Cards and Ratings. R13 candidate uses actual 11:38 MAC1 source plus R12; no R12 file changed.

Package: ANDY_V1_R13_EXTERNAL_TABS_INSTALL.zip, SHA-256 129fd94440e91304a149d73773524d1656593e10e7fcd94668d1212aabf23ba8. Seven files (six presentation files and one development test). Sidebar Cards callback opens existing /signature/ route in a native modal; arrow ↗ beside close uses shared button helper. Cards detached URL uses current origin/port, selected open actor and language; normal standalone data loading and other filters reset. Ratings V2 retains existing modal, real three-phase loader, calculation and sandbox; arrow opens a browser tab with the already computed srcdoc snapshot and restores profile, main view, filters, selected actor and detail state through a small parent/iframe message exchange. New tab bridge executes in the popup realm to preserve source-validated message semantics. No new backend endpoint or repeat rating calculation. Detached Ratings is an independent display snapshot, not a reloadable URL; Previous Ratings Board unchanged. Observer untouched.

Files: andy/presentation/shared/components/andy_external_tab.py; andy/features/cards/andy_cards_ui.py; andy/presentation/shared/shell/andy_v1_shell.py; andy/features/cards/index.html; andy/features/leaderboard/views/andy_ratings_v2_pilot.py and .html; tests/test_v1_r13_external_tabs.py. 42 selected tests passed (including 3 new tests and existing R12 browser tests). Actual Chromium Ratings popup tested with synthetic multi-profile snapshot, preserved rule profile, weight, view, language, sandbox, interaction after source page closed. Cards actual HTML exercised with mocked HTTP fetch/navigation because this environment blocks HTTP navigation; destination includes selected actor/language and a non-default port. Native NiceGUI/browser acceptance remains open. Installer check/apply/repeat passed on copy of actual MAC1 + R12 baseline. No data, rule, port-policy or architecture changes.

Next: MAC1 install R13, verify Cards and Ratings V2 sidebar modal and explicit arrow, no accidental tab on sidebar click. Remaining R12 detail acceptance (including history contrast) still open. Then continue targeted UI checks and agreed Physical Data Separation → Multi-Workspace → Living-Lab-Separation. No new architecture scope.

## 10. R14 — targeted UI stabilization (06.12.2026)

MAC1 screenshots show R13 Cards and Ratings opening in-app with external-tab arrows. External tab native interaction still not fully accepted. User requests seven UI corrections A–G; Observer R12 provisionally looks excellent.

Candidate: ANDY_V1_R14_UI_STABILIZATION_INSTALL.zip, SHA-256 ddb9656275ddf988222727a375f782ce0f58814f0c8ed1e9c896de5bc908e8c2. Actual MAC1 11:38:29 source plus R12/R13. 11 presentation files plus optional test. Check/apply/repeat on baseline copy passed. No engine/data/rules/port/architecture change.

- A: transparent live match info card had no reliable opaque surface in Arena context. Explicit existing Arena shell/theme surface and foreground, narrowly scoped.
- B: central SH-01 designer button height now feeds existing right-side geometry and clock, with fallback 36 px. Remove conflicting hardcoded 42/43 px sizes in relevant rules. Test-match badge aligns to same row. No new toolbar implementation.
- C: screenshot was TEST MATCH; existing request_stop branch intentionally hard-stopped test locally and bypassed normal stop progress. Toolbar confirmation followed by existing stop operation, test match now visibly acknowledges local completion; provider cancellation remains unconfirmed. Normal stop/Hard Kill contract unchanged. No research match created.
- D: receipt_long is the Resume trace button, hidden for fresh matches and visible for requested/attached continuation. Existing resume trace retained.
- E: startup animation already uses maximal z-index; compositor hint/transform animation adjusted. Native startup jitter root cause not reproduced, no timing or loading-work change; MAC1 check required.
- F: Ratings dialog header ANDY Ratings Board, arrow, close only; previous board button and duplicate top mast/intro removed from this view. Rating methodology/evidence and detached snapshot unchanged.
- G: Cards APP embed and explicit APP detach route hide standalone header, historical/version labels, language selector and JSON link; Refresh remains in navigation; existing language preference. Bare standalone route retains its original controls. Observer card link adds app=1 only; no Observer layout/data change.

32 selected tests passed, including 7 new cases: actual extracted Stop callbacks with LiveJob for regular/test, resume visibility contract, actual CSS and SH-01 generator in Chromium with normal/theater DOM fixtures (36 and 32 px), opaque info surface, Cards HTML with mock fetch/app-mode and visible Refresh, Ratings HTML/profile navigation; prior R12/R13 tests also pass. No full NiceGUI application/native MAC1 UI or live provider cancellation test. Actual startup jitter remains open.

Next: install R14 on MAC1, native verify A–G on 8080 (regular and TEST MATCH stop, resume trace, both Arena/Replay headers, Cards/Ratings detach, Observer height). Preserve working components; then Physical Data Separation, Multi-Workspace, Living-Lab-Separation as agreed. Final UI acceptance follows the three projects. Go victory timing and port-neutrality audit remain separate open items.
