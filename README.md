# Factum – Updates

Hier liegen die signierten Android-Pakete von Factum, einem Medikamenten-Tagebuch für Menschen mit Hämophilie. Herausgeberin ist die T Minus One GmbH (Schweiz).

Dieses Repository ist die **originale Quelle** für Updates. Die App fragt nur hier nach einer neuen Version (Datei `factum-update.json` im neuesten Release) und lädt das Paket nur auf Wunsch der Person herunter. Dabei übermittelt sie keine Angaben über die Person.

## Installieren

1. Unter [Releases](../../releases/latest) die Datei `Factum.apk` auf dem Android-Telefon herunterladen.
2. Die Datei öffnen und die Installation aus dieser Quelle einmal erlauben.
3. «Installieren» antippen.

Jedes Paket ist mit demselben Schlüssel signiert. Android installiert ein Update nur, wenn die Signatur zur installierten App passt. Die Prüfsumme (SHA-256) jedes Pakets steht im Release und in `factum-update.json`.

Der Quellcode ist nicht öffentlich. Alle Rechte vorbehalten.
