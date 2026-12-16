---
title: Einsatzansicht
description: Einsatzansicht des EinsatzMonitor Web – Layouts, Einsatzdaten, Rückmeldungen, Karte, Hilfsfrist, Töne und Sprachausgabe
---

::caution
**Der EinsatzMonitor Web ist noch nicht freigeschaltet und kann aktuell noch nicht genutzt werden. Der Beta-Test startet in Kürze.**
::

Sobald ein Einsatz in Connect eingeht, wechselt der Monitor in die Einsatzansicht. Was dort zu sehen ist, stellt ihr im Portal unter **Geräte** → **Monitor** → **Einstellungen** ein.

![Screenshot: Einsatzansicht im Layout „Standard“](/images/einsatzmonitor-web/einsatz-standard.jpg)

Im Layout **Standard** seht ihr:

| Bereich | Inhalt |
|---|---|
| **Kopfzeile** | Stichwort und Sachverhalt, rechts die laufende **Einsatzdauer** und die Uhrzeit der Alarmierung |
| **Zusatzinformationen** | Weitere Angaben der Leitstelle, z. B. Ansprechpartner und RIC |
| **Fahrzeuge** (links) | Alarmierte Fahrzeuge mit aktuellem Status. Bei Statuswechsel läuft die Zeit seit dem Wechsel mit |
| **Karte** (Mitte) | Route vom Standort zum Einsatzort, dazu eine stark vergrößerte Detailkarte des Einsatzorts (**Taktische Ansicht**) |
| **Rückmeldungen** (rechts) | Anzahl **Kommt**, **Bedingt** (kommt später), **Nicht** und **Offen**, die Summe der Funktionen sowie die Namen mit ihren Funktionen |
| **Einsatzort** (unten) | Adresse sowie **Entfernung** und **Fahrzeit** |

---

## Einsatz-Bildschirm

Reiter **Einsatz-Bildschirm**:

![Screenshot: Einstellungen Einsatz-Bildschirm](/images/einsatzmonitor-web/portal-einsatz-bildschirm.jpg)

### Allgemein

| Einstellung | Bedeutung |
|---|---|
| **Layout** | Aufbau der Einsatzansicht (siehe unten) |
| **Benutzerdefiniertes Layout** | Nur bei Layout „Benutzerdefiniert“: eines eurer [Einsatz-Layouts](/einsatzmonitor-web/07_einsatz_layouts) |
| **Anzeige säubern** / **Anzeige säubern (nach Min)** | Nach dieser Zeit seit Einsatzbeginn kehrt der Monitor in den Standby zurück, auch wenn der Einsatz noch nicht abgeschlossen ist. Ausgeschaltet bleibt der Einsatz bis zum Abschluss sichtbar |

### Layouts

| Layout | Beschreibung |
|---|---|
| **Standard** | Karte über den ganzen Bildschirm mit Stichwortleiste sowie Fahrzeug- und Personalübersicht |
| **Kompakt** | Nur das Wichtigste in großer Schrift: Stichwort, Sachverhalt, Adresse, Zeit, Anzahl der Rückmeldungen, Fahrzeuge und eine Karte |
| **Erweitert** | Alle Details mit zwei Karten und vollständigen Personal- und Fahrzeuglisten |
| **Benutzerdefiniert** | Ein eigenes Layout aus dem Reiter [Einsatz-Layouts](/einsatzmonitor-web/07_einsatz_layouts) |

### Einsatzdaten

| Einstellung | Bedeutung |
|---|---|
| **Einsatznummer anzeigen** | Einsatznummer der Leitstelle einblenden |
| **Einsatzbeginn anzeigen** | Uhrzeit der Alarmierung einblenden |
| **Einsatzdauer anzeigen** | Laufende Zeit seit Einsatzbeginn, ggf. mit [Hilfsfrist](#hilfsfrist) |
| **Adresse maskieren** | Nur den Ort anzeigen. Straße und Hausnummer werden ausgeblendet und auch nicht vorgelesen |
| **Entfernung und Fahrzeit anzeigen** | Entfernung und berechnete Fahrzeit vom Standort zum Einsatzort |
| **Zusatzfelder anzeigen** | Weitere Einsatzinformationen der Leitstelle einblenden |
| **Sichtbarkeitsmodus** / **Zusatzfelder** | **Whitelist**: nur die eingetragenen Felder anzeigen. **Blacklist**: die eingetragenen Felder ausblenden. Ohne Einträge werden alle Felder angezeigt, soweit Platz ist |

::callout{type="info"}
Die **RIC** des Einsatzes blendet ihr über ein Zusatzfeld mit dem Namen „RIC“ ein oder aus.
::

### Rückmeldungen

| Einstellung | Bedeutung |
|---|---|
| **Kommt später anzeigen** / **Kommt nicht anzeigen** | Neben „Komme“ auch diese Rückmeldungen anzeigen |
| **Funktionen anzeigen** | Funktionen der Einsatzkräfte (z. B. Atemschutz, Maschinist) einblenden |
| **Fahrzeugstatus anzeigen** | Status der alarmierten Fahrzeuge einblenden |
| **Fahrzeugsichtbarkeit** | **Alle** alarmierten Fahrzeuge oder nur die des **eigenen Standorts** |
| **Angepinnte Benutzer** | Diese Personen werden in der festgelegten Reihenfolge zuerst angezeigt |

---

## Mehrere Einsätze gleichzeitig

Reiter **Mehrere-Einsätze-Bildschirm**: Mit **Mehrere-Einsätze-Bildschirm aktiviert** zeigt der Monitor bei mehreren gleichzeitig aktiven Einsätzen eine Übersicht. Ist die Option aus, seht ihr nur den zuletzt eingegangenen Einsatz.

| Einstellung | Bedeutung |
|---|---|
| **Max. Anzahl Einsätze** | Wie viele Einsätze gleichzeitig angezeigt werden (1–5) |
| **Anzeige säubern** / **(nach Min)** | Wie beim Einsatz-Bildschirm |
| Einsatzdaten, **Fahrzeugstatus anzeigen**, **Benutzerstatus anzeigen**, **Fahrzeugsichtbarkeit** | Wie beim Einsatz-Bildschirm |

::callout{type="info"}
Auf einem Organisationsmonitor werden Einsätze mit derselben Einsatznummer an mehreren Standorten zu einem Einsatz zusammengefasst und nach Standort aufgeschlüsselt.
::

---

## Karte

Reiter **Karteneinstellungen**:

![Screenshot: Karteneinstellungen](/images/einsatzmonitor-web/portal-karte.jpg)

| Einstellung | Bedeutung |
|---|---|
| **Kartenansicht** | **OpenStreetMap**, **Google Maps**, **Google Satellit** oder **Google Hybrid** |
| **Verkehrsdaten anzeigen** | Aktuelle Verkehrslage (nur mit Google-Karten) |
| **Route anzeigen** | Route vom Standort zum Einsatzort |
| **Fahrzeugpositionen anzeigen** | Aktuelle GPS-Positionen der Fahrzeuge |
| **Zoom** | Feste Zoomstufe (1–20). Leer lassen, damit der Zoom automatisch anhand der Route berechnet wird |

**OSM-Einstellungen:** Zusätzlich könnt ihr Feuerhydranten, Wassertanks, Saugstellen, Löschwasserteiche, Landeplätze und Notfallzugangspunkte aus OpenStreetMap einblenden.

**Wasserkarte.info:** Mit **Wasserkarte anzeigen** blendet ihr Hydranten aus [Wasserkarte.info](https://www.wasserkarte.info) ein. Mit **Hydrantenradius (Km)** und **Hydrantenanzahl** legt ihr fest, wie viele Hydranten in welchem Umkreis erscheinen. Voraussetzung ist die eingerichtete Wasserkarte-Schnittstelle in den Organisations-Schnittstellen von Connect (siehe [Wasserkarte](/connect/schnittstellen/wasserkarte)).

---

## Hilfsfrist

Reiter **Hilfsfrist**:

| Einstellung | Bedeutung |
|---|---|
| **Hilfsfrist aktivieren** | Hilfsfrist in der Einsatzdauer anzeigen |
| **Hilfsfrist (Min)** | Länge der Hilfsfrist in Minuten (Standard: 10) |
| **Fahrzeit abziehen** | Die berechnete Fahrzeit zum Einsatzort von der Hilfsfrist abziehen. Ihr seht dann, bis wann ausgerückt sein muss |
| **Sound bei Hilfsfristüberschreitung abspielen** | Einmaliger Warnton, sobald die Hilfsfrist überschritten ist |
| **Hilfsfrist-Sound** / **Lautstärke** | Ton und Lautstärke für die Warnung |

---

## Töne und Sprachausgabe

Reiter **Soundeinstellungen**:

![Screenshot: Soundeinstellungen](/images/einsatzmonitor-web/portal-sound.jpg)

### Sounds

| Einstellung | Bedeutung |
|---|---|
| **Alarmsound abspielen** / **Alarmsound** / **Lautstärke** | Ton bei einem neuen Einsatz. Ihr könnt einen vorgegebenen Ton wählen oder einen eigenen hochladen. Mit ▷ hört ihr den Ton probe |
| **Statusänderungssound abspielen** / **Statusänderungssound** / **Lautstärke** | Ton, wenn sich im aktuellen Einsatz etwas tut: neue Rückmeldung einer Einsatzkraft, Fahrzeug zugewiesen oder Statuswechsel eines Fahrzeugs. Auf den Standby-Bildschirmen Fahrzeugstatus und Fahrzeugkarte auch bei jedem Statuswechsel |

### Text-to-Speech

Der Monitor kann den Einsatz nach dem Alarmton vorlesen.

| Einstellung | Bedeutung |
|---|---|
| **Text-to-Speech aktivieren** | Sprachausgabe einschalten |
| **Stimme** | Stimme für die Sprachausgabe |
| **Startverzögerung (Sekunden)** | Wartezeit vor dem ersten Vorlesen |
| **Wiederholungen** | Wie oft der Text vorgelesen wird |
| **Pause zwischen Wiederholungen (Sekunden)** | Pause zwischen zwei Durchgängen |
| **Sprechgeschwindigkeit** | 0,5- bis 2-fach |
| **Filtern PLZ** | Postleitzahlen in der Adresse nicht mit vorlesen |
| **Alarmtext** | Vorgelesener Text mit Variablen, z. B. `Einsatz - %EINSATZSTICHWORT% %SACHVERHALT% %ADRESSE%` |
| **TTS-Test abspielen** | Text probehalber vorlesen |

Verfügbare Variablen: **EINSATZSTICHWORT**, **SACHVERHALT**, **ADRESSE**, **ZEITSTEMPEL** und **AAO**.

::callout{type="info"}
Die Sprachausgabe nutzt die Stimmen des Browsers bzw. Betriebssystems auf dem Monitor-Rechner. Ist die gewählte Stimme dort nicht installiert, wird die deutsche Standardstimme verwendet. Die Microsoft-Stimmen gibt es z. B. nur unter Windows bzw. in Microsoft Edge.
::

::callout{type="warning"}
Töne und Sprachausgabe funktionieren nur, wenn der Browser die automatische Tonwiedergabe erlaubt. Siehe [Tonwiedergabe erlauben](/einsatzmonitor-web/02_einrichtung#tonwiedergabe-erlauben).
::
