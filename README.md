# Archery-Minispiel-Script – Dokumentation

**AutoIt-Script für das Bogenschieß-Minispiel in Endless Frontier 2 (EF2)**, mit Overlay und Selbstkalibrierung. Es misst das Tempo der Zielscheibe und löst den Schuss genau dann aus, wenn sie über der Bogenmitte steht.

> Nur Dokumentation, kein Quellcode.

![Prinzip](bilder/prinzip-schema.png)

## Inhalt

| Seite | Thema |
|---|---|
| [docs/minispiel.md](docs/minispiel.md) | Das Minispiel und gemessene Tempi |
| [docs/bedienung.md](docs/bedienung.md) | Tasten, Einrichtung, Overlay |
| [docs/kalibrierung.md](docs/kalibrierung.md) | Standardwerte, manuell und automatisch |
| [docs/funktionsweise.md](docs/funktionsweise.md) | Messung, Vorlaufzeit, Treffer-Rückmeldung |
| [docs/tests-und-grenzen.md](docs/tests-und-grenzen.md) | Simulation, Status, Hinweise |

## Ablauf pro Runde

![Ablauf](bilder/ablauf.png)

## Kurzfassung

1. **F1** startet: Das Script klickt auf „Start Game“.
2. Es misst per Pixelsuche laufend die Position des roten Punkts der Scheibe.
3. Aus den Positionen berechnet es das Tempo und löst den Schuss rechtzeitig aus (**Vorlaufzeit** = Flugzeit des Pfeils plus Eingabeverzögerung).
4. Nach jedem Treffer korrigiert es die Vorlaufzeit selbst.
5. Nach sieben Runden schaltet es sich ab.
