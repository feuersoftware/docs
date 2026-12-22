---
title: News & Termine
description: News-Beiträge und Termine erstellen und verwalten im Connect Portal
---

# News & Termine

News und Termine sind auf **Standort-Ebene** und **Organisations-Ebene** verfügbar. Auf Organisationsebene erstellte Inhalte sind für alle Standorte sichtbar, auf Standortebene nur für den jeweiligen Standort.

---

## News

**Seitenleiste → News**

### Übersicht
Die News-Übersicht zeigt alle Beiträge in chronologischer Reihenfolge mit Titel, Datum und Vorschau.

![Screenshot: News-Übersicht](/images/connect/08_news_liste.png)

![Screenshot: News erstellen](/images/connect/08_news_erstellen.png)

### News erstellen
1. **„News erstellen"** klicken
2. Felder ausfüllen:
   - **Typ** – Mitteilung oder Verkehrsbehinderung (siehe unten)
   - **Titel** (Pflichtfeld)
   - **Inhalt** (Freitext mit Formatierung)
   - **Adressatengruppen** – welche Gruppen oder Alarmgruppen den Beitrag sehen können
   - **Mailinglisten** (optional) – Organisations- oder Standort-Mailinglisten direkt als zusätzlichen Verteiler auswählen
   - **Anhänge** (optional) – Dateien anhängen, siehe [Anhänge](#anhänge)
   - **Keine Benachrichtigung versenden** (optional) – siehe [Benachrichtigung](#benachrichtigung)
3. **„Veröffentlichen"** klicken

Der Beitrag erscheint sofort in der EinsatzApp und im Connect-Dashboard. Benutzer mit aktivierten News-Benachrichtigungen erhalten eine Push-Benachrichtigung auf Ihr Mobiltelefon. News werden auch auf dem EinsatzMonitor in der Standby-Anzeige angezeigt.

### Benachrichtigung

Beim Speichern einer News erhalten alle Adressaten mit aktivierten News-Benachrichtigungen eine Push-Benachrichtigung. Beginnt die News erst an einem späteren Tag, wird die Benachrichtigung zu diesem Zeitpunkt verschickt.

Mit **„Keine Benachrichtigung versenden"** wird die News still veröffentlicht oder gespeichert, z. B. wenn nur ein Tippfehler korrigiert wird. Die News ist trotzdem sofort in der EinsatzApp, im Dashboard und auf dem EinsatzMonitor sichtbar.

- Die Option erscheint nur, wenn die News **heute oder früher** beginnt. Wird der Beginn in die Zukunft verschoben, ist sie wieder abgewählt.
- Sie gilt nur für **dieses eine Speichern** und ist beim nächsten Bearbeiten wieder abgewählt.
- Ist sie gewählt, entfällt die Option **„Benachrichtigungen sofort verschicken"**.

Die Option gibt es beim Erstellen und Bearbeiten im Portal und in der [EinsatzApp](/einsatzapp/08_nachrichten_infotafel#news-erstellen).

### Typen

| Typ | Beschreibung |
|---|---|
| **Mitteilung** | Standard-News für allgemeine Informationen |
| **Verkehrsbehinderung** | Ermöglicht das Einzeichnen von Pfaden auf einer Karte, um Straßensperrungen oder ähnliche Hindernisse darzustellen. Es erfolgt **keine** Änderung am Routing aufgrund einer eingetragenen Verkehrsbehinderung. |

#### Verkehrsbehinderung – Pfad einzeichnen

![Screenshot: Verkehrsbehinderung Pfad einzeichnen](/images/connect/08_news_verkehrsbehinderung.png)

Nach Auswahl des Typs **„Verkehrsbehinderung"** erscheint eine interaktive Karte. So wird ein Pfad eingezeichnet:

1. Auf die Karte klicken, um den **ersten Punkt** zu setzen
2. Weitere Punkte entlang der gesperrten Strecke setzen – jeder Klick fügt einen neuen Wegpunkt hinzu
3. Mit **Doppelklick** den Pfad abschließen
4. Der eingezeichnete Pfad wird in der EinsatzApp und am EinsatzMonitor als farbige Linie auf der Karte angezeigt
5. Über eine Farbauswahl kann dem Pfad eine individuelle Farbe zugewiesen werden – praktisch, um z. B. neben der eigentlichen Sperrung zusätzlich eine empfohlene Umleitungsstrecke einzuzeichnen und farblich von der Sperrung abzugrenzen
6. Beim Anlegen mehrerer Streckenzüge wird die gerade bearbeitete Strecke zusätzlich durch eine dickere Linie auf der Karte hervorgehoben, um sie von bereits vorhandenen Pfaden zu unterscheiden

> Punkte können nach dem Setzen per Drag & Drop verschoben werden. Der Pfad kann über das Papierkorb-Symbol vollständig gelöscht und neu gezeichnet werden.

### News bearbeiten und löschen
News in der Übersicht antippen → **„Bearbeiten"** oder **„Löschen"**. Das Löschen erfordert eine Bestätigung.

---

## Termine

**Seitenleiste → Termine**

### Übersicht
Die Terminübersicht zeigt alle anstehenden Termine in einer Liste oder Kalenderansicht mit Titel, Datum, Uhrzeit und Standort.

![Screenshot: Terminübersicht](/images/connect/08_termine_liste.png)

### Kalender erstellen

Bevor Termine angelegt werden können, muss mindestens ein Kalender vorhanden sein. Pro Standort können mehrere Kalender angelegt werden.

**Seitenleiste → Termine → „Kalender verwalten" → „Neu"**

![Screenshot: Kalender verwalten](/images/connect/08_kalender_verwalten.png)

| Feld | Beschreibung |
|---|---|
| **Name** *(Pflichtfeld)* | Aussagekräftiger Name des Kalenders, z. B. „Einsatzabteilung" oder „Dienstplan" |
| **Farbe** *(Pflichtfeld)* | Farbe des Kalenders – Termine werden in der EinsatzApp in dieser Farbe angezeigt, um mehrere Kalender voneinander zu unterscheiden |
| **URL** | iCal-URL für einen Remote-Kalender (siehe unten). Leer lassen für einen lokalen Connect-Kalender. |
| **Erinnerung** | Optional: Push-Benachrichtigung an Mitglieder vor einem anstehenden Termin |
| **Sichtbarkeit eingeschränkt** | Wenn aktiviert, ist der Kalender nur für ausgewählte Benutzergruppen sichtbar |
| **Gruppen** | Wählbar sobald „Sichtbarkeit eingeschränkt" aktiv ist – legt fest, welche Gruppen den Kalender sehen können |

#### Lokaler Connect-Kalender

Beim lokalen Kalender werden Termine direkt im Connect Portal oder in der EinsatzApp erstellt und gepflegt. Das Feld **URL bleibt leer**.

Sobald ein lokaler Kalender angelegt ist, erscheint im Terminbereich die Schaltfläche **„Termin erstellen"**.

#### Remote-Kalender (iCal)

Beim Remote-Kalender werden Termine aus einem externen System – z. B. Google Kalender, Microsoft Outlook oder einem anderen Kalenderanbieter – über einen **iCal-Link** automatisch importiert. Termine können nicht in Connect bearbeitet werden, sondern nur im Quellsystem.

Hierzu wird die **öffentliche iCal-URL** (endet auf `.ics`) in das Feld **URL** eingetragen.

> **Beispiel Google Kalender:** In den Kalendereinstellungen unter „Öffentliche Adresse im iCal-Format" die URL kopieren. Der Kalender muss auf **„Öffentlich"** gestellt sein.

Connect ruft den Remote-Kalender automatisch ab. Um die Synchronisation sofort auszulösen, auf **„Kalender aktualisieren"** neben dem Kalender klicken.

---

### Termin erstellen

![Screenshot: Termin erstellen](/images/connect/08_termin_erstellen.png)

1. **„Termin erstellen"** klicken
2. Felder ausfüllen:

| Feld | Beschreibung |
|---|---|
| **Titel** | Bezeichnung des Termins (Pflichtfeld) |
| **Kalender / Standort** | Welchem Kalender/Standort der Termin zugeordnet wird |
| **Startdatum und -uhrzeit** | Beginn des Termins |
| **Enddatum und -uhrzeit** | Ende des Termins |
| **Ganztägig** | Termin ohne feste Uhrzeit |
| **Anmeldung aktivieren** | Ob Mitglieder sich an-/abmelden können |
| **Anmeldeschluss** | Bis wann eine Anmeldung möglich ist |
| **Beschreibung** | Detailangaben zum Termin |
| **Adressatengruppen** | Wer den Termin sieht |
| **Anhänge** | Optional – Dateien anhängen, siehe [Anhänge](#anhänge) |

3. **„Speichern"** klicken

### Anmeldefunktion
Wenn **„Anmeldung aktivieren"** gesetzt ist, können Mitglieder in der EinsatzApp auf den Termin reagieren:
- ✅ **Zugesagt** – Teilnahme bestätigt
- ❓ **Vielleicht** – unentschlossen
- ❌ **Abgesagt** – keine Teilnahme

Die aktuellen Anmeldungen sind in der Termindetailansicht im Connect Portal einsehbar.

> **Hinweis:** Wenn Termindetails nachträglich geändert werden, gehen bestehende An- und Abmeldungen **nicht** verloren, solange der Termin selbst nicht gelöscht wird. 
**Wenn Datum oder Uhrzeit geändert wird, verfallen die An- und Abmeldungen. Teilnehmer müssen sich dann erneut anmelden.**

### Terminerinnerung manuell auslösen

Bei bevorstehenden Terminen kann eine Push-Benachrichtigung manuell an alle registrierten Benutzer gesendet werden.

**Termin öffnen → „Benachrichtigen"**

Nach einer Bestätigung erhalten alle Benutzer mit registriertem Gerät eine Push-Benachrichtigung über den Termin. Diese Funktion ist nützlich, um kurzfristig auf einen Termin aufmerksam zu machen oder wenn die automatische Erinnerung des Kalenders nicht ausreicht.

### Termin bearbeiten und löschen
Termin in der Übersicht antippen → **„Bearbeiten"** oder **„Löschen"**. Das Löschen erfordert eine Bestätigung.

### Gerätekalender-Synchronisation
Mitglieder können in der EinsatzApp-Einstellung **„Termine mit Gerätekalender synchronisieren"** aktivieren, um alle Organisationstermine automatisch in ihren Gerätekalender zu exportieren.

---

## Anhänge

An **News** und **Termine** können Dateien angehängt werden – z. B. ein Dienstplan als PDF, eine Anfahrtsskizze oder Fotos.

**Beim Erstellen:** Im Formular unter **„Anhänge"** auf **„Anhang hinzufügen"** klicken, eine oder mehrere Dateien wählen und optional eine **Beschreibung** eingeben. Die Dateien werden beim Speichern hochgeladen.

![Screenshot: News mit Anhang in der Detailansicht](/images/connect/08_news_anhaenge.png)

**Nachträglich:** News bzw. Termin öffnen → Bereich **„Anhänge"**. Dort können weitere Dateien hinzugefügt, Beschreibungen bearbeitet, Anhänge heruntergeladen, gemeldet oder gelöscht werden.

- Ein Klick auf einen Anhang öffnet die **Vorschau** (Bilder, PDF, Videos, Office-Dokumente).
- Im Kalender werden die Anhänge eines Termins in der Termindetailansicht angezeigt und können dort angesehen, heruntergeladen und gemeldet werden.

![Screenshot: Termin mit Anhang in der Kalenderansicht](/images/connect/08_termin_anhaenge.png)

- Hochladen, Bearbeiten und Löschen erfordert das Verwaltungsrecht für News bzw. Termine.
- Unterstützte Dateitypen: Bilder, PDF, Word, Excel, TXT, CSV und Videos; max. 25 MB (Connect Storage) bzw. 250 MB (Nextcloud).

> Anhänge von News und Terminen eines **Standorts** werden je nach [Speicherzuordnung](/connect/23_dateispeicher#speicherzuordnung) im Connect Storage oder in der Nextcloud des Standorts abgelegt. Anhänge an News und Terminen auf **Organisationsebene** liegen im Connect Storage oder – wenn eingestellt – in der [Nextcloud der Organisation](/connect/schnittstellen/nextcloud#nextcloud-der-organisation). Wird eine News oder ein Termin gelöscht, werden auch die Anhänge gelöscht.

> **Hinweis:** Die Anzeige von Anhängen in der **EinsatzApp** folgt mit einem späteren App-Update.

---

## Orga-Kalender

Der Orga-Kalender ermöglicht das standortübergreifende Teilen von Terminen innerhalb einer gesamten Connect-Organisation. Mitglieder aller Standorte können auf diesen Kalender zugreifen und sich für Termine anmelden – ohne dass Einträge an jedem Standort separat gepflegt werden müssen.

### Orga-Kalender erstellen

Erfordert **Organisations-Administrator-Rechte**. Alternativ gibt es Orga Rollen für News- oder Kalenderadministratoren. 

1. Im Connect Portal zur **Organisations-Ebene** wechseln (Standort-Dropdown oben in der Seitenleiste → Organisation)
2. **Seitenleiste → Termine → Kalender**
3. **„Kalender erstellen"** klicken
4. Name und Einstellungen vergeben
5. Speichern

### Sichtbarkeit einschränken

Die Sichtbarkeit eines Orga-Kalenders kann auf bestimmte Gruppen eingeschränkt werden. Es können ausschließlich **Organisations-Gruppen** verwendet werden – Standort-Gruppen sind nicht geeignet.

> **Tipp:** Um den Verwaltungsaufwand zu minimieren, empfiehlt es sich, Gruppen automatisch auf Basis von Benutzerfunktionen zu befüllen (z. B. alle Benutzer mit der Funktion „Gruppenführer").

---

## Termine importieren

Mehrere Termine lassen sich auf einmal in einen bestehenden Connect-Kalender importieren.

**Seitenleiste → Termine → „Kalender verwalten" → Upload-Symbol beim Kalender**

Der Import fragt zuerst, woher die Termine kommen:

| Quelle | Beschreibung |
|---|---|
| **ICS-Datei** | Kalenderdatei (`.ics`), z. B. exportiert aus Outlook, Google Kalender oder Apple Kalender |
| **ICS-Link** | Termine einmalig über einen Kalender-Link laden (`http://`, `https://` oder `webcal://`). Der Link wird nicht gespeichert |
| **CSV-Datei** | Tabellendatei im Connect-Importformat (siehe [unten](#termine-per-csv-importieren)) |

Nach dem Import zeigt das Portal, wie viele Termine importiert und wie viele übersprungen wurden.

::callout{type="info"}
Das Upload-Symbol gibt es nur bei lokalen Kalendern. Remote-Kalender (mit URL) lassen sich nicht befüllen, und es wird die Berechtigung zum Verwalten des Kalenders benötigt.
::

### ICS-Datei oder ICS-Link

- Die Termine werden **einmalig** übernommen und sind danach ganz normale Connect-Termine, die sich bearbeiten lassen. Ein ICS-Link wird nicht gespeichert, der Kalender aktualisiert sich also nicht automatisch. Soll ein externer Kalender dauerhaft synchron bleiben, legt stattdessen einen [Remote-Kalender](#remote-kalender-ical) an.
- **Keine Duplikate:** Termine, die schon im Kalender vorhanden sind (gleiche ICS-ID), werden übersprungen. Dieselbe Datei lässt sich also gefahrlos erneut importieren. Vorhandene Termine werden nie überschrieben.
- **Serien:** Einfache Terminserien (täglich, wöchentlich, monatlich an einem festen Tag, jährlich) bleiben eine Serie. Komplexere Regeln wie „jeden 1. Montag im Monat" und Serien mit Ausnahmen werden als Einzeltermine importiert.
- **Zeitraum:** Importiert werden Termine von einem Jahr in der Vergangenheit bis ein Jahr in der Zukunft, bei Serien ab einem Monat in der Vergangenheit. Abgesagte Termine werden übersprungen.
- **Inhalt:** Titel, Beschreibung, Ort und Zeiten werden übernommen, Anhänge, Teilnehmer und Anmeldungen nicht.
- **Grenzen:** höchstens 10 MB bzw. 1000 Termine pro Import.

### Termine per CSV importieren

![Screenshot: CSV-Import](/images/connect/08_csv_import.png)

### Anforderungen an die CSV-Datei

- Dateiformat: **CSV**
- Zeichensatz: **UTF-8 empfohlen**
- Spaltenreihenfolge ist beliebig
- Spaltennamen müssen **exakt** wie angegeben geschrieben sein
- Datumsformat: **TT.MM.JJ** (z. B. `06.01.26`)
- Zeitformat: **HH:MM** (z. B. `19:00`)

### Pflichtfelder

| Spaltenname | Beschreibung |
|---|---|
| `Subject` | Titel des Termins |
| `Start Date` | Startdatum im Format `TT.MM.JJ` |
| `Start Time` | Startzeit im Format `HH:MM` |
| `End Date` | Enddatum im Format `TT.MM.JJ` |
| `End Time` | Endzeit im Format `HH:MM` |

### Optionale Felder

| Spaltenname | Typ | Erlaubte Werte |
|---|---|---|
| `All Day Event` | Boolean | `TRUE`, `FALSE` – bei `TRUE` müssen Start-/Endzeit mindestens `00:00` sein |
| `Description` | Freitext | – |
| `Location` | Freitext | – |
| `Registration Enabled` | Boolean | `True`, `False` |
| `Registration Maximum` | Zahl oder leer | leer = keine Begrenzung, sonst Zahl ≥ 1 |
| `Registration Reply Option` | Enum | `YesOrNo`, `All` |
| `Registration Comment Setting` | Enum | `NotRequired`, `RequiredWhenDeclined`, `RequiredWhenDeclinedOrTentative`, `AlwaysRequired` |
| `Deadline` | Zeitspanne | z. B. `01:00:00` (1 Std.), `1.00:00:00` (1 Tag), `7.00:00:00` (7 Tage) |

### Beispiel-CSV (Pflichtfelder)

```csv
Subject,Start Date,Start Time,End Date,End Time
Monatsübung Gruppe A,06.02.26,19:00,06.02.26,21:00
Atemschutzübung,15.03.26,18:30,15.03.26,21:00
Dienstbesprechung,02.04.26,20:00,02.04.26,21:30
```

### Häufige Fehlerquellen

- Spaltenname falsch geschrieben → Datei wird abgelehnt
- Datumsformat falsch (z. B. `2026-02-06` statt `06.02.26`)
- `All Day Event = TRUE` → Start- und Endzeit müssen mindestens `00:00` sein
- `Registration Maximum` → keine `0`, nur leer oder ≥ 1

> **Tipp:** Eine fertige Excel-Vorlage mit allen Validierungen steht ebenfalls zum Download zur Verfügung.
