---
title: Connect-Update im Dezember 2026
author:
  name: FeuerSoftware Team
  description: Das FeuerSoftware Entwicklungsteam
date: 2026-12-22
description: Gefahrene Strecke und Gesamtzahl Personen im Einsatzbericht, Infrastruktur-Ebenen auf der Einsatzkarte, Kalender-Import, mehrere Anhänge auf einmal, Kurzlinks in E-Mails und ein aufgeräumter EinsatzMonitor Web.
image: /images/einsatzmonitor-web/standby-fahrzeugkarte.jpg
minRead: 5
navigation: false
---

Kurz vor Weihnachten haben wir das letzte große Update des Jahres ausgerollt. Der **Einsatzbericht** wird vollständiger und zuverlässiger, der **EinsatzManager** bekommt neue Kartenebenen und mehr Ordnung bei den Einheiten, und im **Connect Portal** wird vieles einfacher: Termine importieren, News korrigieren, mehrere Dateien auf einmal hochladen. Auch der **EinsatzMonitor Web**, seit letzter Woche als Beta für alle freigeschaltet, hat schon die ersten Verbesserungen bekommen.

---

## Einsatzbericht: Strecke, Personen und keine Hänger mehr

**Gefahrene Strecke je Fahrzeug:** Im EinsatzManager tragt ihr in der Detailansicht eines zugeteilten Fahrzeugs jetzt die gefahrene Strecke ein. Sie erscheint im Einsatzbericht bei der Fahrzeugbesatzung.

![Detailansicht eines Fahrzeugs mit dem Feld „Gefahrene Strecke"](/images/einsatzmanager/05_gefahrene_strecke.png)

**Gesamtzahl Personen:** Der Bericht nennt je Fahrzeug die **„Gesamtzahl Personen"**. Ist Atemschutz aktiviert, steht dort zusätzlich die Zahl der PA-Träger, und auch **Fahrzeugführer** und **Maschinist** haben jetzt ein PA-Kästchen.

**Bericht auch, wenn die Nextcloud hängt:** Liegen eure Einsatzfotos in einer eigenen Nextcloud, die gerade nicht antwortet, kommt der Bericht trotzdem. Nach 30 Sekunden geht es ohne die Nextcloud weiter. Fehlende Fotos stehen im PDF unter **„Bilder nicht verfügbar"**. In diesem Fall wird keine Kopie unter „Erstellte Berichte" abgelegt. Erstellt den Bericht einfach später noch einmal, wenn die Nextcloud wieder erreichbar ist.

Weitere Details: [EinsatzManager: Einsatzbericht](/einsatzmanager/05_einsatzdetails#einsatzbericht-pdf-export) · [Erstellte Berichte](/einsatzmanager/11_anhaenge_und_dokumente#erstellte-berichte)

---

## EinsatzManager: Infrastruktur auf der Karte

![Einsatzkarte im EinsatzManager mit geöffnetem Menü „Infrastruktur"](/images/einsatzmanager/05_infrastruktur.jpg)

Auf der Einsatzkarte gibt es das neue Menü **„Infrastruktur"**. Damit blendet ihr das **Schienennetz** und bundesweite Punkte ein, z. B. **Autobahnkilometer**, **Traumazentren**, **Hubschrauberlandeplätze**, Flughäfen und Häfen. Gerade bei Einsätzen auf der Autobahn, an Bahnstrecken oder wenn ein Hubschrauber nachgefordert wird, habt ihr die wichtigen Orientierungspunkte so direkt im Blick. Alle Ebenen sind zunächst aus und lassen sich einzeln einschalten.

**Zugeteilte Einheiten nach Bereich gruppieren:** Wer mit Kartenbereichen arbeitet, kann die Liste der zugeteilten Einheiten jetzt nach Bereich gruppieren. So seht ihr auf einen Blick, welche Fahrzeuge in welchem Abschnitt sind. Die gewählte Sortierung bleibt beim Seitenwechsel erhalten.

**Einsatzdaten teilen, kompakter:** Rechts in der Einsatzdetailseite stehen nur noch die offenen Fragen anderer Einheiten. Die Übersicht, wer noch beim Einsatz ist und was ihr voneinander seht, liegt hinter der Kopfzeile. Andere Organisationen erscheinen dort erst, wenn es eine Anfrage oder einen Austausch gibt. Geteilte Nachrichten erscheinen außerdem nicht mehr doppelt.

Weitere Details: [Kartenebenen](/einsatzmanager/05_einsatzdetails#kartenebenen) · [Zugeteilte Einheiten](/einsatzmanager/05_einsatzdetails#zugeteilte-einheiten) · [Einsatzdaten teilen](/einsatzmanager/05_einsatzdetails#einsatzdaten-teilen)

::note
Damit geteilte Einsatzdaten auch in der **EinsatzApp** live erscheinen, braucht es das nächste App-Update.
::

---

## Anhänge: mehrere Dateien auf einmal

Im EinsatzManager und im Connect Portal wählt ihr jetzt **mehrere Dateien gleichzeitig** aus, bei Einsätzen ebenso wie bei News, Terminen und Mängelmeldungen. Zehn Einsatzfotos sind damit in einem Schritt hochgeladen. Im Einsatzprotokoll erscheint dafür nur noch **ein Eintrag** statt zehn.

![Dialog „Anhang hinzufügen" mit drei ausgewählten Dateien](/images/einsatzmanager/11_mehrere_dateien.png){style="max-width: 420px"}

Weitere Details: [Dateispeicher & Anhänge](/connect/23_dateispeicher#mehrere-dateien-hochladen) · [EinsatzManager: Anhänge](/einsatzmanager/11_anhaenge_und_dokumente#anhang-hinzufügen)

---

## Kalender: Termine importieren

Termine aus einem anderen Kalender müsst ihr nicht mehr abtippen. Ein Assistent im Connect Portal importiert eine **ICS-Datei**, einen **ICS-Link** oder eine **CSV-Datei** einmalig in einen bestehenden Kalender. Die importierten Termine sind danach ganz normale Connect-Termine und lassen sich bearbeiten.

Weitere Details: [News & Termine](/connect/08_news_und_termine)

## News: Korrigieren ohne neue Benachrichtigung

Tippfehler in einer News entdeckt? Mit der neuen Option **„Keine Benachrichtigung versenden"** speichert ihr die Korrektur, ohne dass alle noch einmal eine Push-Nachricht bekommen. Die Option gibt es für News, die heute oder früher beginnen. Die News ist trotzdem sofort in der EinsatzApp, im Dashboard und auf dem EinsatzMonitor aktuell.

Weitere Details: [News & Termine – Benachrichtigung](/connect/08_news_und_termine#benachrichtigung)

---

## Kurzlinks in E-Mails und auf Ausdrucken

E-Mails von Connect, etwa zur Nextcloud-Verbindung, zum Speicherplatz, zu Mängelmeldungen oder gemeldeten Dateien, enthalten jetzt **Kurzlinks**. Auch der QR-Code auf einer gedruckten Mängelmeldung ist ein Kurzlink. Nach dem Login landet ihr direkt auf der richtigen Seite, und das Portal wechselt dabei zum passenden Standort. Links in E-Mails gelten 30 Tage, Links auf Ausdrucken 90 Tage. Ist ein Link abgelaufen oder fehlt euch der Zugriff, erklärt eine Meldung, woran es liegt.

Weitere Details: [Kurzlinks in E-Mails und Ausdrucken](/connect/23_dateispeicher#kurzlinks-in-e-mails-und-ausdrucken)

---

## EinsatzMonitor Web: die ersten Verbesserungen

![Fahrzeugkarte im EinsatzMonitor Web](/images/einsatzmonitor-web/standby-fahrzeugkarte.jpg)

- **Fahrzeugkarte:** Die Karte zoomt so, dass alle Fahrzeuge sichtbar sind. Einzelne Ausreißer, die mehr als 50 km entfernt stehen, ziehen die Karte nicht mehr auf.
- **Einsatzstatistik und Einsatz-Übersicht** passen sich ohne Scrollen an den Bildschirm an. Die Übersicht zeigt jetzt die Prioritätsfarbe und „AKTIV" oder „GESCHLOSSEN".
- **News und Termine mit Bild:** Auf Wunsch zeigen die Standby-Bildschirme für News und Termine das erste Bild aus den Anhängen, z. B. das Plakat zum Tag der offenen Tür.
- **Weblink:** Verbietet eine Webseite das Einbetten, erscheint ein Hinweis statt einer leeren Fläche.
- **QR-Anmeldung direkt öffnen:** Über [monitor.feuersoftware.com/qr-login](https://monitor.feuersoftware.com/qr-login) startet der Bildschirm sofort mit dem QR-Code.
- **Neue Monitore** starten mit eingeschaltetem Karussell, die Standby-Bildschirme wechseln also von Anfang an.

Im Portal erscheinen **Einstellungen** und **Kopieren** außerdem nur noch bei Monitoren, die mit dem EinsatzMonitor Web laufen, nicht mehr bei solchen mit dem bisherigen Desktop-EinsatzMonitor.

Weitere Details: [Standby-Bildschirme](/einsatzmonitor-web/05_standby_bildschirme) · [Anmeldung](/einsatzmonitor-web/03_anmeldung)

---

## Kleinere Verbesserungen

- **Benutzer-Import:** Die Importdatei kennt die optionale Spalte **PagerIssi** ([Benutzerverwaltung](/connect/04_benutzerverwaltung)).
- **GPS-Tracker:** Positionen von Traccar-Trackern kommen wieder live in EinsatzApp, EinsatzManager und Public API an.
- **Protokoll im EinsatzManager:** Anhänge werden unter ihrem richtigen Dateinamen heruntergeladen.
- **Nextcloud:** Die E-Mail „Verbindung fehlgeschlagen" kommt in der Sprache eurer Organisation und führt zum richtigen Standort. „Verbindung testen" endet nicht mehr mit einem Fehler.
- **Geräte:** Die Geräteliste eines Benutzers zeigt „Letzter App-Start" statt „Aktualisiert am".
- **Public API:** `suppressNotifications` wirkt bei News nur noch, wenn das Startdatum erreicht ist. Feed und Monitore werden trotzdem aktualisiert.

::note
Wir wünschen euch frohe Weihnachten und ruhige Feiertage. Fragen zum Update? Unser Support-Team hilft gerne weiter.
::
