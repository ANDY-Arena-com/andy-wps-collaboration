# ANDY Making-of — Story backlog, 29–30 November 2026
Redaktionelle Arbeitsnotizen aus dem Software-Thread; keine publizierten Benchmark-Ergebnisse. Jede Story folgt Beobachtung → Frage → Entwicklung → überprüfbares Ergebnis → offene Grenze. Keine Rohlogs, Schlüssel, privaten Pfade oder Screenshots in diesem Dokument.

## MO-01 · Wenn eine Marke nicht mehr genügt (Leitstory)
Ausgangspunkt: 53 Cards, 16 Herstellergruppen laut Screenshot. Mit DeepInfra und OpenRouter kann ein Entwickler über verschiedene Zugänge auftreten; ein Zugang kann Modelle vieler Entwickler liefern. Beim Austausch des Alibaba-Logos wurde sichtbar, dass das Qwen-Produktlogo zuvor auch bei DeepInfra erschien. Die drei Rollen sind nicht identisch.
Entwicklung: CARDS-UI01: gruppierte, filterbare Cards ohne redundante rechte Detailspalte, Default Herstellergruppen geschlossen; BRAND-ASSETS01–04: zentrale lokale Bilder, austauschbare Zuordnungen in Settings, optionale Produktfamilien. Entwickler, Produkt, konkretes Modell, API-Gateway getrennt. Tatsächlicher Inferenzanbieter bleibt gesondert und ggf. unbekannt. Ein Produkt kann auf Herstellerlogo zurückfallen; fremdes Gateway nie automatisch auf Produktlogo. Explizite Mehrfachzuordnung erlaubt. Namen, Logos und UI-Zusätze sind keine Forschungsidentitäten.
Beispiel: Alibaba → Qwen → Qwen 3.8 Max → DeepInfra bzw. Qwen. Herstellerüberschrift mit Alibaba-Logo, Card mit Qwen-Logo, Providerchip mit eigenem Providerlogo bzw. neutralem Dummy. Kein automatisches Zusammenführen gleichnamiger Modelle.
Nächster Schritt: New Game, Replay-Auswahl, Cockpit, Cards konsistent mit getrennten Feldern. Statuszusatz „API prüfen“ nicht Bestandteil des Modellnamens. g-Signature als Messprofil statt Markenlogo; nur unten in Full Card, nicht in Übersicht. Bestehendes ANDY-Headerlogo bleibt.
Beleg: vom Nutzer bestätigte neue Cards und Screenshots; vollständige plattformübergreifende Abnahme noch offen.

## MO-02 · Der nicht gespielte Zug
DeepSeek V4 Pro (DeepInfra) gegen Claude Sonnet (DeepInfra), 60 Entscheidungsversuche, TKO wegen ausgeschöpfter illegaler Versuche, nicht Budget. 24 gültige Aktionen pro Seite, 36 versus 24 Versuche, Restbudget 19.465 versus 9.029 laut Bericht. Ein illegaler Zug verändert das Brett nicht. Ohne Markierung erscheinen dieselben Stellungen; der Betrachter versteht den Abbruch nicht. REPLAY-ERROR01 visualisiert vorgeschlagene, nicht ausgeführte Züge und bietet regelbasierte Erklärung, Originalbegründung, Retry-Feedback und Navigation. Funktion vom Nutzer bestätigt; UI-Feinschliff offen. Originalprotokoll unverändert. Keine Interpretation interner Gedanken; Feedback kann sich auf vorherigen Versuch beziehen. Die exakte Schachstellung und konkrete Alternativen für eine Publikation noch unabhängig aus dem Original verifizieren. Kein Blindtest.

## MO-03 · Wer hat gewonnen? Wenn UI und Forschung unterschiedliche Sprachen sprechen
Retry-TKO wurde im Cockpit als technischer Abbruch ohne Wertung dargestellt, während die Leaderboard-Logik bei eindeutig belegtem Verlierer eine TKO-Wertung zuließ. RESULT-UI01 verbindet Evidenzregel und Darstellung; fehlende/widersprüchliche Evidenz bleibt offen. Beispiel DeepSeek gegen Claude, weiterer Output-Limit-TKO zwischen zwei DeepSeek-Zugängen. Keine Änderung der Spielregeln oder Originalberichte. Zeigt, warum eine gemeinsame Ergebnisprojektion nötig ist. Produktive Gesamtregression noch offen.

## MO-04 · Ein Modell registrieren, nicht eine neue APP bauen
Independent DeepSeek-E2E: neues OpenRouter-Modell registriert, Card ohne Partien, Compare und Arena-Auswahl, erfolgreicher API-Test, Referenztarif, später eine reguläre Partie in Cards sichtbar. Keine DeepSeek-spezifische Codeänderung; zwei allgemeine Tarif-UI-Korrekturen (vereinfachte Standardmaske, Datumsauswahl) und weitere allgemeine Ergebnis-/Replay-/Markenverbesserungen sind dokumentierte Abweichungen vom ursprünglich patchfreien Test. Vollständige API-Observation-, Kosten- und Transferabnahme noch offen. Referenzpreise sind keine Rechnung.

## MO-05 · Schnell ist nicht gleich handlungsfähig
Beobachtung: Nutzer meldet schnelle DeepInfra-Aufrufe. Snapshot Cards: DeepSeek V4 Pro 0813 (DeepInfra) 2,4 s pro Entscheidung, 68,1 % ausgeführt (32/47); Claude Sonnet (DeepInfra) 5,7 s, 100 % (24/24); DeepSeek V4.1 Flash (OpenRouter) 10,7 s, 43,8 % (7/16). Kleine, gemischte Stichproben; unterschiedliche Modellversionen, Aufgaben und Konfigurationen. Keine kausale Provider-Rangfolge. Forschungsfrage: Latenz, gültige Aktionen pro Zeit, Ressourcenverbrauch und Erfolg getrennt beobachten; kontrollierte gleiche Modell-/Konfigurationsvergleiche erst entwickeln.

## MO-06 · Ressourcen sind nicht gleich Agency
Die TKO-Partie aus MO-02 endet trotz größerem Restbudget des Verlierers. Aus früheren Fällen: Fable–Astra Original und Refund zeigen unterschiedliche Siegpfade bei veränderten Ressourcen. Die Konsequenz ist nicht ein universeller Intelligenzscore, sondern parallele Betrachtung von Ressourcenreichweite, Legalität, Qualität und Victory Paths. Refund ist eigenständiges Experiment, keine rückwirkende Korrektur. Link: [Observer-Anforderungen](ANDY_CORE_OBSERVER20_INTERFACE_REQUIREMENTS.md).

## MO-07 · macOS ist nicht Windows
Ein temporärer symlinkbasierter macOS-Pfad blockierte fünf Tariftests; mit physischem TMPDIR bestanden alle zehn. Windows zeigte Flaggen-Emojis nicht zuverlässig. Konsequenz: plattformneutrale Pfadprüfung, lokale SVG-Flaggen, source-only Releases und getrennte Forschungsdaten. Keine Lockerung der DB-Symlink-Sicherheit. Windows-Gesamtfreigabe des aktuellen Stands offen.

## MO-08 · Ein CORE, mehrere gleichberechtigte Installationen
CORE06ABC: native Regression, Additivtransfer und explizite Aktivierung, Originale nicht überschreiben; 145 logische Partien in der damaligen Baseline, historische Lücken bleiben sichtbar. Unabhängige Softwareverteilung und Datenzusammenführung; kein automatischer Sync, kein festgelegter Port. Mac/Windows-Roundtrip auf echten Beständen steht noch aus. Link: [CORE-Baseline](ANDY_CORE20_BASELINE.md).

## MO-09 · Vom Replay zur überprüfbaren Wissenschaft
Software-Thread stellt Datenverträge und Checkpoints bereit, Research-Thread entwickelt ausführbare Prognoseverfahren unabhängig von NiceGUI. Holdout nach Partielinie, Eingabeprefix bis X, eingefrorene Methoden und unabhängige Validierung; kein Zukunftswissen. Bekannte Fälle gehören in Entwicklung, nicht Blindtest. Link: [Research-Koordination](observer-research/README.md).

## Redaktionelle Priorität
1. MO-01 Markenidentität: aktueller sichtbarer Making-of-Fall mit klaren Vorher-/Nachher-Bildern.
2. MO-02 + MO-03: Warum Fehler und Ergebnis nachvollziehbar werden müssen.
3. MO-04 + MO-05 + MO-06: vom neuen Zugang zur Forschungsfrage.
4. MO-07 + MO-08: Technik hinter belastbarer, plattformübergreifender Forschung.
5. MO-09: Übergang zu Observer 2.0.
Vor Veröffentlichung Zahlen gegen Originale prüfen, Screenshots bereinigen, Logos auf korrekte Zuordnung prüfen, offene Abnahmen kenntlich machen. Keine Aussage, dass der neue Code bereits in beiden Installationen läuft.
