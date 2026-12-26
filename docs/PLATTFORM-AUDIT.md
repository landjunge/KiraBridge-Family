# Technischer Plattform-Audit der KiraBridge Family

[Zur Family-Übersicht](../README.md)

## Aktueller Stand · 26.12.2026

Die Family verbindet Projektgedächtnis, KI-Teams und direkte Computerbedienung. Ein Auftrag soll von der Spracheingabe über die passende Agentensitzung, die Budget- und Zugriffsprüfung bis zum Ergebnis im Projekt nachvollziehbar bleiben.

**Was heute ausprobiert wird:**

- **App Atlas und App Adapters:** Karten beschreiben verfügbare Programmfunktionen und ihre Eingaben. KiraBridge sucht die passende Karte und führt eine erlaubte Aktion über den jeweiligen Adapter aus. Ziel sind robuste, direkte und messbar schnelle Bedienwege auf mehreren Betriebssystemen.
- **Website Atlas:** Eine Chrome-Erweiterung erkennt unterstützte Webseitenzustände und verbindet sie mit Bedienkarten. Kleinanzeigen dient als Referenz: mehrere reale Seiten und das Erstellen eines Anzeigenentwurfs wurden auf dem Mac geprüft, ohne eine Anzeige zu veröffentlichen. Die Tab-Steuerung und Windows-Unterstützung sind in [PR #590](https://github.com/landjunge/KiraBridge/pull/590) und [PR #591](https://github.com/landjunge/KiraBridge/pull/591) in Entwicklung. Die Windows-Prüfung mit echter Chrome-Erweiterung auf einer Übungsseite ist bestanden; der echte Kleinanzeigen-Ablauf unter Windows 11 bleibt offen.
- **Agenten und Übergaben:** [PR #589](https://github.com/landjunge/KiraBridge/pull/589) ist in main enthalten. Weitere Korrekturen und der tatsächliche CLI-Prüfloop laufen getrennt. Geprüfte Teilfunktionen sind keine vollständige Abnahme des laufenden Systems.
- **Family-Pilot:** Die getrennte Konten- und Sync-Prüfung auf Debian sowie isolierte KirOS- und Tresorprüfungen sind erfolgt. Eine echte, aus ChatGPT gestartete Agentensitzung auf Debian mit bestätigter Rückmeldung, produktiver 4AllPass-Anbindung, Google-Login und vollständiger Mehrnutzerabnahme bleiben offene Ziele.
- **Showbox:** Automatisch wechselnde Filmchen, allgemeine Demos, kontextbezogene Hilfe und Family-News sind in mehreren offenen Pull Requests zur Prüfung vorbereitet ([Player](https://github.com/landjunge/KirasShowbox/pull/4), [KiraBridge](https://github.com/landjunge/KiraBridge/pull/592), [ThreadDesk](https://github.com/landjunge/ThreadDesk/pull/188), [4AllPass](https://github.com/landjunge/4AllPass/pull/352), [TollGate](https://github.com/landjunge/TollGate/pull/105), [Agent Authority](https://github.com/landjunge/AgentAuthority/pull/80)). Die vollständige gemeinsame Abnahme einschließlich KirOS steht noch aus.

### Aktuelle GitHub-Referenzen

Die folgenden Standardzweige wurden am 26.12.2026 direkt abgeglichen. Dieser Stand bezeichnet den Quellcode, nicht automatisch ein veröffentlichtes Installationspaket oder die installierte Version.

| Repo | Standardzweig / Quellcommit |
| --- | --- |
| KiraBridge | [main · f9bdd445](https://github.com/landjunge/KiraBridge/commit/f9bdd445f73222ecf3db25f27bc4f494c943dc41) |
| ThreadDesk | [main · e2956f02](https://github.com/landjunge/ThreadDesk/commit/e2956f02162c8d0c6215ccb0a34eaeda032ff8dc) |
| ThreadDesk Server | [main · 76304d01](https://github.com/landjunge/threaddesk-server/commit/76304d010ed9433c7758e5f46403fa8a34b18aa9) |
| KirOS | [main · 2838b771](https://github.com/landjunge/KirOS/commit/2838b771320889048332e6b8564f52fee3f8c2c5) |
| 4AllPass | [main · 464e5ad3](https://github.com/landjunge/4AllPass/commit/464e5ad3d717ca3124e71b84e5ae843d71498bb0) |
| TollGate | [main · 291b28dd](https://github.com/landjunge/TollGate/commit/291b28ddb42ba52a9874e8c181ae1a73fe9b36d3) |
| Agent Authority | [master · 1a1bc43b](https://github.com/landjunge/AgentAuthority/commit/1a1bc43b86ff713195549040d41ae2e3a5866064) |
| Kiras Showbox | [main · deb906d0](https://github.com/landjunge/KirasShowbox/commit/deb906d02c421f377671837d413f3c0361530427) |

**KiraBridge-Betrieb:** Auf dem Intel-Mac wurde am 26.12. RC97 (`3f9a9569`) als privates Paket installiert; der laufende Dienst und die Verbindung zu ChatGPT wurden bestätigt. Im Live-Test funktionierten die Befehlsübergabe im vorhandenen Terminal-Tab, ein neuer Tab mit Startbefehl und die Auswahl des richtigen Codex-Tabs. Die eigentliche Codex-Promptübergabe, die neu gestartete Desktop-Oberfläche und der automatische Start nach einem Mac-Neustart bleiben offen. Der letzte dokumentierte produktive Debian-Stand ist RC91. Öffentliche Downloads bleiben die in den Produkt-READMEs verlinkten veröffentlichten Pakete. Keine neue Gesamtfreigabe.

## Historischer Plattform-Audit · 22.12.2026

Stand 22.12.2026 (historischer Nachweis; nicht der aktuelle Stand). Standardzweige sind die GitHub-Referenz für Integration und Review. Für Betrieb und Rückweg gelten je Plattform der belegte Quellcommit und das zugehörige Paket. „Offen“ bezeichnet fehlende Nachweise. Alle Prüfsummen sind SHA-256. Kürzere Angaben sind Präfixe aus dem Audit.

| App | Plattform | GitHub-Standardzweig und Commit | Paket und Quelle | Installierter Stand | Abnahme und Beleg |
| --- | --- | --- | --- | --- | --- |
| KiraBridge | macOS Intel | [main · ca0a59e9][kb-ref] (RC88) | RC91-Pin `735825b7e8027c03b23717196c7a042fd7a5cc50`. Originalarchiv offen. RC91-Kandidat `0e2046e0`: Archiv `9df96aa70f8cf1a1e3836c6c405a083642986df62a06b460c36ef2afbc5d4daf`. | Core und App auf `735825b7e802`, App-Anzeige 0.8.0 Build 6. Binary `cf444fbcc9aaf5a560ceeaae189528f71dbe3cad0e7db1cc52a84761f3c4bb21`. | 635/635 Quelldateien und 38/38 Manifestdateien belegt. Live-Abnahme der Terminal-Korrektur offen. KiraBridge Arbeiten #1483–1484. |
| KiraBridge | macOS ARM64 | [main · ca0a59e9][kb-ref] | RC91-Kandidat `0e2046e0`, Archiv `563b8df76cf184cd96c63c79b1b190983f0e5a0014eaf5ef5f11cd98ed539a1b`. | Offen. | Querverpackung und Paketprüfung belegt, nativer Start offen. Private Paketliste #1451–1456. |
| KiraBridge | Windows x64 | [main · ca0a59e9][kb-ref] | RC91-Kandidat `0e2046e0`, ZIP `dc0475892469e8f13a1d4ff4dc856534e9306511bf0ebed2a7f6787e98604af1`. | Offen. | Archiv- und Dateitest belegt, native Abnahme offen. Private Paketliste #1451–1456. |
| KiraBridge | Linux-Desktop | [main · ca0a59e9][kb-ref] | Eigenständiges Desktop-Paket offen. | Offen. | Offen. KiraBridge Arbeiten #1451–1456, #1484. |
| KiraBridge | Debian x64 | [main · ca0a59e9][kb-ref] (RC88) | RC91-Pin `975e1ce6f7e81d6d2f181f80b24f9a34b0c959b0`, Archiv `19426104003d03eff851c4a1547818be8b7025a5ee9fc81132b64e5e06ec55c5`. | Laufender Dienst aus dem gestagten Paket auf `975e1ce6f7e8`. | 635/635 Quelldateien und 2327/2327 Manifestdateien. Frühere native Paketprüfung mit Start, Rückweg und PDF-Test, laufende Quelle lesend belegt. KiraBridge Arbeiten #1455–1456, #1484. |
| ThreadDesk | macOS Intel | [main · f066bd29][td-ref] (0.2.0) | Betreiberpaket `1ed1d237`, ZIP `1a8f9b53918fca4c48ed7292572b30bed3ae0d201d651b17640760afa3fe4ed6`. Separater Build von `f066bd29`: `ba67c67bd9fd`. | Desktop 0.2.2, 6/6 Dateien passen zum Betreiberpaket. | Dateizuordnung belegt, native Abnahme des Builds vom Standardzweig offen. Family-Audit #110, #154. |
| ThreadDesk | macOS ARM64 | [main · f066bd29][td-ref] | Build `f066bd29`, Archiv `45a166d00e656a35db896f4dbd9839c300efa0389a2ad1bde5c70100ba1fd25e`. | Offen. | Build belegt, native Abnahme offen. Family-Audit #110, #154. |
| ThreadDesk | Windows x64 | [main · f066bd29][td-ref] | Aktuelles Paket offen. | Offen. | Offen. Family-Audit #110, #154. |
| ThreadDesk | Linux-Desktop | [main · f066bd29][td-ref] | Aktuelles Paket offen. | Offen. | Offen. Family-Audit #110, #154. |
| ThreadDesk | Debian amd64, separates Server-Repo | [main · 03dddb07][td-server-ref] | DEB `bc7b5ac1`: `7fda246c1817`. Separates Wheel `57105873`: `b1524ab349b9`, Git-Baum wie Standardzweig. | `0.2.0+20261220.3.bc7b5ac` laut Paketverwaltung und Installationszeiger. | Paketstand belegt, gemeinsame Mac-/Server-Funktionsabnahme offen. Family-Audit #154. |
| KirOS | macOS Intel | [main · 2838b771][ko-ref] | Betreiber-ZIP `91a11e60ff0ca1173438b68b33e321142de3f68c76b8a4cf73edabe82a42a120`. Separates I21-DMG `7d6d1b97`: `6746278567fa`. | App 0.8.0 Build 6, 19/19 Dateien passen zum Betreiber-ZIP. `735825b7` kennzeichnet den Träger. Geladener Bibliotheksstand offen. | I21-Lieferweg und Rückweg isoliert geprüft. Native Funktionsabnahme und produktive I21-Installation offen. Family-Audit #144, #155. |
| KirOS | macOS ARM64 | [main · 2838b771][ko-ref] | Eigenständiges aktuelles Paket offen. | Offen. | Offen. Family-Audit #155. |
| KirOS | Windows x64 | [main · 2838b771][ko-ref] | Eigenständiges aktuelles Paket offen. | Offen. | Offen. Family-Audit #155. |
| KirOS | Linux-Desktop | [main · 2838b771][ko-ref] | Eigenständiges Desktop-Paket offen. | Offen. | Offen. Family-Audit #155. |
| KirOS | Debian x64 | [main · 2838b771][ko-ref] | Host-Bibliothek `69f51b85` dokumentiert. Separates P11-Wheel 0.1.0 aus `2838b771`: `3bdaa50a60e3`, verlangt KiraBridge RC83. | Host-Verbund dokumentiert. Geladene Bibliothek und eigener Dienst offen. | P11-Wheel im RC91-Verbund offen. Family-Audit #124, #155 und KiraBridge Arbeiten #1456. |
| 4AllPass | macOS Intel | [main · 464e5ad3][ap-ref] | Kein Paket aus `464e5ad3`. Bisheriges Installations-ZIP `7c8d2a8ec5a04379ec666a59f8227744bb7c1882f427dad24d94bb025c43e304`. Separater Build `2cf65045`: `1caf9aa2590a`. | 0.1.2-rc.3, Host `d19884b5`. Eigener Core-Commit offen. | 1341/1341 Dateien und Links passen zum Installations-ZIP. Quelle `464e5ad3` verifiziert. npm offline ohne Skripte und Cargo-Metadaten offline geprüft, 8/8 Sidecar-Wheels bestätigt. Offline-Nachweis für das Python-Backend unvollständig. Intel-Bau aus `464e5ad3` und native Abnahme offen. Abnahme von `2cf65045` ebenfalls offen. Family-Audit #118, #156, #197, #202, #204, #205. |
| 4AllPass | macOS ARM64 | [main · 464e5ad3][ap-ref] | Build `2cf65045`: `83911d436f3a823e96174a1551ba0a065021e5e1327ba47b193201d3bfcf7871`. | Offen. | Build belegt, native Abnahme offen. Family-Audit #118, #156. |
| 4AllPass | Windows x64 | [main · 464e5ad3][ap-ref] | Build `2cf65045`: `6a7eadfb90a35147dc693f46b52f2ab5d5f4a44a6318486f54d0c5cd5d63d16d`. | Offen. | Build belegt, native Abnahme offen. Family-Audit #118, #156. |
| 4AllPass | Linux-Desktop | [main · 464e5ad3][ap-ref] | AppImage `2cf65045`: `0588a77597a84a17ad0c422e5b74475e3e55a2af3cca1025766a40a1916a1cdb`. | Offen. | Build belegt, native Abnahme offen. Family-Audit #118, #156. |
| 4AllPass | Debian amd64 | [main · 464e5ad3][ap-ref] | Backend-/Web-Images `d8a510bd` / `1058c968`, OCI-Revision offen. Separater Compose-Quellstand `fb59cb6d52a3`. | Betrieb und Git-Zuordnung offen. | Blob-, Manifest- und Layerprüfung belegt. Dienst- und Datenbankabnahme offen. Family-Audit #103, #156. |
| TollGate | macOS Intel | [main · 291b28dd][tg-ref] | Privates Test-DMG aus `291b28dd` (#215), SHA-256 `4012b260d98ea1c9ce428a302a392bf19d7015f9055b18592f5f218c52a2fdb9`. Betreiber-ZIP `56c71d5d2945c1a1fb06ff1ce7bde8912854cf5fe885badad0a0c9ad2a046d4c`. Separater I21-Kandidat von `1725adc6` mit Host-Patch, DMG `1858a2b4e94061a06b9a675c809b4ce3045a7e146d6230bfcdf0716158853769`. | 1.0.12, Plist-Pin `07168997`, 170/170 Dateien passen zum Betreiber-ZIP. I21-Installation offen. | DMG und Ad-hoc-Signatur der App geprüft (#215). Nur der separate Testinstaller (#221) wurde im isolierten Ziel mit Rücknahme und Fehlerfall geprüft. Originalinstaller nicht ausgeführt, native Abnahme von `291b28dd` offen. I21-Start und Paketprüfung isoliert belegt. Gemeinsame Budgetabnahme offen. Lokaler Pfad-Kandidat `6efa184b` wartet auf Builder-/Fixture-Abgleich. Family-Audit #145, #157, #159. |
| TollGate | macOS ARM64 | [main · 291b28dd][tg-ref] | Aktuelles Paket offen. | Offen. | Offen. Family-Audit #157. |
| TollGate | Windows x64 | [main · 291b28dd][tg-ref] | Aktuelles Paket offen. | Offen. | Offen. Family-Audit #157. |
| TollGate | Linux-Desktop | [main · 291b28dd][tg-ref] | Eigenständiges Desktop-Paket offen. | Offen. | Offen. Family-Audit #157. |
| TollGate | Debian | [main · 291b28dd][tg-ref] | Installationsarchiv offen. | Server-Zeiger auf `99cf1ae5`, Katalogrolle dokumentiert. | Betrieb derselben Budgetinstanz offen. Family-Audit #124, #157. |
| Agent Authority | macOS Intel | [master · 1a1bc43b][aa-ref] | Betreiber-ZIP `95ff9a18`: `bf9b0df4d8f02881ed757766c41d0fa849a2fc5fd47c725082235b6c2483fef4`. Separater Build von `705ea25c`: `3f85aa1d6d4a`. | 0.1.0 Build 3, 723/723 Dateien passen zum Betreiber-ZIP. | Installations- und Swift-Zuordnung belegt. Betriebsabnahme für Endpoint Security, authentisiertes XPC und eindeutigen Collector-Endbeleg offen. Family-Audit #138, #158. |
| Agent Authority | macOS ARM64 | [master · 1a1bc43b][aa-ref] | Aktuelles separates Paket offen. | Offen. | Offen. Family-Audit #158. |
| Agent Authority | Windows x64 | [master · 1a1bc43b][aa-ref] | Aktuelles separates Paket offen. | Offen. | Offen. Family-Audit #158. |
| Agent Authority | Linux-Desktop | [master · 1a1bc43b][aa-ref] | Aktuelles separates Paket offen. | Offen. | Offen. Family-Audit #158. |
| Agent Authority | Debian | [master · 1a1bc43b][aa-ref] | Browser-PYZ nur im Staging, `8136ab2b`: `3b13b70934f59cddd6cd2c5c3443d9994285e6823d14871142663eccbc28160b`. | Aktiver Paketstand offen. | Isolierter Rückweg 16/16, Betriebsabnahme offen. Family-Audit #138, #158. |

**Referenzprüfung vor einer Übernahme.** Zielplattform festlegen und aktuellen SHA des GitHub-Standardzweigs erfassen. Vollständigen Betriebscommit gegen Paketmetadaten und installierten Stand abgleichen. Archiv-SHA-256 gegen das Manifest prüfen. Beim belegten Intel-RC91-Stand zusätzlich Binary und Installationsmanifest vergleichen und das fehlende Originalarchiv offen führen. Bei abweichendem Commit oder Hash vor einer Übernahme stoppen. Einen nativen Funktionsnachweis separat im Fachthread festhalten. Beim historischen Abgleich vom 22.12. galten die dortigen RC91-Pins als Betriebsreferenz; beide waren damals im Produkt-Origin nicht abrufbar. Der neue Betriebsstand ist oben separat ausgewiesen.

Grundlage: Big Plan #230, Family-Audit #153–159 und KiraBridge Arbeiten #1484–1486.

[kb-ref]: https://github.com/landjunge/KiraBridge/commit/ca0a59e9b7b342223512092f0a0f0cf06f3dd1a5
[td-ref]: https://github.com/landjunge/ThreadDesk/commit/f066bd292369200deea732126c4ed7399d631a01
[td-server-ref]: https://github.com/landjunge/threaddesk-server/commit/03dddb0763319cf62022877293e928aa97c7698d
[ko-ref]: https://github.com/landjunge/KirOS/commit/2838b771320889048332e6b8564f52fee3f8c2c5
[ap-ref]: https://github.com/landjunge/4AllPass/commit/464e5ad3d717ca3124e71b84e5ae843d71498bb0
[tg-ref]: https://github.com/landjunge/TollGate/commit/291b28ddb42ba52a9874e8c181ae1a73fe9b36d3
[aa-ref]: https://github.com/landjunge/AgentAuthority/commit/1a1bc43b86ff713195549040d41ae2e3a5866064
