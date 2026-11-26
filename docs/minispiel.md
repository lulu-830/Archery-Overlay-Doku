# Das Minispiel

Eine **Zielscheibe mit rotem Mittelpunkt** läuft in sieben Runden von rechts nach links über den Bildschirm. Der Bogen steht fest in der Mitte. Ein Klick an der Stelle des Start-Buttons schießt den Pfeil. Trifft er den roten Mittelpunkt, gibt es die volle Punktzahl.

## Eigenschaften

- **Sieben Runden**, jede mit eigenem Tempo der Scheibe
- Innerhalb einer Runde bleibt das Tempo **gleich**
- Der Pfeil fliegt **immer gleich schnell**
- Geschossen wird per Klick an der Stelle des Start-Buttons

## Gemessene Tempi

Aus einer Bildschirmaufnahme (1920×1080) bestimmte Scheibentempi in Pixeln pro Sekunde:

| Runde | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Tempo (px/s) | ca. 105 | ca. 175 | ca. 150 | ca. 225 | ca. 165 | ca. 210 |

![Tempi](../bilder/tempi.png)

Die Tempi sind nicht monoton. Deshalb misst das Script sie in jeder Runde neu, statt feste Werte anzunehmen.
