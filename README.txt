BELLFIT – KETTLEBELL PWA | Version 1

INHALT
index.html, style.css, app.js, exercises.json, sw.js, manifest.webmanifest und App-Icons.
Keine externen Bibliotheken, keine Registrierung, keine kostenpflichtigen APIs.

SCHNELLSTART AM COMPUTER
1. ZIP entpacken.
2. Python 3 installieren, falls noch nicht vorhanden (python.org).
3. Terminal/Eingabeaufforderung im entpackten Ordner öffnen.
4. Befehl: python -m http.server 8000
   Unter Windows gegebenenfalls: py -m http.server 8000
5. Browser öffnen: http://localhost:8000
   NICHT index.html per Doppelklick öffnen, da Übungsdaten geladen werden müssen.

SMARTPHONE / INSTALLATION
Für die dauerhafte Nutzung den gesamten entpackten Ordner auf einen statischen HTTPS-Webhost
hochladen, z. B. GitHub Pages oder Netlify. Bei Netlify kann der Ordner über die manuelle
Bereitstellung (Drag & Drop) veröffentlicht werden. Die erzeugte HTTPS-Adresse am Handy öffnen.
Android/Chrome: Browsermenü > App installieren / Zum Startbildschirm hinzufügen.
iPhone/Safari: Teilen > Zum Home-Bildschirm > Hinzufügen.
Nach dem ersten vollständigen Laden wird die App über den Service Worker offline bereitgestellt.
Die Seite muss auf HTTPS laufen (oder lokal über localhost), damit die PWA installierbar ist.

DATEN
Verlauf, Favoriten, Ausschlüsse und Feedback liegen nur im lokalen Browser-Speicher.
Einstellungen > JSON exportieren erstellt ein Backup. Einstellungen > JSON importieren stellt
es wieder her. Vor Handywechsel oder Browserdaten-Löschung unbedingt exportieren.
Verschiedene Geräte synchronisieren NICHT automatisch.

ÜBUNGEN ERWEITERN
Die Datei exercises.json enthält 15 Objekte mit id, name, kind, muscles, dose, steps,
breath, errors und easy. Für neue Übungen einen eindeutigen Eintrag ergänzen.
Damit die Übung im Generator erscheint, ihre id in app.js in der passenden Liste
pools.warm, pools.main oder pools.cool ergänzen. Die kind-Angabe sollte zur Phase passen.
Nach Änderungen Cache-Version in sw.js (bellfit-v1) erhöhen, neu veröffentlichen und App neu laden.

WICHTIGE GRENZEN
Keine geprüften Video- oder Bildquellen eingebunden. Kein Tracking der Bewegungsqualität.
Timer pausiert bewusst, wenn die App in den Hintergrund geht. Bildschirm während des Trainings
geöffnet lassen. Tatsächliche Sätze/Wiederholungen nach dem Training im Verlauf eintragen;
die App kann sie nicht automatisch erkennen. Nicht als medizinische Beratung verstehen.
