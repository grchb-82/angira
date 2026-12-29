# DODENA ANGIRA

Bluetooth-Anker für die Ortung von [AKUDIKO](https://github.com/grchb-82/akudiko) auf einem ESP32-C6 Dev Board.
Der Anker misst die Signalstärke der registrierten Beacons und meldet sie über ESPHome und Thread an Home Assistant, ohne WLAN, Matter oder Cloud.

## Voraussetzungen

- ESP32-C6 Dev Board mit mindestens 4 MB Flash, z. B. ESP32-C6-DevKitC-1, und USB-Netzteil 5 V
- Thread Border Router im Heimnetz
- ESPHome 2026.12.0 oder neuer
- Integration DODENA AKUDIKO in Home Assistant

Es wird nichts verdrahtet.

## Installation

1. `angira.yaml` und den Ordner `angira` in das ESPHome-Konfigurationsverzeichnis kopieren.
2. Die beiden Einträge aus `secrets.yaml.example` in die `secrets.yaml` übernehmen und ausfüllen. Sind sie von DODENA SCALOS schon vorhanden, genügen diese.
3. Firmware beim ersten Mal über USB installieren. Spätere Updates laufen über Thread.
4. In Home Assistant das gefundene ESPHome-Gerät hinzufügen und den API-Schlüssel eingeben.

**Mehrere Anker:** Je Gerät eine Kopie von `angira.yaml` anlegen und darin `device_name` und `friendly_name` ändern, z. B. `angira-flur` und `DODENA ANGIRA Flur`. Den Ordner `angira` nutzen alle gemeinsam.

## In AKUDIKO eintragen

1. In den Optionen der Integration „Weiterer Anker (z. B. Waage)“ öffnen und das Gerät wählen.
2. Bereich und Deck angeben.
3. Für die Positionsbestimmung X, Y und Z in Metern eintragen, im selben Koordinatensystem wie die AKUDIKOs, und „Vermessen“ einschalten.
4. Weicht die Entfernung an diesem Anker deutlich ab, die RSSI-Korrektur anpassen.

Die Beacons selbst werden nur in der Integration registriert. Sie überträgt die Liste an den Anker, auch nach einem Neustart.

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

- Gemessen werden Beacons mit fester MAC-Adresse und iBeacons. An einem AKUDIKO angelernte iPhones misst der Anker nicht, weil die Integration deren Schlüssel nur an AKUDIKOs überträgt.
- Thread und Bluetooth teilen sich eine Antenne. Der Anker nimmt deshalb nur als Endgerät am Thread-Netz teil und leitet keine Daten für andere Geräte weiter. Er braucht guten Empfang zu einem Thread-Router oder Border Router. Während einer Messung können Updates und Bedienung verzögert sein.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `angira.yaml` | Name und Version |
| `angira/packages` | ESPHome-Bausteine: Board, Netzwerk, Anker, Diagnose |
| `angira/beacon_scan.h` | Beacon-Liste und Auswertung der Messung |
