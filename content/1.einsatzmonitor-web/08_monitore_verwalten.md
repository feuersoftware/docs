---
title: Monitore verwalten
description: Monitorliste im Connect Portal, Status, allgemeine Einstellungen, Klonen, Passwort erneuern und Verbindung lösen
---

Alle Monitore eines Standorts findet ihr im [Connect Portal](https://connect.feuersoftware.com/v2/) unter **Geräte** → Reiter **Monitor**. Monitore der Organisation verwaltet ihr auf Organisationsebene unter **Geräte**.

![Screenshot: Monitorliste](/images/einsatzmonitor-web/portal-monitorliste.jpg)

---

## Monitorliste

Jede Kachel zeigt:

- **Status** (farbig, siehe unten)
- **Beschreibung** des Monitors
- **Benutzername** des Monitor-Kontos
- Zeitpunkt der letzten Rückmeldung des Monitors (Herz-Symbol)
- **Standort**

### Status

| Status | Bedeutung |
|---|---|
| **Wird ausgeführt** / **Gestartet** (grün) | Der Monitor läuft und meldet sich regelmäßig |
| **Einsatz empfangen** (blau) | Der Monitor hat einen Einsatz empfangen |
| **Beendet** (grau) | Der Monitor wurde beendet oder abgemeldet |
| **Abgestürzt** (rot) | Der Monitor hat einen Fehler gemeldet |
| **Nicht verbunden** (gelb) | Mit diesem Konto hat sich noch kein Bildschirm angemeldet |

Ein laufender Monitor meldet sich alle drei Minuten beim Portal.

### Aktionen

Unter jeder Kachel stehen folgende Aktionen zur Verfügung:

| Symbol | Aktion |
|---|---|
| Zahnrad | **Einstellungen** des Monitors öffnen |
| Stift | **Beschreibung ändern** |
| Schlüssel | **Passwort erneuern**: Das neue Passwort wird an eure E-Mail-Adresse geschickt. Ein angemeldeter Bildschirm wird kurz danach abgemeldet |
| Durchgestrichenes Kettenglied | **Verbindung lösen**: Gibt das Konto für einen anderen Bildschirm frei (siehe [Anmeldung](/einsatzmonitor-web/03_anmeldung#verbindung-lösen)) |
| Kopieren | **Klonen**: Legt einen neuen Monitor mit denselben Einstellungen an |
| Papierkorb | **Gerät löschen** |

::callout{type="info"}
**Einstellungen** und **Klonen** gibt es nur für Monitore des EinsatzMonitor Web. Bei einem Monitor, der zuletzt mit dem bisherigen EinsatzMonitor (Windows-Anwendung) angemeldet war, fehlen beide Symbole, weil die Windows-Anwendung ihre Einstellungen lokal speichert. Ein neu angelegter Monitor, an dem sich noch kein Bildschirm angemeldet hat, lässt sich dagegen schon vorab einrichten.
::

---

## Einstellungen

Mit dem Zahnrad öffnet ihr die Einstellungen eines Monitors. Sie sind in Reiter gegliedert:

| Reiter | Inhalt |
|---|---|
| **Allgemein** | Titel, Logo, Hintergrund, Ausrichtung, Nachtmodus (siehe unten) |
| **Standby-Bildschirme** | [Standby-Bildschirme](/einsatzmonitor-web/05_standby_bildschirme) |
| **Einsatz-Bildschirm** | [Einsatzansicht](/einsatzmonitor-web/06_einsatzansicht#einsatz-bildschirm) |
| **Mehrere-Einsätze-Bildschirm** | [Mehrere Einsätze](/einsatzmonitor-web/06_einsatzansicht#mehrere-einsätze-gleichzeitig) |
| **Karteneinstellungen** | [Karte](/einsatzmonitor-web/06_einsatzansicht#karte) |
| **Soundeinstellungen** | [Töne und Sprachausgabe](/einsatzmonitor-web/06_einsatzansicht#töne-und-sprachausgabe) |
| **Hilfsfrist** | [Hilfsfrist](/einsatzmonitor-web/06_einsatzansicht#hilfsfrist) |
| **Einsatz-Layouts** | [Einsatz-Layouts](/einsatzmonitor-web/07_einsatz_layouts) |

Speichert jede Seite mit **Speichern**. Die Änderungen kommen ohne Neustart auf dem Monitor an.

---

## Allgemein

![Screenshot: Allgemeine Einstellungen](/images/einsatzmonitor-web/portal-allgemein.jpg)

| Einstellung | Bedeutung |
|---|---|
| **Titel** | Text in der Mitte der Statusleiste, z. B. der Name eurer Feuerwehr |
| **Logo** | Eigenes Logo (JPG, PNG, GIF oder WebP, wird quadratisch zugeschnitten). Ohne eigenes Logo erscheint das Standard-Logo |
| **Hintergrundbild** | Eines der Motive **Monitor 1–3** oder **Benutzerdefiniert** mit eigenem Bild (Zuschnitt 16:9) |
| **Ausrichtung** | **Querformat** oder **Hochformat**. Im Hochformat ordnet der Monitor die Inhalte untereinander an |
| **Nachtmodus aktiviert** | Dunklere Darstellung |

Auf Organisationsmonitoren gibt es zusätzlich **Angezeigte Standorte**: Hier wählt ihr, welche Standorte auf dem Monitor erscheinen. Ohne Auswahl werden die Einsätze aller Standorte angezeigt.

::callout{type="info"}
Mit **Hintergrund aktualisieren** in der [Statusleiste](/einsatzmonitor-web/04_bedienung#statusleiste) holt der Monitor Hintergrundbild, Logo und Töne sofort neu aus dem Portal, z. B. nachdem ihr ein neues Bild hochgeladen habt.
::
