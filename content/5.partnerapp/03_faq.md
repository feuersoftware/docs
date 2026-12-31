---
title: Häufige Fragen
description: Antworten auf häufige Fragen zur PartnerApp
---

# Häufige Fragen

## Wann genau wird der Partner benachrichtigt?

Die Benachrichtigung wird ausgelöst, sobald die Einsatzkraft in der **EinsatzApp auf einen Alarm reagiert** – also zusagt, absagt oder „später" auswählt. Der bloße Eingang eines Alarms löst noch keine Benachrichtigung aus.

---

## Welche Einsatzdetails sieht der Partner?

Keine. Die PartnerApp zeigt ausschließlich den **Status der Einsatzkraft** (z. B. „Einsatz bestätigt"). Einsatzadresse, Stichwort und andere operative Daten werden bewusst nicht übermittelt.

---

## Muss die PartnerApp geöffnet sein, damit Benachrichtigungen ankommen?

Nein. Die Benachrichtigungen werden über Firebase Cloud Messaging (FCM) zugestellt und kommen auch an, wenn die App im Hintergrund läuft oder das Gerät gesperrt ist.

---

## Kann ein Partner mehrere Einsatzkräfte verfolgen?

Ja. Die PartnerApp unterstützt mehrere verbundene Einsatzkräfte gleichzeitig. Jede Verbindung wird separat in der Liste angezeigt und muss einzeln per QR-Code eingerichtet werden.

---

## Muss der Partnermodus in Connect aktiviert sein?

Ja. Ein **Organisations-Administrator** muss den Partnermodus im Connect Portal freischalten:

**Connect Portal → Organisations-Ebene → Organisationseinstellungen → Allgemein → „Partnermodus aktiviert"**

Ohne diese Aktivierung ist „Partner verbinden“ in der EinsatzApp ausgegraut.

---

## Die Einsatzkraft ist in zwei Organisationen – wie wird das gehandhabt?

Für jede Organisation muss die Verbindung separat eingerichtet werden. Der Partner zeigt dafür jeweils einen QR-Code in der PartnerApp an, den die Einsatzkraft in der EinsatzApp unter „Partner verbinden“ scannt, während die jeweilige Organisation aktiv ist.

---

## Wie lange ist eine Verbindung gültig?

Jede Verbindung hat ein Ablaufdatum, das in der PartnerApp unter dem jeweiligen Partner angezeigt wird („Verbunden bis…"). Läuft die Verbindung ab, muss sie neu per QR-Code eingerichtet werden.

---

## Was passiert, wenn der QR-Code beim Scannen nicht funktioniert?

Falls der QR-Code abgelaufen ist, einfach in der PartnerApp einen neuen anzeigen lassen. Außerdem Internetverbindung, Kameraberechtigung in der EinsatzApp und den aktivierten Partnermodus prüfen.
