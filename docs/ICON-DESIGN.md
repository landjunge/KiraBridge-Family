# Verbindliche Icon-Gestaltung der KiraBridge Family

**Designentscheidung vom 26.12.2026:** Die sechs Hauptprogramme behalten ihre vorhandenen freigegebenen Original-Icons. Eigenständige Zusatzwerkzeuge erhalten eine verwandte, aber erkennbar abgesetzte Icon-Linie. Die öffentliche [Family-Übersicht](../README.md) und die drei freigegebenen SVG-Entwürfe in [assets/icons/addons](../assets/icons/addons/) sind die Referenz. Die technische Umsetzung des gemeinsamen README-Kopfes erfolgt über den [ThreadDesk-Designvertrag](https://github.com/landjunge/ThreadDesk/blob/main/docs/contracts/readme-header-v1.md).

## 1. Vor dem Entwurf: Produktklasse festlegen

- **Kernprodukt:** eine der sechs integrierten Family-Apps – KiraBridge, ThreadDesk, KirOS, 4AllPass, TollGate, Agent Authority. Bestehende Originale bleiben unverändert. Ein neues Kernprodukt erfordert eine ausdrückliche Produktentscheidung.
- **Eigenständiges Zusatzwerkzeug:** separat nutzbare Anwendung, die zur Family gehört – aktuell BlockDesign, Kira Audio MIDI Studio und KirasShowbox. Neue Zusatztools übernehmen die unten festgelegte zweite Linie.
- **Entwicklungswerkzeug oder Bibliothek:** z. B. App Atlas und App Adapters. Separat in der Entwicklerübersicht aufführen; nicht automatisch als Endnutzerprodukt oder zusätzliches Family-Kernprodukt darstellen.

Die exakten maschinenlesbaren Farbrollen stehen in [ICON-COLORS.json](design/ICON-COLORS.json). Jedes der neun Produktrepos enthält zusätzlich die passende lokale Datei `docs/design/FAMILY-ICON-COLORS.json`. Unterschiedliche bestehende Marken- und Rahmenfarben beschreiben die Originale; sie sind keine Aufforderung zur Farbangleichung.

## 2. Gemeinsame Formensprache

- Schwarzer Innenbereich mit einem weißen bis silberfarbenen räumlichen Drahtgitter; das Gitter wird auf den Rahmen begrenzt. Es darf das Monogramm nicht verdecken.
- Großes, zweibuchstabiges Monogramm, versetzt und überlappend. Erster Buchstabe weiß mit Markenfarbkontur, zweiter Buchstabe in Markenfarbe mit weißer Kontur. Lesbare serifenlose, kräftige Buchstaben.
- Pro Produkt eine eindeutige Markenfarbe, die sich in Rahmen und zweitem Buchstaben wiederfindet. Keine neue Farbe für ein bestehendes Tool erfinden. Neue Farbe und neues Monogramm vor Veröffentlichung mit den vorhandenen Icons vergleichen; keine Doppelbelegung.
- Keine unverwandten Symbole, runden App-Kacheln, Schlagschatten-Experimente, Verläufe oder fremden Logos als Ersatz für das Monogramm. Die freigegebenen Referenzen sind wichtiger als eine freie Neuinterpretation.
- Transparenter Außenbereich, ausreichend Rand, symmetrischer Rahmen; auf hellem und dunklem Untergrund sichtbar. Das Icon bleibt auch bei 48 px eindeutig erkennbar.

## 3. Zwei klar unterscheidbare Linien

| Merkmal | Kernprodukte | Eigenständige Zusatzwerkzeuge |
| --- | --- | --- |
| Rahmen | Original: breiter rechteckiger Farbrahmen mit rechtwinkligen Ecken | Schlanker, doppelt gefasster Farbrahmen mit deutlich abgeschrägten Ecken |
| Hintergrund | Originale weiße Drahtgitterstruktur auf Schwarz | Verwandte, etwas ruhigere perspektivische Drahtgitterstruktur auf Schwarz |
| Buchstaben | Freigegebenes Originalmonogramm | Weißer und farbiger, überlappender Buchstabe; gleiche Monogrammform innerhalb der Zusatzlinie |
| Family-Übersicht | Sechs Haupt-Icons, je 88 × 88 px, in gemeinsamer Reihe | Eigene, kleinere Reihe, je 48 × 48 px |

### Freigegebene Zusatzprodukt-Referenzen

| Produkt | Monogramm | Markenakzent | Referenz |
| --- | --- | --- | --- |
| BlockDesign | BD | Gold `#ecc443` | [SVG](../assets/icons/addons/BlockDesign.svg) |
| Kira Audio MIDI Studio | AM | Mint `#51d7bf` | [SVG](../assets/icons/addons/KiraAudioMIDIStudio.svg) |
| KirasShowbox | SB | Rot `#f45761` | [SVG](../assets/icons/addons/KirasShowbox.svg) |

BlockDesigns bisheriges Original und die bisherigen Studio- und Showbox-Entwürfe werden erhalten. Die Zusatzlinie ist eine bewusste neue Gestaltung, keine versehentliche Neuzeichnung der Kernprodukte.

## 4. Herstellung und dauerhafte Ablage

1. Produktklasse, eindeutiges Monogramm und Markenfarbe festlegen; vorhandene freigegebene Originale zuerst suchen und verwenden.
2. Für neue Zusatzwerkzeuge die freigegebenen SVGs als Vorlage verwenden. Rahmen, Verhältnis, Buchstabenanordnung und Kontrast beibehalten; nur Produktname, Monogramm, bestätigte Farbe und passendes Drahtgitter variieren. Original-SVG als Quelle behalten.
3. SVG mit festem viewBox (512 × 512) und verständlichem Dateinamen sichern. Für reproduzierbare Renderings Buchstaben als Pfade oder fest dokumentierte Schrift speichern. Für README und App-Oberflächen die benötigten 48, 128, 256 und 512 px ableiten; bei Betriebssystem-Paketen zusätzlich native Formate gemäß vorhandener Produktstruktur.
4. Freigegebenen vektorbasierten Master zentral unter `KiraBridge-Family/assets/icons/addons/<Produktname>.svg` (Zusatzwerkzeuge) sowie in den bestehenden Design-Asset-Verzeichnissen des jeweiligen Produktrepos ablegen; keine losen oder nur im README eingebetteten Dateien. Vorherige Originale behalten, nicht löschen.
5. Gemeinsamen ThreadDesk-README-Katalog/Generator aktualisieren, damit beide Reihen und passende Größen überall automatisch reproduziert werden. Produktname, bestehende Wortmarken und reale Downloadlinks nicht beiläufig verändern; deutsche und englische README gemeinsam abgleichen.

## 5. Verbindliche optische Größenprüfung

Gleiche Dateimaße allein reichen nicht: Die tatsächlich sichtbare Außenkante des farbigen Rahmens bestimmt die optische Icon-Größe. Für jedes neue Icon die Bounding Box des sichtbaren Rahmens (nicht die SVG-Leinwand, nicht Schatten oder Glow) in logischen Pixeln messen, horizontal und vertikal zentrieren und auf die festgelegte Größe der jeweiligen Produktlinie normalisieren. Die bestehenden freigegebenen Referenzen und der ThreadDesk-Header-/Appbar-Vertrag bestimmen die Sollmaße. Die Haupt- und Zusatzlinie getrennt vergleichen; absichtlich kleinere Zusatz-Icons sind kein Fehler.

- Master 512 × 512; die Varianten 48/128/256/512 immer aus demselben Master ableiten, nicht unabhängig skalieren. Einheitliche transparente Ränder und identische Ausrichtung innerhalb jeder Linie.
- Für jede Größe Soll-Bounding-Box und Ist-Bounding-Box messen und dokumentieren; maximale Abweichung innerhalb einer Linie 1 logischer Pixel je Kante. Optische Vergleichsansicht aller Icons nebeneinander erstellen, bei 1× und 2× Skalierung, hell und dunkel. Bei einer Abweichung den Rahmen/Innenabstand korrigieren, nicht das Motiv verzerren oder eine bestehende Wortmarke ändern.
- Zusätzlich die echte Kopfleiste aller installierten Family-Apps und die Desktop-/Dock-Icons auf demselben System mit gleicher Skalierung vergleichen. App-Icon-Datei, tatsächliches Rendering und Betriebssystem-Cache separat unterscheiden. Die Prüfung umfasst tatsächlich sichtbare Rahmenabmessungen, mittige Ausrichtung und Abstände; Reparatur erst nach gemessenem Unterschied.
- Diese Größenkontrolle gilt ab sofort für neue Icons. Die vollständige Vermessung und Angleichung bereits installierter Icons ist ausdrücklich ein späteres Arbeitspaket nach Abschluss der funktionalen Family-Abnahme; jetzt keine Änderungen an installierten Icons oder Produktbuilds dafür.

## 6. Abnahme

- Originale der sechs Kernprogramme sind unverändert und die drei Zusatzwerkzeuge sind in ihrer eigenen Reihe erkennbar.
- Die neue Grafik entspricht der Layout-, Farbrahmen- und Monogramm-Vorlage.
- Lesbarkeit und optisches Format bei 48, 128, 256 und 512 px sowie in hellem/dunklem GitHub-Design kontrolliert.
- Master und abgeleitete Assets sind im richtigen Repo und der zentralen Referenz vorhanden; alle README-Links und Bildreferenzen öffnen tatsächlich.
- GitHub-Commit, Designentscheidung und gegebenenfalls offene Punkte nachvollziehbar sichern. Keine Produktbuilds allein für einen README-Icon-Abgleich.

Neue Tools werden nach dieser Vorlage gestaltet, nicht nach einer neuen spontanen Bildidee. Eine Änderung der gemeinsamen Designlinie braucht eine neue ausdrückliche Entscheidung.
