# ANDY GPAI – OpenRouter Tarife 29.11.2026
Recherche am 29.11.2026, ca. 12:05 CET. Offizielle OpenRouter-Seiten und indexierte Fassungen, unterschiedlich alte Crawls; kein Live-API-Abrechnungstest. USD pro Million Tokens, Punkt als Dezimaltrennzeichen. Keine produktive Tarifänderung.

| Modellname (Anzeige: jeweils Suffix · OpenRouter) | API-ID | Input | Output | Cache Read | Quelle |
|---|---|---:|---:|---:|---|
| Meta Muse Wonder | meta/muse-wonder | 4.00 | 20.00 | 0.20 | https://openrouter.ai/meta/muse-wonder/ |
| Meta Muse Ember | meta/muse-ember | 0.10 | 0.50 | 0.004 | https://openrouter.ai/meta/muse-ember |
| Cohere Command A+ | cohere/command-a-plus | 0.30 | 1.50 | 0.15 | https://openrouter.ai/cohere/command-a-plus/ |
| Meta Muse Spark Open | meta/muse-spark-open | 1.25 | 4.25 | 0.15 | https://openrouter.ai/meta/muse-spark-open/ |
| MiniMax M3 | minimax/minimax-m3 | 0.23–0.24 | 0.96 | 0.05 (älterer Preisstand) | https://openrouter.ai/minimax/minimax-m3 ; https://openrouter.ai/de/minimax/minimax-m3 |
| MiniMax M3.1 Flash | minimax/minimax-m3.1-flash | 0.15 | 0.60 | 0.015 | https://openrouter.ai/minimax/minimax-m3.1-flash |
| NVIDIA Nemotron 3 Super | nvidia/nemotron-3-super-120b-a12b | 0.08 | 0.45 | unbekannt | https://openrouter.ai/nvidia/nemotron-3-super-120b-a12b |
| NVIDIA Nemotron 3 Ultra | nvidia/nemotron-3-ultra-550b-a55b | 0.50 | 2.20 | 0.10 | https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b |
| Thinking Machines Lab Inkling 2 Mini | thinkingmachines/inkling-2-mini | 0.02625 | 0.105 | 0.01313 | https://openrouter.ai/thinkingmachines/inkling-2-mini?view=api |
| Thinking Machines Lab Inkling 2 Small | thinkingmachines/inkling-2-small | 0.15 | 0.50 | 0.03 | https://openrouter.ai/thinkingmachines/inkling-2-small |

## Abweichungen und konkrete Provider-Beispiele
- M3.1 Flash: Gratis-Launch endete laut Modellseite 22.10.2026. Listenpreis 0.15/0.60/0.015. Wafer und StreamLake 0.135/0.54/0.0135, Makora 0.17/0.40/0.02. Frühere ANDY-Werte 0.075/0.30/0.0075 nicht ungeprüft übernehmen.
- Inkling 2 Mini: jüngerer indexierter API-View (2 Tage alt) 0.02625/0.105/0.01313; ältere indexierte Snapshot-Seite (6 Tage alt) 0.075/0.30/0.015, https://openrouter.ai/thinkingmachines/inkling-2-mini-20261120 . Früherer ANDY-Wert 0.06/0.24/0.012. Provider-Zuordnung des jüngeren Tarifs nicht verifiziert; vor produktiver Nutzung bestätigen.
- Inkling 2 Small: Prime Intellect 0.15/0.50/0.03, Together/Cloudflare/Modal 0.30/1.00/0.03, DeepInfra mit 5% Rabatt 0.285/0.95/0.0285, Nebius 0.30/1.00/0.06.
- Nemotron Ultra: DeepInfra Standard und KT 0.50/2.20/0.10, Baseten 0.60/2.40/0.12, Venice 0.625/3.125/0.1875, DeepInfra Priority 0.75/3.30/0.15. Flex nicht Standardrouting: 0.40/1.76/0.08.
- Nemotron Super: früher 0.075/0.40, jetzt abrufbare Modellseite 0.08/0.45 (Crawl letzten Monat); Cache-Preis nicht verifiziert, nicht als null behandeln.
- M3: englische Seite 0.24/0.96, deutsche indexierte Seite 0.23/0.96/0.05. Kein gesicherter einheitlicher Provider-Tarif.
- Muse Ember zusätzlich Cache Write 0.125 USD/M, Web Search 2.50 USD/1000 Calls laut indexierter Modellseite. Muse Wonder Web Search 2.50 USD/1000 Calls. Nicht als tatsächlich verwendete ANDY-Features unterstellen.

## Übergabe Economy
Ergänzung zu PROJECT/ANDY_APP_HANDOFF_TRANSFER_OBSERVER_PROVIDER_2026-11-29.md und GPAI-Architektur. Nur Rechercheprotokoll, keine neue Architektur. Vor produktiver Tarifpflege aktuelle Route/Provider und Preisgültigkeit prüfen. Katalogpreise sind Schätzbasis, nicht tatsächliche Rechnungsbeträge. Wenn verfügbar tatsächliche Gateway-Kosten pro Call mit Währung und Provenienz übernehmen; ansonsten Schätzung aus bestätigten Usage-Kategorien und passendem Tarif. Cache Read nicht doppelt zusätzlich zum vollen Input berechnen, wenn bereits im Input enthalten. Reasoning nicht zusätzlich berechnen, wenn bereits in Output enthalten. Cache Write separat nach Provider-Semantik. Unbekannt bleibt unbekannt. Keine rückwirkende Neubewertung historischer Partien anhand heutiger Tarife. Gebühren, Steuern, Rabatte nicht pauschal unterstellen. Modell-ID unverändert, Provider-Suffix genau einmal nach Modellname. Keine Änderungen an APP, DE/EN, Registry, Routing oder Forschungsdaten.
