# DODENA ANGIRA

Bluetooth-Anker für die Ortung von [AKUDIKO](https://github.com/grchb-82/akudiko) auf einem ESP32-C6 Dev Board.
Der Anker misst die Signalstärke der registrierten Beacons und meldet sie über ESPHome und Thread an Home Assistant, ohne WLAN, Matter oder Cloud.

## Voraussetzungen

- ESP32-C6 Dev Board mit mindestens 4 MB Flash, z. B. ESP32-C6-DevKitC-1, und USB-Netzteil 5 V
- Thread Border Router im Heimnetz
- ESPHome 2026.12.0 oder neuer
- Integration DODENA AKUDIKO in Home Assistant, für iPhones ab Version 0.7.7

Es wird nichts verdrahtet.

## Installation

1. `angira.yaml` und den Ordner `angira` in das ESPHome-Konfigurationsverzeichnis kopieren.
2. Die beiden Einträge aus `secrets.yaml.example` in die `secrets.yaml` übernehmen und ausfüllen. Sind sie von DODENA ZIGARIA (früher SCALOS) schon vorhanden, genügen diese.
3. Firmware beim ersten Mal über USB installieren. Spätere Updates laufen über Thread.
4. In Home Assistant das gefundene ESPHome-Gerät hinzufügen und den API-Schlüssel eingeben.

**Mehrere Anker:** Je Gerät eine Kopie von `angira.yaml` anlegen und darin `device_name` und `friendly_name` ändern, z. B. `angira-flur` und `DODENA ANGIRA Flur`. Den Ordner `angira` nutzen alle gemeinsam.

### Update von 0.1.0

1. `angira.yaml` und den Ordner `angira` ersetzen.
2. In eigenen Kopien von `angira.yaml` die Version anpassen und unter `packages:` diese Zeile ergänzen:

   ```yaml
     phones: !include angira/packages/phones.yaml
   ```
3. Jeden Anker in ESPHome neu installieren.

## In AKUDIKO eintragen

1. In den Optionen der Integration „Weiterer Anker (z. B. Waage)“ öffnen und das Gerät wählen.
2. Bereich und Deck angeben.
3. Für die Positionsbestimmung X, Y und Z in Metern eintragen, im selben Koordinatensystem wie die AKUDIKOs, und „Vermessen“ einschalten.
4. Weicht die Entfernung an diesem Anker deutlich ab, die RSSI-Korrektur anpassen.

Die Beacons selbst werden nur in der Integration registriert. Sie überträgt die Liste an den Anker, auch nach einem Neustart.

### iPhones

Ein iPhone wird an einem AKUDIKO angelernt, am Anker ist nichts einzustellen. Die Integration überträgt ihm die Schlüssel der angelernten iPhones innerhalb etwa einer halben Minute. Den Stand zeigt die Entität **AKUDIKO iPhone Schluessel**:

| Anzeige | Bedeutung |
|---|---|
| `keine` | Kein iPhone registriert, oder die Integration ist älter als 0.7.7 |
| `fehlen` | Schlüssel sind angefordert |
| Zeichenfolge, z. B. `3f9a1c07be52` | Schlüssel sind vorhanden, iPhones werden gemessen |

Wer den Schlüssel eines iPhones kennt, kann es überall wiedererkennen. Er wird deshalb für jeden Anker einzeln versiegelt, steht dort nur im Arbeitsspeicher und erscheint weder in Entitäten noch in Protokollen. Wird die Einwilligung in AKUDIKO entfernt, löscht der Anker ihn.

## Verhalten

| Vorgang | Reaktion |
|---|---|
| Normalbetrieb | Alle 30 Sekunden eine Messung von 5 Sekunden |
| Ortungsansicht an einem AKUDIKO geöffnet | Messung alle 10 Sekunden |
| Kein Beacon registriert oder keine Verbindung zu Home Assistant | Keine Messung |
| Schalter **AKUDIKO Anker Messung** aus | Keine Messung |
| Bluetooth-Gerät ohne Registrierung | Wird weder gespeichert noch gemeldet |

Die Namen der Entitäten mit „AKUDIKO“ nicht in der Firmware ändern, daran erkennt die Integration den Anker.

### Grenzen

- Gemessen werden Beacons mit fester MAC-Adresse, iBeacons und angelernte iPhones. Viele iPhones senden gesperrt kaum noch oder gar nicht; dann fehlt auch am Anker der Messwert.
- Thread und Bluetooth teilen sich eine Antenne. Der Anker nimmt deshalb nur als Endgerät am Thread-Netz teil und leitet keine Daten für andere Geräte weiter. Er braucht guten Empfang zu einem Thread-Router oder Border Router. Während einer Messung können Updates und Bedienung verzögert sein.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `angira.yaml` | Name und Version |
| `angira/packages` | ESPHome-Bausteine: Board, Netzwerk, Anker, iPhones, Diagnose |
| `angira/beacon_scan.h` | Beacon-Liste und Auswertung der Messung |
| `angira/phone_keys.h` | Erkennung angelernter iPhones |
| `angira/phone_cipher.h` | Verschlüsselung für iPhones |
