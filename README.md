# KiraBridge Family

Ein Einstieg für Menschen und KI-Assistenten. Der Produktcode bleibt in seinen Repos. Für KI-Arbeit zuerst [AGENTS.md](AGENTS.md) lesen.

## Family-Kern

| Repo | Zuständigkeit |
| --- | --- |
| [KiraBridge](https://github.com/landjunge/KiraBridge) | Verbindet Bedienoberflächen, Tools und Systeme und leitet Aufträge und Rückmeldungen weiter. |
| [ThreadDesk](https://github.com/landjunge/ThreadDesk) | Hält Projektthreads, Boards, Pläne, Übergaben und Arbeitsnachweise fest. Der Big Plan enthält die laufende Family-Arbeit. |
| [KirOS](https://github.com/landjunge/KirOS) | Umgebung für KI-Assistenten und Teams mit CLI-Sitzungen und Modellwahl. |
| [4AllPass](https://github.com/landjunge/4AllPass) | Verwaltung von Schlüsseln, Zugangsdaten und Freigaben. |
| [TollGate](https://github.com/landjunge/TollGate) | Anbieter- und Modellkatalog, Kosten und Budgetregeln. |
| [Agent Authority](https://github.com/landjunge/AgentAuthority) | Nachvollziehbarkeit und Nachweise über Agentenaktionen und Berechtigungen. |

**Zielbild:** ThreadDesk hält Aufgabe und Arbeitsstand fest. KiraBridge verbindet die Komponenten und leitet Aufträge und Antworten weiter. KirOS stellt die Agentensitzungen bereit. TollGate, 4AllPass und Agent Authority ergänzen Budget, Zugang und Nachweise. Das Zielbild ist kein Nachweis, dass jede Verbindung bereits produktiv läuft.

## Family-Plattform

Das private Repo **[KiraBridge-Family-Platform](https://github.com/landjunge/KiraBridge-Family-Platform)** ist für das gemeinsame Portal auf Debian zuständig: Google-Anmeldung, Einladungen, Konten, Betriebsanleitungen und die Abnahme vor dem Pilot. Der Portal-Prototyp wird getrennt getestet; es gibt noch keinen produktiven Family-Login. App-Code, Versionsübersicht und Download-Plan bleiben an ihren bisherigen Orten.

## Gemeinsames Family-Modul

**[Kiras Showbox](https://github.com/landjunge/KirasShowbox)** ist ein einbettbares Präsentationsmodul mit eigenem Repo, kein siebtes Kernprodukt. Der Webplayer zeigt Inhalte aus Family-Projektpaketen als Vorschau oder eingebettete Ansicht; der Market bietet Kampagnen-Downloads. Der Player und ein Einbettungsbeispiel sind im Showbox-Repo dokumentiert. Die Einbindung in weitere Oberflächen der Family ist noch in Entwicklung; ein durchgängiger Einbau in alle Apps ist nicht nachgewiesen.

## Eigenständige Zusatzprojekte

Diese Projekte gehören nicht zum Family-Kern. Die Übersicht dokumentiert Berührungspunkte, ohne eine Anbindung vorwegzunehmen.

- **[BlockDesign](https://github.com/landjunge/BlockDesign):** Sprachgesteuerter Layout-Editor. Wie und ob er an die Family angebunden wird, ist offen. Der ältere private Stand [block-design](https://github.com/landjunge/block-design) ist separat und kein zusätzliches Produkt.
- **[Kira Audio MIDI Studio](https://github.com/landjunge/KiraAudioMIDIStudio) (privat):** Eigenständiges Audio-/MIDI-Studio für iPad und macOS. Nicht mit dem Logic-Modul oder dem MIDI-Router von KiraBridge gleichsetzen; eine produktive Anbindung ist hier nicht bestätigt.

**Offene Langfrist-Idee: AML Studio (Audio, MIDI, Licht).** Kira Audio MIDI Studio könnte um eine optionale Lichtanbindung ergänzt werden. Ein erster Versuch wäre, aus einer Studio-Szene einen vorhandenen Cue in ETC Eos auszulösen. Kein eigenes Lichtpult als erster Schritt; Name und Repo bleiben vorerst unverändert.

**Quellen:** Laufende Arbeit im Big Plan und in den Fachthreads. Code und Tests in den Produktrepos. Dauerhafte gemeinsame Entscheidungen in der [Entscheidungsübersicht](decisions/README.md).
