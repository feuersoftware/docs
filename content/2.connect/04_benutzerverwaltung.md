---
title: Benutzerverwaltung
description: Benutzer einladen und verwalten, Rollen und Gruppen vergeben, Funktionen und Mailing-Listen im Connect Portal
---

# Benutzerverwaltung

Die Benutzerverwaltung ist sowohl auf **Organisations-Ebene** als auch auf **Standort-Ebene** verfügbar. Auf Organisationsebene werden alle Benutzer der gesamten Organisation verwaltet, auf Standortebene nur die Benutzer des jeweiligen Standorts.

---

## Benutzerübersicht

**Seitenleiste → Benutzer**

![Screenshot: Benutzerübersicht](/images/connect/04_benutzer_uebersicht.png)

Die Übersicht zeigt alle Benutzer in einer durchsuchbaren Tabelle:

- Name, E-Mail-Adresse
- Zugewiesene Rollen
- Zugehörige Gruppen
- Gerätestatus und Spalte **„Geräte"** mit der Anzahl der registrierten Alarmgeräte

Über die Suche können Benutzer nach Name oder E-Mail gefiltert werden.

---

## Benutzer einladen

![Screenshot: Benutzer einladen](/images/connect/04_benutzer_einladen.png)

1. **Seitenleiste → Benutzer → „Benutzer einladen"**
2. E-Mail-Adresse eingeben
3. Optional: Rolle und Gruppe direkt bei der Einladung zuweisen
4. **„Einladen"** klicken

Der Benutzer erhält eine E-Mail mit einem Einladungslink. Nach dem Klick auf den Link wird das Konto aktiviert und ein Passwort gesetzt.

> Wenn die Benutzerverifizierung in den Organisationseinstellungen aktiviert ist, muss der Benutzer seine E-Mail-Adresse zusätzlich bestätigen.

---

## Benutzer per CSV importieren

Mehrere Benutzer können auf einmal per CSV-Datei importiert werden.

**Seitenleiste → Benutzer → „Benutzer importieren"**

### Anforderungen an die CSV-Datei

Die CSV-Datei muss folgende Spalten enthalten:

| Spaltenname | Beschreibung |
|---|---|
| `FirstName` | Vorname des Benutzers |
| `LastName` | Nachname des Benutzers |
| `Email` | E-Mail-Adresse des Benutzers |
| `Site` | Standortname *(nur auf Organisationsebene, muss exakt mit dem vorhandenen Standort übereinstimmen)* |

Auf **Standortebene** sind nur `FirstName`, `LastName` und `Email` erforderlich – die Benutzer werden automatisch dem aktuellen Standort zugeordnet. Auf **Organisationsebene** ist zusätzlich `Site` Pflichtfeld.

Optional kann die Datei diese Spalte enthalten:

| Spaltenname | Beschreibung |
|---|---|
| `PagerIssi` | ISSI des TETRA-Pagers. Wird als **TETRA-Pager-Nummer** im Benutzerprofil gespeichert, z. B. für die Alarmierung über TETRA. Leere Felder sind erlaubt |

Beispiel:

```text
FirstName;LastName;Email;PagerIssi
Max;Mustermann;max.mustermann@example.com;1234567
Erika;Musterfrau;erika.musterfrau@example.com;
```

### Importvorgang

1. CSV-Datei auswählen – das System prüft die Datei vorab und zeigt eventuelle Fehler an
2. Vorschau bestätigen: Anzahl der zu importierenden Benutzer wird angezeigt
3. **„Import starten"** klicken
4. Der Fortschritt wird live angezeigt (verarbeitet / erfolgreich / fehlgeschlagen)
5. Einzelne fehlgeschlagene Einträge können über **„Wiederholen"** erneut versucht werden

> **Hinweis:** Per CSV importierte Benutzer können ausschließlich das **neue Connect Portal** und die **neue EinsatzApp** verwenden. Ältere App-Versionen werden nicht unterstützt.

---

## Einladungen erneut senden

Benutzer, die ihre Einladungsmail nicht erhalten oder den Link nicht mehr haben, können erneut eingeladen werden.

**Seitenleiste → Benutzer → „Einladungen erneut senden"**

Diese Aktion sendet an alle Benutzer mit dem Status **„Eingeladen"** (d. h. die Einladung wurde noch nicht angenommen) eine neue Einladungsmail. Der Vorgang läuft mit Fortschrittsanzeige und kann pausiert und fortgesetzt werden. Einzelne fehlgeschlagene Einträge können wiederholt werden.

---

## Benutzer bearbeiten

Benutzer in der Liste antippen → **„Bearbeiten"**. Die Detailansicht hat mehrere Tabs:

![Screenshot: Benutzer bearbeiten](/images/connect/04_benutzer_bearbeiten.png)

### Tab: Allgemein

![Screenshot: Benutzer – Tab Allgemein](/images/connect/04_benutzer_tab_allgemein.png)

- Name, E-Mail, Profilbild
- **Personalnummer** – z. B. für den [Dienstausweis](/connect/12_organisationseinstellungen#dienstausweis) (Platzhalter `{StaffNumber}`). Ist die Personalnummer bereits bei einem anderen Benutzer der Organisation hinterlegt, erscheint der Hinweis **„Personalnummer bereits vergeben"**; das Speichern ist trotzdem möglich. Die Personalnummer wird auch im eigenen Profil angezeigt, kann dort aber nur von Benutzern mit der Berechtigung zur Benutzerverwaltung geändert werden.
- Zwei-Faktor-Authentifizierung zurücksetzen

### Tab: Geräte

![Screenshot: Benutzer – Tab Geräte](/images/connect/04_benutzer_tab_geraete.png)

- Übersicht aller verbundenen Geräte (EinsatzApp und PartnerApp). Die Spalte **„Letzter App-Start"** zeigt, wann die App auf dem Gerät zuletzt gestartet wurde.
- Geräte können hier entfernt werden. Beim Entfernen eines EinsatzApp-Geräts wird auch dessen Anmeldung beendet. Ab EinsatzApp-Version **2026.12.6** meldet sich die App auf dem Gerät dann ab, statt sich beim nächsten Start neu zu registrieren. Ältere App-Versionen können bis zu 7 Tage angemeldet bleiben.

### Tab: Rollen

![Screenshot: Benutzer – Tab Rollen](/images/connect/04_benutzer_tab_rollen.png)

- Rollen auf Organisations- oder Standortebene zuweisen und entziehen

### Tab: Gruppen

![Screenshot: Benutzer – Tab Gruppen](/images/connect/04_benutzer_tab_gruppen.png)

- Benutzer Gruppen zuordnen oder entfernen

### Tab: Benachrichtigungen

![Screenshot: Benutzer – Tab Benachrichtigungen](/images/connect/04_benutzer_tab_benachrichtigungen.png)

- Einstellen, welche Push-Benachrichtigungen der Benutzer erhält

### Tab: Alarmgruppen

![Screenshot: Benutzer – Tab Alarmgruppen](/images/connect/04_benutzer_tab_alarmgruppen.png)

- Benutzer Alarmgruppen zuordnen

---

## Benutzer deaktivieren / löschen

In der Benutzer-Detailansicht kann ein Konto deaktiviert oder dauerhaft gelöscht werden. Deaktivierte Benutzer können sich nicht mehr anmelden, bleiben aber in der Datenbank erhalten.

---

## Rollen

**Seitenleiste → Rollen**

![Screenshot: Rollen-Übersicht](/images/connect/04_rollen.png)

Rollen definieren, welche Bereiche und Aktionen ein Benutzer im Connect Portal nutzen darf. Die Rollen sind fest vorgegeben und können nicht verändert oder gelöscht werden. Eigene Rollen können nicht erstellt werden.

### Rollen auf Organisationsebene

| Rolle | Beschreibung |
|---|---|
| **Organisationsadministrator** | Vollzugriff auf alle Einstellungen der Organisation |
| **Organisation News-Administrator** | Kann News auf Organisationsebene erstellen und verwalten; liest Organisationskalender und Organisations-Mailinglisten |
| **Organisation Kalender-Administrator** | Kann Kalender und Termine auf Organisationsebene verwalten; liest Organisations-News |
| **Organisation Termin-Administrator** | Kann Termine auf Organisationsebene erstellen und verwalten; liest Organisationskalender und -News |

### Rollen auf Standortebene

| Rolle | Beschreibung |
|---|---|
| **Standortadministrator** | Vollzugriff auf den Standort, u. a. Standorteinstellungen, Schnittstellen, Alarmmonitore und Geräte (inkl. Fernsteuerung des EinsatzMonitors per EinsatzApp), Einsätze, Verfügbarkeitsalarm und Ereignisprotokoll |
| **Benutzeradministrator** | Verwaltet Benutzer (einladen, importieren, bearbeiten, löschen), Alarmgruppen, Gruppen, Standort-Mailinglisten und vergibt Standortrollen an Mitglieder – auch die Rolle Standortadministrator |
| **Gerätewart** | Verwaltet Fahrzeuge (anlegen, bearbeiten, löschen), schaltet EinsatzTablets/Fahrzeug-App frei, pflegt GPS-Tracker, CVM-Module und Fahrzeugeigenschaften und bearbeitet Mängelmeldungen |
| **Moderator** | Erstellt News, pflegt das Info-Board, trägt Termine ein, ändert Fahrzeugverfügbarkeit und Fahrzeugbild und kann Benutzer einladen (nicht bearbeiten) |
| **Standort News-Administrator** | Kann News auf Standortebene erstellen und verwalten |
| **Standort Kalender-Administrator** | Kann Kalender und Termine auf Standortebene verwalten |
| **Standort Termin-Administrator** | Kann Termine auf Standortebene erstellen und verwalten |
| **EinsatzManager** | Berechtigt zur Anmeldung am [EinsatzManager](/einsatzmanager/02_zugang_und_anmeldung) für diesen Standort; im Portal keine zusätzlichen Rechte |

Jedes Standortmitglied ist automatisch **Standardbenutzer** und kann damit News, Kalender, Termine, Info-Board, Benutzer, Einsätze und Fahrzeuge des Standorts lesen sowie Mängelmeldungen erstellen.

Werden mehrere Rollen zugewiesen, werden die Rechte addiert. Eine vollständige Übersicht aller Berechtigungen je Rolle findet sich im [Rechtekonzept](./20_rechtekonzept_connect).

---

## Gruppen

**Seitenleiste → Benutzer → Gruppen**

![Screenshot: Gruppen-Übersicht](/images/connect/04_gruppen.png)

Gruppen fassen Benutzer zusammen und steuern, welche Einsatzdetails in der EinsatzApp sichtbar sind. Sie können außerdem in Alarmgruppen und Mailing-Listen referenziert werden.

> **Hinweis:** Gruppen können sowohl auf **Standortebene** als auch auf **Organisationsebene** angelegt werden. Standortgruppen gelten nur für den jeweiligen Standort, Organisationsgruppen stehen organisationsweit zur Verfügung.

### Gruppe erstellen

**„Neu"** klicken und einen aussagekräftigen Namen vergeben. Eine Gruppe hat vier Konfigurationsbereiche:

#### Sichtbarkeit

Legt fest, welche Einsatzdetails Mitglieder dieser Gruppe in der EinsatzApp und im Connect Portal sehen dürfen. Nicht aktivierte Felder werden ausgeblendet.

| Feld | Beschreibung |
|---|---|
| **Stichwort** | Einsatzstichwort |
| **Sachverhalt** | Sachverhaltsfeld in den Einsatzdetails |
| **Adresse** | Straße, Hausnummer, PLZ, Ort, Koordinaten |
| **Kategorie** | Einsatzkategorie (z. B. Feuer, Hilfeleistung) inkl. farblicher Markierung |
| **Zusatzfelder** | Dynamische Zusatzfelder (z. B. Gebäude, Hinweise, Sondersignal) |
| **Lagemeldungen** | Lagemeldungen zum Einsatz – standardmäßig deaktiviert, empfohlen nur für Führungskräfte |
| **Meldender** | Name und Telefonnummer des Meldenden – empfohlen einzuschränken (sensible Daten) |
| **Zusätzliche Informationen** | Inhalte aus Dynamischen Zusatzinfos |
| **RIC** | RIC-Feld (enthält in der Regel ausrückende Fahrzeuge) |
| **Einsatzberichte** | Einsatzberichte zum Einsatz |

#### Funktionen

Benutzer werden **dynamisch** anhand ihrer Funktion in die Gruppe aufgenommen (z. B. alle Gruppenführer). Die Mitglieder werden automatisch und fortlaufend aktualisiert, wenn sich Funktionen ändern.

#### Benutzer

Benutzer werden **statisch** und explizit zur Gruppe hinzugefügt. Sinnvoll wenn eine Filterung über Funktionen nicht ausreicht. Wird nichts ausgewählt, werden alle Benutzer der Gruppe zugeordnet.

#### Monitore

Schränkt die Sichtbarkeit auf bestimmte EinsatzMonitore ein – z. B. um Kalender nur auf ausgewählten Monitoren anzuzeigen. Wird nichts ausgewählt, sind alle Monitore eingeschlossen. Monitore werden ohnehin nur Administratoren angezeigt.

---

> **Hinweis:** Die Rechte eines Benutzers sind immer die **Summe aller Gruppen**, in denen er Mitglied ist. Ist ein Benutzer in einer Gruppe ohne Sichtbarkeit für Lagemeldungen und gleichzeitig in einer Gruppe mit voller Sichtbarkeit, kann er alles sehen.

---

## Funktionen

**Seitenleiste → Funktionen** *(nur Organisations-Ebene)*

![Screenshot: Funktionen](/images/connect/04_funktionen.png)

Funktionen sind Bezeichnungen für Positionen innerhalb der Organisation (z. B. Gruppenführer, Atemschutzgeräteträger). Sie können Benutzern zugewiesen werden und dienen der Darstellung im EinsatzManager.

---

## Mailing-Listen

**Seitenleiste → Mailing-Listen**

![Screenshot: Mailing-Listen](/images/connect/04_mailing_listen.png)

Mailing-Listen sind E-Mail-Verteilerlisten, z. B. für Mängelmeldungen oder Benachrichtigungen.

- Listen anlegen und benennen
- Benutzer oder Gruppen als Empfänger hinterlegen
- Mailing-Listen können in den Standorteinstellungen als Empfänger für Mängelmeldungen eingetragen werden

**Sichtbarkeit:** Organisations-Mailinglisten können neben Organisationsadministratoren auch Benutzer mit der Berechtigung **„Organisations-News verwalten"** einsehen. Standort-Mailinglisten sind für alle Mitglieder des Standorts einsehbar; zum Anlegen, Bearbeiten oder Löschen ist weiterhin eine Rolle mit Benutzerverwaltungs-Berechtigung nötig (z. B. Standortadministrator, Benutzeradministrator).

---

## Geräte-Accounts

**Seitenleiste → Geräte**

Hier werden speziell konfigurierte Accounts für den **EinsatzMonitor** verwaltet. Diese Accounts sind für den Dauerbetrieb auf einem festen Anzeigegerät in der Fahrzeughalle vorgesehen und haben eingeschränkte Berechtigungen.

![Screenshot: Geräte-Accounts](/images/connect/04_geraete_accounts.png)

---

## Mitgliedschaft in mehreren Standorten oder Organisationen

### Mehrere Standorte innerhalb einer Organisation

Ein Benutzer kann an beliebig vielen Standorten der gleichen Organisation berechtigt werden. Ein Administrator wählt dazu in den Benutzereinstellungen die entsprechenden Standorte aus.

Kalender, Einsatzhistorie und weitere standortspezifische Ansichten werden in der EinsatzApp zusammengefasst. Die Verfügbarkeit gilt für alle Standorte gleich – eine getrennte Verfügbarkeit pro Standort innerhalb derselben Organisation ist nicht möglich.

### Mitglied in mehreren Organisationen (Multi-Orga)

Einsatzkräfte mit Doppelmitgliedschaft in zwei voneinander getrennten Organisationen (z. B. Feuerwehr Offenbach und Feuerwehr Fulda) können in der EinsatzApp beide Accounts gleichzeitig eingeloggt haben.

Der Benutzer muss in beiden Organisationen per E-Mail eingeladen werden.

> **Wichtig:** Eine E-Mail-Adresse kann immer nur einer Organisation zugeordnet sein. Es werden daher **zwei verschiedene E-Mail-Adressen** benötigt.

> **Tipp für Gmail-Nutzer:** Durch Hinzufügen eines Pluszeichens und eines Schlagworts können quasi beliebig viele Adressen mit demselben Account genutzt werden – z. B. `VornameNachname+Feuerwehr1@gmail.com`. Alle E-Mails landen im gleichen Postfach, für die Registrierung in FeuerSoftware gelten sie als unterschiedliche Adressen.

**Zweiten Account in der EinsatzApp hinzufügen:**

1. In der EinsatzApp → **Seitliches Menü öffnen**
2. **Konto hinzufügen"** klicken
3. Mit dem zweiten Account anmelden

Nach dem Login werden beide Profile in der Profilübersicht angezeigt.


