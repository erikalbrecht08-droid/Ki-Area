# Area – eigenständige KI fürs iPad

Area läuft komplett auf deinem iPad: Ihr Gehirn ist ein offenes Sprachmodell (Qwen3), das über WebGPU direkt im Browser rechnet – ohne Server und nach dem ersten Download auch offline.

## Was du brauchst
- iPad mit **iPadOS 26** (für WebGPU in Safari)
- Für das Gehirn „Ausgewogen“ ca. 2 GB freien Speicher, am besten ein iPad mit M-Chip

## Auf GitHub Pages bringen
1. Neues Repository anlegen, z. B. `area` (öffentlich).
2. „Add file“ → „Upload files“ → alle Dateien aus diesem Ordner hochladen → „Commit changes“.
3. „Settings“ → „Pages“ → Branch `main`, Ordner `/ (root)` → „Save“.
4. Nach ein bis zwei Minuten ist Area unter `https://DEIN-NAME.github.io/area/` erreichbar.

## Als App auf den Home-Bildschirm
1. Den Link in **Safari** öffnen.
2. Teilen → „Zum Home-Bildschirm“ → „Hinzufügen“.
3. Area öffnen und einmalig das Gehirn herunterladen (im WLAN).

## Dateien
- `index.html` – die ganze App
- `manifest.webmanifest`, `icon-*.png` – Name und Symbol für den Home-Bildschirm
- `sw.js` – damit Area auch offline startet

Gedächtnis, Spiele und Gehirn werden nur auf dem iPad gespeichert.
