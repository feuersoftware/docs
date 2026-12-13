---
title: LORVIS
description: Einsatzdaten aus FeuerSoftware Connect an LORVIS weiterleiten – Einrichtung, Funktionsumfang und Fehlerbehebung
---

# LORVIS

FeuerSoftware Connect bietet eine Schnittstelle zu [LORVIS](https://lorvis.de). Über diese Schnittstelle gehen Einsatzdaten von Connect an LORVIS; was LORVIS im Einsatz erfasst, kann zurück nach Connect gehen.

**Was ist LORVIS?** LORVIS ist eine Einsatzunterstützung für Feuerwehr, Rettungsdienst und Katastrophenschutz – von der Alarmierung bis zur Nachkontrolle. Es besteht aus einer App für das Tablet im Fahrzeug, die auch ohne Netz funktioniert, und einem Verwaltungsportal im Browser.

**Wofür wird es genutzt?** Die Besatzung hat im Fahrzeug Einsatz, Karte und Navigation, Einsatzverlauf, Atemschutz, Gefahrstoffe, Checklisten und Formulare. Dazu kommen Einsatzabschnitte, Drohne und Patienten (MANV). Im Portal pflegt die Wehr Fahrzeuge, Personal, Objekte und Kontakte.

So sieht ein Einsatz am Fahrzeug-Tablet aus – mit Zusatzinformationen, Karte auf Basis von OpenStreetMap und der Route zum Einsatzort:

![LORVIS: Einsatzansicht mit Zusatzinformationen, Karte und Route](/images/connect/schnittstellen/lorvis_01_einsatzansicht.png)

---

## Einrichtung

**Voraussetzung:** Die Einheiten (Standorte, Wachen) müssen in LORVIS vorher angelegt sein. Jeder Standort aus Connect wird einer Einheit zugeordnet.

FeuerSoftware lässt sich auf zwei Wegen als Alarmquelle eintragen:

- **Für die ganze Organisation:** Eine Alarmquelle in der Hauptorganisation; LORVIS verteilt die Alarme an die Einheiten, entweder über die Standorte oder über Alarmgruppen.
- **Je Einheit:** Eine Einheit trägt ihre eigene Alarmquelle FeuerSoftware selbst ein.

Dann in LORVIS (**Manager → Alarmquelle → FeuerSoftware**) das **organisationsweite API-Token** eintragen. Es wird in Connect unter **Schnittstellen → Public API** erzeugt. LORVIS legt danach die Webhooks für alle Standorte selbst an, die es einer Einheit zuordnen kann; die übrigen Standorte ordnet man in LORVIS in der Liste „Standorte aus FeuerSoftware" zu.

**Von Hand:** Im Connect-Portal als Standortadministrator **Schnittstellen → Standort-Webhook** öffnen und je Standort einen Webhook mit der Adresse aus LORVIS anlegen (vollständig, samt aller Platzhalter):

1. Ausführung **„Bei Einsatz alarmiert"** und **„Bei Einsatz beendet"** wählen, optional **„Bei Einsatz aktualisiert"** (Nachmeldungen)
2. Für den Fahrzeugstatus einen weiteren Webhook **„Bei Fahrzeugstatus-Änderung"** mit der Adresse „für den Fahrzeugstatus" anlegen

> **Hinweis:** Der Abspielknopf neben dem Webhook prüft nur die Erreichbarkeit. Connect schickt dabei unersetzte Platzhalter, LORVIS meldet dann „leer". Ob ein Alarm ankommt, zeigt erst ein Probealarm.

---

## Funktionsumfang

Connect überträgt an LORVIS folgende Daten:

- Einsatzdaten (Stichwort, Anschrift, alarmierte Fahrzeuge), Einsatzupdates und Einsatzende
- mit Token zusätzlich Einsatznummer, Koordinate, Meldender und Eingabefelder
- Fahrzeugstatus und Fahrzeugpositionen
- Rückmeldungen der Mannschaft (kommt, später, nicht)
- optional: Personal, Einsatznachrichten in beide Richtungen und News (Informationen, Straßensperrungen)

Einzelheiten zu den optionalen Funktionen: [docs.lorvis.de](https://docs.lorvis.de/schnittstellen/feuersoftware)

---

## Fehlermeldungen

| Fehler | Ursache |
|---|---|
| `422` bei „leer" | Abspielknopf: Platzhalter unersetzt, kein Einsatz vorhanden – kein Fehler |
| Kein Alarm am Tablet | Adresse nicht vollständig übernommen oder Ausführung „Bei Einsatz alarmiert" fehlt |
| Alarm bleibt nach Einsatzende stehen | Ausführung „Bei Einsatz beendet" fehlt (sonst 90 Minuten Vorhaltezeit) |
| Keine Koordinate | Connects Platzhalterliste enthält keine Koordinate; mit Token holt LORVIS sie aus der Connect-API |

---

## Kontakt LORVIS

Bei Fragen: [lorvis.de](https://lorvis.de)
