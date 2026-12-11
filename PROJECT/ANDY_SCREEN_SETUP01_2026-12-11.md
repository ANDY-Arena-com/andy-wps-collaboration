# SCREEN_SETUP01 – Native APP-Drehzustände

**Stand 11.12.2026 · technischer Arbeitsvertrag, Version 0.1.** Ableitung aus tatsächlich zugänglichen Quellen und dem Screen-/Story-Entwicklungsauftrag. Kein bereits implementierter APP-Endpunkt. Native aktuelle Integration und Abnahme sind offen.

## Ziel und Abgrenzung

SELECT → PREPARE → PREVIEW → RECORD → ASSET. Die APP erzeugt den tatsächlichen Ausgangszustand, Screen dirigiert und zeichnet auf, Studio komponiert. Foundation 01 / Beyond the Scoreboard bleibt redaktionelle Referenz. Erste zwei Assets: Arena ca. 12 s und Observer ca. 15 s, dieselbe archivierte Originalpartie, endgültige Auswahl und Timing durch Screen-/Story-Thread. Keine vorbereitenden Dialoge, Mausbewegungen oder Browseroberfläche im fertigen Clip. Nur Replay/Archiv, keine Live-API-Aufrufe, keine Änderungen an Originaldaten. Noch kein neuer Screen-Editor, keine neue DB, kein duplizierter Replay-Controller, keine neue Film-Engine.

## Geprüfte technische Basis und Grenzen

1. MAC1-Producer-Archiv ANDY_Producer_MAC1_20261210_115806.zip (111 Einträge, 10.12.; nur andy/features/producer, nicht aktuelle Arena-/Observer-Implementierung) sowie spätere Producer-Patches. In light/archive.py existiert catalog() als Projektion von andy.application.adapters.andy_workspace_bridge.match_catalog(); Revision ist current_revision_id. archive_data(mid, revision, tempo, include_reasons=...) verwendet read_match(mid, revision, with_frames=True). Der Bridge liefert events, references, frames, catalog_row und report. references tragen match_id, revision_id, source_sha256, source_line und status. Der Light-Code verwendet bei vollständiger physischer Einzelpartie den Frame i+1 für Eventposition i; lifecycle records können die Position gegenüber der originalen Entscheidungsnummer verschieben. Nicht einfach decision index als Arrayoffset behandeln. Die alte Light-Exportrestriktion für Teilpartien/logical_resume gilt nicht automatisch für den allgemeinen Replay-Controller; POC zunächst auf vollständige physische Partien begrenzen, später separat fachlich erweitern.
2. GitHub OliverMerx/cair4_andy_game_v3/main: [Replay-UI](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/andy/features/replay/views/andy_replay_ui.py), Blob 8a28d6d60f7a17653a14928c8b38f49d2144225d. Tatsächlich eingesehen: /replay; clientlokale session (events/report/frames/position/playing/pace_seconds/theme); open_archive_match(mid) lädt aus SQLite, refresh_data() ruft build_frames auf; go_to(index) erzeugt replay_to_view_state und game_view.update; stop_play(), toggle_play(), tick(), filtered_indices(); Filter game/player/include_errors; Filteränderung setzt Position zurück. Native Adapter müssen dieselben Funktionen aufrufen, nicht das Brett nachbauen. Älterer Git-Stand verwendet noch direkt andy_v2_shadow.db; NICHT übernehmen oder feste DB-Pfade neu einführen. Aktuelle Workspace Bridge, Datenpfade, Replay-/Observer-Kopplung im realen V1-Quellstand vor Integration prüfen. GitHub-Pfad andy/features/producer/routes.py dort nicht vorhanden. Arena-Code der alten Basis besitzt start() für echte Live-Partie: nicht für Drehvorbereitung verwenden.
3. Producer routes.py der MAC1-Basis: bestehende lokale NiceGUI/FastAPI-App, install_producer_routes, /api/producer, lokaler Zugriff und bestehende Rollen-/Origin-Regeln; Modi studio/light/analysis. Gemeinsamer Store verwaltet Medien und Produktionen. STUDIO11-Bild↔Video-Austausch nativ bestätigt.
4. Screen-Handoff vom 10.12. berichtet SCREEN01_R02: zwei native Playwright-Testfilme, echte APP, automatische Navigation, Ratings/Model Cards, Scrollen in eingebetteten Fenstern, MP4 1920×1080/25 FPS, virtuelle 3840×2160-Fläche. Vollständiges 4K-Rendering und synchronisiertes Dual View nicht bestätigt. Aktueller SCREEN01/02-Runner-Quellcode liegt hier nicht vor; nicht neu implementieren. [Cast Masterplan](https://github.com/OliverMerx/cair4_andy_game_v3/blob/main/docs/ANDY-CAST-MASTERPLAN-v0.1.md).

## Minimale Erweiterung: ein Adapter an den existierenden Replay-Zustand

A. In der tatsächlichen Replay-UI (und erst danach Observer) die vorhandenen Lade-, Seek-, Tempo-, Filter- und View-Funktionen aus dem jeweiligen Clientkontext gezielt ansprechbar machen. Keine globale mutable Drehzustandsvariable, keine zusätzliche Engine. Identität über die vorhandene Workspace Bridge, nicht über sichtbaren Titel/Zeilennummer. Die manuellen Bedienelemente verwenden dieselbe Logik. Der Adapter kapselt lediglich die Reihenfolge: pausieren → Revision laden → Filter/Theme herstellen → Originalereignis auf vorhandene Frameposition auflösen → Ansicht/Observer-Bereich öffnen → UI fertig rendern → tatsächlichen Zustand zurückmelden. Filter vor Seek, weil Filterwechsel im eingesehenen Replay auf Start zurücksetzt. Kein sichtbarer Dateiauswahldialog. Unbekannte oder nicht verfügbare Zustände als Fehler melden, nicht stillschweigend einen anderen Match/Frame nehmen. Kein nachgebautes Cockpit.

B. Zwei bewusste Aktionen im vorhandenen Screen-Workflow: „Drehzustand übernehmen“ (aus tatsächlich aktiver Clientansicht lesen) und „Drehzustand laden“ (dieselben unterstützten Felder anwenden). Ein JSON-Drehzustand als Teil des existierenden Screen-Drehauftrags; separate JSON-Datei als portabler Austausch möglich. Nicht das gesamte NiceGUI-/Browserobjekt serialisieren, keine Sitzungsgeheimnisse/credentials, keine privaten Logs, kein neuer Projektstore. API/Bridge nur über bestehende lokale Zugriffs- und Rollenregeln; kein frei ausführbarer JS/Python-String im Auftrag. Konkrete Route oder Clientbinding erst am aktuellen Code entscheiden; keine vorgetäuschte vorhandene /api/producer/screen/setup-Route.

C. PREPARE liefert einen pausierten, stabilen ersten Frame. Bei Wunsch running wird der Replay-Start erst nach PREVIEW und bei RECORD ausgelöst (t=0), sonst wandert das Startbild beim Kontrollieren. Rückmeldung soll diesen Unterschied explizit enthalten. Readiness ist nicht bloß HTTP 200: Match-/Revision-/Frame-Identität, sichtbare Ansicht und unterstützte Filter müssen aus dem tatsächlich hergestellten Zustand zurückgelesen werden. Screenshot/erster Frame ist zusätzliche visuelle Abnahme, kein Ersatz für Zustandsvergleich. Der bestehende Playwright-Runner darf erst nach ready aufnehmen.

## Vorgeschlagener minimaler JSON-Datenvertrag (Feldnamen v0.1, Integration noch offen)

Beispiel mit Platzhaltern, keine bereits ausgewählte Produktionspartie:
```json
{
  "schema": "andy-screen-setup-v1",
  "source": {
    "kind": "archive",
    "match_id": "<existing match_id>",
    "revision_id": "<existing revision_id>"
  },
  "entry": { "kind": "decision", "index": 108 },
  "view": { "kind": "arena_replay" },
  "replay": { "on_record": "running", "seconds_per_event": 1.0 },
  "filters": { "game": "all", "player": "all", "include_errors": true }
}
```

Entscheidungsnummer meint Original-event.index, nicht Sliderindex. entry.kind=start und decision zunächst unterstützen; nach aktueller Quellenprüfung weitere Ereignisreferenzen (source_line/segment etc.). source_sha256 aus der tatsächlich aufgelösten Revision im Ergebnis zurückgeben. view.kind=arena_replay oder observer; Observer-Bereich nur über aus aktuellem UI abgeleitete stabile semantische IDs; keine geratenen Selektoren. Theme und unterstützte Ansichtseinstellungen aus aktuellem Client bei „Übernehmen“ speichern und beim Laden verifizieren. Nicht unterstützte Felder/Modi explizit melden. Keine freie Navigation in Live-Start oder Löschfunktionen.

Resultat (konzeptionell): status ready/error, resolved.match_id, revision_id, source_sha256, source_line, decision_index, frame_position (native Position nach Mapping), actual.view/replay/filters, record_start (paused/running), Fehlermeldung. Bei Abweichung keine Aufnahme. Frame-Warnungen/Evidenzstatus aus bestehender Replay-Logik erhalten und nicht durch Ready-Status verschleiern. Noch keine verbindlichen UI-Feldnamen für Observer, Ratings oder Model Cards behaupten.

## Erste Abnahme und Aufgabenverteilung

| Schritt | Studio-/Light-Thread (Backbone) | Screen-/Story-Thread |
|---|---|---|
| SELECT | vorhandene Katalog-/Identitätsauflösung | Partie, Ereignis, Informationsziel wählen |
| PREPARE | Replay-Adapter, Observer-Ansicht und überprüfter Readback | Setup-JSON erstellen |
| PREVIEW | native APP-Ausgangsansicht | Bildwirkung, Einstiegszeit prüfen |
| RECORD | eindeutiges Ready/Start-Signal | bestehenden Playwright-Runner, Scroll-/Cursor-/Spotlight-Regie weiterverwenden |
| ASSET | bestehender Studio-Medienimport, Bild↔Video-Tausch | 12s/15s MP4 übergeben, Timing mit Sprechertext abstimmen |

Abnahme in einem repräsentativen Durchlauf: gleiche Revision und Originalentscheidung mehrfach aus neuem Browserclient öffnen, tatsächlichen Zustand vergleichen; Filter-Roundtrip, pausiert/running, falsche Match-/Revision-/Entscheidungs-ID, kein Live-API-Aufruf, Originaldaten unverändert, dann beide native MP4s ohne vorbereitende Dialoge. Arena/Observer zuerst; Ratings und Cards erst mit konkretem Folgeauftrag. Screen-Rohclips ohne Branding (fertiger Film erhält gemeinsamen Brand Master). Keine neue Schutzbürokratie, lediglich tatsächliche Readiness des Drehzustands.

## Fehlende Basis für einen installierbaren Patch

Benötigt wird aktueller Code aus dem tatsächlich verwendeten V1-APP-Verzeichnis: APP-Entry/Route-Registrierung, Replay-Feature (Views/Controller/Adapter), Observer-Feature (Views/Controller/Integration), Workspace Bridge und ggf. von diesen direkt verwendete Shared-Shell-/GameView-/Theme-Module. Zusätzlich aktueller SCREEN01/02-Runner vom Screen-Thread für den gemeinsamen Aufrufvertrag. Keine .env, DBs, JSONL, API-Schlüssel, Medien oder gesamte private Arbeitsumgebung erforderlich. Erst Quellabgleich, dann kleinster nativer Patch, nicht auf ältere Git-Funktionen raten. Aktuelle Phase: Architektur- und Datenvertragsableitung; keine native PREPARE-Implementierung und keine Foundation-Aufnahme in diesem Schritt.

**Max Reduce auf Implementierungsebene. Maximale Vielfalt auf Anwendungsebene.**
