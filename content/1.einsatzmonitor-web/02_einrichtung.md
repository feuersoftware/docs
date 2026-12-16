---
title: Einrichtung
description: EinsatzMonitor Web einrichten – Monitor im Connect Portal anlegen, Bildschirm vorbereiten und anmelden
---

::caution
**Der EinsatzMonitor Web ist noch nicht freigeschaltet und kann aktuell noch nicht genutzt werden. Der Beta-Test startet in Kürze.**
::

Die Einrichtung besteht aus drei Schritten:

1. Monitor im Connect Portal anlegen
2. Bildschirm bzw. Browser vorbereiten
3. Am Monitor anmelden

---

## Schritt 1: Monitor im Connect Portal anlegen

1. Meldet euch im [Connect Portal](https://connect.feuersoftware.com/v2/) an.
2. Wählt den **Standort**, für den der Monitor gedacht ist.
3. Öffnet in der Seitenleiste **Geräte** und dort den Reiter **Monitor**.
4. Klickt auf **Neuen Monitor erstellen**.
5. Gebt eine aussagekräftige **Beschreibung** ein, z. B. „Fahrzeughalle“ oder „Schulungsraum“, und klickt auf **Speichern**.

Die Zugangsdaten (Benutzername und Passwort) des neuen Monitors erhaltet ihr per E-Mail an eure eigene E-Mail-Adresse.

![Screenshot: Monitorliste im Connect Portal](/images/einsatzmonitor-web/portal-monitorliste.jpg)

::callout{type="info"}
Monitore eines Standorts anlegen und verwalten darf der **Standortadministrator**. Monitore für die ganze Organisation legt der **Organisationsadministrator** auf Organisationsebene unter **Geräte** an. Siehe [Rechtekonzept](/connect/20_rechtekonzept_connect).

Jeder verbundene EinsatzMonitor benötigt eine eigene Lizenz (siehe [Lizenzierung](/connect/14_lizenzierung)).
::

Einen Monitor könnt ihr auch direkt in der EinsatzApp anlegen, während ihr ihn per QR-Code verbindet (siehe [Anmeldung](/einsatzmonitor-web/03_anmeldung)).

Anschließend richtet ihr den Monitor über **Einstellungen** ein. Wie das geht, steht unter [Monitore verwalten](/einsatzmonitor-web/08_monitore_verwalten).

---

## Schritt 2: Bildschirm vorbereiten

Ihr könnt jeden Rechner verwenden, auf dem ein aktueller Browser läuft. Für den Dauerbetrieb an der Wand empfehlen wir:

- **Dauerhaftes Browserprofil:** Der Monitor merkt sich im Browser, auf welchem Gerät er läuft. Nutzt deshalb keinen Inkognito- oder privaten Modus und keine Kiosk-Software, die das Profil bei jedem Neustart löscht. Sonst gilt der Bildschirm nach jedem Neustart als neues Gerät und die Anmeldung wird blockiert (siehe [Ein Konto – ein Bildschirm](/einsatzmonitor-web/03_anmeldung#ein-konto-ein-bildschirm)).
- **Automatische Tonwiedergabe erlauben**, wenn ihr Alarmton oder Sprachausgabe nutzt (siehe unten).
- **Energiesparmodus abschalten:** Bildschirmschoner, Standby und automatisches Abschalten des Displays deaktivieren.
- **Vollbild:** Den Monitor im Vollbild bzw. Kioskmodus starten (siehe unten).
- **Autostart:** Den Browser mit `https://monitor.feuersoftware.com` beim Hochfahren automatisch starten lassen.

### Tonwiedergabe erlauben

Browser blockieren standardmäßig Töne auf Webseiten, bis jemand auf der Seite klickt. Damit Alarmton und Sprachausgabe ohne Klick funktionieren, gebt die Tonwiedergabe für `monitor.feuersoftware.com` frei:

| Browser | Einstellung |
|---|---|
| **Google Chrome** | `chrome://settings/content/sound` → `monitor.feuersoftware.com` bei **Dürfen Töne abspielen** hinzufügen |
| **Microsoft Edge** | `edge://settings/content/mediaAutoplay` → `monitor.feuersoftware.com` bei **Zulassen** hinzufügen |
| **Mozilla Firefox** | `about:preferences#privacy` → **Berechtigungen** → **Automatische Wiedergabe** → Ausnahme für `monitor.feuersoftware.com` |

Direkt nach der Anmeldung blendet der Monitor dazu einen Hinweis ein:

![Screenshot: Hinweis „Tonwiedergabe aktivieren“](/images/einsatzmonitor-web/ton-aktivieren.jpg)

::callout{type="info"}
Ist die Tonwiedergabe nicht freigegeben, reicht auch ein Klick, eine Berührung oder ein Tastendruck auf dem Monitor. Danach sind Töne bis zum nächsten Neuladen der Seite aktiv. Ein blockierter Ton wird dann nachgeholt.
::

### Vollbild und Kioskmodus

- Über das Vollbild-Symbol in der [Statusleiste](/einsatzmonitor-web/04_bedienung#statusleiste) oder mit **F11** schaltet ihr in den Vollbildmodus.
- Für den Dauerbetrieb könnt ihr Chrome bzw. Edge direkt im Kioskmodus starten, z. B.:

```bash
chrome --kiosk https://monitor.feuersoftware.com
```

---

## Schritt 3: Am Monitor anmelden

Öffnet [monitor.feuersoftware.com](https://monitor.feuersoftware.com) auf dem Bildschirm und meldet euch per **QR-Code** oder mit **Benutzername und Passwort** an. Details stehen unter [Anmeldung](/einsatzmonitor-web/03_anmeldung).

Nach der Anmeldung startet der Monitor mit dem Standby-Karussell. Im Portal wechselt der Status des Monitors auf **Wird ausgeführt**.
