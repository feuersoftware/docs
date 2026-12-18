---
title: Der neue EinsatzMonitor Web – jetzt als Beta für alle
author:
  name: FeuerSoftware Team
  description: Das FeuerSoftware Entwicklungsteam
date: 2026-12-18
description: Der EinsatzMonitor läuft jetzt direkt im Browser – ohne Installation, eingerichtet zentral im Connect Portal. Ab sofort ist der EinsatzMonitor Web als Beta für alle Kunden freigeschaltet.
image: /images/blog/einsatzmonitor-web-beta.jpg
minRead: 5
navigation: false
---

Der EinsatzMonitor hängt in vielen Fahrzeughallen und Wachen an der Wand. Bisher war er eine Windows-Anwendung, die auf jedem Monitor-PC installiert, eingerichtet und aktualisiert werden musste. Damit ist jetzt Schluss: Der neue **EinsatzMonitor Web** läuft direkt im Browser unter [monitor.feuersoftware.com](https://monitor.feuersoftware.com). Ab sofort ist er als **Beta für alle Kunden freigeschaltet**.

![Einsatzansicht des EinsatzMonitor Web mit Karte, Fahrzeugen und Rückmeldungen](/images/einsatzmonitor-web/einsatz-standard.jpg)

## Was ist anders?

Der EinsatzMonitor Web ist eine Neuentwicklung. Die wichtigsten Unterschiede zum bisherigen Monitor:

- **Keine Installation:** Browser öffnen, anmelden, fertig. Es reicht jeder PC, Mini-PC oder Thin Client mit aktuellem Chrome, Edge oder Firefox, egal ob Windows, Linux oder macOS.
- **Einstellungen zentral im Connect Portal:** Ihr richtet den Monitor bequem vom Schreibtisch aus ein. Änderungen kommen ohne Neustart auf dem Bildschirm an.
- **Updates automatisch:** Der Monitor lädt sich regelmäßig neu und ist damit immer auf dem neuesten Stand.
- **Anmeldung per QR-Code:** Bildschirm mit der EinsatzApp verbinden, ohne ein Passwort an der Wand eintippen zu müssen.
- **Querformat oder Hochformat:** Die Ausrichtung stellt ihr im Portal ein, der Monitor ordnet die Inhalte passend an.

---

## Das kann der EinsatzMonitor Web

### Standby: alles Wichtige zwischen den Einsätzen

![Standby-Bildschirm mit dem Status aller Fahrzeuge](/images/einsatzmonitor-web/standby-fahrzeugstatus.jpg)

Im Ruhezustand zeigt der Monitor nacheinander eure **Standby-Bildschirme**: Uhrzeit, Wetter, Unwetterwarnungen und Unwetterkarte, Termine, News und Verkehrsbehinderungen, Verfügbarkeit der Einsatzkräfte, Fahrzeugstatus, Fahrzeugkarte, Einsatzstatistiken und die letzten Einsätze. Dazu kommen ein RSS-Feed, eine beliebige Webseite und, für die Pause, die Fußball-Bundesliga. Welche Bildschirme in welcher Reihenfolge laufen, legt ihr im Portal fest.

Mehr dazu: [Standby-Bildschirme](/einsatzmonitor-web/05_standby_bildschirme)

### Einsatzansicht: sofort im Bild

Geht ein Einsatz ein, wechselt der Monitor sofort in die **Einsatzansicht**: Stichwort und Sachverhalt, Adresse mit Entfernung und Fahrzeit, Karte mit Route und **taktischer Ansicht** des Einsatzorts, die alarmierten Fahrzeuge mit Status und die **Rückmeldungen** der Einsatzkräfte samt Funktionen. Alles aktualisiert sich live. Laufen mehrere Einsätze gleichzeitig, zeigt der Monitor auf Wunsch eine Übersicht.

Auf der Karte blendet ihr Hydranten und weitere Löschwasserentnahmestellen aus OpenStreetMap oder von [wasserkarte.info](/connect/schnittstellen/wasserkarte) ein. Die laufende Einsatzdauer zeigt der Monitor mit **Hilfsfrist** an, auf Wunsch mit Warnton bei Überschreitung.

Mehr dazu: [Einsatzansicht](/einsatzmonitor-web/06_einsatzansicht)

### Eigene Layouts

![Raster-Editor für eigene Einsatz-Layouts im Connect Portal](/images/einsatzmonitor-web/portal-layouts.jpg)

Neben den fertigen Layouts **Standard**, **Kompakt** und **Erweitert** gestaltet ihr im Portal eure eigene Einsatzansicht. Im **Raster-Editor** setzt ihr Elemente wie Stichwort, Adresse, Karten, Fahrzeuge oder Rückmeldungen frei auf den Bildschirm und bestimmt ihre Größe. So passt die Ansicht genau zu eurem Bildschirm, z. B. mit einer Übersichtskarte neben einer Satellitenansicht.

Mehr dazu: [Einsatz-Layouts](/einsatzmonitor-web/07_einsatz_layouts)

### Alarmton und Sprachausgabe

Bei einem neuen Einsatz spielt der Monitor einen **Alarmton** ab und liest den Einsatz anschließend **vor**. Den Text stellt ihr selbst zusammen, z. B. aus Stichwort, Sachverhalt und Adresse. Ein eigener Ton bei Rückmeldungen und Statuswechseln ist ebenfalls möglich.

---

## So legt ihr los

1. **Monitor im Connect Portal anlegen:** unter **Geräte** → **Monitor** → **Neuen Monitor erstellen**. Wer seinen bisherigen Monitor schon im Portal hat, kann ihn auch **klonen**.
2. **Einstellungen vornehmen:** Standby-Bildschirme, Einsatzansicht, Karte und Töne einrichten.
3. **Bildschirm vorbereiten:** [monitor.feuersoftware.com](https://monitor.feuersoftware.com) im Browser öffnen, Tonwiedergabe erlauben und Vollbild einschalten.
4. **Anmelden:** per QR-Code mit der EinsatzApp oder mit Benutzername und Passwort des Monitors.

Die ausführliche Anleitung findet ihr unter [Einrichtung](/einsatzmonitor-web/02_einrichtung) und [Anmeldung](/einsatzmonitor-web/03_anmeldung).

::note
Die **Anmeldung per QR-Code** ist aktuell in der [Beta-Version der EinsatzApp](/einsatzapp/01_produktuebersicht#betaversionen) enthalten und kommt mit einem der nächsten regulären Updates für alle. Bis dahin klappt die Anmeldung jederzeit mit Benutzername und Passwort.
::

---

## Gut zu wissen

::warning
**Der EinsatzMonitor Web ist eine Beta.** Funktionen und Oberfläche können sich noch ändern. Testet ihn zunächst **parallel zum bisherigen EinsatzMonitor**, z. B. auf einem zweiten Bildschirm, und stellt erst um, wenn alles wie gewünscht läuft. Am besten prüft ihr das mit einem Probealarm.
::

### Was noch fehlt

Weil der EinsatzMonitor Web im Browser läuft, kann er aktuell **keine lokalen Aktionen** auf dem Monitor-Rechner ausführen. Dazu gehören:

- **Drucken** von Einsatzaufträgen
- **Lokale Alarmauswertung** per E-Mail, Fax, DME oder TETRA-SDS. Einsätze kommen ausschließlich über Connect.
- **TetraControl**-Anbindung und Programme bei Statusänderungen starten
- **Fernsteuerung** des Rechners über die EinsatzApp

Diese Funktionen liefern wir später nach. Braucht ihr eine davon, nutzt bis dahin weiter den bisherigen EinsatzMonitor. Eine vollständige Übersicht und eine Schritt-für-Schritt-Anleitung für den Wechsel findet ihr unter [Umstieg vom bisherigen Monitor](/einsatzmonitor-web/09_umstieg).

---

## Euer Feedback zählt

Etwas funktioniert nicht wie erwartet, ein Bildschirm fehlt euch oder ihr habt eine Idee für ein neues Layout-Element? Dann schreibt uns eine E-Mail an [info@feuersoftware.com](mailto:info@feuersoftware.com). Viele Verbesserungen der letzten Wochen stammen bereits aus Rückmeldungen erster Testerinnen und Tester.

Alle Anleitungen zum neuen Monitor findet ihr in der Dokumentation unter [EinsatzMonitor Web](/einsatzmonitor-web).

Wir freuen uns darauf, den EinsatzMonitor Web gemeinsam mit euch fertigzustellen!
