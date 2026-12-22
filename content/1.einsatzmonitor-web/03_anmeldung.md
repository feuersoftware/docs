---
title: Anmeldung
description: EinsatzMonitor Web per QR-Code oder Passwort anmelden, Verbindung lösen und abmelden
---

Öffnet auf dem Bildschirm [monitor.feuersoftware.com](https://monitor.feuersoftware.com). Ihr habt zwei Möglichkeiten zur Anmeldung:

- **Mit QR-Code anmelden** (empfohlen): Ihr verbindet den Bildschirm mit der EinsatzApp. Am Bildschirm muss kein Passwort eingegeben werden.
- **Mit Benutzername und Passwort anmelden**: mit den Zugangsdaten aus der E-Mail, die ihr beim Anlegen des Monitors erhalten habt.

![Screenshot: Anmeldeseite](/images/einsatzmonitor-web/login-start.jpg)

---

## Mit QR-Code anmelden

::callout{type="info"}
Die Anmeldung per QR-Code ist aktuell nur in der **Beta-Version der EinsatzApp** verfügbar und kommt mit einem der nächsten regulären Updates für alle. So kommt ihr an die Beta: [EinsatzApp – Betaversionen](/einsatzapp/01_produktuebersicht#betaversionen)
::

**Voraussetzung:** Ihr seid in Connect **Standortadministrator** (oder Organisationsadministrator). Nur dann erscheint in der EinsatzApp der Menüpunkt **EinsatzMonitore**.

1. Klickt auf dem Bildschirm auf **Mit QR-Code anmelden**. Der Monitor zeigt einen QR-Code und einen 4-stelligen **Bestätigungscode**.
2. Öffnet die **EinsatzApp** und geht ins **Menü** → **EinsatzMonitore** → **Monitor verbinden**.
3. Scannt den QR-Code auf dem Bildschirm.
4. Wählt, **welchen Monitor** der Bildschirm zeigen soll. Ihr könnt hier auch direkt einen **neuen Monitor** anlegen (Name und Standort bzw. Organisation).
5. Gebt den **Bestätigungscode** vom Bildschirm in der App ein.

Die App meldet **„Monitor verbunden“** und der Bildschirm meldet sich nach wenigen Sekunden an.

Die QR-Anmeldung lässt sich auch direkt öffnen: [monitor.feuersoftware.com/qr-login](https://monitor.feuersoftware.com/qr-login). Praktisch, wenn ihr den Bildschirm per Autostart oder Lesezeichen einrichtet.

![Screenshot: QR-Code-Anmeldung am Monitor](/images/einsatzmonitor-web/login-qr.jpg)

::callout{type="info"}
Der QR-Code ist **12 Minuten** gültig. Danach zeigt der Monitor „Der QR-Code ist abgelaufen.“ an. Mit **Neuen QR-Code anzeigen** erzeugt ihr einen neuen Code. Nach fünf falschen Eingaben des Bestätigungscodes wird der QR-Code ungültig.
::

::callout{type="info"}
Der Bestätigungscode stellt sicher, dass nur jemand den Bildschirm verbinden kann, der wirklich davorsteht. Ein weitergeleitetes Foto des QR-Codes reicht nicht aus.
::

---

## Mit Benutzername und Passwort anmelden

1. Klickt auf **Mit Benutzername und Passwort anmelden**.
2. Gebt **Benutzername** und **Passwort** des Monitors ein. Ihr findet beides in der E-Mail, die ihr beim Anlegen des Monitors erhalten habt.
3. Klickt auf **Anmelden**.

Habt ihr das Passwort nicht mehr, könnt ihr im Portal ein neues anfordern (**Passwort erneuern**, siehe [Monitore verwalten](/einsatzmonitor-web/08_monitore_verwalten#aktionen)).

::callout{type="info"}
Das Passwort wird nur einmal bei der Anmeldung verwendet und nicht im Browser gespeichert. Der Monitor bleibt danach dauerhaft angemeldet, auch über Neustarts des Browsers hinweg.
::

---

## Ein Konto – ein Bildschirm

Ein Monitor-Konto kann immer nur auf **einem Bildschirm** gleichzeitig angemeldet sein. Bei der Anmeldung wird das Konto an den Browser des Bildschirms gebunden.

Ist das Konto bereits mit einem anderen Bildschirm verbunden, erscheint bei der Anmeldung:

> Dieses Monitor-Konto ist bereits mit einem anderen Bildschirm verbunden.

Die Bindung wird aufgehoben, wenn:

- der Bildschirm sich über die Statusleiste **abmeldet**,
- ein Verwalter im Portal oder in der EinsatzApp **Verbindung lösen** wählt,
- das **Passwort** des Monitors im Portal **erneuert** wird oder
- der bisherige Bildschirm **einen Tag lang** nicht mehr online war.

::callout{type="warning"}
Löscht ihr die Browserdaten, tauscht ihr den Rechner oder setzt eine Kiosk-Software das Browserprofil zurück, gilt der Bildschirm als **neues Gerät**. Löst dann zuerst die Verbindung, bevor ihr euch erneut anmeldet.
::

### Verbindung lösen

So gebt ihr einen Monitor für einen anderen Bildschirm frei, z. B. nach einem Hardwaretausch:

- **Im Portal:** **Geräte** → **Monitor** → beim Monitor auf das Symbol **Verbindung lösen** klicken und bestätigen.
- **In der EinsatzApp** (aktuell nur Beta-Version): **Menü** → **EinsatzMonitore** → Monitor auswählen → **Verbindung lösen**.

Das Passwort bleibt dabei unverändert. Ein gerade verbundener Bildschirm wird sofort abgemeldet und zeigt wieder die Anmeldeseite mit dem Hinweis, dass die Verbindung beendet wurde.

::callout{type="info"}
Der bisherige EinsatzMonitor (Windows-Anwendung) läuft beim Lösen der Verbindung weiter. Abgemeldet wird nur der EinsatzMonitor Web.
::

---

## Abmelden

Klickt in der [Statusleiste](/einsatzmonitor-web/04_bedienung#statusleiste) unten links auf das Symbol **Abmelden**. Das Konto ist danach sofort für einen anderen Bildschirm frei.

---

## Meldungen bei der Anmeldung

| Meldung | Bedeutung und Lösung |
|---|---|
| **Falscher Benutzername oder Passwort** | Zugangsdaten prüfen. Im Zweifel im Portal **Passwort erneuern** |
| **… bereits mit einem anderen Bildschirm verbunden** | Das Konto ist an einem anderen Bildschirm angemeldet. **Verbindung lösen** und erneut anmelden |
| **Die Verbindung dieses Monitors wurde beendet …** | Jemand hat die Verbindung gelöst oder das Konto auf einem anderen Bildschirm angemeldet. Erneut anmelden |
| **Die Anmeldung ist nicht möglich: Der Monitor oder die Organisation ist deaktiviert.** | Den Monitor bzw. die Organisation im Portal prüfen oder den Support kontaktieren |
| **Der QR-Code ist abgelaufen.** | **Neuen QR-Code anzeigen** klicken |
| **Der QR-Code konnte nicht geladen werden.** | Internetverbindung prüfen und erneut versuchen |
