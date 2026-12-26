# Gemeinsame Datei- und Ablagestruktur der KiraBridge Family

**Daniel, 26.12.2026:** Die vorhandene Family-Struktur ist die Vorlage für alle sechs Kernprodukte und eigenständigen Zusatztools. Beide Ebenen sind verbindlich zu dokumentieren: Produkt-Repository und installierte Anwendung/Nutzerdaten. Vorhandene funktionierende Pfade nicht ungefragt verschieben, neue Tools von Anfang an konsistent anlegen.

## 1. Produkt-Repository

Jedes Tool bleibt in seinem eigenen Repo. Die Rollen unten sind der Standard; bestehende technisch notwendige Fach- und Sprachordner (z. B. Swift `Sources/`, Tauri `src-tauri/`, Web `frontend/` und `backend/`) bleiben gültig und werden dokumentiert, nicht mechanisch umbenannt.

| Verzeichnis/Datei | Inhalt |
| --- | --- |
| `README.md`, `README.de.md` | verständlicher Einstieg, gemeinsame Icon-Navigation, Medienblock, belegter Entwicklungs-/Release-Stand |
| `LICENSE`, `AGENTS.md` | Produktlizenz und klare Arbeitsvorgaben |
| `src/` bzw. natives Projekt | Produktcode und plattformspezifische Module, kein persönlicher Laufzeitbestand |
| `tests/` | automatisierte Tests, synthetische Fixtures und echte Abnahmeprüfungen, getrennt gekennzeichnet |
| `docs/` | Benutzerhilfe, Architektur, Schnittstellen, Abnahme-/Release-Dokumentation |
| `docs/design/` | gemeinsame Farb- und Designinformationen, Referenz auf Family-Vorgaben |
| `assets/design/icons/` | freigegebene Master-Icons, helle/dunkle und plattformspezifische Varianten |
| `assets/readme/` | normalisierte README-Icons, Downloads und Medien; `screenshots/` für vier echte Ansichten je App |
| `scripts/` | Entwicklung, Prüfwerkzeuge und reproduzierbare Hilfsprogramme |
| `installer/` oder `packaging/` | deklarierte plattformspezifische Installations-/Paketlogik, sofern benötigt |
| `examples/` | geprüfte, sicher nutzbare Demo-Daten und Beispiele |
| `.github/` | GitHub-Prüfungen, Workflows und Repo-Vorlagen |
| `dist/`, `build/` | erzeugte Artefakte, nur bewusst veröffentlichte/versionierte Pakete; nicht automatisch in Git übernehmen |

Die KiraBridge-/ThreadDesk-Repos haben bereits den Großteil dieser Struktur. 4AllPass und andere native/Web-projekte nutzen fachlich notwendige Unterteilungen, Kira Audio MIDI Studio ein Swift/Xcode-Projekt und KirasShowbox einen eigenständigen Webplayer. Die gemeinsamen Ablageorte ergänzen; keine erzwungene Quellcode-Verschiebung. Bestehende Spezialbereiche bleiben im zuständigen Repo (Karten/Adapter im Website-/App-Atlas und den vorgesehenen Produktmodulen, Showbox-Material im Showbox-Repo, keine Kopien in jedem Host).

## 2. Installierte Apps und Nutzerdaten

Der vorhandene KiraBridge-Mac-Bestand definiert die Trennung von App-Bundle, persönlicher Dokumentablage und lokalen Laufzeit-/Entwicklungsdaten. Der genaue Pfad jedes Produkts und jeder Plattform wird im Installer-/Datenmanifest nachvollziehbar und versionsgebunden dokumentiert.

| Rolle | macOS-Referenz und Regel |
| --- | --- |
| Installierte Programme | In der von ihrem regulären Installer gewählten Programme-Ablage (`~/Applications` oder `/Applications`), nicht in einem Quellcode-Worktree oder im Dokumentenordner |
| Persönliche Dokumente / Export | `~/Documents/KiraBridge Family/` mit getrennten Produktordnern und gemeinsamer Ablage für ausdrücklich dort gespeicherte Dokumente. Vorhandene Ordner erweitern, keine Nutzerdaten still migrieren |
| Interne App-Daten | Pro Produkt die bestehende tatsächliche App-Support-/Konfigurationsablage, insbesondere `~/Library/Application Support/<Produkt>` oder die bereits bewährte kanonische Family-/LocalData-Bindung. Keine zwei konkurrierenden produktiven Datenbanken |
| KiraBridge lokale Arbeits-/Laufzeitdaten | vorhandener kanonischer `~/KiraBridge/LocalData/`-Ordner: `runtime/`, `config/`, `coordinator-config/`, `app-support/`, `builds/`, `artifacts/`, `backups/`, `rollback/`, `worktrees/`, `validation-worktrees/`, `validation/`, `audits/`, `archives/`. Bestehende Integrations-Symlinks werden erst bei einer separat geprüften Migration geändert |
| Zugangsdaten | im eigenen berechtigten 4AllPass-Tresor bzw. vorgesehenen Betriebssystem-Sicherheitsdienst, niemals im öffentlichen Repo, Screenshot, Klartextprotokoll, geteilten Dokumenten oder lose im Home-Ordner |
| Backups | getrennt vom aktiven Datenbestand, versioniert, Produkt-/Nutzerzuordnung und Wiederherstellung nachweisbar; Updates erhalten Einstellungen und Daten |

Der persönliche Family-Dokumentenordner ist **kein** Speicherort für den App-Code, Tresore oder interne produktive Dienste. Bestehende App-Support-Daten, LaunchAgent-/Dienstpfade und lokale Aliasbindungen sind vor einem Umbau gezielt zu prüfen. Für Windows und Debian die vorhandenen per-user/XDG-/Dienst- und Installerpfade entsprechend derselben Rollen abbilden; keine macOS-Pfade blind übertragen. Auf Debian bleibt jede Benutzerumgebung strikt getrennt, Einzel- und Gesamtsicherung müssen einzeln wiederherstellbar sein.

## 3. Neue Produkte: Vorlage und Abnahme

1. Produktklasse bestimmen, eigenes Repo nach [Produkt-Repo-Vertrag](https://github.com/landjunge/ThreadDesk/blob/main/docs/contracts/product-repo-v1.md) und [Icon-Vorgabe](ICON-DESIGN.md) verwenden.
2. Quellcode-, Doku-, Test-, Design-, Karten-, Medien- und Installationsrollen vor der Entwicklung festlegen. Produktbezogene Sonderordner nur wenn technisch sinnvoll.
3. Konfiguration, Daten, Logs, Caches, Artefakte, vorläufige Arbeitsstände und Sicherung außerhalb der Git-Quellen oder ausdrücklich ignoriert halten. `dist`-Pakete nur über geprüfte Releasewege veröffentlichen.
4. Eine kanonische Ablage und dokumentierte Migrationen pro Produkt/Plattform; keine neuen Alias-/doppelten Datenordner als Workaround.
5. Tatsächliche Struktur im Repo und Installationsmanifest prüfen, Branding/README-Assets gegenchecken, getrennte Nutzer und Daten-/Backup-Erhalt bei Aktualisierung nachweisen. Erst danach als konform kennzeichnen.

## 4. Dauerhafte Umsetzung im Programm und Installer

Eine Ordnerkorrektur gilt erst als abgeschlossen, wenn die jeweils installierte App und ihr Installer dieselben kanonischen Pfade verwenden. Nicht nur Dateien manuell verschieben: pro Produkt die Pfadauflösung, Start-/Initialisierung, Konfigurationsvorlagen, Installations-/Update-/Rollback-Skripte, Hintergrunddienste und Verknüpfungen gegen das gemeinsame Ablagemanifest prüfen und bei Abweichung im zuständigen Quellcode korrigieren. Einen eindeutigen autoritativen Datenpfad pro Rolle haben; keine parallele Ablage oder Rückkehr zu alten Pfaden bei einem weiteren Start. Erforderliche Migrationen nachvollziehbar und reversibel gestalten; vorhandene Nutzerdaten und Schlüssel nicht überschreiben oder ungeprüft löschen.

Verbindliche praktische Abnahme pro Produkt und Plattform:

1. Neuinstallation in isoliertem Testprofil: die App erzeugt ausschließlich die vorgesehenen Daten-/Config-Ordner.
2. Aktualisierung bzw. Migration einer kontrollierten vorhandenen Installation: Daten, Einstellungen, Rechte und Rückweg bleiben intakt; alter Pfad wird nicht unbesehen wieder verwendet.
3. Zweiter Start, Fensterschließung/Wiederöffnung und regulärer Neustart der betreffenden App/Dienste: dieselben kanonischen Orte, keine unerwünschten neu angelegten Altordner oder zweite produktive Datenbank.
4. Funktionale Anwenderprüfung über KiraBridge/ChatGPT bzw. die sichtbare Oberfläche: tatsächlich nutzbare Daten und korrekter Programmstand müssen bestätigt werden. GitHub- und Unit-Tests allein ersetzen diesen Nachweis nicht.
5. Quellstand, Installer, tatsächlich laufende Programmdatei und Datenpfade im Abnahmebericht gemeinsam festhalten. Erst wenn die Prüfung bestanden ist, ist die Strukturkorrektur fertig. Separate Benutzerprofile und Sicherungen bleiben isoliert.

**Stand:** Struktur der vorhandenen Mac-Repos und des bestehenden KiraBridge-`LocalData`-Standards wurde lesend abgeglichen. Der repo- und plattformübergreifende Angleichungs-/Migrationsplan bleibt separate Arbeit nach der funktionalen Family-Abnahme; durch diese Vorgabe werden keine bestehenden Dateien oder Nutzerdaten verschoben.
