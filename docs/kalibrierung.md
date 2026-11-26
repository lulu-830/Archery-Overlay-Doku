# Kalibrierung

## Standardwerte

Aus einer Aufnahme bei 1920×1080:

| Wert | Standard |
|---|---|
| Start-Button | X 960, Y 718 |
| Höhe der Scheibe | Y 441 |
| Bogenmitte | X 960 |
| Vorlaufzeit | 650 ms |

## Manuell

- **F2, F3, F4** speichern Button-Position, Scheibenhöhe und Bogenmitte, indem man die Maus darauf hält.
- Trifft der Pfeil **rechts** von der Mitte, **F6** drücken (Vorlaufzeit erhöhen). Trifft er **links**, **F5**.
- **F7** setzt alles Gelernte zurück.

## Automatisch (F9)

Nach jedem Treffer steckt der Pfeil in der Scheibe. Das Script erkennt ihn, misst die Abweichung zur Mitte und korrigiert die Vorlaufzeit entsprechend. So gleicht es kleine Unterschiede in Eingabeverzögerung und Bildrate von selbst aus.

## Speicherort

Die Einstellungen stehen in der Datei `ArcheryBot.ini` neben dem Script.
