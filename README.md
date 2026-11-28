# Ikonia

Zeichen- und Illustrations-App fÃ¼r das iPad, im Stil von Procreate und Adobe Illustrator.

Status: privates Projekt, Arbeitstitel â€žZeichnenâ€œ. Der endgÃ¼ltige App-Name ist noch offen.

## Geplante Funktionen (Entwurf)
- Freihand-Zeichnen mit Pinseln, Stiften und Radierer, Druck- und NeigungsunterstÃ¼tzung (Apple Pencil)
- Ebenen (Ebenen-Stapel, Deckkraft, FÃ¼llmodi)
- Vektor-Werkzeuge: Pfade, Formen, Ankerpunkte (Illustrator-Stil)
- Undo/Redo, Export als PNG, JPG, PDF und SVG
- Auswahl, Transformation, Ausrichtung

## Plattform
- iPad (iPadOS), Apple Pencil optional

## Prototyp (Web)
Ein erster lauffähiger Prototyp liegt in `prototype/index.html`. Er ist eine einzelne Datei ohne Abhängigkeiten.

- Öffnen: die Datei im Browser öffnen (am iPad in Safari, am PC in Chrome oder Edge).
- Enthalten: Pinsel (Apple Pencil: Druck steuert die Breite), Weich, Kreide, Radierer, Ebenen mit Sichtbarkeit und Deckkraft, Rückgängig und Wiederholen, PNG-Export.
- Speichern und Öffnen: ein Projekt ist eine JSON-Datei mit allen Ebenen (Strg+S und Strg+O). Die Datei lässt sich in der Dateien-App ablegen.
- Eigene Idee: Symmetrie-Modus spiegelt jeden Strich an der Bildmitte.

## Entwicklung
- Technologie noch offen (Swift/SwiftUI mit PencilKit oder anderer Ansatz)

