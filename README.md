# Archery-Minispiel-Script – Dokumentation

Dokumentation zu einem **AutoIt-Script für das Bogenschieß-Minispiel** in Endless Frontier 2 (EF2), mit Overlay und Selbstkalibrierung. Nur Beschreibung, kein Quellcode.

## Das Minispiel

Eine Zielscheibe mit rotem Mittelpunkt läuft in sieben Runden von rechts nach links. Jede Runde hat ihr eigenes Tempo, innerhalb einer Runde bleibt es gleich. Der Pfeil fliegt immer gleich schnell. Ein Klick an der Stelle des Start-Buttons schießt, ein Treffer in die Mitte gibt die volle Punktzahl.

Aus einer Bildschirmaufnahme gemessene Scheibentempi: etwa 105, 175, 150, 225, 165 und 210 Pixel pro Sekunde in den Runden 1 bis 6.

## Prinzip

![Schema des Zeitpunkts](bilder/prinzip-schema.png)

Schemazeichnung, kein Spiel-Screenshot.

## Was das Script macht

1. **F1:** Es klickt auf „Start Game“.
2. Es misst per Pixelsuche laufend die Position des roten Punkts und berechnet daraus das Tempo.
3. Es klickt genau dann erneut an die Stelle des Start-Buttons, wenn die Scheibe nach der **Vorlaufzeit** (Flugzeit des Pfeils plus Eingabeverzögerung) über der Bogenmitte steht.
4. Nach sieben Runden schaltet es sich ab.

## Bedienung

| Taste | Funktion |
|---|---|
| F1 | Start/Stopp |
| F2 | Maus auf „Start Game“ halten: Position speichern (es wird nicht geklickt) |
| F3 | Maus auf den roten Punkt halten: Höhe speichern |
| F4 | Maus auf die Bogenmitte halten: Mittelachse speichern |
| F5 / F6 | Vorlaufzeit −10 / +10 ms |
| F7 | Gelerntes zurücksetzen |
| F8 | Overlay ein/aus |
| F9 | Auto-Kalibrierung ein/aus |
| F10 | Beenden |

## Overlay

Transparent und klick-durchlässig, oben links: Status, Schusszahl, Vorlaufzeit, Position und Tempo der Scheibe. Dazu Hilfslinien an der Mittelachse.

## Kalibrierung

- **Standardwerte** stammen aus einer Aufnahme bei 1920×1080: Start-Button 960/718, Scheibenhöhe Y 441, Bogenmitte X 960, Vorlaufzeit 650 ms.
- **Manuell:** Trifft der Pfeil rechts von der Mitte, F6 drücken, trifft er links, F5.
- **Automatisch:** Nach jedem Treffer steckt der Pfeil in der Scheibe. Das Script erkennt ihn und korrigiert die Vorlaufzeit.
- Einstellungen stehen in `ArcheryBot.ini`.

## Voraussetzungen

Windows-Skalierung auf 100 %, sonst stimmen die Koordinaten nicht (alternativ F2 bis F4 neu setzen). AutoIt muss installiert sein.

## Status

In einer Simulation mit den Daten aus dem Video traf jeder Schuss, die Abweichung lag höchstens bei 3 Pixeln. Im echten Spiel ist das Script **nicht getestet**.

## Hinweis

Das Script klickt selbstständig. Prüfe vor der Nutzung, ob die Nutzungsbedingungen des Spiels das erlauben.
