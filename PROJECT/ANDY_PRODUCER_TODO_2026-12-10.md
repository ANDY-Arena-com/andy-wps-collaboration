# ANDY Producer – priorisierte Arbeitsliste ab 10.12.2026
Basis: ausgelieferter 10a9d9k, native Abnahme offen. Anforderungen und Prüfaufgaben, keine Implementierungsbehauptung. Siehe [Release-Handoff](ANDY_PRODUCER_RELEASE_10A9D9H_2026-12-09.md).

## P0 – Serienproduktion und Publikation (höchste Priorität)
- [ ] KI-Autotext für YouTube: Titel, Kurz-/Langbeschreibung, Modell-/Partiefakten, Gewichtsklasse, Ergebnis/Abschlussart, belegte Highlights, Tags und Journal-/HTML-Verweise aus vorhandenen strukturierten Publikationsfakten. Nur verfügbare freigegebene Fakten; keine erfundenen Ratings, Absichten oder Sieger. Text prüfbar/editierbar, Providerfehler und fehlende Werte sichtbar.
- [ ] Automatischer Upload: vorhandene Publikations-/OAuth-Komponenten prüfen und realen End-to-End-Test durchführen; MP4 plus separates Thumbnail, Metadaten, Kapitel aus Filmzeit, zunächst privat. Fortschritt, Fehler, Wiederaufnahme/Retry, Video-ID, URL und Exportversion lokal persistieren; keine Duplikate bei Wiederholung. Öffentliche Freigabe bewusst separat; Zugangsdaten lokal, keine Secrets in Export-/Projekt-/GitHub-Dateien. Live-Upload bisher nicht abgenommen.
- [ ] Zentraler Ergebnis-/Ratingsanschluss: angeforderten privaten Quellcapture ANDY_Rating_Interfaces.zip aus aktiver Installation prüfen; bestehende Competition-/Ratings-V2-Projektion über Workspace-Vertrag lesend und revisionsgebunden anbinden, keine zweite Formel/DB. 199-Einträge-Audit: 67 erkannte Sieger, 72 weitere mögliche B/W-Abschlüsse zentral abgleichen, offene/ungewertete/STOP/Remis trennen, logische RESUME/REFUND-Ketten berücksichtigen. Keine fehlenden Ratings als null Punkte interpretieren. Qualitätsklasse A/B/C separat von Abschlusscode S/A/B/W, Match Score und Provenienz nur wenn verfügbar. Neutrale/gestufte Zeremonien aus demselben Vertrag für alle Formate.
- [ ] DB-Partieauswahl: sortierbare Tabelle (Spaltenüberschriften, auf-/absteigend), freie Suche, kombinierbare Filter für beide Modelle/Provider, Datum, Gewichtsklasse/Tokenbudget, Abschlussart, Siegerseite, Partie- und Produktions-/Publikationsstatus; Ratingqualität und Match Score nur bei zentral verfügbarer Evidenz; Anzahl Treffer, Filter zurücksetzen, fehlende Werte gesondert. Sinnvolle weitere Spalten: Dauer, Ereignisse/Züge, Match-ID, ggf. Varianten/Output-Cap. Stabile Sortierung (IDs als Tie-breaker), numerisch/chronologisch statt lexikografisch; Auswahl stabil an Match-/Revisions-ID binden. Vorhandene Workspace Bridge und APP-Picker-Patterns wiederverwenden, keine zweite DB. Gemeinsamer Picker für drei Modi als Ziel; native Light-Abnahme zuerst.
- [ ] Produktionspaket und erste Pilotserie: 3 unterschiedliche Referenzpartien/Editionen prüfen, anschließend 10–20 hochwertige Light-Produktionen; HTML und MP4 unabhängig exportieren, Produktions-/Publikationsstatus nachvollziehbar; vor öffentlicher Freigabe Daten- und Darstellungsprüfung.
- [ ] Native Abnahme 9j/9k: gleichmäßiger Ereignistakt vs Originalzeit, historische Uhr, Seek/Pause/Fullscreen, konsistente Filmkapitel; Zeitlücken/Altprotokolle nicht erfinden; HTML/MP4/Preview-Abgleich auf MAC1/MAC2. Zwei ältere Testfehler und elf wegen APP-Abhängigkeiten blockierte Tests gesondert prüfen.

## P1 – sichtbarer Feinschliff und Replay-Integrität
- [ ] Farbalerts im Spielbild analog APP-Replay: zentraler gut lesbarer Hinweis für Fehlzug/ungültigen Versuch, Schach, Matt und weitere belegte Warnzustände; bestehende APP-Alertsemantik und Prioritäten prüfen, Farbe plus Klartext, kontrastreich auf wechselnden Hintergründen, keine doppelten Alerts oder erfundenen Zustände. Preview/HTML/MP4 konsistent, Fehlversuch ohne Brettmutation.
- [ ] Countdown 3–2–1 zu schnell seit beobachtetem Timingwechsel: Ursache noch ungeprüft; Countdown von Ereignistakt und Zeitraffer unabhängig machen, als Vorschlag jede Zahl eine volle Filmsekunde (3 Sekunden gesamt), auch bei 0,28/0,6/1 s je Entscheidung. Position mittig, Übergänge und tatsächliche MP4-Framezahl prüfen.
- [ ] Intro mit tatsächlichem Spiel-/Partiedatum aus der DB (nicht Export- oder Publikationsdatum), gut lesbar in der bestehenden Metadatenzeile; bei fehlendem oder widersprüchlichem Datum keine Erfindung, bei logischen Fortsetzungen den zentral definierten Partiedatumsvertrag verwenden. Preview, HTML und MP4 konsistent.
- [ ] Originalfarbe auch für BLACK explizit wählbar: ORIGINAL erhält Masterfarben ohne erzwungene Abdunklung; SIDE/Auto bewusst separat; Figur und Go-Stein, Speichern/Laden, Preview/HTML/MP4.
- [ ] Kurzes Intro mit belegten Highlights; konfigurierbare Dauer und optionale Spoiler-Vermeidung; keine erfundenen Aktionen, Highlight-Clip und chronologischen Replay-Verlauf klar unterscheiden.
- [ ] Lange Modellnamen: adaptive Schriftgröße, Umbruch/Abstand, keine Überlagerung von Logo, Tokenbudget, VS oder Ergebnisrahmen; beide Seiten und Intro/Spiel/Finale/Thumbnail prüfen.
- [ ] Countdown 3–2–1 optisch mittig in der Bühne, unabhängig von Panelgrößen und Assets; kein Text-/Brettkonflikt.
- [ ] HTML-Export mit aufgezeichneten Spielbegründungen (Originaltext, Ereignisreferenz, Zuordnung zur Spielseite und zum Zugversuch, optional ein-/ausblendbar; fehlende Begründung als fehlend; keine erfundenen Gründe/ungeprüfte Veröffentlichung sensibler Rohdaten).
- [ ] Brett-Highlighting: farblich an Brettmaterial/Farbpalette adaptieren, klare Unterscheidung Quelle/Ziel/Go/Fehlerzustand, genügend Kontrast auf hellen/dunklen Feldern; kein unnötiges Überstrahlen.
- [ ] Inkorrekte Spielzüge/Fehlversuche: als Versuch mit dokumentiertem Fehlergrund zeigen, nicht als ausgeführten Zug animieren oder Brett verändern; korrekte Position/Seite/Phase, X (Entscheidungen) von Z (ausgeführten Zügen) trennen.
- [ ] Außenschatten/Alpha-Konturen: schwarze verschwommene Säume an weißen Figuren vermeiden; lokale Kontrastfarbe, schmaler sauberer Rand und separater dezenter Kontaktshadow; keine künstliche Aura. Helle/dunkle Figuren und Hintergründe prüfen.
- [ ] Finale/Intro: sichtbare gemeinsame Standlinie, Figuren ausreichend groß, keine schwebenden Sockel, ausgewogene Randpositionen, großzügiger Ergebniskasten, Sieger- und neutrale Varianten; reale Sets/verschiedene Seitenverhältnisse testen.

## P2 – Adaptive Material Channels 01
- [ ] Bestehendes Material Lab und Asset Factory prüfen; moderne Elfenbein/Metall- und chinesische Porzellan-Edition als POC; BASE, METAL, ORNAMENT, ACCENT, PROTECTED; rastergenaue Masken, Originale, Relief, Reflexe erhalten.
- [ ] SIDE/SHARED/ORIGINAL/MANUAL pro vorhandenem Kanal; PROTECTED unverändert; Spielerpalette getrennt von gemeinsamer Materialpalette, auch bei Steinen über Stone-Link. BLACK darf Shared-Metall nicht abdunkeln.
- [ ] Standardansicht Körper Weiß/Schwarz, gemeinsame Metallfarbe, Auto; erweiterte Kanalansicht, RGB/HEX/Pipette, Maskenvorschau/Korrektur. Persistenz, Versionierung, BASE-only-Kompatibilität; keine zweite Assetdatenbank. Automatische Maskierung nicht als gelöst voraussetzen.

## P3 – gemeinsame Regie und Folgeausbau
- [ ] Apply Concept für ausgewählte/alle Light-Projekte mit Vorschau, Undo, Erhalt von Background, Assets und bewusst gesperrten manuellen Values; keine stillschweigende Migration oder Überschreiben veröffentlichter Exporte.
- [ ] Bedienkonsistenz: gemeinsame Regiefenster, objektzentrierte Vorschau, Busy-Feedback, eindeutige Status, Tooltips und gemeinsame Werte; persistente Einstellungen und Exportversionen; weitere native Sichtprüfung.
- [ ] Reproduzierbare Exporte: Assets, Renderer-/Konzeptversion, Ratingstand, Filmzeit, Kapitel und Projektrevision nachvollziehbar; Altprojekte stabil renderbar.
- [ ] Filmstudio: gemeinsame Zeit-/Asset-/Ergebnisbausteine in Oberfläche integrieren, individuelle Dramaturgie und Clip-Regie.
- [ ] Analysis: separater Konzeptthread, Story Finder, Evidenz/Methoden/Traceability, interaktive HTML-Analysen, Analysis-Videos, Journal und Model-Cards. Keine fertige Analyseengine behaupten.
- [ ] MAC1 Release-Master und MAC2 Produktion: aktiven Stand abgleichen, Backup, nur Producer-Patches, Originalpartien und APP-Core unverändert; keine temporären APP-Kopien. Native Abnahme und Dokumentation pro Release.

## Abnahmereihenfolge
1. Zentrale Ergebnisdaten und Publikationsfakten; parallel UI-/Picker- und Replay-Fixes.
2. Drei Referenzproduktionen mit unterschiedlichen Ergebnissen, Assets, langen Modellnamen und Fehlversuchen; Originalzeit/gleichmäßig, MP4/HTML/Thumbnail.
3. KI-Text und privater YouTube-Testupload, Wiederholung ohne Duplikat, bewusste Freigabe.
4. Materialkanal-POC und Serienstandard, dann 10–20 Light-Produktionen.
Priorisierung und zusätzliche Abnahmedetails sind Vorschläge aus dem Entwicklungsdialog; Freigabe durch Projektleitung. Keine Ausführung oder automatische Veröffentlichung durch diese Liste.
