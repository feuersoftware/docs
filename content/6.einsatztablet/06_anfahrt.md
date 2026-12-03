---
title: Anfahrt
description: Die Anfahrt-Ansicht im EinsatzTablet – Navigation starten, Funkstatus setzen, Protokoll mit Lagemeldungen der Ersteintreffenden, Stärke, Gesamtstärke und Einsatzmittel
---

# Anfahrt

**Einsatz → Anfahrt**

Die Anfahrt bündelt alles, was auf dem Weg zum Einsatzort wichtig ist. Bei **Status 3** wechselt das Tablet automatisch hierher (siehe [Alarmierung](/einsatztablet/04_alarmierung#status-3-automatisch-zur-anfahrt)).

![Screenshot: Anfahrt mit Karte, Funkstatus, Stärke, Protokoll und Einsatzmitteln](/images/einsatztablet/10_anfahrt.png)

---

## Karte und Navigation

Die Karte zeigt Einsatzort, eigene Position, die Positionen der beteiligten Fahrzeuge und die [Kartenformen](/einsatztablet/07_karte#kartenformen) des Einsatzes – so ist schon auf der Anfahrt zu sehen, wo z. B. der Bereitstellungsraum oder die Wasserentnahme liegt. Darunter stehen Adresse und die Zusatzfelder der Leitstelle.

![Screenshot: Anfahrt mit der Kartenform „Wasserentnahme" auf der Karte](/images/einsatztablet/36_anfahrt_kartenformen.png)

Der Navigations-Button (Pfeil-Symbol) neben der Adresse – bzw. **„Navigation starten"** auf der Karte – öffnet die Route zum Einsatzort in der Navigations-App, die unter [Setup → Darstellung → „Navigationstyp"](/einsatztablet/15_setup#darstellung) gewählt ist:

| Plattform | Auswahl | Standard |
|---|---|---|
| **iPad** | Apple Karten, Google Maps, Waze | Apple Karten |
| **Android** | Google Maps, Waze, Andere App | Google Maps |

Die Route wird immer **mit dem Auto** berechnet. Ist die gewählte App nicht installiert, öffnet sich die Route im Browser. Bei **„Andere App"** fragt Android beim ersten Mal, welche App die Route öffnen soll. Fehlen Koordinaten, wird die Adresse als Ziel übergeben; fehlt auch sie, meldet die App „Keine Koordinaten für die Navigation vorhanden."

---

## Protokoll

Die neuesten Einträge aus dem [Protokoll](/einsatztablet/08_protokoll) – Lagemeldungen der Ersteintreffenden, Einträge aus dem EinsatzManager und von anderen Fahrzeugen. So weiß die Besatzung schon auf der Anfahrt, was sie erwartet.

- **„Filter"** schränkt die angezeigten Kategorien ein, z. B. nur Lagemeldungen. Der Filter der Anfahrt ist unabhängig von dem in Übersicht und Protokoll; welche Einträge beim Öffnen eines Einsatzes zu sehen sind, wird unter [Setup → Anzeige & Filter → Protokollfilter](/einsatztablet/15_setup#protokollfilter) festgelegt
- **„Maximieren"** vergrößert die Karte, um mehr Einträge zu sehen
- **„Stand HH:MM"** erscheint, wenn die Einträge nicht neu geladen werden konnten – ein Tipp darauf lädt neu

---

## Funkstatus

Über das Tastenfeld **„Funkstatus"** oberhalb der Stärke setzt die Besatzung den Status des eigenen Fahrzeugs (1–6). Ohne Netz wird der Status nachgesendet (siehe [Offline & Fehlerbehebung](/einsatztablet/16_offline_und_fehlerbehebung)).

Das Tastenfeld erscheint nur, wenn der Status am Tablet gesetzt werden darf – das wird unter [Setup → Anzeige & Filter → „Funkstatus manuell setzen erlauben"](/einsatztablet/15_setup#anzeige-filter) festgelegt.

---

## Stärke

Eine schmale Zeile **„Stärke"** zeigt die gemeldete Stärke des eigenen Fahrzeugs (z. B. 1/8 mit 4 PA), damit die Liste der Einsatzmittel möglichst viel Platz behält:

- **„Melden"** – noch keine Stärke gemeldet
- **„Ändern"** – Stärke ist gemeldet und kann korrigiert werden
- **„Fahrzeug zuweisen"** – das eigene Fahrzeug ist dem Einsatz noch nicht zugewiesen

„Melden" und „Ändern" öffnen die [Besatzung](/einsatztablet/09_besatzung) als Fenster über der Anfahrt. Sobald die Stärke oder die namentliche Besatzung gesendet ist, schließt es sich wieder – die Besatzung ist mit einem Tipp zurück in der Anfahrt.

---

## Einsatzmittel und Gesamtstärke

Die Liste **„Einsatzmittel"** zeigt alle beteiligten Fahrzeuge mit Funkstatus, Zeitpunkt der letzten Statusänderung, gemeldeter Stärke und – falls bekannt – Position auf der Karte.

- **Sortierung:** Standard, Status oder Statuszeit
- **Darstellung:** „Kompaktansicht" oder „Kachelansicht"
- **Stärke melden:** Über den Stift an einem Fahrzeug lässt sich die Stärke auch **für andere Fahrzeuge** eintragen
- **Tags:** Die Tags eines Fahrzeugs stehen in einer eigenen Zeile – Tags einer [Kartenform](/einsatztablet/07_karte#kartenformen) mit einem Balken in deren Farbe, freie Tags umrandet. Passen nicht alle in die Zeile, zeigt ein Tipp darauf alle Tags in voller Länge
- **„Einsatzmittel hinzufügen"** – weitere Fahrzeuge zum Einsatz hinzufügen, siehe unten

### Einsatzmittel hinzufügen

Der Dialog **„Einsatzmittel hinzufügen"** zeigt alle Fahrzeuge, die noch nicht im Einsatz sind, als Chips mit Funkstatus – gruppiert nach Standort (der eigene zuerst), danach die externen Einheiten. So ist auch auf einen Blick zu sehen, wer noch frei ist.

1. Die gewünschten Fahrzeuge antippen – sie werden markiert, ein zweiter Tipp nimmt die Markierung zurück. Über **„Einsatzmittel suchen oder Freitext eingeben"** lässt sich die Liste filtern
2. Für ein Fahrzeug, das nicht in Connect angelegt ist, den Namen eingeben und mit **+** (oder der Eingabetaste) als **Freitext** übernehmen. So lassen sich auch mehrere Freitexte nacheinander sammeln
3. **„… hinzufügen"** – alle markierten Fahrzeuge und Freitexte werden gemeinsam dem Einsatz zugewiesen

Klappt die Zuweisung nur für einen Teil, bleibt der Dialog offen und die fehlgeschlagenen Einsatzmittel bleiben markiert („… von … Einsatzmitteln konnten nicht zugewiesen werden. Sie sind noch markiert.").

Darüber fasst **„Gesamtstärke"** den Einsatz zusammen: Einheiten, Personal und PA – jeweils **im Einsatz**, **beendet** und **gesamt**, dazu die Verteilung der Funkstatus und die Herkunft („Eigene" / „Andere Organisationen"). Die Filter **„Ohne Stärkemeldung"** und **„Mit PA"** zeigen schnell, welche Einheiten noch nicht gemeldet haben bzw. Atemschutzgeräteträger mitbringen.

![Screenshot: Aufgeklappte Gesamtstärke des Einsatzes](/images/einsatztablet/11_gesamtstaerke.png)
