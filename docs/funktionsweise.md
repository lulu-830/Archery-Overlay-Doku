# Funktionsweise

## Messung

Das Script sucht per **Pixelsuche** den roten Punkt der Scheibe auf der kalibrierten Höhe. Aus den laufend gemessenen Positionen ergibt sich das Tempo in Pixeln pro Sekunde.

## Zeitpunkt

Die Scheibe muss über der Bogenmitte stehen, wenn der Pfeil sie erreicht. Der Klick muss daher früher erfolgen:

> Klickzeitpunkt = Zeitpunkt, zu dem die Scheibe die Mitte erreicht, minus **Vorlaufzeit**

Die Vorlaufzeit umfasst die Flugzeit des Pfeils und die Verzögerung zwischen Klick und Spielreaktion. Sie ist die einzige Größe, die sich pro System unterscheidet. Standard sind 650 Millisekunden.

## Rückmeldung

Nach dem Schuss erkennt das Script, wo der Pfeil steckt. Aus dem Abstand zur Mitte korrigiert es die Vorlaufzeit.

## Rundenende

Nach sieben Runden schaltet sich das Script ab.
