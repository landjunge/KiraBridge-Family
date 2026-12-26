# Gemeinsames UI-Schema der KiraBridge Family

**Designentscheidung 26.12.2026:** Neue Family-Oberflächen übernehmen die vorhandene gemeinsame Formensprache. Die öffentliche [Family-Übersicht](../README.md) ist die Referenz für die klare Unterscheidung zwischen sechs Kernprogrammen und eigenständigen Zusatzwerkzeugen. Diese Vorgabe betrifft den späteren UI-Ausbau; keine sofortige Umgestaltung produktiver Fenster.

## Gemeinsamer Header

1. **Obere Hauptreihe:** exakt die sechs Kernprodukte KiraBridge, ThreadDesk, KirOS, 4AllPass, TollGate, Agent Authority in einer festen, konsistenten Anordnung. Gleich große Haupt-Icons, bestehende Produktnavigation, jeweilige Originalfarbe.
2. **Darunter eine separate, kleinere Zusatztool-Leiste:** BlockDesign, Kira Audio MIDI Studio und KirasShowbox. Sie nutzt die freigegebene zweite Icon-Linie mit schlankerem Rahmen und abgeschrägten Ecken, einheitliche optische Maße innerhalb dieser Reihe. Die drei Icons sind zugleich die einzigen Bedienziele der Zusatztool-Leiste: Anklicken bzw. Tastaturaktivierung bringt das entsprechende eigenständige Tool nach vorn. Keine zusätzlichen Namensbuttons, doppelte Navigationsreihe oder weiteren Schalter wie bei der oberen Haupt-Family. Zugängliche Namen/Tooltips dürfen die Icon-Bedienung erläutern, ohne zusätzliche sichtbare Buttons zu erzeugen. Weitere eigenständige Zusatztools können später explizit in dieselbe Leiste aufgenommen werden. Keine bloßen Entwicklungsbibliotheken hineinmischen.
3. **Gemeinsames Modul statt individuelle Kopie:** Die Umsetzung soll auf dem vorhandenen Family-Header/Appbar-Vertrag aufbauen: eine gepflegte Komponente und ein versionierter Katalog, aus dem alle passenden Oberflächen ihre Darstellung ableiten. Die bestehende Struktur darf nicht zu sechs auseinanderlaufenden Varianten werden.
4. **Eigenständige Zusatztools bleiben eigenständig:** Der Header verlinkt bzw. öffnet die zugehörige Anwendung über den vorgesehenen Host-Weg; eine Verknüpfung bedeutet nicht automatisch, dass eine App installiert, verbunden oder vollständig integriert ist. Status und Rückmeldung müssen den echten Zustand benennen.
5. Alte Header-Regeln zu Position und Bedienung bleiben Referenz: Magnet optisch exakt mittig, Sidebar-Schalter rechts, gleiche Form/Abstände, keine beliebigen Fachbuttons im Header. Beim späteren Umbau die ausdrücklich freigegebene Zusatztool-Zeile ergänzen; sonst keine unbesprochene Layoutänderung.
6. **Versionsangabe (27.12.2026):** In allen Haupt- und Zusatz-Apps steht die tatsächlich installierte Versionsnummer klein in einer eigenen zweiten Textzeile direkt unter dem Produktnamen im Header. Keine Versionsangabe neben dem Magneten oder verteilt im Fenstertitel. Der Magnet bleibt unabhängig von der Länge der Produktnamen und Versionswerte optisch exakt mittig. Abnahme durch sichtbaren Vergleich bei gleicher Fenstergröße und bei schmalen Fenstern; keine fest einkodierten veralteten Versionswerte.

## Weitere Oberflächen

- Vorhandene Family-Komponenten, Schrift-/Abstandsregeln, Farbtokens, Navigations- und Statuskonventionen übernehmen. Produktbezogene Fachaktionen gehören in Hauptbereich oder passende Seitenleiste; die genauen Sidebar-Anpassungen sind eine getrennte Entscheidung.
- Die Showbox ist ein gemeinsames Präsentations- und Hilfemodul, das nicht die eigentliche Detailansicht verdrängen darf. Aktivhilfe ist unabhängig vom allgemeinen Film- und Tipp-Programm.
- Schmale Fenster, Bildschirmauflösung, sichtbare Icon-Größe, helle/dunkle Ansicht und Tastaturbedienung berücksichtigen; eine neue Anwendung darf nicht bei abweichender Anzeige unbenutzbar werden.
- Magnetmodus für die sechs Kernprodukte nach bestehendem Vertrag prüfen: ein konsistenter sichtbarer Wechsel bei gleicher Fensterposition und Größe.

## Zukunft: iPad und iPhone

Die spätere Family soll auch auf iPad und iPhone nutzbar werden. Das iPad ist als vollwertige, an Touch und kleinere Fenster angepasste Arbeitsoberfläche vorgesehen; das iPhone als kompakte Sprach-, Steuerungs- und Statuszentrale. Beide übernehmen dieselbe Produktidentität, Farb-/Icon-Regeln und die wiederverwendbaren Schnittstellen, aber passen Navigation und Informationsdichte an Bildschirm und Bedienung an. Nicht jedes Desktop-Tool wird automatisch als vollständige Mobil-App nachgebaut: KiraBridge ist die gemeinsame mobile Zentrale; ThreadDesk und 4AllPass sind Kandidaten für eigenständig nutzbare mobile Apps. Auf dem iPad können die Arbeitsoberflächen umfangreicher sein. Weitere mobile Produktgrenzen werden nach tatsächlichem Bedarf entschieden. Agentenarbeit kann weiterhin auf dem Mac oder eigenen Debian-Server erfolgen, mit authentifizierter persönlicher Sitzung, getrennten Daten/Rollen und nachvollziehbaren Rückmeldungen. iOS-/iPadOS-spezifische Funktionalität und Rechte werden einzeln geprüft; keine Gleichsetzung mit unbeschränkter macOS-Terminal- oder App-Steuerung. Zukunftsplanung, noch kein mobiler Entwicklungs- oder Veröffentlichungstermin.

## Farb- und Icon-Referenz

- [Verbindliche Icon-Gestaltung](ICON-DESIGN.md)
- [Maschinenlesbare Farbwerte](design/ICON-COLORS.json)
- [Bestehende KiraBridge UI-Struktur](https://github.com/landjunge/KiraBridge/blob/main/docs/UI-SCHEMA.md)
- [Gemeinsamer ThreadDesk-Appbar-Vertrag](https://github.com/landjunge/ThreadDesk/blob/main/docs/contracts/appbar-v1.md)

## Abnahme vor dem späteren Umbau

Die vorhandene freigegebene KiraBridge/KirOS-Oberfläche als konkrete Referenz sichern; anschließend einen Header-Ausbaustand mit oberer Hauptreihe und kleinerer Zusatzreihe vorzeigen. Die exakten pixelgenauen Maße der neuen Zusatzreihe und ihr Verhalten bei schmalen Fenstern anhand dieser Referenz festlegen und abnehmen, anstatt sie jetzt ohne Sichtprüfung zu erfinden. Alle Hosts mit demselben Katalog rendern, sichtbare Größen und Farben vergleichen, die tatsächlichen Öffnungsaktionen inklusive Status-/Fehlerfällen überprüfen. Keine neue Produktklassifizierung, Migration oder Änderungen der bestehenden Fenster allein durch diese Dokumentation.
