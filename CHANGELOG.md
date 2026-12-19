# Changelog

Änderungen am Projekt werden hier zusammengefasst.

## Unreleased

- OTA-Updatepfad ergänzt: Manifestprüfung über HTTPS mit eingebetteten, expliziten Root-Zertifikaten, Versions-/Board-/URL-Prüfung und persistentem Überspringen einzelner Versionen.
- Firmware-Download in den inaktiven OTA-Slot mit Größenkontrolle, SHA-256-Prüfung über die vollständige Binärdatei und Imagevalidierung vor Aktivierung.
- Weboberfläche um Update-Hinweis sowie Aktionen zum Installieren, Überspringen und erneuten Prüfen erweitert.
- OTA-Health-Check mit 120-Sekunden-Frist: WLAN und echte Vallox-Feuchteantwort müssen erfolgreich sein; andernfalls automatischer Rollback. Normale USB-Starts sind davon ausgenommen.
- Eigenes, optionales zweiteiliges 3D-Gehäuse als STL-Vorschlag ergänzt; Passform bisher nur mit den Platinen des Projektentwicklers erprobt.
- Hinweise auf alternative ESP32-C3-Super-Mini-Gehäuse und den Abgleich mit der eigenen Platinenrevision ergänzt.
- Setup-Modus über persistenten Boot-Zähler: Aktivierung ab drei Neustarts vor Ablauf von jeweils 10 Sekunden Uptime; Rücksetzung des Zählers erst nach 10 Sekunden.
- Setup-Access-Point mit gemeinsamem Passwort `vallox123` und maximal 3 Minuten Laufzeit.
- Nach Ablauf des Setup-AP erneuter Verbindungsversuch mit gespeicherten WLAN-Daten.
- Unbegrenzte, nicht blockierende WLAN-Wiederverbindungsversuche im Abstand von 30 Sekunden; kein automatischer Wechsel in den Setup-Modus bei WLAN-Ausfall.
- WLAN-Verbindungsaufbau mit zwei zeitbegrenzten Versuchen: Nach einem fehlgeschlagenen ersten Versuch wird die WLAN-Schnittstelle vollständig zurückgesetzt; der zweite Versuch startet nach 500 ms. Nach zwei Fehlversuchen beginnt nach 30 Sekunden ein neuer Zyklus.
- Zeitliche Prüfung und Verwaltung der Feuchte-Vergleichshistorie verbessert.
- mDNS-Dienstregistrierung gegen wiederholte Initialisierung bei erneutem Netzwerkaufbau abgesichert.
- Serielle Speicherdiagnose ergänzt: Mit `m` oder `M` lassen sich freier Heap, maximal zusammenhängender Heap-Block, WLAN-RSSI und Uptime ausgeben.

- BOOST-Freigabe erst bei mindestens 5 erfolgreichen Messwerten und vollständiger zeitlicher Abdeckung der Vergleichshistorie.
- Hauptseiten-Schaltfläche **END BOOST NOW** beendet einen laufenden BOOST und sperrt die automatische Wiedereinschaltung bis zur ursprünglichen Ausschaltschwelle.
- Mindestanzahl über die globale Firmware-Konstante `MINIMUM_HUMIDITY_SAMPLES` änderbar.
- Neues öffentliches Repository `JanSieb/vallox-humidity-boost` angelegt.
- Aktuellen ESP32-C3-Firmwarestand aus dem Branch `esp32-vallox-boost` des Entwicklungsrepositorys übernommen.
- Erste Projekt-, Installations-, Konfigurations-, Hardware- und Sicherheitshinweise ergänzt.

## Firmware-Entwicklungsstand

Die Firmware enthält unter anderem:

- WLAN-Setup-Access-Point und persistente WLAN-Konfiguration
- mDNS-Adresse `vallox-boost.local`
- Vallox-Suche und manuelle IP-Konfiguration
- Feuchtigkeitsbasierte BOOST-Steuerung mit NORMAL-, BOOST- und RECOVERY-Zuständen
- Verifikation von Vallox-Profiländerungen und Wiederholungsversuche
- Wiederherstellung des vorherigen Vallox-Profils
- Schutz gegen externe Profiländerungen während BOOST
- NTP-Systemzeit und täglichen Neustart
- 24-Stunden-Diagramm mit relativer Luftfeuchtigkeit und Lüfterleistung
- manuelle BOOST-/HOME-Diagnosefunktionen

- Nichtkommerzielle Weiterverwendung und Anpassung des Projekts geregelt: PolyForm Noncommercial 1.0.0 für die Firmware, CC BY-NC 4.0 für Dokumentation und Gehäuse.
