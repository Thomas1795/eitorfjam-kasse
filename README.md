# EitorfJam Kasse 2026

Kassensystem für Markenverkauf und Spendeneinnahmen – als Progressive Web App (PWA).

## Dateien

| Datei | Beschreibung |
|---|---|
| `index.html` | Die Kassenseite (Hauptdatei) |
| `manifest.json` | PWA-Konfiguration (Name, Icon, Farben) |
| `service-worker.js` | Ermöglicht Offline-Betrieb |
| `icon-192.png` | App-Icon klein |
| `icon-512.png` | App-Icon groß |

## Einrichtung auf GitHub Pages

1. GitHub-Repository anlegen (Public)
2. Alle 5 Dateien hochladen
3. Settings → Pages → Branch: main → Save
4. Warten bis die Seite unter `https://DEINNAME.github.io/REPONAME` erreichbar ist

## Installation auf dem iPad

1. URL in **Safari** öffnen (kein Chrome, kein Firefox)
2. Teilen-Symbol antippen (Viereck mit Pfeil nach oben)
3. „Zum Home-Bildschirm" wählen
4. Name bestätigen → „Hinzufügen"

Die App erscheint jetzt als Icon auf dem Homescreen und läuft im Vollbild ohne Browser-Leiste.

## Offline-Betrieb

Nach der ersten Installation funktioniert die App vollständig ohne Internet.
Alle Buchungsdaten werden lokal auf dem iPad gespeichert (LocalStorage).

## Erster Start

Einstellungen öffnen → Markenpreis eingeben → Speichern → fertig.
