# Gym-Log auf dem iPhone

Die App läuft als Web-App: Du öffnest sie einmal in Safari und legst sie auf den Home-Bildschirm. Danach startet sie im Vollbild wie eine normale App, hat ein eigenes Symbol und funktioniert auch ohne Internet. Du brauchst dafür keinen Mac und kein Apple-Entwicklerkonto.

## 1. Dateien online stellen (einmalig, kostenlos mit GitHub Pages)

1. Auf https://github.com anmelden und ein neues Repository anlegen, zum Beispiel `gym-log-web`. Es muss **Public** (öffentlich) sein, weil GitHub Pages im kostenlosen Konto nur dafür funktioniert. Im Repository liegt nur der Programmcode, keine Trainingsdaten.
2. Im Repository auf **Add file > Upload files** gehen. Den **Inhalt** dieses entpackten Ordners hineinziehen: `index.html`, `manifest.webmanifest`, `sw.js` sowie die Ordner `icons` und `fonts`. Die Datei `index.html` muss direkt im Hauptverzeichnis liegen, nicht in einem Unterordner. Danach unten auf **Commit changes** tippen.
3. Auf **Settings > Pages** gehen. Bei **Source** „Deploy from a branch“ wählen, bei **Branch** `main` und `/ (root)`, dann **Save**.
4. Nach ein bis zwei Minuten erscheint oben auf der Seite die Adresse, ungefähr so: `https://DEIN-NAME.github.io/gym-log-web/`

## 2. Auf dem iPhone installieren

1. Die Adresse in **Safari** öffnen.
2. Auf das Teilen-Symbol tippen (Quadrat mit Pfeil nach oben), dann **Zum Home-Bildschirm** und **Hinzufügen**.
3. Die App ab jetzt über das neue Symbol „Gym-Log“ starten.

## Wichtig

- **Eigener Speicher:** Die App auf dem Home-Bildschirm speichert getrennt von Safari und von allen anderen Versionen (Claude-Fenster, Android). Öffne sie nach dem Hinzufügen immer über das Symbol.
- **Daten mitnehmen:** In der alten Version auf **Verlauf > Daten sichern > Kopieren** tippen und den Text in eine Notiz oder Nachricht an dich selbst einfügen. In der neuen App auf **Verlauf > Daten sichern**, den Text bei „Wiederherstellen“ einfügen und **Zusammenführen** wählen.
- **Regelmäßig sichern:** Löschst du die App vom Home-Bildschirm, sind die Daten weg. Auch bei sehr wenig Speicherplatz kann iOS Daten einer Web-App entfernen. Sichere deshalb ab und zu mit **Daten sichern > Teilen**.
- **Updates:** Bei einer neuen Version im Repository die Datei `index.html` ersetzen (Add file > Upload files, gleicher Name). Die App lädt sie beim nächsten Start mit Internet. Falls noch die alte Version erscheint, die App einmal komplett schließen und neu öffnen.
- **Adresse:** Die Seite ist öffentlich erreichbar. Wer den Link kennt, kann die leere App öffnen, aber nie deine Daten sehen, weil sie nur auf deinem iPhone liegen.
