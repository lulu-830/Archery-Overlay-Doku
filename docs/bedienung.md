# Bedienung

## Tasten

| Taste | Funktion |
|---|---|
| F1 | Start/Stopp |
| F2 | Maus auf „Start Game“ halten: Position speichern (es wird nicht geklickt) |
| F3 | Maus auf den roten Punkt halten: Höhe der Scheibe speichern |
| F4 | Maus auf die Bogenmitte halten: Mittelachse speichern |
| F5 | Vorlaufzeit −10 ms |
| F6 | Vorlaufzeit +10 ms |
| F7 | Gelerntes zurücksetzen |
| F8 | Overlay ein/aus |
| F9 | Auto-Kalibrierung ein/aus |
| F10 | Beenden |

## Voraussetzungen

- Windows mit installiertem AutoIt
- **Windows-Skalierung auf 100 Prozent.** Bei anderen Werten stimmen die Standardkoordinaten nicht. Dann F2 bis F4 neu setzen.
- Spiel sichtbar im Vordergrund

## Overlay

Transparent und klick-durchlässig, oben links. Es zeigt:

- Status (läuft, wartet, Pause)
- Schusszahl
- aktuelle Vorlaufzeit
- Position und gemessenes Tempo der Scheibe
- Hilfslinien an der Mittelachse

Mit F8 lässt es sich ausblenden, zum Beispiel für Aufnahmen.

## Ablauf

1. Spiel öffnen und zum Minispiel gehen.
2. Bei Bedarf F2, F3 und F4 setzen.
3. F1 drücken.
4. Nach sieben Runden stoppt das Script von selbst. F1 oder F10 beenden jederzeit.
