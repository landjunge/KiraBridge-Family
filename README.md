# KiraBridge Family

**Du sagst, was du erledigen möchtest. Deine KI arbeitet mit deinen Programmen, Projekten und Werkzeugen.**

Die KiraBridge Family verbindet sechs eigenständige Anwendungen zu einer gemeinsamen Arbeitsumgebung. Du kannst mit deiner KI sprechen oder schreiben, Aufgaben vorbereiten, Informationen wiederfinden und mehrere KI-Assistenten zusammenarbeiten lassen, ohne jedes Fenster und jeden einzelnen Arbeitsschritt selbst bedienen zu müssen.

Die Idee ist einfach: Jede App hat ihre eigene Aufgabe. Zusammen sollen sie einen Arbeitsauftrag vom ersten Gedanken bis zum nachvollziehbaren Ergebnis begleiten.

## Was gehört zur Family?

| Anwendung | Was sie für dich macht |
| --- | --- |
| **[KiraBridge](https://github.com/landjunge/KiraBridge)** | Verbindet deine KI mit deinem Rechner und unterstützten Programmen. Du kannst Aufgaben per Sprache oder Text formulieren, Dateien finden, App-Funktionen nutzen und Arbeit an KI-Assistenten übergeben. |
| **[ThreadDesk](https://github.com/landjunge/ThreadDesk)** | Dein Projektgedächtnis. Ideen, Aufgaben, Notizen, Dateien und Entscheidungen bleiben zusammen. Du kannst später an derselben Stelle weiterarbeiten, auch mit einem anderen KI-Assistenten. |
| **[KirOS](https://github.com/landjunge/KirOS)** | Deine Arbeitsumgebung für KI-Agenten. Mehrere Assistenten wie Codex und Claude bekommen eigene Sitzungen, sichtbare Aufgaben und Rollen. |
| **[4AllPass](https://github.com/landjunge/4AllPass)** | Dein Tresor für Passwörter, API-Schlüssel und Zugänge. Die sichere Nutzung von Zugangsdaten durch die übrigen Family-Apps ist ein zentrales Entwicklungsziel. |
| **[TollGate](https://github.com/landjunge/TollGate)** | Überblick über KI-Anbieter, Modelle und Kosten. Budgets sollen dir helfen, die Kosten deiner KI-Arbeit kontrollierbar zu halten. |
| **[Agent Authority](https://github.com/landjunge/AgentAuthority)** | Macht nachvollziehbar, was KI-Agenten tun, welche Berechtigungen sie nutzen und welche Ergebnisse tatsächlich belegt sind. |

## Wie kann ich die Family einsetzen?

- **Alltag und Computerbedienung:** Sprich mit deiner KI, statt dich durch Menüs und Dialoge zu klicken. Unterstützte Programmfunktionen können über geprüfte Bedienkarten angesprochen werden.
- **Ideen und Projekte:** Beginne ein Vorhaben im Gespräch, sammle Entscheidungen und Aufgaben in ThreadDesk und setze später dort fort, ohne alte Chats zusammensuchen zu müssen.
- **Softwareentwicklung:** Verteile Aufgaben an verschiedene KI-CLIs, halte ihre Arbeitsstände sichtbar und führe die Ergebnisse im richtigen Projekt zusammen.
- **Kreative Arbeit:** Die direkte Programmbedienung wird auch an Logic Pro erprobt, damit mehr vom musikalischen Workflow per Sprache möglich wird.
- **Webseiten:** Website Atlas und die Browser-Schablone sollen wiederkehrende Abläufe auf unterstützten Internetseiten zuverlässig erfassen und bedienen. Kleinanzeigen ist eines der ersten praktischen Testbeispiele.

Dabei gehen wir einen anderen Weg als eine reine Maussteuerung: App Atlas und Website Atlas beschreiben die Funktionen der Programme und Webseiten in erweiterbaren, geprüften Karten. KiraBridge soll über seine Schnittstellen jeweils den schnellsten zuverlässigen Bedienweg wählen. Neue Karten können künftig gemeinsam erweitert und getestet werden.

## Wie arbeiten die Anwendungen zusammen?

Stell dir vor, du möchtest eine neue Idee umsetzen. Du beschreibst sie deiner KI. ThreadDesk hält das Vorhaben fest, KirOS stellt die passenden KI-Sitzungen bereit, TollGate kontrolliert das Budget, und 4AllPass soll den berechtigten Zugang zu benötigten Diensten ermöglichen. KiraBridge verbindet die einzelnen Schritte; Agent Authority hält die Nachweise fest.

Das ist das gemeinsame Zielbild. Es wird bereits praktisch erprobt, aber noch nicht jeder Schritt der vollständigen Kette ist für alle Plattformen abgenommen.

## Kiras Showbox

**[Kiras Showbox](https://github.com/landjunge/KirasShowbox)** ist das gemeinsame Präsentations- und Hilfemodul der Family. Es soll die Anwendungen mit kleinen Filmchen, Demos, wechselnden Tipps, aktuellen Family-News und kontextbezogener Aktivhilfe lebendiger und verständlicher machen. Die Einbindung und Prüfung in allen sechs Apps ist in Arbeit.

## Ausprobieren und mitmachen

Die Family befindet sich in aktiver Entwicklung. Die einzelnen Repositories enthalten die jeweilige Beschreibung, verfügbare Vorschau-Versionen und Installationshinweise. Ein gemeinsames Portal auf Debian und getrennte Testzugänge werden vorbereitet; sie sind noch nicht öffentlich verfügbar.

Du möchtest beitragen? Neue App-Karten, Website-Karten, Fehlerberichte und nachvollziehbare Praxistests sind willkommen. Die erste gemeinsame Testgruppe ist geplant.

**[KiraBridge entdecken](https://github.com/landjunge/KiraBridge)** · **[Fragen und Feedback](https://github.com/landjunge/KiraBridge/discussions/520)**

## Weitere eigenständige Projekte

- **[BlockDesign](https://github.com/landjunge/BlockDesign):** Sprachgesteuerter Layout-Editor.
- **Kira Audio MIDI Studio:** Eigenständiges Audio-/MIDI-Studio für iPad und macOS (in Entwicklung).

Beide sind Zusatzprojekte, nicht Bestandteil des sechsteiligen Family-Kerns.

## Für Entwickler

- [Aktueller Quellstand und technischer Plattform-Audit](docs/PLATTFORM-AUDIT.md)
- [Gemeinsame Architekturentscheidungen](decisions/README.md)
- [Einstieg für KI-Assistenten](AGENTS.md)
