# ANDY Producer – konsolidierter Entwicklungs- und Abnahmestand 11.12.2026

**Stand:** Abend, 11.12.2026. **Interne Entwicklungsdokumentation / keine öffentliche Publikationsfreigabe.** Belege: Entwicklungsdialog, native Screenshots, ausgelieferte Patches und lokale Producer-Archive. Abnahme einzelner Funktionen nicht mit Gesamtregression gleichsetzen. APP-Code auf dem Anwender-Mac nicht vollständig einsehbar; kein behaupteter Source-Commit der lokal installierten APP. Ergänzt die [priorisierte Arbeitsliste](ANDY_PRODUCER_TODO_2026-12-10.md) und [Making of](ANDY_MAKING_OF_STORIES_20261130.md).

## 1. Gemeinsame Architektur und Zuständigkeiten

One Source – Multiple Modes. Light (The Manufactory) = vollautomatische Serienproduktion authentischer Partien. Studio (The Atelier) = editierbare allgemeine Filmkomposition, Erklärfilm/Editorial oder Show, Greenfield oder Template, unabhängig von einer Originalpartie. Analysis (The Laboratory) = reale Fragen, Recherche/Evidenz und Erkenntnisvermittlung. Screen = programmierbare Regie der tatsächlichen APP und Lieferant wiederverwendbarer Screen-Assets; kein zweites Filmstudio. Gemeinsame Bedienlogik, Asset Library, JSON-Regie, Brand Master und Publishing, soweit technisch integriert. Unterschiedliche Modi/Arbeitsabläufe bleiben legitim. Gallery ist gemeinsame Bestands-/Publikationsverwaltung, kein fünfter Modus. Studio-/Light-Thread verantwortet gemeinsame Produktionsinfrastruktur und APP-Schnittstellen; Screen-/Story-Thread verantwortet redaktionelle Auswahl, Sprecherregie und APP-Drehaufträge. Analyse-/Journal-/Marketing-Arbeit bleibt anschlussfähig. Keine neue Gesamt-Rearchitektur.

## 2. Light – gestalterischer Stand abgenommen

Die Projektleitung bestätigt nach STANDARD08/09 am Abend: „Es gefällt mir ausgezeichnet.“ Screenshot 20:36 zeigt Kranichmotiv mit Claude Haiku 5.5 vs. Claude Opus 5.5, saubere Duellkarten und Gewichtsklassenbanner. Dies ist eine qualitative native Bestätigung, keine vollständige Prüfung sämtlicher Partien/Exporte. Keine weiteren gestalterischen Umbauten ohne konkreten Anlass.

Verbindlicher Serienablauf: 4,4 s Logo-Intro mit zwei schnellen typografischen Punches aus der Tiefe und kurzen Wuschs, offizielle englische Claims; individuelles Duell-Intro (Namen/Logos, Gewichtsklasse, Budgets, neutrale Highlighting-Folge), Überblendung, 1,6 s ruhige Brettansicht, 3/2/1 je 1 s, 1x Glocke beim tatsächlichen Spielstart; gleichmäßig 1 s/Ereignis als Default; authentischer Spielverlauf, Ergebnisdarstellung, 4,4 s stiller Logo-Abspann. 3x Glocke ausschließlich bei belegtem KO/TKO beim entscheidenden Ereignis; kein Ton bei ungeklärtem technischem Ende. Keine Sprecher, individuellen Soundeffekte, Punch-Regie während der Partie oder redaktionellen Einzeleingriffe. Bereits gespeicherte individuelle Entwürfe müssen bei späterer Batch-Umstellung ausdrücklich auf den verbindlichen Standard gebracht werden.

| Lieferstand | Inhalt / Status |
|---|---|
| BRAND01–03 | Logo-Rahmen im Export und gesperrter Arbeitsvorschau, offizielle Claims, Bell; spätere Audio-Regie ersetzt die ursprüngliche Glocke im Intro/Outro |
| STANDARD01–03 | Lesetiming, weniger Abdunklung, Brett-Ruhezeit, Lichtspot verworfen und entfernt, 1 s/Ereignis, spoilerfreie Publishing-Logik |
| STANDARD04–05 | Ergebnisprojektion, Alert und Namenslayout, Replay-Footer entfernt, HTML-Zugbegründungen auf Klick, typografischer Punch und ereignisbezogene Glockenlogik |
| STANDARD06–07 | Schnellere Wuschs, Namens-/Logo-Layout, größere Seitentafeln, Claim ohne Auslassungspunkte, technische TKO-Evidenz, gemeinsamer Brand V8 |
| STANDARD08 | Neutral schwarzer Gewichtsklassenbanner, bündiger Spielbanner, gleiche Logo-Innenabstände, adaptive weiche Zugmarkierungen |
| STANDARD09 | WEISS/SCHWARZ spiegelbildlich mit 16 px sichtbarem Innenabstand im Duell-Intro/Cover; letzte native gestalterische Rückmeldung positiv |

HTML: anklickbare Original-Zugbegründung samt Modell, Zug, Status, Originalzeit, Tokens, API-Dauer und Replay-Evidenzstatus von Projektleitung ausdrücklich als gelungen bewertet. Keine Rekonstruktion privater Gedanken. Ergebnis: vorhandene S/A/B/W- und KO/TKO-Logik verwenden; belegter Sieger im Mittelpunkt, offene/widersprüchliche Wertung neutral. Thinking Machines/Nemotron-Fall weiter ungeklärt ohne Original-Abschlussprotokoll; keine nachträgliche Wertungsänderung. Standardisierte Highlights: ein Akzent pro Brett/Theme, unterschiedliche Farben je Material/Farbwelt, weiche kontrastierende Konturen, Ausgangs-/Zielfeld gleiche Akzentfarbe bei unterscheidbarer Markierung. Designer-Werte weiterverwendbar, keine globale Einheitsfarbe.

**Offene kleine Markenkorrektur:** abschließenden Punkt der zweiten Intro-Zeile entfernen. V8-Metadaten enthalten ihn nachweislich noch. Solltext exakt: „Every AI has a plan“ / „until it gets punched in the ANDY Arena“ (keine Auslassungspunkte, kein abschließender Punkt). Dies wurde noch nicht implementiert. Keine Änderung von Dauer, Logo, Schrift, Punch, Wusch, Bell oder Layout.

## 3. Gemeinsamer Brand Master

Zentrale Dateien unter andy/features/producer/brand/, master.json und referenzierte Bild-/Tondateien; V8: andy-foundation-brand-v8, 25 FPS, 110 Frames je Logo-Slot, 10 Frames Übergang, Claim-Zeilen bei Frames 9 und 24, Attack 3 Frames, Settle 2 Frames. ANDY_SHARED_BRAND_V8.zip enthält ANDY_Intro.mp4, ANDY_Outro.mp4, ANDY_Intro_Wush.wav, brand-master.json und README. Intro-MP4 enthält Wuschs; Studio verwendet separaten WAV-Clip, da dort Videoton stummgeschaltet ist. Kein doppeltes Mischen. Outro: EXPERIENCE · EXPLORE · ENVISION, stumm. Nur fertig komponierte Filme rahmen, keine Screencast-Rohclips. Bestehende Logo-Szenen ersetzen statt verdoppeln. Light automatisch integriert; Studio/Analysis/Screen noch keine bestätigte automatische Einbindung. Nach Claim-Punkt-Korrektur auch das portable Paket synchronisieren, damit nicht zwei Markenstände entstehen.

## 4. Studio – Stand der gemeinsamen Filmfabrik

| Lieferungen | Funktion / Abnahmestatus |
|---|---|
| HOUSEKEEPING01 / PUBLISHING02A / YOUTUBE_ENV01 | gemeinsame Grundlagen, Export-/Publikationsarchiv, OAuth-Konfiguration; erster automatisierter privater Upload 10.12. bestätigt |
| STUDIO01 / UI01 / STUDIO02 | gemeinsame Galerie/Materialien und native Studio-MP4-Produktion; nativer Export und Upload bestätigt |
| UPLOAD_PROGRESS01 / EXPORT_URL01 | Upload-Fortschritt und neutrale Export-URL; ausgeliefert, vollständiger aktueller Plattformtest offen |
| STORY_JSON01 / CAMERA01–02 / PUNCH | JSON-Import/Export, virtuelle Brettkamera, ereignisbezogene Punch-Experimente; Brettkamera positiv bestätigt, keine Pflicht für Light |
| STUDIO03 MOTION01 | Video als bearbeitbarer Layer; externes Video über/unter anderen Layern; Bild und Video im selben Film |
| STUDIO05–06 | Greenfield, Filmtyp Erklärfilm/Show, Templates, getrennte Dialoge Neu/Öffnen/Medienimport/Film mit Assets importieren; native Nutzung bestätigt |
| STUDIO07 / 07A | gemeinsame WAV-Bibliothek, durchgehender Voice-Track, Vorschau/Asset-Auswahl, Offline-Tonmischung |
| STUDIO08 LAYOUT01 | HTML-Cut: präzisere Layoutparameter, Gruppenübergänge, 42,55 s Brodie-WAV ab Sekunde 3, 49,05 s Film; Sync positiv bestätigt, Typografie/Animation nicht vollständig präzise |
| STUDIO09 | Auswahl ohne Einfügen/Scrollsprung, Hörprobe, bewusstes Einfügen/Ersetzen/Entfernen, Timing erhalten |
| STUDIO10 / 10A | eigene Filme samt Versionen nach Bestätigung löschen, gemeinsame Assets und Originalpartien erhalten; System-Sounds und importierte WAV/MP3 in gemeinsamer Auswahl; MP3→PCM-WAV |
| MOV01 | MOV-Einzel-/ZIP-Import, bei H.264 verlustfreie Remux-Normalisierung zu MP4, andere Codecs bei Bedarf konvertieren |
| STUDIO11 | Video-Vorschau, Bild↔Video-Austausch, Geometrie/Timing erhalten, Katalogsichtbarkeit; Projektleitung ausdrücklich bestätigt: „Asset-Import u. Austausch funzt super“ |

Foundation 01 / Beyond the Scoreboard: Referenzfilm aus Screen-/Story-Thread, native Studio-Komposition inklusive Bildern, Sprecher und Übergängen erfolgreich exportiert. Frühe 57,5 s Fassung hatte Sprecherzeitproblem; neuer HTML-Cut 49,05 s orientiert sich an tatsächlicher WAV. Statische APP-Screenshots sind die nächsten gezielten Austauschobjekte. Neue Screen-Assets nicht als komplette alternative Film-Engine einführen. Noch offen: präzise native KI-Regie für Asset-Tausch, Layout/Animation und sprachbezogene Marker; volle UI-Gruppensteuerung; automatischer gemeinsamer Brand-Rahmen; weitere vollständige native Motion-/MP4-Regressionsprüfungen. Nicht allein aus bisherigen Testzahlen ableiten.

## 5. Figuren und adaptives Material

DM01-Paket tatsächlich geprüft: 72 PNG-/Metadaten-Paare, sechs Set-IDs mit je zwölf Figuren (König, Dame, Springer, Läufer, Turm, Go-Stein jeweils hell/dunkel). DM03-Zonenmanifest tatsächlich geprüft: 72 Einträge, 36 Schutzmasken für adaptive Editionsgruppen; zwölf Holzfiguren mit eigener Regel ohne Einzelmaske; 24 Porzellan-/Eisfiguren mit fixierter Originalfarbgebung. Das Testkit enthält echte installierbare Store-Medien, nicht nur HTML-Vorschauen. Ob alle Dateien und Zonen im aktuell genutzten Workspace installiert/aktiv sind, ist noch nicht belegt. DUAL_MASTER01/03 waren separate Installer, nicht automatisch Teil jedes Producer-Patches. Figure Set Lab 01 war als ausgelieferte HTML-Datei unvollständig; Lab 02 nativ geöffnet. FIGURE SETS01 ergänzt Set-Archivierung/Wiederherstellung (keine physische Löschung, alte Projekte reproduzierbar). Alte Elfenbein Satin-, Modern Grau-, Winter-Kristall- und weitere Set-IDs nicht mit V2 verwechseln. Native Bereinigung nicht vollständig bestätigt.

Offen: dunkle Ivory-Originale bzw. ihre Materialkomponenten müssen metallische Ringe ebenso erhalten wie helle Originale; nicht pauschal das gesamte Set neu einfärben. Original-PNG, Zonen und Renderpfad getrennt prüfen; keine unbewiesene Ursache behaupten. Read-only Inventarcheck anhand der 72 erwarteten IDs/Zonen geliefert; keine Installation/Löschung, kein visueller Qualitätsnachweis. Selbstpartien künftig optional mit gleichem Tiermotiv in zwei Rollen darstellen; exakt dieselbe Modellidentität von zwei unterschiedlichen Modellen derselben Familie unterscheiden (Haiku vs. Opus = Familienduell, nicht zwingend Selbstpartie). Redaktioneller Vorschlag, kein automatisches Matching implementiert.

## 6. Publishing – nächste Light-Aufgabe nach kleinem Brand-Fix

Spoilerfreie Titel mit Modellnamen, neutraler Text und Faktenblock, keine Sieger-/Siegesart-/Wendepunkt-Leaks; optional KI-Text auf ergebnisneutraler Datenbasis, Standardtext ohne API-Aufruf. KI-Prompt und Faktenblock in STANDARD03 geändert, produktive KI-Antwort noch nicht verifiziert. Originalforschung bleibt vollständig. Thumbnail als separates standardisiertes Cover aus bestehendem Renderer, nicht zwingend Filmframe; noch nicht endgültig gestaltet. Produktionsmaster-Version an Exportrevision; Batch Altfilme neu rendern und Neuproduktionen exakt gleich behandeln, individuelle Bildwelten behalten. Bereits aktuelle Produktionen überspringen, Fehlversuche gezielt wiederholen. Keine neue Video-ID für reine Metadaten-/Thumbnail-Updates; neuer MP4 benötigt neue YouTube-ID, Vorgänger verknüpfen, nicht automatisch löschen. Batch-Rendering und Batch-Upload noch nicht umgesetzt/freigegeben. First Collection und Publikumstest gemäß MO-21 weiter Ziel.

## 7. Nächster Entwicklungsfokus Screen

[SCREEN_SETUP01 – technische Ableitung und Datenvertrag](ANDY_SCREEN_SETUP01_2026-12-11.md): native reproduzierbare APP-Ausgangszustände aus bestehenden Replay-/Observer-Funktionen; Arena- und Observer-Clip für Foundation als erste konkrete Abnahme. Aktueller vollständiger APP-Quellstand dafür fehlt noch; keine Integration auf alter Git-Basis behaupten. Keine neue DB, kein künstliches Cockpit, keine zweite Screen-/Film-Engine. Arbeitsteilung und gemeinsame Identität gelten fort.

**Making-of-Bezug:** MO-25 dokumentiert elf Branding-/Standardpakete und beobachtete drei Stunden spätere Verfeinerungsphase (nicht Nettoarbeitszeit). STANDARD09 ist ein weiteres UI-Finishing-Paket; Lab01→02 zusätzliche Lieferkorrektur. Qualitative Abnahme am Abend zeigt tatsächlichen Nutzen nach den Korrekturschleifen. Genaue Stundenanteile nicht gemessen. Keine Änderung von APP, Forschungsdaten oder YouTube durch diese Dokumentation.

### Native Inventar-Abnahme – DM01/DM03

Projektleitung hat ANDY_FIGURE_INVENTORY01.py im verwendeten V1-APP-Verzeichnis ausgeführt und das vollständige Ergebnis übermittelt: 72/72 erwartete, installierte, aktive und DM03-konforme Figuren, jeweils 12/12 in Chinese Porcelain V2, Classic Ivory V2, Classic Wood V2, Ice Crystal V2, Mineral Ceramic V2 und Modern Monolith V2. Keine notes. Zusätzlich 36 aktive Altfiguren in sechs Set-IDs (Elfenbein_Satin, Klassisch_Holz_tradition, Mineral_Keramik, Modern_Grau, zweimal Winter_Kristal_Frost, je sechs). Damit ist die frühere Unsicherheit über die Installation ausgeräumt. Keine visuelle Abnahme, keine Aussage über die tatsächlich in einem Film referenzierte Asset-ID oder Qualität der Materialmasken. Altsets können nach Bedarf über FIGURE SETS01 archiviert werden; noch nicht als bereinigt bestätigt. Dunkle Metallringe anhand der konkreten Asset-Referenz und Materialberechnung prüfen, keine erneute Gesamtinstallation. Keine APP-/DB-Änderung.
