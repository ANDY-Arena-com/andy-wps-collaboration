# ANDY Producer – Common Framework und Shared Asset Center
Stand: 09.12.2026 · Kandidat 10a9d4 · native Abnahme offen

Fortsetzung von [Producer Light 10a8](ANDY_PRODUCER_LIGHT_10A8_HANDOFF_2026-12-08.md) und [V1-Architekturübergabe](ANDY_V1_THREAD_HANDOFF_2026-12-06.md). Dieser Text dokumentiert die konzeptionellen Entscheidungen und den tatsächlich lokal geprüften Producer-Kandidaten; kein APP-Release und keine Veröffentlichung privater Produktionsdaten.

## 1. Leitidee und Aufgaben
Kleine Kunstwerke mit knallharter Analytik dahinter. Künstlerische Freiheit bei Inszenierung, strikte Evidenztreue bei Spielzuständen, Entscheidungen und Ergebnissen. Arena/Factory erzeugen Originalereignisse, Replay/Observer erschließen sie, Living Lab forscht; Producer vermittelt. Marketing und Redaktion wählen, prüfen und veröffentlichen. Keine zweite Partien-DB oder Modellverwaltung. MAC1 bleibt APP-/Architektur-/Release-Master, MAC2 Producer-Arbeitsplatz; Änderungen nur im Producer-Feature, vorhandene Workspace Bridge und Pfadverträge bewahren.

## 2. Drei Arbeitsweisen, ein Rahmen
| Bereich | Light | Filmstudio | Analysis Studio |
|---|---|---|---|
| Produktionsziel | vollständige Partie inszenieren | Geschichte erzählen | Erkenntnis vermitteln |
| Regie | standardisiert | freie Szenen/Spuren/Timeline | analytische Regie, konzeptionell |
| Header/Transport | gemeinsamer Kern | Referenz für vollständige Bedienung | gemeinsamer Kern |
| Navigation/Fenster | gemeinsame Regeln | zusätzliche Werkzeuge erhalten | gemeinsame Regeln |
| Medien | gemeinsame Asset-Zentrale | führende Funktionsreferenz | gemeinsame Asset-Zentrale |
| Ausgabe | MP4/JPG, interaktives HTML | Film, Journal, Shorts etc. | Whitepaper, analytische Filme/Grafiken etc. |

Keine individuellen Rahmenelemente je Modus; Unterschiede bei Features und Storytelling. Vollständigen Studio-Transport erhalten: Play/Stop, vorherige/nächste Szene bzw. Phase, separate 0,1-s-Einzelschritte, Zeitregler und direkte Zeiteingabe. Stop hält Position. Gemeinsame schwebende Arbeitsfenster bzw. Modale für abgeschlossene Aufgaben, keine erzwungene feste Seitenleiste. Keine Funktion allein aufgrund ähnlicher Icons entfernen. Das Framework ist derzeit eine erste Konsolidierung, kein vollständig gemeinsames Projektmodell/Renderer. Analysis ist ein Rahmenprototyp ohne Analyse-, Projekt- oder Exportengine.

## 3. Produktions- und Publikationsprinzip
Light: Bildpalette, individuelle Duell-Signaturen (je Seite Schachfigur + Go-Stein), neutrale schwarztransparente Statusflächen, kurze filmische Regie mit Countdown am sichtbaren Brett, Materialbretter (Arena Glass, Classic Light, Marble), separate MP4/JPG-Ausgabe und interaktives HTML. Ziel für öffentliches HTML: reduzierte Gestaltung, gemeinsame Farb-DNA, Detail-Overlays, optional später überprüfte Observer-Auszüge; endgültige Trennung noch offen. Originalspiel bleibt unverändert. Thematische Spielfiguren auf dem Brett sind Renderer-/Stilparameter, keine dekorativen Medien.

Publication Center als gemeinsamer Einstieg mit modusspezifischen Profilen, nicht als starre Zuordnung von Modus zu Kanal. Beispiele: Light YouTube-Text und Direktupload (geplant), Studio vorhandene Journal-Vorschau, Analysis Whitepaper (geplant). Journal, YouTube, Instagram, LinkedIn und Website verwenden unterschiedliche redaktionelle Formen. Geprüfte Forschung aus dem Living Lab bleibt von der redaktionellen Vermittlung getrennt; vorhandenes Research-Publisher-Konzept berücksichtigen. Keine automatische Veröffentlichung. Native YouTube-OAuth-Integration noch offen.

Story Finder ist eine Marketing-Idee, noch keine Implementierung: messbare Auffälligkeiten (Kontrolländerung, Budget, Fehler, unerwartete Enden) aus Originaldaten auswählen, interpretieren, mit Match-/Revision-/Ereignisreferenzen belegen, redaktionell freigeben, anschließend in Studio/Light inszenieren. Genialität oder Kausalität nicht allein aus einer Kennzahl behaupten. Hochformat als eigenes Layout, kein bloßer Beschnitt. Medienpaket mit Film, Thumbnail, freigegebenen Originalassets, Fakten und Texten perspektivisch.

## 4. Shared Asset Center – 10a9d4
Anwenderbefund: Hintergründe lassen sich gut austauschen; Figuren/Steine und weitere Assets bislang nicht gleichwertig. Studio-Bibliothek vermischt Markenlogos mit Figuren; Light hat separate Dateiauswahlfelder. Ziel: Filmstudio als funktionale Referenz, eine identische zentrale Verwaltung in allen drei Modi.

Umgesetzt:
- Gemeinsames modales Asset Center in framework.js, aufrufbar in allen drei Modi; gleiche Suche, Vorschau, Kategorie, Import, Eigenschaften, Archiv/Wiederherstellung.
- Weiterverwendung des bestehenden Store/Medienordners und der content-addressed SHA-256-Datei-IDs, keine neue DB. Metadaten in bisherigen JSON-Sidecars: category (background/figures/other), subtype (duel_pair/chess_piece/go_stone), side (white/black/neutral), name, archived. Bestehende roles und URLs bleiben erhalten; ältere Einträge werden bei Anzeige abgeleitet, nicht automatisch umgeschrieben. Transparenz ist technische Eignung, kein Nachweis für Bildinhalt.
- Import PNG/JPEG/WebP/GIF; Figuren benötigen statisches freigestelltes PNG/WebP bis 24 Megapixel. Metadatenänderungen über POST /api/producer/media/{aid}/metadata mit bestehendem lokalen Origin-/Producer-Header-Schutz. Metadaten atomar geschrieben, keine Änderung der Mediendatei.
- Archivieren statt hart löschen: Standardauswahl im gemeinsamen Center sowie relevanten Light-/Studio-Auswahllisten ausgeblendet; bestehende Projekt-/Versionsreferenzen und Datei bleiben erhalten. Wiederherstellung im Archiv. Alte Referenzen bleiben auflösbar. Physische Löschung und vollständige Verwendungsprüfung fehlen bewusst.
- Light: Hintergrund ersetzen über bestehenden Weg; Duell-Paar explizit Weiß oder Schwarz zuordnen, Metadaten-Seite bei Auswahl beachten. Einzel-Schachfigur/Einzel-Go-Stein und sonstige Bilder können zentral verwaltet, aber noch nicht als freie Light-Ebenen angewendet werden.
- Studio: Hintergrundweg beibehalten; ausgewählten freien, entsperrten Bildclip ersetzen (Asset-Referenz und ggf. alter Anzeigelabel ändern; Position, Größe, Timing, Opazität, Animation und Clip-ID erhalten) oder explizit neuen Bildclip hinzufügen. Native/evidenzgebundene und Brand-Clips schützen. Vorhandener kontextbezogener Szenen-/Systemasset-Katalog bleibt separat erreichbar, um Drag-and-drop, Audio und alte Filmvorlagen zu erhalten.
- Markenlogos in der bestehenden Studio-Library vor figAssets klassifizieren, damit sie unter Vordergrund/Logos statt Figuren auftauchen. Korrektheit tatsächlicher Akteurs-/Modellzuordnung im zentralen APP-Registry-Bestand separat prüfen, kein pauschaler Fix behauptet.
- Analysis kann dieselben importierten Medien verwalten; noch keine Anwendung in einem Analyseprojekt.

Offen: gemeinsamer Katalog der eingebauten System-/Storyassets einschließlich Audio und zentraler Logos, durchgängiger Austausch sämtlicher Elemente in allen Modi, vollständige Archivfilter in sämtlichen älteren Studio-Werkzeugen, Verwendungsprüfung und sichere physische Löschung, native Logo-Zuordnung, gemeinsame Projekt-/Renderer-/Partienkataloglogik und Ausgabeprofile. Kein Löschen oder Ändern originaler Spiel-/Forschungsdaten.

## 5. Patch, Prüfung und nächste Abnahme
Paket: ANDY_PRODUCER_10a9d4_SHARED_ASSET_CENTER.patch
SHA-256: 94d6035cc5e10aebb5ae2dbaceac12c7f24734a3e8ad374527b678df007e7ecf
Basis: rekonstruierter 10a9d3-Stand aus privater Producer-Basis und bisherigen inkrementellen Patches. Neun Dateien ausschließlich unter andy/features/producer/ (sieben Runtime-Dateien, zwei Testdateien). Kein APP-Core-Eingriff. git diff --check und git apply --check auf separatem 10a9d3-Stand erfolgreich. Python-/JS-Syntax geprüft.

11 gezielte Tests bestanden (test_asset_center_10a9d4.py, test_framework_10a9d3.py, test_shared_media_10a9d2.py). Tatsächliche Frontend-Skripte im Chromium mit simulierten API-Daten, Import/Metadaten/Archiv/Wiederherstellung mit temporärem realem Store über Testadapter, Bytegleichheit des Mediums und einer beispielhaften Projektdatei, Light-Seitenzuordnung, Studio-Austausch über Testhook in der echten Clip-Logik inklusive Erhalt aller übrigen Clipparameter, vorherige Shell-/Medientests. Kein tatsächlicher NiceGUI-Server-/Registry-End-to-End-Test und kein neuer MP4-Exporttest. Keine native Abnahme auf MAC2 behauptet.

Nativ nach 10a9d3 installieren (APP stoppen, git apply --check, git apply, git apply --reverse --check, APP neu starten). Test: ein externes Figurenpaar im Studio importieren, in Light ohne erneuten Upload finden und zuordnen, in Analysis wiederfinden; Studio-Clip auswählen und ersetzen, Geometrie/Timing kontrollieren; archivieren und ältere Produktion erneut öffnen; wiederherstellen. Hintergrundwechsel als Regression prüfen. Logo-Befund anhand konkreter Partie, tatsächlicher Modell-/Provider-ID und zentralem Branding nachvollziehen. Erst nach dieser Abnahme weitere Renderer-/Projektkonvergenz. Öffentlich nur Konzept und Prüfstatus, kein privater Quellcode, keine privaten Fotos, Originalpartien oder Forschungsdaten.
