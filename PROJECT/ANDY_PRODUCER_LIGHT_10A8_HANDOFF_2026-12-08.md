# ANDY Video Producer — Light 10a8
## Entwicklungsstand, Architektur, Abnahme und strategischer Ausblick

**Stand:** 08.12.2026 · **Status:** lokaler Producer-Light-Meilenstein, produktiv am MacBook erprobt; kein vollständiges APP-Release.  
**Ziel:** Data-based Video Co-Creation — von der dokumentierten Originalpartie zur lokal reproduzierbaren, individuell gestalteten Videoproduktion.

Dieses Dokument ergänzt den [zentralen V1-Thread-Handoff](ANDY_V1_THREAD_HANDOFF_2026-12-06.md), insbesondere Abschnitte 26–28, sowie die [V1-Architektur](ANDY_V1_ARCHITECTURE_2026-12-05.md). Es hält die Producer-Entwicklung bis 10a8, ihre Grenzen und die nächste Arbeitsrichtung fest. Es ersetzt keine zentrale Release- oder Infrastrukturabnahme.

## 1. Strategischer Meilenstein

Producer Light ist nicht mehr nur ein automatischer Videoexport. Er ist eine interaktive, lokale Produktionsumgebung: Eine geeignete archivierte Partie kann ausgewählt, mit einem individuellen Hintergrundmotiv und abgestimmter visueller Gestaltung versehen, unmittelbar abgespielt, gespeichert, erneut geöffnet und als HTML bzw. MP4 ausgegeben werden. Schachbewegungen sind seit 10a8 zeitlich animiert.

Die Projektleitung hat die native Entwicklung positiv bestätigt und einen erzeugten MP4-Export zur Begutachtung übergeben. Damit ist eine tragfähige Basis für zwei redaktionelle Aufgaben vorhanden:

- **Basisbefüllung:** das bestehende Partienarchiv systematisch für einen YouTube-Kanal erschließen; historische Modellbegegnungen, Gewichtsklassen und ausgewählte Originalpartien zugänglich machen.
- **Laufende Aktualisierung:** neue Modelle, neue Begegnungen und besondere Ereignisse mit geringem Produktionsaufwand zeitnah publizieren.

Die entscheidende Qualität ist die Wiederverwendbarkeit des Prozesses, nicht ein maximal komplexer Einzelfilm. Die tatsächliche Publikationspipeline ist noch nicht implementiert.

### Leitmotiv

**Nicht die Wirklichkeit wird generiert, sondern ihre Inszenierung.**

ANDY Arena erzeugt die Ereignisse. Living Lab untersucht die Ereignisse und erzeugt nachvollziehbare Erkenntnisse. Producer vermittelt die Ereignisse und Erkenntnisse audiovisuell. YouTube und Journal sind mögliche Publikationskanäle, keine Voraussetzung für die lokale Produktion.

## 2. Operative Grundlage und Zuständigkeit

Der zentrale Handoff vom 08.12. dokumentiert die ursprünglich vorgesehene Arbeitsteilung MAC1 (APP-Architektur/Living Lab/Release-Master) und MAC2 (Producer). Im weiteren Tagesverlauf wurden die Producer-Patches tatsächlich im bestehenden MAC1-MacBook-APP-Ordner erprobt. Die Projektleitung hat dies ausdrücklich korrigiert, nachdem ein Patchbefehl irrtümlich noch den MAC2-Pfad enthielt.

Daher: Der hier dokumentierte native Teststand bezieht sich auf MAC1, nicht auf MAC2. Eine dauerhafte Änderung der gesamten Rechnerzuständigkeit oder eine Synchronisation nach MAC2 wird daraus nicht abgeleitet. Vor weiteren Updates tatsächlichen Zielrechner, aktiven Quellstand und Datenwurzeln prüfen.

Der Producer bleibt ein Feature innerhalb von `andy/features/producer/`, erreichbar über die relative Route `/producer`; keine separate APP-Installation, keine fest codierten Rechnerpfade oder Ports. APP-Core, zentrale Navigation, Data Core, Provider, Modellregistry, Living Lab und Spielengine verbleiben in den vereinbarten Zuständigkeiten. Keine konkurrierenden Adapter oder DBs.

## 3. Entwicklungslinie 10a2 bis 10a8

Referenzbasis war das am 08.12. übergebene private Producer-ZIP mit Light 10a2 und bestehendem Showmaster/Studio 09b. Die anschließenden Updates wurden als inkrementelle Patches entwickelt, nicht als vollständiger APP-Ersatz.

| Stand | Patch | Inhalt |
|---|---|---|
| 10a2 | Übergebener ZIP-Stand | Light-Bühne, Inspector, Moduswechsel, Partienmodal, Workspace-Bridge-Anbindung, lokaler Export |
| 10a3 | ANDY_PRODUCER_10a3_PLAYER.patch | Interaktive Arbeitsvorschau ohne vorherigen MP4-Export, Transportsteuerung, Szenensprünge |
| 10a4 | ANDY_PRODUCER_10a4_PROJECTS.patch | Arbeitsstand speichern/laden, Produktionsstatus im Katalog, Exporthistorie, manuelle Publikationsmarkierung |
| 10a5 | ANDY_PRODUCER_10a5_BANNER_OPACITY.patch | Transparenz von Runtime-Bannern und Ergebnis, vorläufig gemeinsame Runtime-Deckkraft |
| 10a6 | ANDY_PRODUCER_10a6_TRANSPORT.patch | Scrubbing vor erstem Play, kontinuierliche Zeitsteuerung, Vorschauaktualisierung und Live-Deckkraft |
| 10a7 | ANDY_PRODUCER_10a7_UNIFIED_STAGE.patch | Dieselbe Transportleiste im Vollbild, gemeinsame Styles für Intro/Runtime, Intro-Überblendung und Brett-Deckkraft |
| 10a8 | ANDY_PRODUCER_10a8_CHESS_MOTION.patch | Verifizierbare Schachanimationen in Arbeitsvorschau, HTML und MP4, ohne Verlängerung der einzelnen Szenen |

10a5 und 10a6 sind historische Zwischenschritte. Der separate Runtime-Deckkraftregler aus diesen Versionen ist seit 10a7 durch die gemeinsame Gestaltung ersetzt. Nicht erneut als unabhängige Einstellung einführen.

Die Patch-Namen dokumentieren den privaten Entwicklungs- und Übergabeweg. Sie sind keine Behauptung, dass die privaten Patch-Dateien oder der vollständige Producer-Quellcode im öffentlichen Repository liegen.

## 4. Aktuelle Bedienung und Workflow

1. Producer öffnen und Light im Moduswechsler wählen.
2. Im Partienmodal eine geeignete Originalpartie auswählen; begonnene, exportierte oder manuell als veröffentlicht markierte Produktionen erkennen.
3. Hintergrundbild und Titelbildgestaltung einstellen; Spielerfarben, Konturen, Deckkraft und Brett-Palette abstimmen.
4. Filmlänge über Zeitraffer und Intro-Dauer gestalten; Arbeitsvorschau direkt starten, pausieren, stoppen, frei vor-/zurückspulen oder Szenen ansteuern.
5. Bei Bedarf Vollbild nutzen; die Transportleiste bleibt dabei verfügbar und ist an denselben Wiedergabezustand gekoppelt.
6. Arbeitsstand speichern; später anhand derselben Match- und Revisionsidentität wieder öffnen.
7. HTML bzw. MP4 und JPG-Titelbild lokal erzeugen. Vorhandenes MP4 auf der Bühne ansehen; eine Kopie bewusst herunterladen, statt einen Download als notwendiges Abspielverfahren zu behandeln.
8. Vorhandenen Export in der Historie prüfen; eine tatsächlich erfolgte Veröffentlichung derzeit manuell kennzeichnen.

Arbeitsvorschau, Arbeitsprojekt, Export und Veröffentlichung sind unterschiedliche Zustände. Ein gespeicherter Entwurf ist kein fertig gerendertes Video; ein gerendertes Video ist nicht automatisch veröffentlicht.

## 5. Gemeinsame Bühne und visuelle Grammatik

Die Weiterentwicklung wurde unmittelbar anhand realer Produktionen und der Rückmeldungen der Projektleitung vorgenommen. Kernproblem: Intro und Laufzeitdarstellung wirkten zunächst wie unterschiedliche Oberflächen. Der Lösungsweg war nicht mehr Regler, sondern mehr gemeinsame Gestaltung.

### 5.1 Shared Style

Seit 10a7 werden Spielerfarben und -konturen sowie die jeweiligen Spieler-Deckkraftwerte für Intro und Spielverlauf gemeinsam verwendet. Hardfacts, Laufzeitinformationen und Ergebnis nutzen abgestimmte Kennzahlen-Farbe, Kontur, Deckkraft und Textfarbe. Die individuelle Deckkraft beider Spieler bleibt sinnvoll; die zusätzliche separate Runtime-Deckkraft entfällt.

Die ältere Eingabe `replay_panel_opacity` wird aus Kompatibilitätsgründen im Datenmodell noch akzeptiert, ist aber keine eigenständige aktuelle Gestaltungseinstellung mehr. Vorhandene gespeicherte Intro-Styles sind maßgeblich; bestehende Exporte werden nicht rückwirkend verändert.

Das dekorative Diagonalbanner des Fight-Night-Intros bleibt eine eigene, szenenspezifische Gestaltung. Es ist nicht mit den wiederkehrenden Spieler- und Kennzahlenflächen zu verwechseln.

### 5.2 Brett als Bestandteil der Bildkomposition

Vier bestehende Brett-Paletten: Arena-Blau, Bernstein, Fels/Elfenbein und Japanisches Holz. Seit 10a7 ist die Brettoberfläche in einem Bereich von 35–100 % deckend einstellbar, Standard 88 %. Figuren, Steine, Linien und Zugmarkierungen bleiben klar erkennbar. Ziel ist eine atmosphärische Verbindung von Spielfläche und Motiv, nicht eine unleserliche Überlagerung.

Optionale dekorative Spielfiguren, Go-Steine und Hybridbrett im Intro bleiben von den eigentlichen Replay-Figuren getrennt. Die UI wählt die dekorativen Elemente standardmäßig ab; das Python-Style-Modell akzeptiert weiterhin `auto` und hat für piece/stone entsprechende Defaults. Dies ist ein zu beachtender Unterschied bei späterer Vereinheitlichung, kein Anlass für einen neuen Adapter.

### 5.3 Dramaturgischer Übergang

Nach dem Intro: 0,6 s Fade-out zum Hintergrund, 0,8 s Ruhe auf dem Hintergrund, 0,6 s Fade-in zur Spielbühne. Zusätzlich bleibt die Ausgangsstellung mindestens 0,8 s sichtbar, bevor der erste Zug gezeigt wird. Der Hintergrund ist das verbindende Motiv. Die zusätzlichen Zeiten sind Produktionszeit, keine Originalspielereignisse. Ein Schluss-Fade ist ebenfalls vorhanden.

Die bestehende SVG-Komposition dient als gemeinsames visuelles Fundament. HTML-Vorschau und MP4 bilden die Übergänge mit ihren jeweiligen Wiedergabe-/Rendermechanismen ab; es werden keine neuen Spielereignisse erzeugt.

### 5.4 Transport

Die interaktive Arbeitsvorschau wird über den vorhandenen Renderer bereitgestellt. Die Zeitsteuerung basiert auf der Filmzeit, nicht nur auf dem Wechsel der Entscheidung. Play/Pause, Stopp, Szenensprünge und Scrubbing sind ohne vorherigen Videoexport möglich. Im Vollbild werden dieselben Steuerelemente umpositioniert, statt einen zweiten unabhängigen Transportzustand zu pflegen.

Gestaltungsänderungen sollen möglichst direkt auf der Bühne sichtbar sein. Relevante Einstellungen werden in der Arbeitsvorschau neu angewendet, ohne den Nutzer zu einem dauerhaften Export zu zwingen.

## 6. 10a8 Chess Motion: Bewegung aus Evidenz

Der entscheidende Qualitätssprung ist der Übergang von einer Abfolge statischer Brettzustände zu einer zeitlich nachvollziehbaren Bewegung.

Die Animation verwendet protokollierte Schachzüge und rekonstruierte Vorher-/Nachher-Stellungen. Sie zeigt eine interpolierte Bewegung vom Ausgangsfeld zum Zielfeld mit sanftem Bewegungsverlauf. Unterstützt und in synthetischen Testfällen geprüft: normaler Zug, Schlagen, Rochade, En passant und Umwandlung. Geschlagene Figuren werden passend ausgeblendet, König und Turm bei Rochaden koordiniert bewegt.

Die Animationsdauer beträgt bis zu 0,4 s, bei sehr kurzen Szenen entsprechend weniger. Die Zwischenbilder belegen einen Teil der vorhandenen Szenendauer. Das bereits definierte Zeitraster wird nicht durch künstlich zusätzliche Zugzeiten verlängert. Scrubbing soll auch innerhalb der Bewegung den entsprechenden Zwischenzustand zeigen.

**Evidenzregel:** Ist ein Zug nicht ausgeführt oder nicht eindeutig anhand der rekonstruierten Zustände zuzuordnen, wird keine Bewegung erfunden. Die dokumentierte Stellung hat Vorrang. Zwischenpositionen sind visuelle Interpolation, keine zusätzlich beobachteten Originalzustände.

Go-Setzeffekte, differenzierte Fehlerdarstellung analog zur APP und eine gemeinsame Replay-Rendering-Nutzung durch Light und Filmstudio bleiben offen.

## 7. Technische Architektur

### 7.1 Datenzugang

`light/archive.py` verwendet `andy.application.adapters.andy_workspace_bridge.match_catalog()` und `read_match(..., with_frames=True)`. Der Light-Katalog verwendet Match- und aktuelle Revisionsidentität. Der Export übernimmt die bestehende Replay-Rekonstruktion und prüft die Originalquellenzuordnung; keine zweite Spiel-DB und kein unabhängiger Zugriff auf beliebige Rohdateien als neuer Datenkern.

Der Export unterstützt derzeit vollständige, physische Einzelpartien mit eindeutigem Originalquellenbezug. Logische Fortsetzungen und Teilpartien sind im Katalog gekennzeichnet, aber nicht allgemein exportierbar. Der Code prüft u. a. Partiestart/-ende, Entscheidungsfolge, Quellenhash, Revisionszuordnung und erwartete Framezahl. Lifecycle-Ereignisse werden für die Rekonstruktion berücksichtigt, ohne als zusätzliche Entscheidungen ausgegeben zu werden.

Match-/Revisions-/Eventidentitäten bleiben zentral definiert. Eine sichtbare Entscheidungsnummer ist keine technische globale Ereignisidentität. Für den späteren Studio-Storyboard-Pilot sind exakte Ereignisreferenzen nach Bridge-Vertrag zu speichern. Fehlende oder veränderte Referenzen nicht stillschweigend neu zuordnen.

### 7.2 Arbeitsprojekt und Exporte

`light/projects.py` verwaltet einen editierbaren Light-Arbeitsstand pro exakter Match-/Revisionskombination:

- `projects/light-<sha256(match_id + newline + revision_id)>/working.json` im bestehenden Producer Data Root.
- Schema `andy-producer-light-project-v1`; Match-ID, Revision, Speicherzeitpunkt und Gestaltungseinstellungen.
- Referenz auf vorhandenes Hintergrund-Asset; keine zusätzliche Kopie des Videos oder der Originalspielereignisse.
- Atomare JSON-Speicherung unter Verwendung des bestehenden Producer-Store.
- `exports/<job-id>/production.json` enthält Match-ID, Revision, Exportzeitpunkt, Erfolgsstatus und ggf. manuell gesetzten Publikationszeitpunkt.
- Katalogstatus und Exporthistorie werden aus dem vorhandenen lokalen Produktionsbestand abgeleitet, einschließlich anderer Revisionen.

Alt-Exporte können anhand der Dateinamen einer Partie zugeordnet werden. Der darin kodierte Quellenhash wird nicht als exakte Revisions-ID ausgegeben. Unbekannte Revision bleibt unbekannt. Die manuelle Publikationsmarkierung ist eine Nutzerbestätigung, kein mit YouTube verifizierter Remote-Status.

Mehrere Exporte pro Partie sind möglich. Eine umfassende Light-Projektversionierung, mehrere unabhängige editierbare Light-Produktionen je Revision, eine verlustfreie Überführung ins Studio und die gemeinsame Produktionsidentität aller Modi sind noch nicht umgesetzt.

### 7.3 Rendering und Ausgabe

| Datei | Aufgabe |
|---|---|
| `light/light.html` | Light-Editor, Inspector, Moduswahl, Transport, Arbeitsvorschau, Speichern und Katalog/Export-Historie |
| `light/match_template.html` | SVG-Szenenrenderer, HTML-Replay, eingebettete Vorschau, Style und zeitliche Bewegung |
| `light/style.py` | Validiertes Style-Modell, Asset-Einbettung, Brett-Paletten und Produktionszeiten |
| `light/archive.py` | Workspace-Bridge-Projektion und Quellen-/Revisionsprüfung |
| `light/export_match.py` | Datenprojektion, HTML, SVG-/Raster-Rendering, JPG, MP4 mit Übergängen/Schach-Zwischenbildern |
| `light/service.py` | Export-/Vorschau-Orchestrierung |
| `light/projects.py` | Persistente Arbeitsstände und Export-/Publikationshistorie |
| `routes.py`, bestehender `store.py` | Producer-Routen und vorhandene lokale Speicher-/Medienfunktionen |

HTML kann lokal ohne Server oder erneuten KI-Aufruf abgespielt werden. Der MP4-Pfad nutzt Node für SVG-Erzeugung, CairoSVG/Pillow für Rasterung bzw. Bildmischung und FFmpeg für H.264-Encoding (1280 × 720, 25 FPS, ohne Ton). Übergangs- und Bewegungszwischenbilder entstehen temporär; keine zusätzlichen dauerhaften Filmkopien als normale Vorschau. Animation erhöht den temporären Speicherbedarf und die Renderzeit.

Die originale Spielzeit, Ressourcen und Entscheidungsausgänge bleiben von Filmzeit, Zeitraffer und kreativen Anweisungen getrennt. Zugbegründungen sind nur optional eingebettet; vor Veröffentlichung bewusst prüfen. Rohprompts und interne API-Texte gehören nicht in öffentliche Exporte.

## 8. Abnahmestand und Reproduzierbarkeit

### 8.1 Lokale Rückmeldungen

- 10a3: Projektleitung bestätigt funktionierendes Vorspulen/Player.
- 10a4: Speichern im nativen Betrieb ausdrücklich bestätigt.
- 10a5: Anwendung zunächst durch veralteten Rechnerpfad bzw. Patch-Kontext fehlgeschlagen; später sichtbarer 10a5-Stand. Kein erzwungener Patch.
- 10a6: Bedienung verbessert; weitere konkrete Wünsche zu Fullscreen und gemeinsamer Gestaltung.
- 10a7: Projektleitung meldet gute Verbesserung und priorisiert animierte Schachzüge.
- 10a8: ausdrücklich positive Rückmeldung und Übergabe eines real erzeugten MP4.

Die übergebene Datei wurde technisch mit ffprobe geprüft: H.264, 1280 × 720, 25 FPS, 95,16 s, 3.171.011 Bytes (ca. 3,17 MB). Dies ist ein konkreter Exportnachweis, keine vollständige Einzelprüfung aller Partien, Sonderzüge, Plattformen oder Datenpfadvarianten. Der private Film und die Originalpartie werden nicht mit diesem Dokument veröffentlicht.

### 8.2 Entwicklungsseitige Tests

Im Entwicklungsdialog wurden folgende ausgewählte Testläufe berichtet:

| Version | Berichtetes Ergebnis | Schwerpunkt |
|---|---:|---|
| 10a3 | 20/20 | Vorschau/Transport |
| 10a4 | 23/23 | Speicherung, Revisionszuordnung, Publikationsstatus |
| 10a5 | 24/24 | Transparenz, Rendering, Export |
| 10a6 | 14/14 | Browser-Transport und Live-Deckkraft |
| 10a7 | 29/29 | Vollbild, Überblendung, gemeinsame Gestaltung |
| 10a8 | 40/40 | Schachbewegung/Sonderzüge, Scrubbing und MP4-Zwischenbilder |

Diese Zahlen betreffen unterschiedliche ausgewählte Testgruppen, sind nicht addierbar und wurden für dieses Dokument nicht als neuer vollständiger Testlauf wiederholt. Entwicklungstests nutzten synthetische Partien und teilweise simulierte APP-Schnittstellen. Browser- und Exporttests wurden im Entwicklungsdialog berichtet; keine unabhängige native Gesamt-APP-/Windows-Abnahme daraus ableiten.

Vorhandene Regressionstests umfassen u. a. `test_replay_10a3.py`, `test_projects_10a4.py`, `test_transport_10a6.py`, `test_motion_10a8.py` sowie Style-, Fight-Night- und Exporttests. Der zur Dokumentation vorliegende rekonstruierte Producer-Quellstand trägt 10a8; eine unabhängige vollständige Kopie des aktuell laufenden APP-Systems liegt nicht vor.

### 8.3 Update-Disziplin

Bei gestoppter APP und bereits im **tatsächlich aktiven** APP-Ordner, Beispiel für 10a7 → 10a8:

```bash
git apply --check ~/Downloads/ANDY_PRODUCER_10a8_CHESS_MOTION.patch &&
git apply ~/Downloads/ANDY_PRODUCER_10a8_CHESS_MOTION.patch
```

Nur ausführen, wenn die betreffende Datei vorhanden ist und der Zielstand stimmt. Bei fehlgeschlagenem Check zunächst `git apply --reverse --check` mit derselben Datei prüfen. Bei Konflikten tatsächlichen Quellstand erfassen; nichts erzwingen. Kein fixer Rechnerpfad, kein zusätzlicher APP-Ordner. Dieser Dokumentationscommit enthält keine Installation oder Codeübernahme.

## 9. Filmstudio: weniger ist mehr

Die Projektleitung formuliert zum Abschluss des Tages ausdrücklich: Beim Filmstudio ist wahrscheinlich **weniger mehr**. Das ist eine Produkt- und UX-Richtung, keine bereits implementierte Studio-Änderung.

Die Entwicklung von Light zeigt, dass eine sehr leistungsfähige Produktion mit wenigen kohärenten Bedienelementen möglich ist. Der ursprüngliche Weg — komplexes Studio bauen und daraus eine einfachere Variante ableiten — wird perspektivisch umgekehrt:

**Light ist das Fundament des Filmstudios, nicht bloß dessen abgespeckte Kopie.**

Die gemeinsame Bühne, Transportlogik, Partienauswahl, Stilparameter, Medien, Replay-Spezifikation und Publikation sind Kandidaten für gemeinsame Komponenten. Das Filmstudio ergänzt nur die tatsächlich erforderlichen kreativen Freiheitsgrade: Szenenregie, flexible Timeline, Kamera, Assets, Dramaturgie und optional KI-Regie. Advanced Controls erst bei Bedarf offenlegen. Kein zweiter Bedienstandard für dieselbe Aufgabe.

| Modus | Nutzerziel | Zusätzliche Komplexität |
|---|---|---|
| Light | Eine Originalpartie produzieren | Wenige gut abgestimmte Gestaltungsmöglichkeiten, standardisierter Ablauf |
| Filmstudio | Eine Geschichte erzählen | Individuelle Dramaturgie, Szenenauswahl, kreative Detailregie, optionale KI |
| Analysis Studio | Eine Erkenntnis vermitteln | Evidenzgebundene Forschungsvisualisierung und analytische Einordnung |

Zielbild: Produktionen sollen später von Light ins Studio weiterentwickelt werden können, ohne Gestaltung und Quellenbezug zu verlieren. Dazu sind Produktionsformate und Referenzen evolutionär abzustimmen. Bestehende Studio-Funktionen nicht vorschnell löschen oder durch eine große Neuimplementierung ersetzen. Der heutige Light-Stand ist ein UX-Referenzmodell, noch kein vereinheitlichter Shared Producer Core.

**Nächste Sitzung:** Filmstudio-Bestand gemeinsam ansehen, vom einfachen Light-Workflow ausgehend entscheiden, welche zusätzliche Funktion tatsächlich nötig ist, und dann priorisieren. Noch kein Studio-Umbau beschlossen oder vorgenommen.

## 10. Publication Center 11 — strategische Fortsetzung

### 10.1 Prinzip

YouTube ist ein nachgelagerter Kanal. ANDY bleibt die lokale Produktions- und Verwaltungsinstanz. Upload verwendet das vorhandene MP4, statt zunächst eine weitere dauerhafte Kopie zu erzeugen. Lokale Produktionen müssen ohne YouTube-Konto, ohne KI und ohne externen Publikationsdienst weiterhin nutzbar bleiben.

### 10.2 Erster technischer Schnitt (Vorschlag 11a)

Die vorliegende technische Idee verwendet YouTube Data API v3, `videos.insert`, OAuth 2.0 mit lokalem Desktop-Client und fortsetzbaren Uploads. Ein reiner API-Key reicht nicht zur Autorisierung eines Kanal-Uploads. Vorgeschlagene Bibliotheken: `google-api-python-client`, `google-auth`, `google-auth-oauthlib`. Noch nicht als Producer-Abhängigkeiten integriert.

Vorgesehene Schritte: optionaler OAuth-Verbindungsdialog mit eindeutiger Kanalanzeige; vorhandenen Export wählen; Titel/Beschreibung/Sichtbarkeit prüfen; ausdrücklicher Upload-Start; Fortschritt und Fehlerstatus; bestätigte Video-ID und URL lokal persistieren. Zunächst private Testuploads. Fortschrittsanzeige und Wiederaufnahme von Übertragungen innerhalb eines Uploads vorsehen; echte Wiederaufnahme über APP-Neustarts ist gesondert zu prüfen.

OAuth-Zugangsdaten/Refresh-Tokens lokal geschützt und außerhalb des öffentlichen Repositorys halten, über bestehende lokale Pfadauflösung; keine Zugangsdaten in Produktions- oder Exportdateien. API-Audit, Sichtbarkeitsregeln, OAuth-Tokenlaufzeit, Berechtigungsumfang und aktuelle Quoten vor Implementierung anhand der offiziellen Google-Dokumentation und des konkreten Projekts prüfen. Aus früheren Gesprächsaussagen keine Garantie für öffentliche Uploads oder Tageskapazität ableiten.

### 10.3 Redaktioneller Ausbau (Vorschlag 11b/11c)

Metadaten aus nachgewiesenen Originaldaten, optional KI-gestützte Redaktion über gemeinsame Modellregistry und Provider-Infrastruktur, Thumbnails, Playlist-Zuordnung, Publikationshistorie, mehrere Produktionen je Partie. Unterscheiden: exportiert, Upload läuft, hochgeladen/Verarbeitung, tatsächliche Sichtbarkeit bzw. Veröffentlichung und Fehler. Remote-Status nicht mit lokalem manuellem Publikationsmarker verwechseln. Wiederholte Uploads nicht unbemerkt als weitere Publikation erzeugen.

Später gruppenweise Auswahl z. B. nach Modell, Zeitraum, Gewichtsklasse oder Produktionsstatus. Gemeinsame Gestaltungsvorlagen, individuelle Motive und nachvollziehbare Titel/Beschreibungen erleichtern Basisbefüllung und laufende Aktualisierung. Keine automatische Massenveröffentlichung ohne redaktionelle Freigabe und überprüfte Kanal-/API-Grenzen.

Journal als unabhängigen, optionalen Publikationskanal mit vorhandener interaktiver HTML-Produktion betrachten. Nicht an YouTube koppeln.

Referenzen für die spätere Implementierung: [YouTube videos.insert](https://developers.google.com/youtube/v3/docs/videos/insert), [Resumable upload protocol](https://developers.google.com/youtube/v3/guides/using_resumable_upload_protocol), [OAuth for installed apps](https://developers.google.com/identity/protocols/oauth2/native-app). Hier nur technische Ansatzpunkte, kein aktuelles Compliance-Audit.

## 11. Backlog und nächste Entscheidungen

Die Nummerierung ist eine vorgeschlagene, nicht verbindliche Releasefolge. Priorität und Zuschnitt mit Projektleitung abstimmen.

| Bereich | Offener Schritt |
|---|---|
| 10a9 / Rendering-Feinschliff | Go-Setzeffekte; differenzierte APP-Fehlerdarstellung (illegaler Zug vs. Ausgabelimit etc.); Ergebnissemantik und Typografie; ggf. gezielte Mikroanimationen |
| Shared Producer UI | Studio anhand des Light-Workflows vereinfachen; gemeinsame Bühne, Player, Partienmodal, Mediathek und Styles weiterentwickeln |
| Shared Production Core | Studio auf zentrale Match-/Revisionszugänge abstimmen; gemeinsame Produktionsreferenzen; Light→Studio-Weiterentwicklung und Versionierung |
| Vertical Pilot 01 | KI-Regie aus zentraler Registry; drei Schlüsselmomente aus echter Partie; referenziertes Regie-JSON; unmittelbare Wiedergabe, manuelle Änderung, neue Version, Wiederöffnung ohne KI |
| 11a | Optionaler YouTube-OAuth und erster Direktupload aus vorhandenem MP4 |
| 11b | Metadaten, Thumbnail, Playlists, verifizierbare Publikationshistorie |
| 11c | Optionale KI-Redaktion, vorbereitete Mehrfachproduktion, redaktionelle Freigabe |
| 12 | Analysis Studio; Living-Lab-Erkenntnisse und Observer-Visualisierungen mit überprüftem Evidenzbezug |
| Querschnitt | Native Windows-/Workspace-Abnahme, Public-Light/Private-Full-Trennung und vollständige APP-/Producer-E2E-Abnahme |

Weitere bewusste Grenzen: vollständiger Export logischer Fortsetzungen/Teilpartien, historische Revisionen außerhalb des aktuellen Bridge-Katalogs, Observer-to-Event-Verknüpfung, dynamische Modellwahl und transparente getrennte Regiekosten, ggf. Sounddesign und dynamische Schlüsselmoment-Dramaturgie. Keine pauschale Zusage, dass diese Funktionen bereits existieren.

**Keine allgemeine Camtasia-Kopie bauen.** Jede neue Funktion muss sich aus dem konkreten ANDY-Produktionsprozess begründen.

## 12. Making-of: Entwicklung durch Nutzung

Die heutige Iteration ist ein Beispiel für menschlich-KI-gestützte Produktentwicklung mit engem Feedback: konkrete Nutzung → visuelles/operatives Problem → kleiner überprüfbarer Patch → erneute native Nutzung. Die Projektleitung hat die entscheidenden Anforderungen aus dem tatsächlichen Workflow identifiziert: Vorspulen, Speichern, Publikationsübersicht, gleiche Styles statt doppelter Einstellungen, Vollbildtransport, filmischer Übergang und bewegte Figuren.

Ein zweiter Lernpunkt ist Kontextkoordination. Mehrere KI-Threads und Macs dürfen nicht zu parallelen Implementierungen oder unklaren Installationsständen führen. Datierte Handoffs, explizite Patch-Basen, portable Befehle und klare Zuständigkeiten sind Teil der Entwicklungsqualität. Der lokale Rückmeldungs- und Teststand gehört in eine dauerhafte Dokumentation, nicht ausschließlich in einen endlichen Chat.

Der wesentliche Perspektivwechsel: Reduktion der Bedienkomplexität ist nicht Reduktion des kreativen Potenzials. Gemeinsame Bausteine und konsistente Styles schaffen einen schnelleren Einstieg und eine bessere Grundlage für anspruchsvollere Produktionen.

## 13. Geltungsbereich dieses Dokumentationsstands

Dieses Dokument basiert auf dem übergebenen Producer-ZIP, der Patch-Kette 10a3–10a8, dem dazu vorliegenden rekonstruierten Producer-Quellstand, dem Entwicklungsdialog, den nativen Rückmeldungen der Projektleitung, einem technisch geprüften lokalen MP4 und dem zentralen Architektur-Handoff. Es ist ein Entwicklungs- und Übergabedokument, kein neuer vollständiger Testbericht und keine APP-Freigabe.

Keine privaten Originalspiele, Rohaufzeichnungen, Produktionsprojekte, Medien, API-Schlüssel, OAuth-Dateien oder private Producer-Quellpakete werden hier veröffentlicht. Die konkrete APP-Installation, die Architektur-Roadmap und offene Defektregister werden durch dieses Dokument nicht verändert.

**Anschlussstand: Producer Light 10a8. Nächstes Thema: Filmstudio — weniger ist mehr.**

Gemeinsame Infrastruktur. Eigenständige Produktionswelten. Eine verbindliche Spielwirklichkeit.
