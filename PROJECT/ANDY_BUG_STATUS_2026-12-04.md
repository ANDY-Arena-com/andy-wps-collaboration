# ANDY — Konsolidierter Bug- und Umsetzungsstand 04.12.2026
Stand nach DEV05-Lieferung. Entwicklung ausschließlich in MAC1 Kopie 2, Integration in separater Kopie, kumulatives Release erst nach lokaler Abnahme auf Original und MAC2. Umsetzung, Test und Rollout sind getrennte Status. Kein produktiver Import freigegeben.

| ID / Bezug | Ursprung | Befund | Umsetzung / Abnahme | Offen |
|---|---|---|---|---|
| SIDEBAR-PARITY01 #18 | Zusätzliche Instanz aus 8080, Prüfauftrag heute | Legacy-Leaderboard statt Ratings Board/Observer | Offen | Reproduktion, Ursache, Korrektur |
| REPLAY-OBSERVER-STABILITY01 #19 | MAC2 | Absturz bei schneller Replay-Navigation großer Partien mit Observer | Offen | Prozess-/Browserdiagnose, stabiler Updatepfad |
| HARD-STOP-EVIDENCE01 #21 | MAC2, MAC1 | Lang laufende API-Calls nicht hart stoppbar; Abbruch im Replay nicht ausreichend sichtbar | DEV04C auf Kopie 2: realer Hard Kill 264,9 s, Bericht/JSONL/Checkpoint und ZIP verifiziert | Spätantwort-/Neustartregression, vorhandene Züge/Observer, MAC2-Rollout; externe Cancellation unbekannt |
| HARD-STOP-DISPLAY | MAC1 Kopie 2 | Spielende 0 Ereignisse, Replay 0 Calls trotz begonnenem Attempt, unbekannte Usage als 0, Nutzerabbruch statt Hard Kill | Offen; Original-Abbruchnachweis bereits vorhanden | Gemeinsame Anzeige von begonnenen/abgeschlossenen Aufrufen, Wartezeit, unbekannter Usage, Endgrund |
| TRANSFER-REPAIR01 #22 | MAC2→MAC1 | Drei alte Segmente statt gültiger reparierter Partie im Export gemeldet | DEV01/02 verwenden Replay-Katalog, logische Ketten im Diagnosepaket; synthetische Tests | Echter reparierter Referenzfall und importfähige Repräsentation, kein vollständiger Fix |
| TRANSFER-CONFLICT01 #23 | MAC1 Kopie 1 | V2 Preview erlaubt Import trotz Konflikt, FAIL bei Doctor-Blueprint | Ursache im Code eingegrenzt | Gemeinsamer Preview-/Apply-Vertrag, Revisionen, Konfliktauflösung; keine pauschale Überschreibung |
| TRANSFER-LIFECYCLE01 #23 | MAC1 Kopie 1 | APP endet bei Import, Wiederanlauf blockiert, danach FAIL | Offen | Konsistente Aktivierung/Rückabwicklung, verständlicher Beleg, APP-Lifecycle |
| ARCHIVE-PORTABILITY01 #23 | MAC1 Kopien | Replay 0/0 durch absolute Doctor-Pfade; ohne Import reproduziert | Auf MAC1 Original und Kopie 2 nativ abgenommen | MAC2 kumulativ aktualisieren; keine DB-Zerstörung nachgewiesen |
| ARCHIVE-ISOLATION01 #23 | MAC1 | Einzelne ungültige Freigabe kann gesamtes Archiv blockieren | Offen | Unabhängige Fälle verfügbar halten; Integritätsprüfung erhalten |
| REPLAY-CASE-EXPORT01 DEV01 | MAC1 | Selektiver Einzelfall mit Quellen/Evidenz | Nativ bestätigt an offenem Fall und Hard-Kill-Fall | Echter reparierter Mehrsegmentfall; kein Importformat |
| REPLAY-BATCH-EXPORT01 DEV02 | MAC1 Kopie 2 | Selektiver Sammelexport in Settings | 10-Fall-ZIP und Hashes verifiziert | Importfähigkeit separat, kein atomarer Gesamtstand |
| TRANSFER-PREVIEW-UI01 DEV03 | MAC1 | Fehlende Vorschau bei Diagnose-ZIP, unübersichtliche Liste | Geliefert; Tabelle nativ sichtbar in DEV04C | Automatische Vorschau im echten Browser erneut bestätigen; bisheriger Import bleibt |
| OBSERVER-EXPORT01 DEV04C | MAC1 | Vorhandene KI-Bewertungen bei Problemexporten nicht enthalten | Selektiver Export nach Segment-ID implementiert, 6 Offline-Tests, nativ 0-Treffer bestätigt | Realfall mit vorhandenen Live-/Replay-Bewertungen einschließlich Kette, später Import |
| BATCH-SELECTION01 DEV05 | MAC1 Kopie 2 | Detailtabelle zeigt nur Vorauswahl, keine direkten Checkboxen | Kumulatives Paket geliefert, 4 Callback-Tests bestanden | Native Auswahl über mehrere Seiten und exportierte IDs abgleichen |
| DEV-DELIVERY | MAC1 Kopie 2 | DEV04 Installationsabbruch an abweichender Transfer-UI; kleinteilige Lieferungen | DEV04C kumulative Installation nativ bestätigt, DEV05 kumulativ | Weitere fachlich zusammenhängende Lieferungen und End-to-End-Abnahme |
| NON-REPLAY-TRANSFER | MAC1/MAC2 | Ausgeblendete/gelöschte noch vorhandene, defekte und verwaiste Daten unabhängig von Replay erfassen | Konzept, offen | Eigenständiges Inventar, selektiver Problemexport und inaktiver Import |
| SELECTIVE-IMPORT | MAC1/MAC2 | Neuer Import als Spiegel des selektiven Exports | Offen; Diagnose-ZIPs ausdrücklich nicht aktivierbar | Vorschau/Revisionen/Integrität/Transaktionen, Roundtrip ohne Dubletten |
| DATA-HYGIENE | MAC1/MAC2 | Historische redundante Daten verursachen Probleme | Konzept, offen | Abhängigkeitsanalyse, reversible Inaktivierung, separate Freigabe vor Löschung |
| LAB-RESEARCH-EXPORT-SELECT01 #20 | Architektur | Research-Transfer ausschließlich im abtrennbaren Living Lab | Offen; Alt-V2 weiterhin in Settings | Gemeinsamer Transferkern, keine Lab-Pflicht für normalen Partientransfer |

## Nächste integrierte Abnahme
DEV05 Checkboxen, realer Export mit vorhandenen Observer-Zeilen und reparierter Kette, danach selektiver Import/Preview/Revisionen und Archivrobustheit gemeinsam entwickeln; Hard-Kill-Darstellung und Abbruchsemantik im nächsten funktionalen Paket berücksichtigen. Keine Einzelpatch-Pflicht. Separat MAC2 Replay-Stabilität und Sidebar-Parität offen. Original/MAC2 noch nicht mit DEV01–05 freigegeben oder aktualisiert; Portability auf Original bestätigt. Native DEV05-Abnahme offen. Keine vollständige Fehlerfreiheit oder echte Provider-Cancellation behaupten.
Bezug: https://github.com/OliverMerx/cair4_andy_game_v3/issues/18 bis #23; [Release-Register](ANDY_DEV_RELEASE_REGISTER_2026-12-04.md), [Transfer-Redesign](ANDY_TRANSFER_REDESIGN01_2026-12-04.md), [Making-of MO-15](ANDY_MAKING_OF_STORIES_20261130.md).
