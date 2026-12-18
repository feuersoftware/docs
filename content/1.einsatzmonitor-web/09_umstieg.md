---
title: Umstieg vom bisherigen Monitor
description: Vom bisherigen EinsatzMonitor (Windows-Anwendung) auf den EinsatzMonitor Web umsteigen
---

Der EinsatzMonitor Web ersetzt mittelfristig den bisherigen EinsatzMonitor (Windows-Anwendung). Während der Beta-Phase könnt ihr beide parallel nutzen.

::callout{type="warning"}
Der EinsatzMonitor Web befindet sich in der **Beta-Phase**. Testet ihn zunächst parallel zum bisherigen Monitor, bevor ihr umstellt.
::

---

## Was sich ändert

| Thema | Bisheriger EinsatzMonitor | EinsatzMonitor Web |
|---|---|---|
| **Installation und Updates** | Installation auf einem Windows-PC, Updates von Hand | Keine Installation, Updates automatisch |
| **Einstellungen** | Lokal in der Anwendung | Zentral im Connect Portal, auch aus der Ferne |
| **Anmeldung** | Benutzername und Passwort in den Einstellungen | QR-Code mit der EinsatzApp oder Benutzername und Passwort |
| **Einsatzdaten** | Über Connect oder lokale Auswertung (E-Mail, Fax/Datei, DME, TETRA) | Ausschließlich über Connect |
| **Datensicherung** | Lokales Backup | Nicht nötig, alle Einstellungen liegen in Connect |

::callout{type="info"}
Wertet ihr Alarme bisher **lokal am Monitor** aus (E-Mail, Fax, DME oder TETRA-SDS), müssen die Einsätze für den EinsatzMonitor Web über Connect ankommen, z. B. über eine [Leitstellenanbindung](/connect/19_leitstellenanbindungen) oder ein Tool wie [Pocsag2Connect](/tools/pocsag2connect). Sprecht uns an, wenn ihr dabei Unterstützung braucht.
::

---

## Was der EinsatzMonitor Web noch nicht kann

::callout{type="warning"}
**Wichtige Einschränkung:** Der EinsatzMonitor Web läuft im Browser und kann deshalb aktuell **keine lokalen Aktionen** auf dem Monitor-Rechner ausführen. Diese Funktionen werden später nachgeliefert. Braucht ihr eine davon, nutzt bis dahin weiter den bisherigen EinsatzMonitor.
::

| Funktion des bisherigen EinsatzMonitors | Im EinsatzMonitor Web |
|---|---|
| **Drucken** von Einsatzaufträgen | Noch nicht möglich |
| **Lokale Alarmauswertung** per E-Mail, Fax/Datei, DME (POCSAG) oder TETRA-SDS inkl. Pattern und Alarmablauf-Plugins | Noch nicht möglich. Einsätze kommen ausschließlich über Connect |
| **TetraControl**: Status auswerten, Programme bei Statusänderungen starten | Noch nicht möglich |
| **Fernsteuerung per EinsatzApp** (z. B. Rechner neu starten, Ansicht wechseln) | Noch nicht möglich |
| **Energieoptionen**: Bildschirm zeitgesteuert abschalten | Noch nicht möglich. Bitte über die Energieeinstellungen des Betriebssystems lösen |
| **Systemüberwachung** per E-Mail | Nicht nötig: Status und letzte Rückmeldung seht ihr im Portal |
| **Lokale Benutzer und Gruppen** für Zusatzalarmierungen | Noch nicht möglich |
| **Kalender** aus externen Kalendern (z. B. ICS) | Termine kommen aus Connect |
| **Slideshow** aus einem lokalen Bilderordner | Noch nicht möglich |
| **Verkehrsbehinderungen** am Monitor anlegen | Als News mit der Kategorie Verkehrsbehinderung in Connect anlegen |

---

## So steigt ihr um

1. **Monitor im Portal anlegen:** Legt einen neuen Monitor an. Öffnet dann die **Einstellungen** und richtet Standby-Bildschirme, Einsatzansicht und Töne ein (siehe [Monitore verwalten](/einsatzmonitor-web/08_monitore_verwalten)).
2. **Neuen Bildschirm vorbereiten:** Browser einrichten, siehe [Einrichtung](/einsatzmonitor-web/02_einrichtung#schritt-2-bildschirm-vorbereiten).
3. **Anmelden:** [monitor.feuersoftware.com](https://monitor.feuersoftware.com) öffnen und mit dem Monitor-Konto anmelden.
4. **Testen:** Mit einem Probealarm prüfen, ob Einsatzansicht, Alarmton und Sprachausgabe wie gewünscht funktionieren.
5. **Alten Monitor abschalten**, sobald alles passt.

::callout{type="info"}
Für den Parallelbetrieb legt ihr einen **eigenen Monitor** für den EinsatzMonitor Web an. So laufen alter und neuer Monitor unabhängig voneinander. Den bisherigen Monitor könnt ihr nicht klonen: Die Windows-Anwendung speichert ihre Einstellungen lokal, deshalb gibt es im Portal für diesen Monitor weder Einstellungen noch Klonen. Habt ihr mehrere Bildschirme, richtet zuerst einen Web-Monitor ein und klont dann diesen.
::
