# OTA-Updates

Die Firmware enthält jetzt die OTA-Update-Funktion. Sie lädt ein Manifest über HTTPS, prüft dessen Schema und Zielplattform und installiert ein Release-Abbild nur nach ausdrücklicher Bestätigung. Das Firmware-Abbild wird vor der Aktivierung bytegenau per SHA-256 geprüft. Nach dem Neustart muss die neue Firmware WLAN und eine echte Vallox-Feuchteantwort nachweisen; andernfalls wird automatisch auf die vorherige Firmware zurückgeschaltet.

**Aktueller Stand:** Die OTA-Funktion ist im ESP32-C3-Firmwarestand implementiert und auf dem Gerät praktisch geprüft. Das Manifest `ota/latest.json` steuert, welche stabile Version angeboten wird. USB-Upload über die Arduino IDE bleibt als zusätzlicher Installations- und Wiederherstellungsweg erhalten.

## 1. Grundprinzip

Die Update-Veröffentlichung besteht aus zwei Teilen:

1. **Update-Manifest:** `ota/latest.json` im Standard-Branch dieses Repositorys. Es teilt dem ESP mit, welche stabile Version aktuell angeboten wird und wo das passende Firmware-Abbild liegt.
2. **Firmware-Abbild:** Eine fertig kompilierte `.bin`-Datei als Asset eines GitHub Releases. Ein veröffentlichtes Release-Asset wird nicht nachträglich überschrieben; jede Version erhält eine eigene Datei.

Der ESP lädt beim Update nicht den Quellcode aus dem Repository, sondern ausschließlich das zum Release gehörende Binärabbild.

Manifest-Adresse:

`https://raw.githubusercontent.com/JanSieb/vallox-humidity-boost-esp/main/ota/latest.json`

## 2. Manifest-Format

Das Manifest ist JSON und wird bei jeder stabilen Veröffentlichung auf die neue Version aktualisiert.

Beispiel für die Struktur (Platzhalter, **kein aktives Update-Angebot**):

```json
{
  "manifest_version": 1,
  "channel": "stable",
  "version": "X.Y.Z",
  "board": "esp32c3",
  "firmware_url": "https://github.com/JanSieb/vallox-humidity-boost-esp/releases/download/vX.Y.Z/ValloxBoost_X.Y.Z.bin",
  "sha256": "SHA256_HEX",
  "release_notes_url": "https://github.com/JanSieb/vallox-humidity-boost-esp/releases/tag/vX.Y.Z"
}
```

Felder:

| Feld | Bedeutung |
|---|---|
| `manifest_version` | Version des Manifest-Formats, unabhängig von der Firmware-Version |
| `channel` | Update-Kanal; zunächst ausschließlich `stable` |
| `version` | SemVer-Version der angebotenen Firmware, z. B. `1.2.0` |
| `board` | Zielplattform; zunächst `esp32c3` |
| `firmware_url` | Direkter Download-Link zum Binärabbild des GitHub Releases |
| `sha256` | SHA-256-Prüfsumme der exakt veröffentlichten Binärdatei, als 64-stelliger Hex-String |
| `release_notes_url` | GitHub-Seite mit den Änderungen dieses Releases |

Ein Manifest mit Platzhaltern wird nicht veröffentlicht. Solange es kein echtes Release gibt, wird auch kein scheinbares Update-Angebot in `ota/latest.json` eingetragen.

## 3. Versionsregeln

Es gilt Semantic Versioning:

- `1.0.0`: erste stabile, ausgelieferte Version
- Erhöhung der PATCH-Stelle (z. B. `1.0.1`): rückwärtskompatible Fehlerkorrektur
- Erhöhung der MINOR-Stelle (z. B. `1.1.0`): rückwärtskompatible Funktionserweiterung
- Erhöhung der MAJOR-Stelle (z. B. `2.0.0`): inkompatible Änderung

Die Firmware-Version wird beim Build fest in die Firmware eingebettet. Sie darf nicht aus dem Manifest abgeleitet werden: Der ESP muss die installierte Version unabhängig vom angebotenen Update kennen.

Versionsvergleiche müssen die drei numerischen SemVer-Komponenten getrennt vergleichen. Ein einfacher lexikografischer Textvergleich ist ungeeignet (beispielsweise ist `1.10.0` neuer als `1.9.0`).

## 4. Release-Ablauf

Für jedes stabile Release wird folgender Ablauf verwendet:

1. Firmware-Version im Quellcode auf die neue SemVer-Version setzen.
2. Den festgelegten Build mit dokumentierter Arduino-IDE-/ESP32-Core-Version und den geprüften Board- und Partitionseinstellungen erstellen.
3. Das erzeugte Binärabbild lokal aufbewahren und dessen SHA-256-Prüfsumme berechnen.
4. Ein GitHub Release mit Tag `vX.Y.Z` erstellen.
5. Die Firmware-Datei als Release-Asset mit dem Namen `ValloxBoost_X.Y.Z.bin` hochladen.
6. Das Release-Asset herunterladen oder anderweitig bytegenau prüfen und sicherstellen, dass seine SHA-256-Prüfsumme mit der berechneten Prüfsumme übereinstimmt.
7. Erst danach `ota/latest.json` mit Version, Asset-URL und Prüfsumme aktualisieren.
8. Update-Erkennung und Installation mit einem Testgerät prüfen, bevor das Update als allgemein verfügbar betrachtet wird.

Die Reihenfolge ist wichtig: Ein ESP darf erst dann auf eine Version hingewiesen werden, wenn das zugehörige Release-Asset vollständig verfügbar und geprüft ist.

## 5. Verhalten der Firmware

- Die Update-Prüfung erfolgt nach erfolgreicher WLAN-Verbindung, sobald die NTP-Zeit synchronisiert ist.
- Weitere automatische Prüfungen erfolgen höchstens einmal innerhalb von 24 Stunden.
- Ein fehlendes Manifest (HTTP 404) bedeutet: Es ist derzeit kein Release veröffentlicht. Andere Verbindungsfehler blockieren den normalen Controllerbetrieb nicht.
- Die Weboberfläche zeigt eine verfügbare neuere stabile Version an.
- **Update installieren:** Erst nach ausdrücklicher Bestätigung wird der Vallox-Zustand geprüft und das Firmware-Abbild geladen.
- **Version überspringen:** Die übersprungene Versionsnummer wird dauerhaft in `Preferences` gespeichert. Diese Version wird nicht erneut angeboten; eine höhere Version dagegen schon.
- Die automatische Update-Prüfung läuft nur im Zustand NORMAL. Eine Installation wird während BOOST oder RECOVERY verweigert und zusätzlich verhindert, wenn die Vallox nicht erreichbar ist oder ihr Profil nicht sicher bestimmt werden kann.

Der Firmwarewechsel selbst ist ein synchroner Vorgang. Während des Downloads und Schreibens wird der normale Loop angehalten; deshalb wird er nur nach manueller Bestätigung und im Zustand NORMAL gestartet.

## 6. Sicherheits- und Zuverlässigkeitsmaßnahmen

In der Firmware umgesetzt:

- HTTPS mit explizit eingebetteten Root-Zertifikaten für die derzeit verwendeten GitHub-Endpunkte (ISRG Root X1 und Sectigo Public Server Authentication Root E46); keine deaktivierte TLS-Prüfung wie `setInsecure()`. Die NTP-Zeit muss vor der HTTPS-Prüfung gültig sein.
- Die Root-Zertifikate sind bewusst fest in der Firmware hinterlegt. Bei einer CA-Umstellung auf den GitHub-Endpunkten muss der Trust Store geprüft und gegebenenfalls mit einem Firmware-Update erweitert werden.
- Prüfung von Manifest-Version, Kanal, SemVer-Version, Zielplattform, URL-Host und SHA-256-Format.
- Firmware-Download in den inaktiven OTA-Slot; Größenprüfung gegen die tatsächliche Partitionsgröße.
- SHA-256-Prüfung über exakt alle heruntergeladenen Binärbytes, bevor der neue Slot aktiviert wird.
- Prüfung des Firmware-Images durch `esp_ota_end()` und Aktivierung erst danach.
- Fehlerhafte, unvollständige oder hash-inkonsistente Downloads werden nicht als Boot-Slot aktiviert.
- OTA-Health-Check nur bei `ESP_OTA_IMG_PENDING_VERIFY`: WLAN und mindestens eine erfolgreiche Vallox-Feuchteantwort innerhalb von 120 Sekunden.
- Bei Erfolg wird die Firmware mit `esp_ota_mark_app_valid_cancel_rollback()` bestätigt; bei Zeitüberschreitung wird `esp_ota_mark_app_invalid_rollback_and_reboot()` aufgerufen.
- Normale USB-Uploads und reguläre Neustarts lösen keinen OTA-Health-Check aus.
- Ein USB-Wiederherstellungsweg über die Arduino IDE bleibt erhalten.

**Praktisch am ESP32-C3 Super Mini nachgewiesen:**

- OTA-Update von Firmware 1.1.3 auf 1.1.4 mit erfolgreichem Download und übereinstimmender SHA-256-Prüfsumme.
- Start des neuen Images im Status `PENDING_VERIFY` und erfolgreiche Validierung nach WLAN-Verbindung sowie einer echten Vallox-Feuchteantwort.
- Dauerhafte Bestätigung des Images mit anschließendem regulärem Neustart; das Image wurde danach als `VALID` erkannt.
- Erzwungener Test-Rollback auf die vorherige Firmware, einschließlich Anzeige der Rollback-Meldung in der Weboberfläche.
- Ablehnung eines Downloads mit absichtlich falscher SHA-256-Prüfsumme.

Die Tests wurden mit einem ESP32-C3 Super Mini, Arduino-ESP32 Core 3.3.7 und einer Vallox ValloPlus 350 MV (Software 3.1.6) durchgeführt. Andere Router-, Vallox- und Board-Kombinationen sind damit nicht automatisch als getestet anzusehen.

## 7. Bereits geprüfte Gerätebasis

Für das verwendete ESP32-C3-Gerät sind folgende Voraussetzungen bestätigt:

- Partition Scheme: `No FS 4MB (2MB APP x2)`
- `app0` und `app1`: jeweils 2.031.616 Bytes
- Bootloader-App-Rollback im Firmware-Build aktiviert
- Arduino-ESP32 Core 3.3.7
- Die Firmware mit OTA-Health-Check ließ sich lokal kompilieren.

Die Kompilierung des vollständigen OTA-Downloadpfads und der anschließende Gerätetest stehen noch aus.
