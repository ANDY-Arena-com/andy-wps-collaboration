# ANDY Producer – Duell-Regie und Asset-Usability 10a9d6
Stand: 09.12.2026 · Entwicklungskandidat · native Abnahme auf MAC2 offen

Fortsetzung von [Common Framework und Shared Asset Center](ANDY_PRODUCER_COMMON_FRAMEWORK_ASSET_CENTER_2026-12-09.md) und [Producer Light 10a8](ANDY_PRODUCER_LIGHT_10A8_HANDOFF_2026-12-08.md). Die Originalpartien und die gemeinsame APP-Dateninfrastruktur bleiben unverändert. Dieses Dokument enthält nur Architektur, Bedienkonzept, Entwicklungsstand und Prüfstatus, keine privaten Medien oder APP-Quellcodes.

## 1. Anwenderbefund und Ziel
Die Bildwelt und die materialabhängigen Brettstile funktionieren in der praktischen Produktion. Die verbleibende Schwierigkeit ist die Anordnung dekorativer Requisiten. Fertige Paar-PNGs können nicht nachträglich als zwei unabhängige Objekte behandelt werden. Externe Einzel-Schachfiguren und Go-Steine sollen deshalb jeweils eigene Medienreferenzen und Regieparameter bekommen. Das gemeinsame Asset Management ist die einzige sichtbare Importstelle für Light; aus Regieeinstellungen heraus wird dieselbe Bibliothek kontextbezogen geöffnet. Filmstudio bleibt die funktionale Referenz für freie Ebenenregie. Analysis verwendet denselben Rahmen, ohne vorgetäuschte Analyse-Engine.

## 2. 10a9d5 – Busy Feedback
Gemeinsame Ladeanzeige für asynchrone Medien- und Projektvorgänge; Light-Arbeitsvorschau wartet auf die Player-Rückmeldung. Mehrere gleichzeitig aktive Vorgänge und Fehlerfälle berücksichtigt. Keine native Installation auf MAC2 als bestätigt voraussetzen: ein wiederholter Installationsversuch von 10a9d4 schlug fehl, der anschließende 10a9d5-Aufruf meldete keinen Erfolg. Vor Installation 10a9d6 den tatsächlichen Stand prüfen.

## 3. 10a9d6 – tatsächlich umgesetzt
- Light: pro Seite wahlweise bestehendes Paar-PNG oder getrennte Schachfigur und Go-Stein. Individuelle Skalierung, X/Y-Verschiebung und Deckkraft. Stein vor oder hinter Figur. Optionale virtuelle Standfläche und weicher Kontaktschatten, standardmäßig aus.
- Transparente sichtbare Bildbereiche, proportionale Einpassung und unterer mittiger Bezugspunkt. Originalmedien werden nicht geändert. Positions- und Größenparameter wirken auf die phasenspezifischen Standardrahmen für Intro, Spielverlauf, Ergebnis und Thumbnail; eigene manuelle Einstellungen je Phase sind noch nicht implementiert.
- Neue Regieparameter und Medienreferenzen werden im bestehenden Light-Projektmodell gespeichert und für Service, Vorschau und Export verwendet. Alte Paar-PNG-Projekte bleiben unterstützt. Ein Paar wird nicht automatisch in Einzelobjekte zerlegt.
- Sichtbare konkurrierende Light-Uploadfelder entfernt. Auswahl öffnet das gemeinsame Asset Center mit dem vorgesehenen Ziel und passenden Filtern. Zugeordnete Medien mit Miniaturvorschau und Namen; Entfernen der Zuordnung löscht nicht die Originaldatei. Beim Austausch bleiben Regieparameter erhalten.
- Gemeinsames Asset-Fenster in allen drei Modi an der Titelleiste verschiebbar und skalierbar; Begrenzung auf den sichtbaren Arbeitsbereich. Bestehende Busy-Feedback-Komponente bleibt erhalten.
- Keine Änderung am APP-Core, den Partiedaten oder den eigentlichen Brettfiguren. Keine zusätzliche Medienbibliothek.

## 4. Offene Arbeit
Direktes Ziehen/Skalieren der einzelnen Objekte auf der Bühne, Drop-Targets und Drag-and-drop von der Bibliothek auf die Bühne sind noch nicht implementiert. Phasenspezifische Regieparameter, gemeinsame Regiekomponenten mit Filmstudio, vollständige Integration der älteren Studio-System-/Szenenassets und Audioelemente, belastbare Akteurslogo-Zuordnung, vollständige Verwendungsprüfung vor physischer Löschung, endgültige HTML-/Filmprofiltrennung und Publication Center bleiben offen. Analysis besitzt weiterhin keine Analyse-/Projekt-/Exportengine. Story Finder und Social-Media-Formate bleiben Roadmap. Die Standfläche ist eine experimentelle grafische Illusion und keine perspektivische Rekonstruktion des fotografischen Bodens.

## 5. Patch und Prüfung
Patch: ANDY_PRODUCER_10a9d6_DUEL_REGIE.patch
SHA-256: 932d7a64d65a626af51f362b5b9487ec829efb5721e08194d5f521c71a75992e
Basis: rekonstruierter 10a9d5-Stand. Neun Dateien ausschließlich unter andy/features/producer/. git diff --check und git apply --check sowie Anwendung und Reverse-Check auf separatem 10a9d5-Stand erfolgreich.

17 gezielte Tests bestanden, einschließlich Browser-Auswahl, verschiebbarem Asset-Fenster, bisherigen Asset- und Busy-Feedback-Regressionen, unabhängiger Figurenregie, phasenbezogenem Rendering und kurzem H.264-MP4-Testexport. Testdaten und API-Simulationen ersetzen keine vollständige native APP-Abnahme. Installationsstatus von 10a9d5/10a9d6 auf MAC2 weiterhin prüfen. Keine privaten Produktionsbilder, Spiele oder Quellcode veröffentlicht.

## 6. Native Erprobung
1. APP stoppen. Zuerst 10a9d5 sicherstellen, danach 10a9d6 mit git apply --check installieren. Bei Konflikten stoppen, nichts zurücksetzen.
2. APP neu starten, Browser hart aktualisieren.
3. Bestehendes Paar-PNG-Projekt öffnen. Bildgestaltung muss erhalten bleiben.
4. Über Asset Management externe freigestellte Einzel-Schachfigur und passenden Go-Stein importieren, Typ und Spielfarbe setzen. Im Regiefenster jeweils auswählen. Skalierung, X/Y, Deckkraft und Ebenenreihenfolge verändern.
5. Intro, Spielverlauf, Ergebnis und Titelbild prüfen. Standfläche/Schatten optional ausprobieren. Speichern und neu laden; Asset-Austausch prüfen.
6. Gemeinsames Asset-Fenster in Light, Studio, Analysis verschieben und skalieren. Hintergrundwechsel als Regression prüfen.
7. Kurzen MP4-Export auf MAC2 durchführen und mit Arbeitsvorschau vergleichen.

Leitsatz: kleine Kunstwerke mit knallharter Analytik dahinter. Einmal importieren, überall nutzen; Originaldaten unverändert, Gestaltung flexibel.
