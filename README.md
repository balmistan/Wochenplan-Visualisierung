# Wochenplan – Visualisierung

Eigenständiger, browserbasierter Viewer für Wochenpläne im JSON-Format. Dieses Repository enthält ausschließlich die Visualisierungsseite aus [wochenplan-app](https://github.com/balmistan/wochenplan-app), nicht den Editor.

## Funktionen

- Wochenplan aus einer JSON-Datei öffnen
- Wochentage und Tabellen anzeigen
- Zielbild-Beschreibungen per Klick öffnen
- Scrollen sperren bzw. freigeben
- Druckansicht für den Wochenplan

## Verwendung

Die Seite kann direkt als statische Website veröffentlicht werden. Es sind weder Node.js noch ein Build-Schritt erforderlich.

Zum lokalen Testen genügt ein einfacher HTTP-Server im Repository-Verzeichnis, zum Beispiel:

```bash
python3 -m http.server 8000
```

Danach im Browser `http://localhost:8000` öffnen.

Über das Menü oben rechts kann eine JSON-Datei ausgewählt werden. Die Daten werden lokal im Browser verarbeitet und im Local Storage dieses Ursprungs gespeichert.

## Veröffentlichung mit GitHub Pages

In den Repository-Einstellungen unter **Settings → Pages** als Quelle **Deploy from a branch** auswählen, Branch `main` und Ordner `/ (root)`. Nach der Veröffentlichung ist der Viewer unter der von GitHub Pages angegebenen Adresse erreichbar.

## Zusammenhang mit dem Editor

Der Viewer ist bewusst unabhängig vom Editor. Die Weiterentwicklung des Editors erfolgt in [balmistan/wochenplan-app](https://github.com/balmistan/wochenplan-app).

## Lizenz

Der Projektcode wird unter der MIT-Lizenz veröffentlicht. Siehe [LICENSE](./LICENSE).
