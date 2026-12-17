# OTA-Updates

Dieses Dokument legt die geplante Update-Infrastruktur für die ESP32-C3-Firmware fest. Es beschreibt zunächst den Release-Ablauf und das Manifest. **Die Firmware enthält derzeit noch keine OTA-Update-Funktion.** Bis zur gesonderten Implementierung und Prüfung der ESP32-Partitionierung bleibt das USB-Update über die Arduino IDE der normale Installationsweg.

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

## 5. Verhalten der späteren Firmware

Geplantes Verhalten:

- Update-Prüfung nach erfolgreicher WLAN-Verbindung beim Start.
- Weitere Prüfung höchstens einmal innerhalb von 24 Stunden.
- Ein fehlender Internetzugang oder ein nicht erreichbares Manifest darf den normalen Controllerbetrieb nicht blockieren.
- Die Weboberfläche zeigt eine verfügbare neuere stabile Version an.
- **Update:** Installation erst nach ausdrücklicher Bestätigung.
- **Später:** Hinweis für die aktuelle Sitzung beziehungsweise bis zur nächsten regulären Prüfung zurückstellen.
- **Überspringen:** Die übersprungene Versionsnummer dauerhaft speichern. Diese Version wird nicht erneut angeboten; eine höhere Version dagegen schon.
- Die Update-Prüfung darf den normalen BOOST-/RECOVERY-Betrieb nicht unterbrechen. Ein Firmwarewechsel erfolgt nur nach Bestätigung und unter geeigneten Betriebsbedingungen.

Der zuletzt übersprungene Versionsstand wird mit `Preferences` im nichtflüchtigen Speicher abgelegt. Diese Bibliothek wird von der bestehenden Firmware bereits verwendet.

## 6. Sicherheits- und Zuverlässigkeitsanforderungen

Vor einer Implementierung müssen mindestens folgende Punkte erfüllt und getestet sein:

- HTTPS-Verbindungen mit Zertifikatsprüfung; keine deaktivierte TLS-Prüfung wie `setInsecure()`.
- Prüfung von Zielplattform und Versionsformat, bevor ein Update angeboten wird.
- SHA-256-Prüfung der heruntergeladenen Firmware gegen den Manifest-Eintrag.
- Download- und Schreibfehler müssen erkannt werden; eine unvollständige Firmware darf nicht gestartet werden.
- Die Update-Partition muss ausreichend groß für das Firmware-Abbild sein.
- Die Partitionierung muss zwei OTA-App-Slots unterstützen, wenn ein sicherer Wechsel zwischen laufender und neuer Firmware vorgesehen ist.
- Ein automatischer Rückfall auf die vorherige Firmware setzt zusätzlich passende Bootloader-/Rollback-Unterstützung voraus. Zwei OTA-Slots allein garantieren noch keinen automatischen Rollback.
- Ein USB-Wiederherstellungsweg über die Arduino IDE bleibt dokumentiert.

## 7. Noch zu prüfen, bevor Firmware-Code geändert wird

Am tatsächlichen Gerät und in der Arduino IDE müssen ermittelt werden:

- erkannte Flash-Größe des konkreten ESP32-C3-Boards;
- aktuell ausgewählte Partition Scheme-Einstellung;
- daraus resultierende Größe der OTA-App-Partitionen;
- Größe des kompilierten Firmware-Binärabbilds;
- Unterstützung und Konfiguration des Bootloader-Rollbacks im verwendeten Arduino-ESP32-Core.

Erst nach diesen Prüfungen werden Partitionierung, OTA-Download und Installationslogik implementiert. Die laufende Firmware wird bis dahin nicht verändert.
