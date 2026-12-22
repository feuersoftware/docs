---
title: Standby-Bildschirme
description: Alle Standby-Bildschirme des EinsatzMonitor Web und ihre Einstellungen im Connect Portal
---

Im Ruhezustand zeigt der Monitor nacheinander die Standby-Bildschirme. Welche Bildschirme in welcher Reihenfolge erscheinen, legt ihr im Portal fest.

---

## Bildschirme einrichten

1. Öffnet im Portal **Geräte** → **Monitor** und klickt beim Monitor auf **Einstellungen**.
2. Wechselt in den Reiter **Standby-Bildschirme**.

![Screenshot: Standby-Bildschirme im Portal](/images/einsatzmonitor-web/portal-standby.jpg)

| Einstellung | Bedeutung |
|---|---|
| **Karussell aktiviert** | Bildschirme wechseln automatisch |
| **Standard-Anzeigedauer (Sekunden)** | Anzeigedauer für alle Bildschirme ohne eigene Dauer (10–120 Sekunden) |
| **Bildschirm hinzufügen** | Neuen Bildschirm anlegen |

Für jeden Bildschirm könnt ihr einstellen:

| Einstellung | Bedeutung |
|---|---|
| **Schalter** | Bildschirm aktivieren oder deaktivieren |
| **Pfeile** | Reihenfolge ändern |
| **Papierkorb** | Bildschirm entfernen |
| **Bildschirmtyp** | Was der Bildschirm zeigt (siehe unten) |
| **Anzeigedauer (Sekunden)** | Eigene Anzeigedauer (1–120 Sekunden) |
| **Titel** | Eigener Name, der rechts in der Statusleiste erscheint. Leer lassen für den Standardnamen |

Klickt anschließend auf **Speichern**. Die Änderungen erscheinen ohne Neustart auf dem Monitor.

::callout{type="info"}
Habt ihr noch keine Bildschirme eingerichtet, zeigt der Monitor eine Standardauswahl: Uhrzeit, Wetter, Wetterwarnungen, News, Termine, Statistik, Fahrzeugstatus und Verfügbarkeit. Bei neu angelegten Monitoren ist **Karussell aktiviert** von Anfang an eingeschaltet.
::

---

## Übersicht der Bildschirmtypen

| Bildschirmtyp | Inhalt | Einstellungen |
|---|---|---|
| **Uhr** / **Datum** | Uhrzeit und Datum in groß | – |
| **Wetter** | Aktuelles Wetter und Vorhersage | **Stadt** |
| **Unwetterwarnungen** | Aktuelle amtliche Warnungen (Deutscher Wetterdienst bzw. MeteoAlarm). Nur sichtbar, wenn Warnungen vorliegen | – |
| **Unwetterkarte** | Karte mit den Warngebieten und Liste der Warnungen | **Kartenausschnitt**: eigene Unwetterregion oder Landkreis der Region |
| **Terminübersicht** | Liste der nächsten Termine, optional mit Zu- und Absagen | **Anmeldungen anzeigen**, **Max. Einträge** |
| **Anstehende Termine** | Ein Termin pro Bildschirm mit allen Details | **Max. Bildschirme** (1–5), **Anhänge anzeigen** |
| **News-Übersicht** | Liste aktueller News, Verkehrsbehinderungen mit Karte | **Max. Einträge** |
| **Anstehende News** | Eine News pro Bildschirm | **Max. Bildschirme**, **Anhänge anzeigen** |
| **Benutzerverfügbarkeit** | Verfügbar, eingeschränkt und nicht verfügbar, mit Namen | **Sortierart** |
| **Fahrzeugstatus** | Status aller Fahrzeuge, 20 Fahrzeuge pro Bildschirm | siehe [Fahrzeugstatus](#fahrzeugstatus) |
| **Fahrzeugkarte** | Fahrzeuge mit GPS-Position auf der Karte | – (Kartentyp aus den Karteneinstellungen) |
| **Einsatzstatistiken** | Kennzahlen zu den Einsätzen | – |
| **Einsatz History** | Die letzten 20 Einsätze | **Sachverhalt anzeigen**, **Adresse anzeigen** |
| **RSS-Feed** | Meldungen aus einem RSS-Feed | **URL** |
| **Weblink** | Eine beliebige Webseite | **URL** |
| **Fußball-Bundesliga** / **Fußball-Meisterschaft** | Spiele der Bundesliga bzw. Champions League | – |

---

## Alle Bildschirme im Detail

### Uhr und Datum

![Screenshot: Uhr](/images/einsatzmonitor-web/standby-uhr.jpg)

Große Uhrzeit mit Datum und Wochentag. Die Typen **Uhr** und **Datum** zeigen dieselbe Ansicht.

### Wetter

![Screenshot: Wetter](/images/einsatzmonitor-web/standby-wetter.jpg)

Aktuelle Temperatur und Wetterlage für die eingestellte **Stadt**, dazu gefühlte Temperatur, Luftfeuchtigkeit, Wind, Bewölkung und eine Vorhersage für die nächsten fünf Tage.

### Unwetterwarnungen

![Screenshot: Unwetterwarnungen](/images/einsatzmonitor-web/standby-wetterwarnungen.jpg)

Amtliche Warnungen des Deutschen Wetterdienstes für eure Region mit Warnstufe, Zeitraum und Beschreibung. Liegen keine Warnungen vor, wird der Bildschirm übersprungen.

### Unwetterkarte

![Screenshot: Unwetterkarte](/images/einsatzmonitor-web/standby-unwetterkarte.jpg)

Karte mit den aktuellen Warngebieten und daneben die Details der Warnung, inklusive Hinweisen und Handlungsempfehlungen. Unter **Kartenausschnitt** wählt ihr, ob die Karte eure **eigene Unwetterregion** oder den **Landkreis der Region** zeigt.

### Terminübersicht

![Screenshot: Terminübersicht](/images/einsatzmonitor-web/standby-termine.jpg)

Die nächsten Termine aus Connect mit Uhrzeit, Datum und Ort. Mit **Anmeldungen anzeigen** seht ihr rechts die Anzahl der Zu-, Vielleicht- und Absagen. **Max. Einträge** begrenzt die Liste.

### Anstehende Termine

![Screenshot: Einzelner Termin](/images/einsatzmonitor-web/standby-termin-einzeln.jpg)

Je ein Termin pro Bildschirm mit allen Details. Mit **Max. Bildschirme** (1–5) legt ihr fest, wie viele der nächsten Termine einzeln gezeigt werden. Mit **Anhänge anzeigen** erscheint neben dem Text ein Bild aus den Anhängen des Termins (siehe [Anhänge anzeigen](#anhänge-anzeigen)).

### News-Übersicht

![Screenshot: News-Übersicht](/images/einsatzmonitor-web/standby-news-uebersicht.jpg)

Die aktuellen News aus Connect als Liste mit Kategorie, Titel, Text und Zeitraum. Bei News der Kategorie **Verkehrsbehinderung** zeigt eine Karte die betroffene Strecke. **Max. Einträge** begrenzt die Liste.

### Anstehende News

![Screenshot: Einzelne News mit Verkehrsbehinderung](/images/einsatzmonitor-web/standby-news-verkehrsbehinderung.jpg)

Je eine News pro Bildschirm in großer Schrift. Bei einer Verkehrsbehinderung erscheint daneben die Karte mit der gesperrten Strecke.

![Screenshot: Einzelne News als Mitteilung](/images/einsatzmonitor-web/standby-news-mitteilung.jpg)

Mit **Max. Bildschirme** (1–5) legt ihr fest, wie viele News einzeln gezeigt werden. Mit **Anhänge anzeigen** erscheint neben dem Text ein Bild aus den Anhängen der News (siehe [Anhänge anzeigen](#anhänge-anzeigen)).

::callout{type="info"}
News legt ihr wie gewohnt im Connect Portal unter **News** an (siehe [News und Termine](/connect/08_news_und_termine)). Ohne aktuelle News werden beide News-Bildschirme übersprungen.
::

### Anhänge anzeigen

Bei **Anstehende Termine** und **Anstehende News** könnt ihr mit **Anhänge anzeigen** ein Bild neben dem Text einblenden, z. B. ein Plakat zum Tag der offenen Tür oder ein Foto zur Übung. Die Einstellung ist standardmäßig aus.

- Angezeigt wird das **erste Bild** unter den Anhängen. Hängt das Bild deshalb als erste Datei an, wenn die News oder der Termin mehrere Anhänge hat.
- Möglich sind **JPG, PNG, GIF, WebP, BMP und AVIF**. PDFs, Office-Dokumente und iPhone-Fotos im HEIC-Format werden nicht angezeigt. Hat die News oder der Termin kein passendes Bild, bleibt die Ansicht wie gewohnt ohne Bild.
- Bei großen Bildern (über 5 MB) zeigt der Monitor ein verkleinertes Vorschaubild. Für eine scharfe Darstellung ladet das Bild deshalb in einer Größe bis 5 MB hoch.
- Bei einer **Verkehrsbehinderung** hat die Karte Vorrang, dann wird kein Bild angezeigt.

Anhänge fügt ihr beim Erstellen oder Bearbeiten der News bzw. des Termins im Portal hinzu (siehe [News und Termine – Anhänge](/connect/08_news_und_termine#anhänge)).

### Benutzerverfügbarkeit

![Screenshot: Benutzerverfügbarkeit](/images/einsatzmonitor-web/standby-verfuegbarkeit.jpg)

Anzahl und Namen der Einsatzkräfte, die **verfügbar**, **eingeschränkt** oder **nicht verfügbar** sind. Die **Sortierart** legt fest, ob nach Nachname oder nach Verfügbarkeit sortiert wird, jeweils auf- oder absteigend.

### Fahrzeugstatus

![Screenshot: Fahrzeugstatus](/images/einsatzmonitor-web/standby-fahrzeugstatus.jpg)

Für den Fahrzeugstatus gibt es eigene Einstellungen:

| Einstellung | Bedeutung |
|---|---|
| **Fahrzeuge** | **Alle**, **Eigener Standort** oder **Eigene Auswahl**. Bei Organisationsmonitoren könnt ihr zusätzlich einzelne Standorte wählen |
| **Sortierung** | Bei „Alle“: nach **Funkrufname** oder **Standort, dann Funkrufname** |
| **Zweite Zeile** | Text unter dem Funkrufnamen: **Organisationskennwort und Ortsbezeichnung** oder **Beschreibung des Fahrzeugs** |
| **Filter nach Funkrufname** | Nur Fahrzeuge mit bestimmtem Organisationskennwort, Ortsbezeichnung oder Ortsnummer anzeigen. Leere Felder gelten für alle Fahrzeuge |
| **Ausgewählte Fahrzeuge** | Bei „Eigene Auswahl“: Fahrzeuge hinzufügen und per Drag-and-drop sortieren |

Je 20 Fahrzeuge bilden einen Bildschirm. Bei mehr Fahrzeugen legt der Monitor automatisch weitere Bildschirme an („Fahrzeuge 1“, „Fahrzeuge 2“ …). Bei jedem Statuswechsel ertönt der Statusänderungston, sofern aktiviert.

### Fahrzeugkarte

![Screenshot: Fahrzeugkarte](/images/einsatzmonitor-web/standby-fahrzeugkarte.jpg)

Die Karte zeigt alle Fahrzeuge mit aktueller GPS-Position, z. B. über die EinsatzApp oder einen [GPS-Tracker](/connect/21_gps_tracker). Den Kartentyp (OpenStreetMap oder Google) übernimmt sie aus den [Karteneinstellungen](/einsatzmonitor-web/06_einsatzansicht#karte).

Die Karte zoomt automatisch so, dass alle Fahrzeuge zu sehen sind. Einzelne Ausreißer, die mehr als 50 km von den übrigen Fahrzeugen entfernt sind (z. B. ein Fahrzeug in der Werkstatt), ziehen die Karte dabei nicht auf.

### Einsatz History

![Screenshot: Einsatz History](/images/einsatzmonitor-web/standby-einsatz-history.jpg)

Die letzten Einsätze (höchstens 20) mit Status (**AKTIV** oder **GESCHLOSSEN**) und der Farbe ihrer Priorität, Uhrzeit, Stichwort und Adresse. Mit **Sachverhalt anzeigen** und **Adresse anzeigen** blendet ihr diese Angaben ein oder aus. Ist im Einsatz-Bildschirm **Adresse maskieren** aktiv, gilt das auch hier. Der Monitor zeigt so viele Einsätze, wie ohne Scrollen auf den Bildschirm passen.

### Einsatzstatistiken

![Screenshot: Einsatzstatistiken](/images/einsatzmonitor-web/standby-einsatzstatistiken.jpg)

Kennzahlen zu euren Einsätzen, z. B. Einsätze in diesem Monat, nach Tageszeit und Wochentag, Einsätze pro Tag und Woche, durchschnittliche Einsatzdauer sowie häufigstes Stichwort und häufigste Kategorie. Die Ansicht passt sich an die Bildschirmgröße an, sodass alles ohne Scrollen sichtbar ist.

### Fußball-Bundesliga und Fußball-Meisterschaft

![Screenshot: Bundesliga](/images/einsatzmonitor-web/standby-bundesliga.jpg)

**Fußball-Bundesliga** zeigt die Spiele und Ergebnisse des aktuellen Spieltags der 1. Bundesliga.

![Screenshot: Champions League](/images/einsatzmonitor-web/standby-champions-league.jpg)

**Fußball-Meisterschaft** zeigt die Spiele der UEFA Champions League.

### RSS-Feed

![Screenshot: RSS-Feed](/images/einsatzmonitor-web/standby-rss.jpg)

Meldungen aus einem beliebigen RSS-Feed, z. B. vom Deutschen Feuerwehrverband (`https://www.feuerwehrverband.de/feed/`) oder eurem Landesfeuerwehrverband. Tragt die Adresse des Feeds unter **URL** ein. Bei vielen Meldungen läuft die Liste automatisch weiter.

### Weblink

![Screenshot: Weblink](/images/einsatzmonitor-web/standby-weblink.jpg)

Eine beliebige Webseite direkt auf dem Monitor, z. B. eine Pegelanzeige, ein Dienstplan oder die Homepage eurer Feuerwehr. Tragt die Adresse unter **URL** ein.

::callout{type="info"}
Manche Webseiten erlauben es nicht, in andere Seiten eingebettet zu werden. Der Monitor zeigt dann einen Hinweis statt der Seite. Bietet die Seite einen RSS-Feed an, nutzt stattdessen den Bildschirmtyp **RSS-Feed**.
::

::callout{type="info"}
Neu hinzugefügte Bildschirme mit Daten aus dem Internet (z. B. RSS-Feed oder Fußball) erscheinen spätestens nach dem nächsten Neuladen der Seite. Wollt ihr sie sofort sehen, ladet den Monitor mit **F5** neu.
::
