# Mein Teller

Ess-, Trainings- und Gewichtstracker für Handy und PC. Mahlzeiten per Text, Foto, Barcode oder Lebensmittel-Liste eintragen, Tagesteller in Ampelfarben, Gewicht, Bauch/Brust, BMI, Kantinen-Speiseplan, Trainingsprogramme.

**App öffnen:** https://bernhard1337.github.io/Mein-Teller---My-plate/

## Installieren
- **iPhone (Safari):** Teilen → „Zum Home-Bildschirm“
- **Android (Chrome):** Menü ⋮ → „App installieren“
- **PC (Chrome/Edge):** Installieren-Symbol in der Adressleiste

## Datenschutz
- Alle Einträge bleiben **nur auf deinem Gerät** (IndexedDB im Browser). Kein Server, kein Konto.
- Handy und PC sind getrennt. Übertragen: Profil → Backup erstellen → am anderen Gerät „Wiederherstellen“.
- Browser-Daten löschen = Einträge weg. Deshalb regelmäßig Backup machen (optional mit Passwort verschlüsselt).
- Barcode-Suche: Nur die Barcode-Nummer geht an Open Food Facts (dabei sieht der Dienst wie jede Webseite die IP-Adresse). Das Kamerabild bleibt auf dem Gerät.

## Barcode-Scanner
Heute → „Barcode“: Kamera an den Strichcode halten oder Nummer eintippen, Menge in g/ml eintragen, übernehmen. Produktdaten: [Open Food Facts](https://world.openfoodfacts.org) (ODbL), von Nutzern gepflegt, daher kurz mit der Packung vergleichen. Braucht Internet.

## KI-Funktionen (optional)
Für kcal-Schätzung aus Text/Foto, Speiseplan-Erkennung, Ideen und Feedback braucht die App einen eigenen **Claude-API-Key**:
1. Auf https://console.anthropic.com anmelden, Guthaben aufladen, unter „API Keys“ einen Key erstellen (beginnt mit `sk-ant-`).
2. In der App: Profil → KI → Key einfügen → Speichern.

Der Key bleibt nur auf deinem Gerät und geht direkt an Anthropic. Kosten: ca. 1 Cent pro Foto (Sonnet) bzw. unter 0,1 Cent (Haiku).
Ohne Key funktionieren Eintragen per Hand, Lebensmittel-Liste, Statistik und Training trotzdem.

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | die komplette App |
| `manifest.json` | Installation als App |
| `sw.js` | Offline-Betrieb |
| `zxing-ean.js` | Barcode-Erkennung für Browser ohne eigene (aus @zxing/library 0.23.0, Apache-2.0) |
| `icon-*.png`, `apple-touch-icon.png` | App-Icons |
| `version.json` | Versionsstand |

## Neue Version veröffentlichen
`APP_VERSION` in `index.html`, `CACHE` in `sw.js` und `version.json` gemeinsam erhöhen, dann hochladen.

## Hinweis
Keine medizinische Beratung. kcal-Werte sind Schätzungen.
