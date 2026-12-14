BELLFIT V2 – UPDATE FÜR DIE BEREITS VERÖFFENTLICHTE APP

WICHTIG: Vorher auf der bisherigen BellFit-Seite Einstellungen > JSON exportieren.
Die ZIP-Datei entpacken und die Dateien im GitHub-Repository BellFit im Root ersetzen.
GitHub Pages muss weiterhin aus dem Root-Verzeichnis dieses Branches veröffentlichen.
Nach dem Commit warten, Seite neu laden. Der Service Worker verwendet einen neuen Cache-Namen.
Die Daten werden unter demselben localStorage-Schlüssel bellfit-data-v1 weitergelesen.
Alte History-Einträge bleiben als Altformat lesbar; neue Einträge speichern detaillierte Sätze.

Bedienung: Dauer wählen > Workout generieren > Plan ansehen > Starten.
Wiederholungsübungen werden nur durch Satz abgeschlossen beendet. Tatsächliche Wdh. links/rechts
über +/- einstellen. Null wird als ausgelassen markiert. + Satz hängt einen Satz an;
- Satz entfernt nur einen noch nicht begonnenen letzten Satz. Pausen starten automatisch.
Zeitbasierte Übungen haben Countdown. App-Wechsel pausiert den Timer. Die laufende Sitzung
wird lokal gespeichert und nach Neuladen pausiert wiederhergestellt.

Daten sichern: Einstellungen > JSON exportieren; auf neuem Gerät JSON importieren.
Keine automatische Synchronisation zwischen Geräten.

TRAININGSPROFILE.txt enthält alle 15 Parameter. exercises.json ist editierbar.
Bei neuen Übungen id, phase, pattern, type, dose, secPerRep, sets, rest, sides und switch
vollständig setzen. Bei Änderungen Cache-Namen in sw.js erhöhen.

GRENZEN: Keine verifizierten Videos/Bilder in der hier zuvor erstellten Basisversion.
Nicht automatisch ausgeführte Gerätetests sind ungeprüft. Kein Ersatz für Trainingsanleitung.

BILDER: 15 bereitgestellte JPGs unter images/. 12 passend zu vorhandenen Übungen eingebunden. halo.jpg, catcow.jpg und squatmob.jpg sind als Reserve enthalten. Illustrationen sind keine verifizierten Trainer-Demonstrationen.
