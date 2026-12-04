# ANDY — Entwicklungs- und Release-Register
Beginn 04.12.2026. Projektleitung: jedes ZIP und jeden Patch erfassen, spätere kumulative Synchronisation ermöglichen; temporäre Schutzmechanismen möglichst nicht in die APP integrieren.

## Installationsrollen
- MAC1 Kopie 2: Entwicklung; MAC1 Kopie 1: unabhängiges Integrationsziel (Diagnosezustand vor destruktiven Tests sichern).
- MAC1 Original: stabiler produktiver Referenzbestand; MAC2: erst nach lokaler Abnahme kumulativ identischer Softwarestand.
- Rollen sind organisatorisch, keine APP-seitigen Pfad-, Port-, Maschinen- oder Testmodus-Beschränkungen. Keine zusätzliche Infrastruktur oder Pflichtbranch. Exakte lokale Pfade/Ports nicht geraten.
- Software-Sync und Partientransfer trennen. Nur abgenommene Codeänderungen einschließlich Löschungen und erforderlicher getesteter Migrationen übertragen; keine Entwicklungsdatenbank, Testpartien, lokalen Konfigurationen, Secrets, Doctor-Freigaben oder Diagnoseartefakte als Softwarepayload. Bestand vor Release auf Abweichungen prüfen; produktive Änderungen seit Baseline nicht still überschreiben.
- Möglichst keine temporären Schutzmechanismen, feature flags, Release-Sonderpfade oder Testbeschränkungen im APP-Code. Tests und Installationsprüfungen außerhalb der APP. Dauerhafte fachliche Integrität, konsistente Transaktionen, Abbruch-Fencing und sichere Datenverarbeitung sind Funktionalität, nicht temporäre Schutzschalter. Vorhandene Integritätsregeln nicht pauschal entfernen.

## Startbasis
MAC1-Capture 09:39:28: 369 Quellfiles + Manifest. Tatsächlich erneut verglichen: 09:37:51 und 09:39:28 ZIPs enthalten dieselben 369 Quellfiles, nur Manifest unterscheidet sich. Basis DEV-BASE01 = Capture 09:39:28 plus abgenommener ARCHIVE-PORTABILITY01.
PORTABILITY01: andy/features/doctor/logical_projection01.py vorher SHA256 2fb7e4220c45e3bd472f1d229a1bb20692f1aa49d4ea90e55d065b3e47d78886, nachher erwarteter SHA256 60ff4144cda73e67f40c44600dc8873e662abdefb503c8c1ff90a49cf7a8d1f1 (Installer-Konstanten geprüft). Anwender bestätigt Installation auf MAC1 Original und Kopie 2 funktioniert; post-install vollständiges Capture noch nicht vorliegend. Kopie 1 und MAC2 nicht als aktualisiert behaupten. Nächster Schritt HARDSTOP_CHECK01 auf Kopie 2; keine APP-Änderung.

## Paketregister
Prüfsummen und Größen der aktuell tatsächlich verfügbaren Dateien neu berechnet. Alle neun ZIPs CRC OK. Historische Pakete dienen nur der Referenz, nicht als automatisch anzuwendende Upgrade-Kette. GitHub enthält hier Metadaten, keine ZIP-Binärdateien. Originalpakete lokal aufbewahren. Nicht vorliegende frühere Lieferungen sind keine verifizierten Registereinträge.

| ID | Datei | Bytes | SHA-256 | Rolle/Status |
|---|---|---:|---|---|
| H01 | ANDY_RELEASE01B_WINDOWS(1).zip | 1603337 | 90d41cbea3591db93245dd7d0c2dcfe101d88d4cc69a017a4871afa35fde9e9d | Historische Referenz, Installationsstatus hier nicht geprüft |
| H02 | ANDY_RELEASE02_MASTER.zip | 1181499 | 6e9110564ebd057864bf427c5076680ec9747a1f587e6d69a8157c589ed5af4a | Historische Referenz |
| H03 | ANDY_RELEASE02_SEED.zip | 590781 | 879f957e3d1a1b77c493ecb21ee9b331e8faadb43342fabd10f839dacc9fe1fe | Historisches Seed-Paket, kein automatischer Sync |
| H04 | ANDY_RELEASE02_TEST.zip | 1218786 | fef177d5a6c22a3a11f168e8dbb44d2aa851acf19007e702372dde536add6795 | Historische Referenz |
| H05 | ANDY_MAC1_8080_CODE_20261203_153644.zip | 1207970 | 8c76ef95dd5f742161be8c8e756147b4b3213eeed13fc6cc6a6fad37f9135ffb | Älterer Quellcapture |
| C01 | ANDY_MAC1_CAPTURE01.command | 10369 | e787b67e95c9da7911cd822e1da4c1bfb9193e314193900b3e56b6a5ad3fcd17 | Lesendes Capture-Skript, kein APP-Patch |
| C02 | ANDY_MAC1_CURRENT_CODE_20261204_093751_435758.zip | 1339494 | 5d50b1c9a57f96171b0fd363134d83671ca0f4e91f7db542ee02cbf6c05dd569 | Quellreferenz vor PORTABILITY01 |
| C03 | ANDY_MAC1_IMPORT_DIAG_20261204_093751_435758.zip | 133589 | ba9b45ffa7688584e20dc5e17e840648b0983e2a03034205b28750c0261fd341 | Diagnose, kein Softwarepayload |
| C04 | ANDY_MAC1_CURRENT_CODE_20261204_093928_140038.zip | 1339494 | cedf14cae652904390c7abd392e6ce33068f855d9ecc835a57928d4839867b3b | DEV-BASE01 vor Patch, maßgeblicher Capture |
| C05 | ANDY_MAC1_IMPORT_DIAG_20261204_093928_140038.zip | 133589 | e6c0c66e70b672aa4933a61b687f411407873047dadb19c2537875df9fe4ec86 | Diagnose, kein Softwarepayload |
| P01 | INSTALL_ANDY_ARCHIVE_PORTABILITY01.py | 29481 | 2033b77162f99e9c853994127d06ca0a0fbd047ede8ae02aa8e081d4340e8cfc | Basis C04, eine Datei, keine Migration, MAC1 Original + Kopie 2 nativ bestätigt |
| T01 | ANDY_HARDSTOP_CHECK01.py | 42429 | 7abc7dbcf94ab8fb9e2172f484d6e4b58dd656d55475415b0f1f46b840b99974 | Diagnose/Test, kein APP-Patch, native Ausführung Kopie 2 ausstehend |

## Pro neuer Lieferung verpflichtend
Eindeutige DEV-Sequenznummer, Dateiname/Größe/SHA256, Vorgänger/Basis und vollständige Liste hinzugefügter/geänderter/entfernter Dateien mit Vor-/Nachhashes, Migrationen samt Version und Rückabwicklung, Testfälle und Ergebnisse, getrennte Installations-/Abnahmestatus der vier Installationen, bekannte Abweichungen. Reine Test-/Diagnosepakete von Release-Payload trennen. ZIPs nicht allein anhand ihres Namens als kumulativ einstufen. Jede erneute Lieferung mit neuer Prüfsumme eigenständig registrieren. Register bei tatsächlicher Lieferung und tatsächlichem Testfeedback aktualisieren, nicht vorab als abgenommen markieren.
Endabnahme: konsolidierten Sollbestand aus tatsächlich abgenommenen Änderungen erzeugen, gegen finalen Capture von Kopie 2 vergleichen, Integration auf Kopie 1, Original auf aktuelle Abweichungen prüfen und nur Software übernehmen, native Abnahme, identisches Release auf MAC2. Keine manuelle Nachpflege vergessener temporärer APP-Sperren.

## Aktueller Stand
HARDSTOP_CHECK01 als nächster lesender Test; HARD-STOP01/02 und Transfer-Redesign noch nicht implementiert. STOP bleibt regulärer Abschluss des laufenden Zuges; HARD STOP ist ausschließlich manuell ausgelöste Eskalation beim Warten auf dessen Abschluss, keine automatische Zeitgrenze. Konkrete technische Umsetzung nach Test. Keine neue APP-Datei oder Datenbank verändert durch dieses Register.


## DEV01 — REPLAY-CASE-EXPORT01 (04.12.2026)
Paket ANDY_DEV01_REPLAY_CASE_EXPORT01.zip, 31979 Bytes, SHA256 1e51691f6eea64f22e505cef72586e82867410bd2b8096e517a3e8d52a76cb67, ZIP CRC OK. Basis DEV-BASE01 + ARCHIVE-PORTABILITY01. Neue Datei andy/application/adapters/andy_replay_case_export.py SHA256 eb6329e595f04b238a87a5e00e38ac6d5eee3b3e8f184a0c81a1b195b5401ca5; geändert andy/features/replay/views/andy_replay_ui.py vorher 185a7df87ec6ecf122c06fd25d7c94ec317a5fa718a29baf2c8b57bda5ac359f, nachher 08710d61658d17442dc6bc644fca81cb6b38b0bb4c1a37cb4600eb82692120ba. Keine Migrationen oder Löschungen. Sieben synthetische Exporttests bestanden laut Paketmanifest, native UI-/Installationsabnahme offen. Nur selektiver Replay-Diagnoseexport, keine Kompatibilität zum alten Importer, kein Hard Stop enthalten. Projektleitung meldet weiterhin fehlenden Hard-Kill-Button im STOP-Wartezustand; HARD-STOP01/02 bleiben offen und sind als nächstes zu bearbeiten. Keine Installationsbestätigung für DEV01 auf einer der vier Instanzen.
