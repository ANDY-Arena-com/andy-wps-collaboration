# ANDY – Offenes Architekturproblem: Modell- und Tarifintegration

Datum: 29.11.2026
Status: OFFEN / ZURÜCKGESTELLT – keine Umsetzung freigegeben.

## Beobachteter Fehler
Nach DEEPINFRA-01 meldet der Betreiber, dass neu registrierte Modelle trotz hinterlegter Preise in den Model Cards keine Kosten zeigen und im Leaderboard überhaupt nicht erscheinen. Bereits bei OpenRouter trat fehlende Kostenabdeckung auf, worauf ein separater November-Referenzpatch folgte. Die aktuelle Meldung zeigt, dass das grundlegende Integrationsproblem nicht gelöst ist. Die früheren isolierten Tests sind kein Nachweis einer funktionierenden produktiven Gesamtkette.

## Vorgeschichte
Das zentrale Modellregister wurde bereits mit dem Ziel eingeführt, wiederholte modellspezifische Ergänzungen zu vermeiden. Trotzdem waren nach Modell- und Tarifimporten weitere Anpassungen nötig. Siehe ANDY_GPAI_OPENROUTER_TARIFFS_IMPORT01_2026-11-29.md, ANDY_FIX_NOVEMBER_REFERENCE01_2026-11-29.md und ANDY_DEEPINFRA01_2026-11-29.md. Die tatsächliche Ursache der aktuellen Leaderboard- und Cards-Ausfälle ist noch nicht verifiziert. Insbesondere ist offen, ob Identitätsauflösung, Tarifselektion, Ranking-Kriterien, Datenprojektion oder andere Ursachen verantwortlich sind.

## Anforderung des Betreibers
Ein Modell einmal registrieren, einen Tarif einmal hinterlegen. Alle relevanten APP-Bereiche müssen die Informationen ohne weitere modellspezifische Einträge oder Codepatches verwenden können. Historische Partien und die Trennung nominaler Referenzkosten von tatsächlicher Abrechnung bleiben erhalten. Leaderboard-Aufnahme nach den bestehenden fachlichen Kriterien.

## Entscheidung
Der zuletzt vorgeschlagene Ansatz (erneute Bestandsaufnahme, Bereinigung redundanter Mechanismen, anschließend Test mit unbekanntem Modell) überzeugt den Betreiber nicht und ist nicht als Umsetzungskonzept freigegeben. Das Thema wird ausdrücklich verschoben. Keine weiteren Installer, keine Architekturänderungen, keine Datenbankänderungen im Rahmen dieses Vorgangs. Bei späterer Wiederaufnahme zuerst die bisherigen Lösungsversuche und ihre konkret nachgewiesenen Schwächen berücksichtigen; kein erneuter Zentralisierungsentwurf ohne überzeugenden Lösungsnachweis. Keine Ursache oder Lösung als bestätigt darstellen, solange die produktive Gesamtkette nicht nachgewiesen ist.
