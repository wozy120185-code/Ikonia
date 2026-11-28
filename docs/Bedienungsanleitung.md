# Ikonia – Bedienungsanleitung (Prototyp)

Ikonia ist eine Zeichen- und Illustrations-App. Der Prototyp läuft als einzelne Webseite im Browser, auch auf dem iPad in Safari. Die Datei dafür ist `prototype/index.html`.

Dieser Text beschreibt den Stand des Prototyps. Der App-Name ist ein Arbeitstitel.

---

## 1. Oberfläche

Die Oberfläche hat fünf Bereiche:

| Bereich | Inhalt |
|---|---|
| **Menüleiste** (oben) | Datei, Bearbeiten, Ebene, Ansicht, Filter, Hilfe |
| **Werkzeugleiste** (oben) | Farbe, Größe, Deckkraft, Symmetrie, Rückgängig, Wiederholen, Öffnen, Speichern, PNG-Export |
| **Werkzeugkasten** (links) | Zeichen- und Auswahlwerkzeuge |
| **Zeichenfläche** (Mitte) | Das Bild, 2048 × 1536 Pixel |
| **Ebenenpanel** (rechts) | Ebenenliste, Deckkraft und Mischmodus der aktiven Ebene |
| **Statusleiste** (unten) | Aktives Werkzeug, Größe, aktive Ebene, Symmetrie, Zoomstufe |

---

## 2. Werkzeuge

### Zeichenwerkzeuge
- **Pinsel** – harter, runder Strich. Mit dem Apple Pencil wird der Strich je nach Druck breiter oder schmaler.
- **Weicher Pinsel** – Strich mit weichem Rand.
- **Kreide** – körniger Strich aus einzelnen Punkten.
- **Radierer** – entfernt Pixel auf der aktiven Ebene.

Alle Zeichenwerkzeuge nutzen Farbe, Größe und Deckkraft aus der Werkzeugleiste.

### Auswahl
- **Auswahl** – Ziehe ein Rechteck auf. Die Auswahl erscheint gestrichelt.
  - **Innen ziehen:** verschiebt die Pixel.
  - **Eckgriff ziehen:** skaliert die Auswahl. Das Seitenverhältnis bleibt erhalten, die gegenüberliegende Ecke bleibt fest.
  - **Drehgriff** (Kreis über der Auswahl) ziehen: dreht die Auswahl um ihre Mitte. Der Winkel rastet nahe an 15°-Schritten ein.
  - **Außerhalb klicken:** hebt die Auswahl auf.

### Weitere Werkzeuge
- **Ansicht verschieben** (Hand) – verschiebt die vergrößerte Ansicht. Nur sinnvoll bei Zoom über 100 %.
- **Füllen** (Eimer) – füllt eine zusammenhängende Fläche mit der aktuellen Farbe. Die Fläche stoppt an Linien. Die Toleranz ist fest eingestellt.
- **Pipette** – übernimmt die Farbe aus dem sichtbaren Bild (alle Ebenen) als aktuelle Farbe.
- **Text** – Klick auf die Zeichenfläche öffnet ein Textfeld. **Enter** schreibt den Text auf die aktive Ebene, **Escape** verwirft ihn. Die Schriftgröße folgt dem Größen-Regler.

---

## 3. Werkzeugleiste

- **Farbe:** Klick auf den farbigen Kreis öffnet den Farbwähler.
  - Farbfläche: Sättigung und Helligkeit durch Ziehen wählen.
  - Farbtonregler darunter.
  - Hex-Feld: Farbcode direkt eintippen, z. B. `#00ff00`.
  - Palette mit 16 festen Farben.
  - Zuletzt verwendet: die letzten 8 Farben.
  - Ein Klick außerhalb schließt das Panel.
- **Größe:** Strichstärke, Schriftgröße und Radierer (1–200).
- **Deckkraft:** Deckkraft des Werkzeugs (1–100 %).
- **Symmetrie:** Jeder Strich wird zusätzlich an der Bildmitte gespiegelt. Eine gestrichelte Mittellinie zeigt die Achse.
- **Rückgängig / Wiederholen:** bis zu 15 Schritte zurück.
- **Öffnen / Speichern / PNG:** siehe Abschnitt 6.

---

## 4. Ebenen

### Ebenenliste
- **Auge:** Ebene ein- oder ausblenden.
- **Name:** Klick macht die Ebene aktiv. Gesperrte Ebenen zeigen 🔒 vor dem Namen.
- **⋯ (drei Punkte):** öffnet das Optionsmenü:
  - **Duplizieren:** kopiert die Ebene direkt darüber.
  - **Mit darunterliegender zusammenführen:** mischt die Ebene in die darunterliegende. Eine Rückfrage kommt vorher. Das Zusammenführen lässt sich **nicht** rückgängig machen.
- **Papierkorb:** löscht die Ebene.
- **Griff (sechs Punkte):** Ebene per Ziehen umsortieren. Die Reihenfolge bestimmt, was oben liegt.

### Ebenenpanel
- **Deckkraft der Ebene:** Regler für die aktive Ebene.
- **Mischmodus:** zwölf Modi für die aktive Ebene: Normal, Multiplizieren, Screen, Ineinanderkopieren, Abdunkeln, Aufhellen, Farbig abwedeln, Farbig nachbelichten, Weiches Licht, Hartes Licht, Differenz und Ausschluss. Anzeige und PNG-Export sind gleich.
- **+:** neue Ebene.
- **× im Kopf des Panels:** leert die aktive Ebene (die Ebene bleibt erhalten). Zum Löschen einer Ebene dient der Papierkorb in der Ebenenliste.

### Sperren und Umbenennen
Über das Menü **Ebene** lassen sich aktive Ebenen sperren und umbenennen. Gesperrte Ebenen lassen sich nicht bemalen, nicht füllen, nicht filtern, nicht beschriften und ihre Auswahl nicht löschen. Die Pipette funktioniert weiter.

---

## 5. Menüs

### Datei
| Eintrag | Tastenkürzel | Wirkung |
|---|---|---|
| Öffnen… | Strg+O | Projekt-Datei (`.json`) öffnen. Ersetzt das aktuelle Bild. |
| Speichern | Strg+S | Projekt als `ikonia-projekt.json` herunterladen. |
| Hintergrundbild laden… | – | Bild als unterste Ebene „Hintergrund“ einpassen. Darüber entsteht eine leere Ebene „Zeichnung“. |
| Als PNG exportieren | – | Ganzes Bild als PNG mit weißem Hintergrund. |
| Neu | Strg+N | Alle Ebenen verwerfen und neu beginnen. Eine Rückfrage kommt vorher. |

### Bearbeiten
| Eintrag | Tastenkürzel | Wirkung |
|---|---|---|
| Rückgängig | Strg+Z | Letzten Schritt zurücknehmen. |
| Wiederholen | Strg+Umschalt+Z oder Strg+Y | Zurückgenommenen Schritt wiederholen. |
| Aktive Ebene leeren | – | Alle Pixel der aktiven Ebene entfernen. |
| Alles auswählen | Strg+A | Auswahl über die ganze Ebene. |
| Auswahl aufheben | Esc oder Strg+D | Auswahl entfernen. |
| Auswahl löschen | Entf | Pixel in der Auswahl entfernen. |
| Ausschneiden | Strg+X | Auswahl kopieren und löschen. |
| Kopieren | Strg+C | Auswahl kopieren (intern und als PNG in die Systemzwischenablage). |
| Einfügen | Strg+V | Kopie oder Bild aus der Zwischenablage einfügen. Bilder aus anderen Apps werden auf die Zeichenfläche verkleinert und mittig gesetzt. |

### Ebene
Neue Ebene, Aktive Ebene löschen, Ein-/ausblenden, Ebene sperren / entsperren, Ebene umbenennen….

### Ansicht
| Eintrag | Tastenkürzel | Wirkung |
|---|---|---|
| Symmetrie umschalten | – | Spiegel-Modus ein oder aus. |
| Vergrößern | Strg+Plus | Zoom 125 % pro Schritt, maximal 600 %. |
| Verkleinern | Strg+Minus | Zoom zurück, mindestens 100 %. |
| Ansicht zurücksetzen | Strg+0 | Zoom 100 %. |

### Filter
Helligkeit und Kontrast… (mit Vorschau, Abbrechen stellt den Ausgangszustand her), Weichzeichnen, Schärfen, Graustufen, Invertieren. Die Filter wirken auf die Auswahl oder ohne Auswahl auf die ganze aktive Ebene.

### Hilfe
Tastenkürzel: zeigt eine Übersicht aller Tastenkürzel. Schließen mit Knopf oder Escape.

---

## 6. Speichern, Öffnen, Export

- **Speichern** erzeugt eine Datei `ikonia-projekt.json`. Sie enthält alle Ebenen als PNG, dazu Namen, Sichtbarkeit, Deckkraft, Mischmodus und Sperre.
- **Öffnen** lädt eine solche Datei. Das aktuelle Bild wird dabei ersetzt.
- **PNG exportieren** erzeugt ein Bild mit allen sichtbaren Ebenen auf weißem Hintergrund.

Auf dem iPad lässt sich die Datei in der Dateien-App ablegen und wieder öffnen.

---

## 7. Apple Pencil und Handballen

- Der Druck des Apple Pencils steuert die Strichbreite.
- Solange der Stift aktiv ist (und 1,2 Sekunden danach), werden Berührungen mit Finger oder Hand ignoriert.
- Berührungen mit einer Auflage über 35 Pixel gelten als Handballen und werden ignoriert.
- Diese Schwellen sind Richtwerte und müssen auf einem echten iPad geprüft werden.

---

## 8. Bekannte Grenzen

- **Zusammenführen** ist nicht rückgängig zu machen. Die App fragt vorher nach.
- **Zoom** läuft nur über Menü und Tastatur. Zoomen mit zwei Fingern ist noch nicht umgesetzt.
- **Drehen:** Nach dem Drehen ist die Auswahl das Rechteck um das gedrehte Stück, keine schräge Form.
- **Text** ist einzeilig. Die Schrift ist die Systemschrift.
- **Füllen:** Die Toleranz ist fest eingestellt und lässt sich nicht ändern.
- **Rückgängig** speichert höchstens 15 Schritte.
- **Systemzwischenablage:** Das Schreiben kann der Browser verweigern. Dann bleibt nur die interne Zwischenablage.
- **Nicht getestet:** Bedienung mit Finger und Apple Pencil auf dem iPad sowie die Schriftdarstellung dort.

---

## 9. Tests

Die Testseite `prototype/tests.html` führt 23 automatische Abläufe aus. Sie braucht einen lokalen Webserver. Im Ordner `prototype` ausführen:

```powershell
python -m http.server 8765
```

Dann im Browser öffnen: http://127.0.0.1:8765/tests.html

Die Tests prüfen Zeichnen, Rückgängig, Ebenen, Symmetrie, Speichern und Öffnen, Auswahl, Füllen, Pipette, Text, Zoom, Filter, Mischmodus im Export und die Handballen-Erkennung. Sie laufen im Browser, nicht auf dem iPad.

---

## 10. Dateien

| Datei | Inhalt |
|---|---|
| `prototype/index.html` | Der Prototyp (eine Datei, ohne Abhängigkeiten) |
| `prototype/tests.html` | Automatische Tests |
| `docs/Bedienungsanleitung.md` | Diese Anleitung |
| `README.md` | Kurzbeschreibung und Start |
