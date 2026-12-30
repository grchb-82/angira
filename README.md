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

### Update von 0.2.0

1. Den Ordner `angira` ersetzen.
2. In `angira.yaml` und in eigenen Kopien davon die Version anpassen und jeden Anker in ESPHome neu installieren.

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
| Normalbetrieb | Fast ununterbrochen Messungen von 10 Sekunden, nach jeder ein Messwert an Home Assistant |
| Kein Beacon registriert oder keine Verbindung zu Home Assistant | Keine Messung |
| Schalter **AKUDIKO Anker Messung** aus | Keine Messung |
| Bluetooth-Gerät ohne Registrierung | Wird weder gespeichert noch gemeldet |

Der Anker lauscht etwa 70 % der Zeit. In den Lücken dazwischen empfängt er Daten über Thread. Reißt die Verbindung zu Home Assistant wiederholt ab, hilft zuerst ein Platz mit besserem Thread-Empfang. Reicht das nicht, bekommt Thread mehr Zeit, wenn unter `substitutions:` in `angira.yaml` ein kleinerer Wert als die üblichen 45 ms steht:

```yaml
  scan_window: 30ms
```

Die Namen der Entitäten mit „AKUDIKO“ nicht in der Firmware ändern, daran erkennt die Integration den Anker.

### Grenzen

- Gemessen werden Beacons mit fester MAC-Adresse, iBeacons und angelernte iPhones. Viele iPhones senden gesperrt kaum noch oder gar nicht; dann fehlt auch am Anker der Messwert.
- Thread und Bluetooth teilen sich eine Antenne. Der Anker nimmt deshalb nur als Endgerät am Thread-Netz teil und leitet keine Daten für andere Geräte weiter. Er braucht guten Empfang zu einem Thread-Router oder Border Router. Änderungen aus Home Assistant kommen etwas verzögert an. Während eines Updates wird nicht gemessen.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `angira.yaml` | Name und Version |
| `angira/packages` | ESPHome-Bausteine: Board, Netzwerk, Anker, iPhones, Diagnose |
| `angira/beacon_scan.h` | Beacon-Liste und Auswertung der Messung |
| `angira/phone_keys.h` | Erkennung angelernter iPhones |
| `angira/phone_cipher.h` | Verschlüsselung für iPhones |
