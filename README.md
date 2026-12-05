# Factum – Updates

Hier liegen die Pakete von Factum, einem Medikamenten-Tagebuch für Menschen mit Hämophilie. Herausgeberin ist die T Minus One GmbH (Schweiz).

Dieses Repository ist die **originale Quelle** für Updates. Die App fragt nur hier nach einer neuen Version (Datei `factum-update.json` im neuesten Release) und lädt das Paket nur auf Wunsch der Person herunter. Dabei übermittelt sie keine Angaben über die Person.

## Installieren

1. Unter [Releases](../../releases/latest) die Datei `Factum.apk` auf dem Android-Telefon herunterladen.
2. Die Datei öffnen und die Installation aus dieser Quelle einmal erlauben.
3. «Installieren» antippen.

## Computer

Im selben Release liegen die Pakete für den Computer. Sie sind noch **nicht signiert**; das System warnt darum beim ersten Öffnen.

- **macOS:** `Factum-…-macos.dmg` öffnen und Factum in «Programme» ziehen. Beim ersten Start meldet macOS einen nicht verifizierten Entwickler: in den Systemeinstellungen unter «Datenschutz & Sicherheit» «Dennoch öffnen» wählen.
- **Windows:** `Factum-…-windows-x64.zip` entpacken und `factum.exe` im Ordner `Factum` starten. Meldet Windows SmartScreen eine unbekannte App: «Weitere Informationen», dann «Trotzdem ausführen».
- **Linux:** `Factum-…-linux-x64.tar.gz` entpacken und `Factum/factum` starten.

Die Pakete für den Computer aktualisieren sich nicht selbst; eine neue Version wird hier von Hand geholt.

## Prüfsummen

Jedes Android-Paket ist mit demselben Schlüssel signiert. Android installiert ein Update nur, wenn die Signatur zur installierten App passt. Die Prüfsumme (SHA-256) jedes Pakets steht im Release, in `SHA256SUMS.txt` und in `factum-update.json`.

Der Quellcode ist nicht öffentlich. Alle Rechte vorbehalten.
