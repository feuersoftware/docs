---
title: Einsatz-Layouts
description: Eigene Layouts für die Einsatzansicht des EinsatzMonitor Web im Raster-Editor gestalten
---

::caution
**Der EinsatzMonitor Web ist noch nicht freigeschaltet und kann aktuell noch nicht genutzt werden. Der Beta-Test startet in Kürze.**
::

Reichen euch die fertigen Layouts **Standard**, **Kompakt** und **Erweitert** nicht, gestaltet ihr im Reiter **Einsatz-Layouts** eine eigene Einsatzansicht. Ihr setzt die einzelnen Elemente frei auf ein Raster und bestimmt ihre Größe.

![Screenshot: Einsatz-Layout-Editor](/images/einsatzmonitor-web/portal-layouts.jpg)

---

## Layout anlegen

1. Öffnet im Portal **Geräte** → **Monitor** → **Einstellungen** und wechselt in den Reiter **Einsatz-Layouts**.
2. Legt mit **+** ein neues Layout an und gebt ihm einen Namen.
3. Wählt das **Bildschirmverhältnis** eures Monitors (16:9, 16:10, 21:9, 4:3 oder 32:9). Die Vorschau entspricht dann dem späteren Bild.
4. Fügt über **Element hinzufügen** die gewünschten Elemente hinzu.
5. Verschiebt die Elemente per Drag-and-drop und zieht sie an der unteren rechten Ecke auf die gewünschte Größe.
6. Speichert das Layout.
7. Wählt im Reiter **Einsatz-Bildschirm** unter **Layout** den Eintrag **Benutzerdefiniert** und darunter euer Layout.

Über **Optionen** könnt ihr ein Layout umbenennen, klonen, in einen anderen Monitor kopieren (**Klonen in...**), leeren oder löschen.

---

## Verfügbare Elemente

| Element | Inhalt |
|---|---|
| **Stichwort** | Einsatzstichwort in der Farbe der Einsatzkategorie |
| **Sachverhalt** | Meldebild der Leitstelle |
| **Adresse** | Einsatzadresse (optional maskiert) |
| **Einsatzdetails** | Zusatzfelder der Leitstelle (mit Whitelist/Blacklist) |
| **Zusatzinformationen** | Weitere Informationen zum Einsatz |
| **Einsatznummer** | Einsatznummer der Leitstelle |
| **Einsatzbeginn** | Uhrzeit der Alarmierung |
| **Einsatzdauer** | Laufende Einsatzzeit, ggf. mit Hilfsfrist |
| **Entfernung** / **Fahrzeit** | Entfernung bzw. Fahrzeit zum Einsatzort |
| **OpenStreetMap Karte** | Karte auf Basis von OpenStreetMap |
| **Google Karte** / **Google Satellit Karte** / **Google Hybrid Karte** | Karte von Google in der jeweiligen Ansicht |
| **Zugewiesene Einheiten** | Liste der alarmierten Fahrzeuge, optional mit Status |
| **Einheiten-Zusammenfassung** | Anzahl der Fahrzeuge |
| **Benutzer-Status** | Namen der Einsatzkräfte mit Rückmeldung, optional mit Funktionen |
| **Benutzer-Zusammenfassung** | Anzahl der Rückmeldungen (Komme, Komme später, Komme nicht) |

Viele Elemente haben eigene Einstellungen, die ihr über **Element bearbeiten** öffnet, z. B.:

- **Karten:** Zoom, Verkehrsdaten, Route, Fahrzeugpositionen, Wasserkarte und OSM-Ebenen, unabhängig von den allgemeinen Karteneinstellungen
- **Adresse:** Adresse maskieren
- **Einsatzdetails:** Sichtbarkeitsmodus und Zusatzfelder
- **Benutzer-Status:** Kommt später/Kommt nicht anzeigen, Funktionen anzeigen, angepinnte Benutzer
- **Zugewiesene Einheiten:** Fahrzeugsichtbarkeit, Fahrzeugstatus anzeigen

::callout{type="info"}
Mit zwei Kartenelementen könnt ihr z. B. eine Übersichtskarte mit Route neben eine Satellitenansicht in hoher Zoomstufe stellen.
::

