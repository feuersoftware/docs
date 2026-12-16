---
title: Bedienung
description: Aufbau des EinsatzMonitor Web, Statusleiste, Standby-Karussell und Wechsel in die Einsatzansicht
---

::caution
**Der EinsatzMonitor Web ist noch nicht freigeschaltet und kann aktuell noch nicht genutzt werden. Der Beta-Test startet in Kürze.**
::

Der EinsatzMonitor Web läuft im Normalfall ohne Bedienung. Er wechselt selbstständig zwischen Standby-Bildschirmen und Einsatzansicht. Mit Maus, Tastatur oder Touch könnt ihr trotzdem eingreifen.

---

## Aufbau

![Screenshot: Monitor im Standby mit Fahrzeugstatus](/images/einsatzmonitor-web/standby-fahrzeugstatus.jpg)

Der Bildschirm besteht aus zwei Bereichen:

- **Inhaltsbereich:** der aktuelle Standby-Bildschirm oder die Einsatzansicht
- **Statusleiste** am unteren Rand

### Statusleiste

![Screenshot: Statusleiste](/images/einsatzmonitor-web/statusleiste.png)

| Position | Inhalt |
|---|---|
| **Links** | Symbole **Abmelden**, **Hintergrund aktualisieren** und **Vollbild wechseln**, daneben Datum und Uhrzeit |
| **Mitte** | Logo und Titel des Monitors (ohne eigenen Titel: der Name des Standorts) |
| **Rechts** | Name des aktuellen Bildschirms und ein Fortschrittsbalken bis zum nächsten Wechsel |

Über der Statusleiste seht ihr Punkte für jeden Standby-Bildschirm. Mit einem Klick auf einen Punkt oder auf die Pfeile springt ihr direkt zu einem Bildschirm.

Ist die Live-Verbindung zu Connect unterbrochen, erscheint der Hinweis **Keine Verbindung**. Der Monitor verbindet sich automatisch neu.

---

## Standby-Karussell

Im Ruhezustand zeigt der Monitor die im Portal eingerichteten [Standby-Bildschirme](/einsatzmonitor-web/05_standby_bildschirme) nacheinander an. Jeder Bildschirm bleibt so lange sichtbar, wie im Portal eingestellt.

- Bildschirme ohne Inhalt, z. B. Wetterwarnungen ohne aktuelle Warnung, werden automatisch übersprungen.
- Sind alle Bildschirme deaktiviert, zeigt der Monitor nur die Uhrzeit.

---

## Einsatzansicht

Geht ein Einsatz ein, wechselt der Monitor sofort in die [Einsatzansicht](/einsatzmonitor-web/06_einsatzansicht):

1. Der Monitor springt auf den Einsatz, das Karussell pausiert.
2. Der **Alarmton** wird abgespielt (falls aktiviert).
3. Danach wird der Einsatz **vorgelesen** (falls Text-to-Speech aktiviert ist).

Rückmeldungen der Einsatzkräfte, Fahrzeugstatus und Änderungen am Einsatz erscheinen ohne Verzögerung auf dem Bildschirm.

### Zurück in den Standby

Der Monitor kehrt automatisch ins Standby-Karussell zurück, wenn

- der Einsatz in Connect **abgeschlossen** wird oder
- die im Portal eingestellte Zeit **Anzeige säubern** abgelaufen ist.

Wenn ihr die Maus bewegt, erscheinen für einige Sekunden die Schaltflächen **Standby** (in der Einsatzansicht) bzw. **Zum Einsatz** (im Standby, solange ein Einsatz aktiv ist). Damit wechselt ihr von Hand zwischen beiden Ansichten.

---

## Automatische Aktualisierung

- Neue Einsätze, Statusänderungen und geänderte Einstellungen aus dem Portal kommen **live** auf dem Monitor an.
- Alle übrigen Daten (Termine, News usw.) werden regelmäßig im Hintergrund aktualisiert.
- Der Monitor lädt sich **alle 8 Stunden** komplett neu. So erhält er automatisch die neueste Version.
