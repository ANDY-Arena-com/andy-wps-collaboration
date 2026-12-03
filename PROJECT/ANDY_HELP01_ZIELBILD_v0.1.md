# ANDY HELP-01 — Funktionsgedächtnis und interaktive Orientierung
**Stand:** 03.12.2026 · **V0.1 Zielbild** · geplant, keine Implementierungsfreigabe.
**Betreiberimpuls:** Auch wer alle Aspekte der APP mitentwickelt hat, kann selten benutzte Funktionen und deren Existenz aus dem Blick verlieren. Kampf gegen das Vergessen durch seltene Nutzung. Nicht alles gleichzeitig umsetzen, aber ein gemeinsames Zielbild schaffen.

## 1. Zweck
Help ist ein operatives Funktionsgedächtnis: Entdecken (was existiert?), Anwenden (wie geht es?) und Vertiefen (warum und unter welchen Grenzen?). Es erschließt den ANDY-Eisberg, statt die Oberfläche mit Funktionen oder Erklärungen zu überfrachten. Freiwillig, lokal nutzbar, kein obligatorisches Onboarding. Erleben. Erforschen. Erahnen. bleibt das Leitmotiv; kein vierter Claim. Der Help-Button steht neben Settings.

## 2. Ein gemeinsamer Inhaltsbestand, mehrere Zugänge
- Aufgabenorientiert „Ich möchte …“ als vorgeschlagener Einstieg: konkrete Alltagssituationen statt Kenntnis von Modulnamen voraussetzen.
- Funktionslandkarte: alle tatsächlich vorhandenen Bereiche nach Arena, Beobachtung, Daten/Forschung und Betrieb; auch selten genutzte Funktionen auffindbar. Geplantes, Konzeptprototyp, verfügbar, eingeschränkt, CLI-only und noch nicht abgenommen unterscheidbar kennzeichnen. Keine angekündigte Funktion als nutzbar darstellen.
- A–Z / Glossar: Fachbegriffe, Abkürzungen, Synonyme DE/EN, Suche über Fragen, Aufgaben und Begriffe. Ein Artikel kann in mehreren Kategorien erscheinen, kein mehrfacher redaktioneller Bestand.
- Guided Tours: freiwillige Schrittfolge im echten APP-Kontext; Nutzer kann pausieren, zurückgehen, abbrechen und überspringen, ohne Datenänderungen.
- Kontextuelle Hilfe: Kurzbeschreibung am relevanten Element mit Link zum vollständigen Hilfeartikel.
- Vorschlag für spätere Ergänzung: „Wusstest du schon?“ / Wiederentdecken, manuelle Favoriten, zuletzt gelesene Hilfe, neue/geänderte Funktionen seit Release. Keine Telemetrie oder KI-Abfrage zur Nutzungserfassung nötig; optional lokaler Verlauf erst nach Freigabe. Keine aufdringlichen Popups, keine Nutzungsquoten als Ziel.

## 3. Zielinventar und typische Fragen
Inventar ist aus bisherigen APP-Übergaben und dem Help-Konzept abgeleitet, kein erneuter Live-Funktionsnachweis. Vor Implementierung gegen tatsächlich installierten Release und Rollen prüfen.

| Bereich | Einstieg / Wiederentdecken | Vertiefung |
|---|---|---|
| Arena / Regeln / Start | Was ist ANDY? Wie sehe ich ein Replay ohne API-Kosten? Wie starte ich eine Partie? | Spielfeld, Hubs, Tabu, Setup, Kopplung, KO/TKO |
| Konfiguration | Wie wähle ich Modelle und Budget? Was bedeutet Awareness? | Strategie, Reasoning, Limits, Anbieterroute |
| Live Center / Replay | Wie finde ich eine Partie oder einen bestimmten Zug? | Live vs. Replay, Ereignisindex, technische Unterbrechungen |
| Leaderboard / Model Cards / Signature | Was bedeuten die Ergebnisse? Warum fehlt eine Partie? | Vergleichbarkeit, Datenabdeckung, Signaturgrenzen |
| Observer / Pulse | Wie analysiere ich eine Partie? Wie vergleiche ich KI-Observer an gleichem X? | Victory Paths, getrennte Bewertungsdimensionen, Evidenz, Unsicherheit, keine ungeprüfte Gesamtwahrscheinlichkeit |
| Geometry | Wie erkenne ich Muster oder Symmetrie? | Räumliche Analyse, legale Setzgelegenheiten, Go-Kontrolle; Muster ≠ Absicht |
| Economy | Wie hoch ist der Verbrauch? | Spielkonto vs. Provider-Usage, historische Tarife, unbekannte Kosten |
| Data / Statistik / Builder | Wie finde ich Daten und erstelle einen Chart? | Filter, Grundgesamtheit, fehlende Werte, Quellen und Export |
| Serien | Wie erstelle ich einen Rückkampf oder Farbwechsel? | Vergleichsprofile, logische Partien, historische Zuordnung, Evidenz |
| Resume / Refund / Doctor | Wie gehe ich mit einer unterbrochenen Partie um? | Unterschied reguläre Fortsetzung vs. Intervention, Patientenakte, Ready Check, Recovery ohne Änderung der Originale |
| Living Lab | Wie wird eine Beobachtung zur Forschungsfrage? | Forschungsdesign, Serien, Evidenz; Neubewertung gemäß RM-12 geplant; Prototyp-/Produktivgrenze |
| Settings / GPAI / Tarife | Wie richte ich Modelle ein oder ändere Sprache? | API-Qualifikation, lokale Keys, Tarifaudit, Anbieteridentität |
| Transfer / Betrieb | Wie übertrage ich Partien zwischen Windows und Mac? | Importvorschau, Backup, getrennte Observer-CLI, keine automatische Synchronisierung; Observer-Abruf in UI nicht zugesichert |
| Designer / Ansicht | Wie ändere ich Theme und Darstellung? | Darstellung ≠ Spielzustand |

## 4. Bestehende öffentliche Dokumentation als Vertiefung
Quelle geprüft: [docs/andy-dokumentation-regeln-lab.html](../docs/andy-dokumentation-regeln-lab.html), Blob bfa1b60331298e8644b63782b2db556f36736707. Die veröffentlichte URL ließ sich im Prüfwerkzeug nicht direkt öffnen; die 13 Kapitelanker stammen aus der tatsächlichen Repository-Datei, nicht aus einer früheren Roadmap. Live-Erreichbarkeit, Sprache und inhaltliche Aktualität je Release noch prüfen. Ältere Dokumentation nicht stillschweigend als verbindlichen aktuellen UI-Stand übernehmen.

Basis-URL: https://andy-arena-com.github.io/andy-wps-collaboration/andy-dokumentation-regeln-lab.html

| Kapitelanker | Titel |
|---|---|
| #intro | 01 ANDY entdecken |
| #arena | 02 Arena bedienen |
| #lab | 03 Lab nutzen |
| #rules | 04 Spielregeln: Schach und Go |
| #challenge | 05 Komplexität von ANDY |
| #designer | 06 Designer & Wahrnehmung |
| #score | 07 ANDY-Score und AQP |
| #logos | 08 Logos & Anbieter |
| #integrity | 09 Originaldaten & Validierung |
| #development | 10 Weiterentwicklung |
| #collaboration | 11 Mensch × KI |
| #philosophy | 12 ANDY Philosophy |
| #behavior | 13 Behavior Cards & g-Signature |

APP-Hilfe erklärt konkrete Bedienung und Voraussetzungen, Web-Dokumentation liefert Regel- und Methodikvertiefung, Journal vermittelt Geschichten und Forschung, GitHub hält technische und wissenschaftliche Nachweise. Nicht alles lokal duplizieren. Kurze lokale Hilfetexte und Offline-Fallback; externe Links klar markieren. Sprachwechsel und Zielanker auf Gültigkeit prüfen. Regelkonflikte mit aktuellem Regelvertrag klären, keine zweite Regeldefinition in Help.

## 5. Artikel- und Aktionsmodell (Vorschlag)
Stabile help_id, Titel und Fragevarianten, DE/EN, Bereich, Kurztext, Voraussetzungen, Anleitung, verwandte Artikel, versionierte Quellen/Anker, Funktionsstatus, zuletzt überprüfter Release/Rolle und geprüfte action_id. Keine geheimen Daten in Hilfeinhalten. Ein Inhaltsregister, keine redundanten Handbücher. Hilfeseiten können aus einer gemeinsamen strukturierten Datei gerendert werden; konkrete Technik erst nach Audit entscheiden.

Action Registry bindet erlaubte Ziele an vorhandene UI-Callbacks bzw. geprüfte Routen. Keine beliebigen Befehle/URL-Parameter als ausführbare Aktion. Navigation und Anzeige sind direkt möglich, Vorbereitung nutzt bestehende Validierungen, Datenänderung und kostenpflichtige Aufrufe erfordern bewusste Freigabe im Zielmodul. Nie automatische Start-, Resume-, Refund-, Doctor-, Import- oder API-Aktion. Fehlende Ziele verständlich anzeigen, auf manuelle Anleitung zurückfallen. Keine zweite Geschäftslogik.

Beispiel Doctor-Tour: Doctor öffnen → Patient auswählen → Checkpoint prüfen → Befund dokumentieren → Intervention vorbereiten → vorhandener Freigabe-/Ready-Check → Ergebnis prüfen. Schritte und Bedienelemente vor Freigabe am aktuellen Release verifizieren. Negative Ready Checks sind zulässige Tour-Enden. Keine automatisch gespeicherte Intervention, kein regeländernder Zusatzprompt. Guided Tour soll beim Wechsel in Dialoge erhalten bleiben, ohne aktive Partie zu stören.

## 6. Zielbild für gestufte Umsetzung
HELP-01A: Button, lokales Funktionsregister, Suche/A–Z, Aufgaben und Bereichsansicht, kurze Texte, Quellenlinks und erste verifizierte sichere Navigationsziele. Mit ca. 30–40 Kernartikeln starten, übrige Module als offene Abdeckung erfassen, nicht als fiktive Hilfe. Priorität Start/Replay/Regeln, Kosten, Settings, Transfer, Resume/Doctor.
HELP-01B: freiwillige Guided Tours und kontextbezogene Hilfe, sichere zustandsabhängige Ziele. Einstieg, Replay/Observer, Serien, Doctor, Transfer. Pilot an einer tatsächlich abgenommenen Tour.
HELP-01C: Wiederentdecken, methodische Vertiefung, Forschungsfragen/Chartwahl, Living Lab und Serien-Neubewertung nach fachlicher Abnahme. Optionale lokale Favoriten/Verlauf erst bei Bedarf.
Keine Termin- oder Implementierungszusage; Phasen können unabhängig nach Erfahrungsgewinn priorisiert werden.

## 7. Dauerhafte Pflege — Schutz gegen Vergessen
Bei späteren Feature-Releases Abgleich Funktionsregister ↔ tatsächliche UI/CLI ↔ Doku. Neue/geänderte/entfernte Funktionen samt Status, Voraussetzungen, Help-ID, Quellenlink und Navigation in der Release-Checkliste erfassen. Nicht dokumentierte Features sichtbar als Doku-Lücke führen. Prüfen: Findbarkeit über Alltagssprache und A–Z, DE/EN, externe Links, Rollen-/Versionskompatibilität, sichere Navigation; keine Seiteneffekte bei reiner Hilfe. Testaufgaben: Einsteiger findet Replay ohne Kosten; erfahrener Nutzer findet selten genutzten Doctor/Transfer ohne Kenntnis der Modulnamen; geplanter RM-12 wird nicht gestartet; Abbruch einer Tour erhält Spiel- und Forschungszustand. Funktionslandkarte ist kein Nachweis fachlicher Validierung. Vor Freigabe echte APP-Tests auf den unterstützten Plattformen, keine vorgetäuschten Tests.

## 8. Status und Grenzen
Dieses Zielbild erweitert RM-11, nicht die APP. Feature Freeze und RELEASE02-native Abnahme, reale Spiele, Erfahrungssammlung und Transfer bleiben vorrangig. Die genaue Fachthread-Spezifikation zur Neubewertung (RM-12) bleibt offen. Kein Code, keine Datenbank, keine Keys, keine neue KI-Funktion. Die vorgeschlagenen Ausbaustufen, Content-Zahl und Pflege-/Wiederentdeckungsfunktionen sind Arbeitsvorschläge, nicht bereits vom Betreiber im Detail freigegeben.
