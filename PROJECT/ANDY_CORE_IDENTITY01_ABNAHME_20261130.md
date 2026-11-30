# ANDY — Entwicklungsprotokoll und CORE-IDENTITY01-Abnahme
Stand: 30.11.2026 | Anschluss an [Making-of-Protokoll MO-01–09](ANDY_MAKING_OF_STORIES_20261130.md), Commit 7264a3d58001c4df39c388f9f6526d1a38e7daa6.

## 1. Status und Evidenz
Dieses Protokoll dokumentiert den Software-Thread, Nutzer-Browserbefunde und den hochgeladenen produktiven Installationsaudit identity_audit.json. Es ist kein neuer APP-Release, kein Git-Tag des privaten APP-Quellcodes und keine unabhängige Prüfung sämtlicher Originalprotokolle. Frühere Entwickler-Testangaben werden als berichtete Pakettests, nicht als in diesem Dokument erneut ausgeführte Tests behandelt. Keine Rohdaten, Zugangsdaten, privaten lokalen Pfade oder Screenshots veröffentlichen.

## 2. Chronologie seit dem letzten Making-of-Protokoll
| Paket / Schritt | Änderung | Befund / Grenze |
|---|---|---|
| BRAND-ASSETS04 | Optionale Produktfamilie zusätzlich zu Hersteller und API-Zugang; separate lokale Logo-Rollen, explizite Mehrfachzuordnung | Nutzer bestätigte grundsätzliche Funktion; weitere Oberflächen noch uneinheitlich |
| IDENTITY-UI01 | g-Signature aus Übersicht entfernt, Messprofil ans Ende der Full Card; neue Modelldropdowns, Replay-/Resume- und Cockpit-Darstellung | Produktive Regression: New Game ohne Modelle, Replay und Settings öffneten nicht, Resume sichtbar. Simulierte Tests hatten das nicht erkannt. |
| IDENTITY-UI01A | Gezielte Rücknahme von sechs Python-Dateien auf vorherigen Stand; Cards-Verbesserungen erhalten | Nutzer: Navigation funktioniert wieder, Cards ebenfalls OK. Exakte Laufzeitursache der Regression nicht abschließend belegt. |
| IDENTITY-UI02 | Native Modellauswahl erhalten; ergänzende Modell-/Providerlogo-Zeile erst nach Auswahl | SHA-256 der installierten Datei und laufendes APP-Verzeichnis vom Nutzer geprüft. Nutzer bestätigte anschließend die Funktion; bewusst so belassen. Keine Logos innerhalb des geöffneten Dropdowns. |
| BRAND-ASSETS05 | Settings-Herstellerauflösung an Cards angepasst; bekannte API-Namensräume bei fehlender Herstellerangabe, explizite Angaben vorrangig | Anlass: NVIDIA/Nemotron via OpenRouter ohne Hersteller/Produkteditor, via DeepInfra vorhanden. Keine Ableitung des tatsächlichen Inferenzanbieters aus Namensräumen. |
| BRAND-ASSETS06 | Durchsuchbare Entwickler-Auswahlliste bei Registrierung und Bearbeitung; vorhandene Schreibweise übernehmen, neue Namen zulassen | DeepSeek/Deepseek erzeugten zwei Herstellergruppen. Auswahl funktionierte, nachträgliches Speichern zunächst nicht. |
| BRAND-ASSETS07 | Separater Entwickler-Speichervorgang bei lokalen aktiven Modellen; Direktanbieter-Logo-Standards | Screenshot bestätigte gespeicherten Entwickler DeepSeek. Providergruppen teilweise korrigiert, Kimi/MiMo noch Dummy; Produktlogo als Providerlogo teilweise unerwünscht. |
| BRAND-ASSETS08 | Editierbarer Anzeigename getrennt von Originalkennung; API-Prüfzusätze aus gemeinsamen sichtbaren Modellnamen; explizite Providerlogo-Zuordnung statt automatischem Produktlogo | Kein neues Modell für Rechtschreibkorrektur. Kimi/MiMo/Gemini/Qwen: bewusste Zuweisung vorhandener Bilder möglich, nicht automatisch. Manuelle Zuordnungen erhalten, berichtete Firmenstandards für Direktanbieter bleiben. Vollständige produktive Abnahme der Anzeigenamen, aller Spezialansichten und Logos noch offen. |
| CORE-IDENTITY01 | Zentrale Routenzuordnung statt Gruppierung nach Evidenzstatus | Produktive Screenshots und Audit bestätigen unten genannte Ergebnisse. |

UI-Learning: Funktion vor Kosmetik. Native NiceGUI-Auswahl beibehalten, Änderungen isolieren und nach jedem Schritt real im Browser abnehmen. Eine simulierte UI oder ein Chromium-Test mit eingebetteten Testdaten beweist keine produktive NiceGUI-Navigation oder tatsächliche HTTP-Bildauslieferung. Keine erneute kosmetische Änderung ohne konkrete Ursache und Abnahme.

## 3. Verbindlicher Identitätsvertrag (ersetzt frühere Gruppierung nach Evidenzstatus)
Eine konkrete Modellroute = ein Wettbewerbsteilnehmer = eine Card = ein potenzieller Ranglisteneintrag. Identität basiert auf konkreter Modellkennung/Version und API-Zugang, nicht auf sichtbarem Namen, Logo, Hersteller, Produktfamilie oder Protokollierungsqualität. Unterschiedliche API-Zugänge oder tatsächlich unterschiedliche Modellversionen bleiben getrennt. Gleichnamigkeit allein genügt niemals als Zuordnungsbeleg. Requested/returned model, konfigurierte Route und tatsächlich belegter Inferenzanbieter bleiben unterschiedliche Sachverhalte. Widersprüche oder nicht auflösbare Zuordnungen als Prüffälle führen; nicht durch Namen oder heutige API-Tests rückwirkend als bestätigt behandeln.

Historische DB-Modellschlüssel und neuere route:-Schlüssel hatten denselben Teilnehmer in verschiedenen Projektionen getrennt. Neue Regel: vorhandene gespeicherte Route-/Modellangaben zentral auflösen, sofern eindeutig; alte und neue Beobachtungen derselben Route zusammenfassen. Kein eigener Teilnehmer für historische, konfigurierte oder protokollierte Evidenz. Diese Metadaten bleiben im Hintergrund erhalten, sofern fachlich relevant. Kein obligatorischer Evidenz-Umschalter in Cards. Kennzahlen aus Einzelbeobachtungen berechnen (nicht Mittelwert von Card-Mittelwerten), je Kennzahl Datenabdeckung und fehlende Werte ausweisen. Fehlend ≠ 0. Kostenprovenienz/Referenzpreis ≠ Rechnung. Keine Änderung der Originale, keine nachträgliche Aufwertung der Evidenz.

Gemeinsamer Vertrag für Registry, Cards, Leaderboard, Compare, Lab und zukünftigen Observer. CORE-IDENTITY01 berichtete fünf geänderte Quelldateien; produktiv belegt sind die Audit-Prüfungen unten. Ältere separate JSONL-Lab-Explorer, sämtliche Compare-Fälle und Observer-Laufzeit noch nicht vollständig abgenommen. Keine neue Modell-ID nur zur Namenskorrektur; ursprüngliche IDs und historische Verknüpfungen erhalten. Anzeigenamen sind redaktionell editierbar, keine Identitätsmigration.

## 4. Produktive Abnahme (Mac, 30.11.2026)
Quelle: vom Nutzer hochgeladene identity_audit.json sowie Screenshots nach Installation. Prüfbericht des Installers, nicht unabhängiger Rohdaten-Audit.

| Kennzahl | Vorher | Nachher |
|---|---:|---:|
| Cards insgesamt | 59 | 52 |
| Cards mit Partien / Leaderboard | 45 | 39 |
| Rechnerischer Bestand ohne Partien | 14 | 13 |
| Logische Wettbewerbspartien | 149 | 149 |
| Teilnahmen | 298 | 298 |
| Entscheidungen | 9.164 | 9.164 |
| Selbstpartien | 35 | 35 |
| Herstellergruppen (Cards-Screenshot) | 16 | 16 |

Audit meldet 0 unaufgelöste Teilnahmen und sechs zusammengeführte Gruppen mit jeweils altem numerischen Schlüssel und route:-Schlüssel (alte IDs 23, 11, 24, 9, 22, 3). Audit enthält keine Namen/Match-ID-Liste zu diesen Gruppen: konkrete Zuordnung zu den sechs beobachteten Kandidaten nicht allein daraus beweisbar. Siebter entfallener Card-Eintrag rechnerisch im Unterschied Cards insgesamt minus Leaderboard; konkrete registrierte Identität und Ursache nicht im Bericht ausgewiesen. Nicht behaupten, dass eine konkrete Registrierung gelöscht wurde. 52 ist produktiver Wert; 51 war älterer Testbestand (142 Partien), keine Sollzahl für produktiven Bestand.

Audit-Felder: identical_participant_measurements=true; identical_sport_totals=true; identical_cost_coverage=true; lab_cards_parity=true. Sport totals: matches=149, models=39, kos=10, tkos=91, tech=2, open=46, draws=0, self_play=35, cross_model_decisions=82 (Feldname wie im Audit; nicht als Anzahl einzelner AI-Aufrufe interpretieren). Screenshots: 151 DB-Partien + 1 Archivpartie, 3 Prüffälle; 149 Wettkampfprojektion. Keine Gleichsetzung der 0 unaufgelösten Teilnehmer mit den 3 separat ausgewiesenen Archiv-Prüffällen. Leaderboard ist vorläufige Ergebnisreihenfolge nach bestätigten KO/TKO-Siegen, keine Elo-Rangliste. Selbstpartien und technische Abbrüche zählen nicht als Siege.

Entwicklerbericht vor Installation: 12/12 neue Identitätstests, 6/6 CORE02-Tests, sechs simulierte Splits auf älterem Archiv behoben, Testbestand 57→51 Cards / 40→34 Leaderboard bei 142 Partien, 284 Teilnahmen und 8.893 Entscheidungen. Diese Werte nicht mit der produktiven Abnahme vermischen.

Abnahmeentscheidung: CORE-IDENTITY01 hat die vorgesehenen produktiven Integritätsprüfungen bestanden. Kein erneuter grundlegender Architekturzyklus nötig. Restfrage zur siebten Card bei nächster Registry-Inventur konkret nachvollziehen; kein Grund für ungesichertes Zusammenführen oder Löschen.

## 5. Marken- und Präsentationsvertrag
- Herstellerlogo in Herstellergruppe; Produktlogo vor Modellnamen (optionaler Hersteller-Fallback); API-Zugangslogo aus eigener Providerrolle, keine modellabhängige Vererbung. Bewusste Mehrfachverwendung einer Bilddatei möglich. Direktanbieter-Standards müssen auf expliziter Anbieterzuordnung beruhen und überschreibbar sein. Fehlendes Logo neutral darstellen. Tatsächlicher Inferenzanbieter bleibt ggf. unbekannt.
- Zentrale lokale Bibliothek developers/, products/, providers/, flags/; assignments.json und product_families.json; individuelle Anzeigenamen als Darstellungsschicht. Keine separate Logo-Pflege pro Oberfläche. Herstellerliste kanonische Schreibweise (DeepSeek statt Deepseek); Produktfamilien-Auswahlliste nach demselben Prinzip noch nicht als umgesetzt belegt.
- Original-ANDY-Logo oben links; g-Signature ist wissenschaftliches K4-Messprofil, kein Markenlogo in Card-Übersicht. Vergleich Model/Median am Ende der Full Card; Berechnung bleibt erhalten. Nutzer bestätigte Cards nach Recovery.
- API-Prüfhinweise aus prominenten Namen in Arena/Replay/Leaderboard entfernen, in Settings/Forschungsdetails erhalten. Aktueller Funktionstest ist keine historische Identitätsbestätigung.
- Marketing benötigt saubere Arena-/Cards-Bilder für Instagram und YouTube. Keine Freigabe sämtlicher Screenshots oder Logos behaupten; Logo-Rollen, Bildqualität, technische Hinweise und Namen vor Veröffentlichung überprüfen. Replay-/Resume-/Refund-Spalten, Cockpit und ältere Spezialansichten noch konsistent gestalten; New Game UI02 vorerst belassen.
- KPI-Beschriftung perspektivisch Modellrouten insgesamt / mit Partien / ohne Partien / Hersteller statt missverständlicher Modellzählung; keine neue Berechnungslogik nötig.

## 6. Vor Windows-Release / Observer
1. Aktuellen realen Mac-Quellstand inventarisieren; kumulatives source-only Release (CORE06ABC, E2E UI, Result/Replay, Cards, Brand-Assets, IDENTITY-UI01A/02, CORE-IDENTITY01). Den zurückgenommenen UI01-Code nicht versehentlich wieder übernehmen. Lokale Logo-Zuordnungen/Anzeigenamen als bewusst verwaltete Konfiguration berücksichtigen; Transfer-/Merge-Verhalten für neue Metadaten prüfen, nicht stillschweigend überschreiben.
2. Produktive Browser-Smoke-Prüfung aller betroffenen Ansichten, insbesondere New Game, Replay, Resume, Refund, Settings, Cards, Leaderboard, Compare; Logo-/Namenspflege, tatsächliche Bildauslieferung, alte Lab-Explorer prüfen. Keine pauschale Abnahme der gesamten APP aufgrund eines Audits.
3. Windows-Installation und plattformübergreifende Prüfung mit echten Beständen; Mac→Windows und Windows→Mac additive Transferprüfung, keine automatische Synchronisation, keine Portbindung, keine Übernahme lokaler Secrets. Alte Factory-/Studio-Abhängigkeiten bei Release-Inventur prüfen.
4. DeepSeek-E2E restliche reale API-Observation-/Kosten-/Transferprüfung abschließen; ursprünglichen patchfreien Test durch allgemeine Korrekturen nicht rückwirkend als patchfrei darstellen.
5. Observer erst auf dem stabilen gemeinsamen CORE aufbauen; Actor-Identität gemäß Abschnitt 3, Evidenzqualität pro Beobachtung, unveränderliche Checkpoints und versionierte Assessments. Siehe [Handoff](ANDY_CORE_OBSERVER20_HANDOFF.md).
