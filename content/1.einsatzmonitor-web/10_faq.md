---
title: Häufige Fragen
description: Häufige Fragen und Lösungen zum EinsatzMonitor Web
---

::caution
**Der EinsatzMonitor Web ist noch nicht freigeschaltet und kann aktuell noch nicht genutzt werden. Der Beta-Test startet in Kürze.**
::

## Der Monitor spielt keinen Ton ab

Browser blockieren Töne, bis jemand auf der Seite klickt. Gebt die automatische Tonwiedergabe für `monitor.feuersoftware.com` frei (siehe [Tonwiedergabe erlauben](/einsatzmonitor-web/02_einrichtung#tonwiedergabe-erlauben)) oder klickt einmal auf den Monitor. Prüft außerdem im Portal unter **Soundeinstellungen**, ob **Alarmsound abspielen** aktiviert ist und die Lautstärke passt.

## Die Sprachausgabe klingt anders als ausgewählt

Der Monitor verwendet die Stimmen, die auf dem Rechner installiert sind. Fehlt die gewählte Stimme, nimmt er die deutsche Standardstimme. Wählt eine Stimme, die auf dem Monitor-Rechner vorhanden ist.

## „Dieses Monitor-Konto ist bereits mit einem anderen Bildschirm verbunden“

Ein Konto kann nur auf einem Bildschirm gleichzeitig laufen. Löst im Portal unter **Geräte** → **Monitor** die Verbindung (**Verbindung lösen**) und meldet euch erneut an. Siehe [Ein Konto – ein Bildschirm](/einsatzmonitor-web/03_anmeldung#ein-konto-ein-bildschirm).

## Nach jedem Neustart muss ich mich neu anmelden

Der Browser verliert seine Daten beim Beenden, z. B. im Inkognito-Modus, durch eine Kiosk-Software oder durch die Einstellung „Cookies beim Beenden löschen“. Verwendet ein dauerhaftes Browserprofil (siehe [Bildschirm vorbereiten](/einsatzmonitor-web/02_einrichtung#schritt-2-bildschirm-vorbereiten)).

## Der Monitor zeigt „Keine Verbindung“

Die Live-Verbindung zu Connect ist unterbrochen. Der Monitor verbindet sich automatisch neu. Prüft die Internetverbindung des Rechners. Bleibt der Hinweis bestehen, ladet die Seite neu (**F5**).

## Ein Einsatz bleibt zu lange auf dem Bildschirm

Aktiviert im Reiter **Einsatz-Bildschirm** die Option **Anzeige säubern** und stellt ein, nach wie vielen Minuten der Monitor in den Standby zurückkehrt. Von Hand wechselt ihr mit der Schaltfläche **Standby**, die bei einer Mausbewegung erscheint.

## Ein Standby-Bildschirm wird nicht angezeigt

Bildschirme ohne Inhalt überspringt der Monitor, z. B. Unwetterwarnungen ohne aktuelle Warnung, RSS-Feed oder Weblink ohne URL. Prüft außerdem, ob der Bildschirm im Portal aktiviert ist.

## Die Weblink-Seite bleibt leer

Viele Webseiten verbieten, dass sie in andere Seiten eingebettet werden. Diese Seiten können im Weblink-Bildschirm nicht angezeigt werden. Prüft, ob die Seite einen RSS-Feed anbietet, und nutzt stattdessen den Bildschirmtyp **RSS-Feed**.

## Google Maps oder Verkehrsdaten werden nicht angezeigt

Ist Google Maps nicht verfügbar, zeigt der Monitor automatisch OpenStreetMap. Verkehrsdaten gibt es nur mit Google-Karten.

## Wie bekomme ich Updates?

Gar nicht, das passiert automatisch. Der Monitor lädt sich alle 8 Stunden neu und ist danach auf dem neuesten Stand.
