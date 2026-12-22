---
title: Einsätze
description: Einsatzübersicht, Details, Protokoll und Kartenansicht im Connect Portal
---

# Einsätze

Die Einsatzverwaltung ist auf **Standort-Ebene** verfügbar. Auf **Organisations-Ebene** können Einsätze aller Standorte übergreifend eingesehen werden (sofern Einsatz-Sharing aktiviert ist).

---

## Einsatzübersicht

**Seitenleiste → Einsätze**

![Screenshot: Einsatzübersicht](/images/connect/07_einsatz_liste.png)

Die Übersicht zeigt alle Einsätze des Standorts in einer Tabelle mit:

- Startdatum und -uhrzeit
- Stichwort
- Adresse
- Status (aktiv / abgeschlossen)

### Suche und Filter
- Freitextsuche über alle Felder
- Filterung nach Zeitraum
- Filterung nach Status (Aktiv / Abgeschlossen)
- Filterung nach Standort (auf Organisationsebene)

### Kartenansicht
Über den Button **„Karte"** wechselst du zur geografischen Darstellung aller Einsätze.

---

## Einsatz anlegen (manuell)

![Screenshot: Einsatz anlegen](/images/connect/07_einsatz_anlegen.png)

1. **Seitenleiste → Einsätze → „Einsatz anlegen"**
2. Felder ausfüllen:
   - **Stichwort** (aus konfigurierten Stichwörtern wählen oder frei eingeben)
   - **Adresse** (Straße, Hausnummer, PLZ, Ort)
   - **Startzeit**
   - **Alarmgruppen** (welche Einheiten alarmiert werden)
   - **Fahrzeuge** (welche Fahrzeuge zugeordnet werden)
   - **Zusatzinformationen** (optional)
3. **„Einsatz erstellen"** klicken

Der Einsatz wird sofort in der EinsatzApp, im EinsatzManager und auf dem EinsatzMonitor angezeigt.

---

## Einsatz-Detailansicht

Einen Einsatz in der Übersicht antippen → Detailansicht mit mehreren Tabs:

![Screenshot: Einsatz-Detailansicht](/images/connect/07_einsatz_detail.png)

### Tab: Allgemein
- Stichwort, Adresse, Start- und Endzeit
- Zugeordnete Alarmgruppen und Fahrzeuge
- Personenstatus (wer kommt / wer kommt nicht)
- Karte mit Einsatzort und Fahrzeugpositionen
- Zusatzinformationen und Dynamische Felder
- Kartenformen aus dem EinsatzManager (siehe unten)

### Kartenformen

Im [EinsatzManager](/einsatzmanager/05_einsatzdetails#kartenformen-zeichnen) gezeichnete Kartenformen – z. B. Einsatzabschnitte, Bereitstellungsräume oder Sperrbereiche – werden auch auf der Karte im Tab „Allgemein" angezeigt: als Fläche, Rechteck, Kreis oder Linie in ihrer Farbe und mit ihrem Namen. Formen, die ein anderer Standort über [Einsatzdaten teilen](#einsatzdaten-teilen) bereitstellt, erscheinen **gestrichelt und blasser** und tragen zusätzlich den Namen dieses Standorts.

![Screenshot: Einsatz-Detailansicht mit Kartenformen](/images/connect/07_kartenformen.png)

Im Connect Portal werden die Formen nur angezeigt; gezeichnet und bearbeitet werden sie im EinsatzManager.

### Tab: Protokoll
Chronologisches Protokoll aller Ereignisse des Einsatzes:
- Alarmierungszeitpunkt
- Statusmeldungen der Einsatzkräfte
- Fahrzeugbewegungen
- Manuelle Einträge aus dem EinsatzManager

Das Protokoll kann nach Sichtbarkeit gefiltert werden (öffentlich / intern). Jeder Eintrag zeigt zudem seine Herkunft (EinsatzApp, ConnectPortal, EinsatzTablet, EinsatzManager oder Öffentliche Schnittstelle) – bei Einträgen aus dem EinsatzManager inklusive Benutzername.

> Ein detailliertes **Zugriffsprotokoll** (wer den Einsatz wann und wie lange angesehen hat) steht aktuell im [EinsatzManager](/einsatzmanager/05_einsatzdetails#zugriffsprotokoll) zur Verfügung.

Das Hinzufügen und Löschen von Anhängen wird automatisch protokolliert (**„Anhang hinzugefügt"** / **„Anhang gelöscht"**). Mehrere zusammen hochgeladene Dateien ergeben einen gemeinsamen Eintrag; über **„Anhang öffnen"** lässt sich der Anhang direkt aus dem Protokoll ansehen.

### Tab: Anhänge

Fotos und Dateien zum Einsatz – z. B. Einsatzfotos, Skizzen oder Dokumente.

![Screenshot: Tab „Anhänge" mit erstelltem Einsatzbericht](/images/connect/07_einsatz_anhaenge.png)

- **Hinzufügen:** Eine oder mehrere Dateien wählen, optional Beschreibung und **Standort** angeben. Der Standort wird auf einer Karte gesetzt, per **„Meinen Standort verwenden"** übernommen oder bei Fotos mit GPS-Daten automatisch ausgelesen („Aus Foto").
- **Verwalten:** Vorschau, Herunterladen, Beschreibung bearbeiten, Standort setzen/bearbeiten, [Melden](/connect/23_dateispeicher#anhang-melden), Löschen.
- **Geteilte Anhänge** aus verbundenen Einsätzen anderer Standorte/Organisationen (siehe [Einsatzdaten teilen](#einsatzdaten-teilen)) sind mit „Geteilt von {Standort}" gekennzeichnet und nicht veränderbar.
- **Erstellte Berichte:** Jeder heruntergeladene Einsatzbericht wird automatisch als PDF gespeichert und hier aufgelistet.

**Berechtigungen:** Ansehen dürfen Benutzer mit Verwaltungsrecht für Einsätze sowie Gruppen mit der Sichtbarkeit **„Einsatzanhänge"**. Hochladen und Bearbeiten erfordert das Verwaltungsrecht für Einsätze. Ohne Freigabe erscheint „Die Anhänge dieses Einsatzes sind für dich nicht freigegeben."

Im EinsatzManager werden Anhänge mit Standort zusätzlich auf der Einsatzkarte angezeigt – siehe [EinsatzManager: Anhänge & Dokumente](/einsatzmanager/11_anhaenge_und_dokumente).

---

## Einsatzbericht herunterladen

Für abgeschlossene Einsätze kann ein Einsatzbericht als PDF heruntergeladen werden. Die Seite zur Fahrzeugbesatzung enthält je Fahrzeug die im EinsatzManager eingetragene **gefahrene Strecke** und die **„Gesamtzahl Personen"**, bei aktiviertem Atemschutz mit der Zahl der PA-Träger. Hängt die Nextcloud mit den Fotos, wird der Bericht nach 30 Sekunden ohne sie erstellt (siehe [EinsatzManager: Erstellte Berichte](/einsatzmanager/11_anhaenge_und_dokumente#erstellte-berichte)). Welche Seiten/Inhalte der Bericht enthält, wird zentral in den [Organisationseinstellungen](./12_organisationseinstellungen#einsatzberichte) festgelegt.

### Berichtsabschnitte, Lagekarte und Bilddokumentation

Im Reiter **„Bericht"** lassen sich über Kacheln die gewünschten **Berichtsabschnitte** ein- oder ausschließen (Einsatzdaten, Zusätzliche Infos, Fahrzeugbesatzung, Lagemeldung, Protokoll inkl. Kategorienauswahl, Lagekarte, Bilddokumentation).

In der Kachel **„Lagekarte"** werden die [Kartenformen](#kartenformen) des Einsatzes einzeln oder über **„Alle auswählen"** ausgewählt (standardmäßig keine, maximal 50). Im PDF erscheinen sie auf einer eigenen Seite als **Karte mit Legende** – vor der Bilddokumentation. Details: [EinsatzManager: Lagekarte im Einsatzbericht](/einsatzmanager/11_anhaenge_und_dokumente#lagekarte-im-einsatzbericht)

In der Kachel **„Bilddokumentation"** können über **„Bilder auswählen"** bis zu **10 Fotos** aus den Einsatzanhängen gewählt werden. Sie erscheinen zwei pro Seite am Ende des Berichts; die Reihenfolge der Auswahl bestimmt die Reihenfolge im Bericht.

Jeder heruntergeladene Bericht wird im Tab [Anhänge](#tab-anhänge) unter „Erstellte Berichte" gespeichert.

### Vollständigkeits-Check

![Screenshot: Vollständigkeits-Check mit Statuskacheln in der Einsatz-Detailansicht](/images/connect/07_einsatzbericht_status.png)

Im Reiter **„Bericht"** der Einsatz-Detailansicht zeigt ein Statusbereich auf einen Blick, welche für den Bericht relevanten Angaben bereits vorhanden sind (grün) und welche noch fehlen (orange) – u. a.:

- Stichwort, Sachverhalt, Adresse, Melder, Kategorie, Enddatum
- Einsatzleiter, Protokollant sowie die weiteren Berichtsfelder (siehe Tabelle unten)
- Fahrzeuge ohne eingetragene Besatzungsstärke oder mit abweichender Anzahl zugeordneter Personen

Solange Pflichtangaben fehlen, erscheint zusätzlich ein Hinweisbanner mit der Schaltfläche **„Einsatzdaten vervollständigen"**.

### Erweiterte Berichtsfelder

| Feld | Beschreibung |
|---|---|
| **Einsatzleiter** | Verantwortliche Führungskraft des Einsatzes |
| **Protokollant** | Name der Person, die den Bericht erstellt |
| **Lage beim Eintreffen** | Beschreibung der vorgefundenen Situation |
| **Tätigkeit** | Durchgeführte Maßnahmen |
| **Eigentümer/Halter** | Angaben zum betroffenen Eigentümer oder Halter |
| **Geschädigter** | Angaben zur geschädigten Person |
| **Verursacher** | Angaben zum Verursacher |
| **Eingesetzte Materialien** | Übersicht der verwendeten Einsatzmittel |
| **Noch zu erledigen (nach dem Einsatz)** | Offene Nacharbeiten oder Folgemaßnahmen |
| **Bemerkungen** | Allgemeine Anmerkungen zum Einsatz |

### Assistent „Einsatzdaten vervollständigen"

Der Assistent führt Schritt für Schritt durch alle fehlenden Angaben, bevor die Berichte heruntergeladen werden:

1. **Enddatum** setzen, falls der Einsatz noch nicht abgeschlossen ist (nur bei Einsätzen ab dem 01.08.2025)
2. **Sachverhalt**, **Kategorie** und **Melder**, falls nicht bereits erfasst
3. Für jedes betroffene Fahrzeug: **Besatzungsstärke** und ggf. **namentliche Besatzung**
4. **Einsatzleiter** und **Protokollant**
5. Die restlichen Berichtsfelder aus der Tabelle oben (Lage, Tätigkeit, Schadensinformationen, Materialien, Nachbereitung & Bemerkungen)
6. Abschließender **Download-Schritt** mit allen für den Einsatz verfügbaren Dokumenten:
   - **Einsatzbericht**
   - **Benutzerrückmeldungen** – Übersicht, wer alarmiert wurde und wie reagiert wurde
   - **Verdienstausfallbescheinigung** (sofern aktiviert, siehe [Weitere Funktionen](/einsatzapp/14_weiteres#verdienstausfallbescheinigung))

Jeder Schritt außer den Downloads kann über **„Überspringen"** ausgelassen werden; die Eingaben werden direkt beim Klick auf „Weiter" gespeichert.

Alternativ steht der klassische Weg weiterhin zur Verfügung: **Einsatz öffnen → Reiter „Bericht" → „Herunterladen"**.

Die Felder sind optional – der Bericht kann auch ohne Zusatzangaben heruntergeladen werden.

---

## Einsatz bearbeiten

In der Detailansicht → **„Bearbeiten"**:
- Stichwort, Adresse und Zeiten ändern
- Alarmgruppen und Fahrzeuge hinzufügen oder entfernen
- Einsatz manuell abschließen (Endzeit setzen)

---

## Einsatz abschließen

Einsätze werden automatisch abgeschlossen, wenn die Leitstelle ein Endsignal sendet. Manuell:

1. Einsatz öffnen → **„Bearbeiten"**
2. **„Einsatz abschließen"** klicken oder Endzeit manuell eintragen
3. Speichern

> Ein automatisches Beenden nach einer konfigurierbaren Zeit ist in den Connect Organisationseinstellungen konfigurierbar.

---

## Einsatz löschen

In der Detailansicht → **„Einsatz löschen"** → Bestätigungsdialog. Gelöschte Einsätze können nicht wiederhergestellt werden.

---

## Einsatz-Sharing (Organisations-Ebene)

Wenn Einsatz-Sharing aktiviert ist, können Einsätze eines Standorts für andere Standorte der Organisation sichtbar gemacht werden. Die Konfiguration erfolgt in den [Standort-Einstellungen](./05_standorte) und den [Organisationseinstellungen](./12_organisationseinstellungen).

---

## Einsatzdaten teilen

„Einsatzdaten teilen" (auch Einsatzdatenfreigabe genannt) ermöglicht den **Echtzeit-Austausch von Einsatzinformationen zwischen verschiedenen Standorten oder Organisationen** – z. B. wenn eine Leitstelle mehrere Feuerwehren zum selben Ereignis alarmiert und die beteiligten Kräfte gegenseitig über Fahrzeuge, Besatzung, Lagemeldungen und Protokolleinträge informiert bleiben sollen, ohne dass Daten doppelt gepflegt werden müssen.

Anders als beim oben beschriebenen **Einsatz-Sharing** (reine Sichtbarkeit von Einsätzen zwischen Standorten derselben Organisation) werden hier gezielt **einzelne Datentypen** eines Einsatzes mit **frei wählbaren** Standorten oder ganzen Organisationen ausgetauscht – auch über Organisationsgrenzen hinweg.

### Voraussetzung: Gleiche Einsatznummer

Zwei Einsätze können nur miteinander verbunden werden, wenn sie:

- die **identische Einsatznummer** besitzen (i. d. R. von der Leitstelle vergeben),
- beide noch **aktiv** sind (nicht abgeschlossen),
- nicht älter als **30 Tage** sind.

Ohne Einsatznummer ist eine Freigabe nicht möglich.

> **Welche Daten fließen?** Ein Datentyp (z. B. Lagemeldungen) wird nur übertragen, wenn ihn **beide verbundenen Einsätze** unter „Freigegebene Daten" ausgewählt haben. Hat nur eine Seite einen Datentyp angehakt, wird er in keine Richtung ausgetauscht.

### Freigabe manuell einrichten

![Screenshot: Dialog „Einsatzdaten teilen" in der Einsatz-Detailansicht](/images/connect/07_einsatzdaten_teilen.png)

**Einsatz-Detailansicht → „Einsatzdaten teilen"** (Schaltfläche nur mit der Berechtigung „Einsätze verwalten" sichtbar)

| Feld | Beschreibung |
|---|---|
| **Aktiviert** | Schaltet die Freigabe für diesen Einsatz ein |
| **Ebene** | **Organisation** – nur Standorte der eigenen Organisation kommen als Ziel infrage. **Leitstelle** – zusätzlich alle Organisationen derselben Leitstelle (nur verfügbar, wenn eine Leitstellenanbindung besteht) |
| **Freigegebene Daten** | Zugewiesene Fahrzeuge, Besatzung (nur die Stärke, ohne Namen; nur zusammen mit Fahrzeugen wählbar), Lagemeldungen, Protokoll (nur von Hand geschriebene Einträge), Einsatzanhänge, Kartenformen |
| **Freigabedauer** | 1 / 2 / 6 / 12 / 24 Stunden ab Einsatzbeginn – danach endet die Freigabe automatisch |
| **Zielstandorte** | Auswahl der Standorte bzw. Organisationen, mit denen der Einsatz verbunden werden soll (Vorschlagsliste basiert auf Einsätzen mit gleicher Einsatznummer, siehe unten) |

Im Auswahlfeld für Zielstandorte schlägt Connect automatisch alle **anderen aktiven Einsätze mit derselben Einsatznummer** vor, die für die gewählte Ebene infrage kommen.

### Verbindung bestätigen (beidseitige Freigabe)

Eine Verbindung zwischen zwei Einsätzen muss von **beiden Seiten** bestätigt werden, ähnlich einer Kontaktanfrage:

1. Standort/Organisation **A** wählt im Dialog den Einsatz von Standort/Organisation **B** als Ziel aus → für A erscheint der Status **„Ausgehende Anfrage"**, für B **„Eingehende Anfrage"**.
2. Standort/Organisation **B** öffnet ebenfalls „Einsatzdaten teilen" und nimmt die eingehende Anfrage an (bzw. wählt umgekehrt A als Ziel aus).
3. Sobald beide Seiten den jeweils anderen Einsatz als Ziel eingetragen haben, wechselt der Status auf **„Verbunden"** und die freigegebenen Daten werden gegenseitig live ausgetauscht.

Der Verbindungsstatus jedes Ziels wird direkt in der Zielliste angezeigt: *Keine Verbindung*, *Eingehende Anfrage*, *Ausgehende Anfrage* oder *Verbunden*.

### Anfrage ablehnen

Eine eingehende Anfrage kann im **EinsatzManager** mit **„Nein"** abgelehnt werden. Das „Nein" wird gespeichert:

- Die Frage verschwindet auf allen Geräten, auch in älteren Versionen der Apps.
- Die anfragende Seite sieht „Möchte bei diesem Einsatz nichts austauschen" und kann für diesen Einsatz nicht erneut fragen.
- Wer abgelehnt hat, kann es sich später anders überlegen und doch austauschen.

Wie das im EinsatzManager aussieht: [EinsatzManager: Einsatzdetails – Einsatzdaten teilen](/einsatzmanager/05_einsatzdetails#einsatzdaten-teilen).

### Welche Daten bei einer Anfrage im Einsatz geteilt werden

Wird erst im Einsatz gefragt oder einer Anfrage zugestimmt, gelten **Datenarten und Höchstdauer aus der Einrichtung im Portal** (Regel des Standorts, sonst der Organisation). Das gilt auch, wenn dort „Nur von Fall zu Fall" eingerichtet ist.

### Automatische Freigabe per Vorlage

Damit nicht in jedem Einsatz gefragt werden muss, wird das Teilen einmal in den [Organisationseinstellungen → Einsatzdaten teilen](/connect/12_organisationseinstellungen#einsatzdaten-teilen) eingerichtet. Neue Einsätze mit derselben Einsatznummer werden dann automatisch verbunden.

> **Beide Seiten müssen einander auswählen.** Automatisch verbunden wird nur, wenn die Einrichtung **beider** Standorte bzw. Organisationen auf die jeweils andere Seite zeigt. Wählt nur eine Seite die andere aus, wird **nichts** verbunden. Das Ergebnis hängt nicht davon ab, wer zuerst alarmiert wird. Auch zwei gleichzeitig alarmierte Standorte werden zuverlässig verbunden.

Automatisch übernommene Einstellungen sind im Dialog entsprechend gekennzeichnet und können bei Bedarf für den einzelnen Einsatz überschrieben werden.

### Freigabe beenden

Die Freigabe endet automatisch nach Ablauf der **Freigabedauer** oder wenn der Einsatz abgeschlossen wird. Bereits ausgetauschte Daten bleiben bis zu diesem Zeitpunkt einsehbar. Eine bereits abgeschlossene Freigabe kann nicht erneut aktiviert werden; die freigegebenen Daten bzw. Zielstandorte lassen sich in diesem Fall aber weiterhin zurücksetzen.

### Im EinsatzManager

Im **EinsatzManager** zeigt die Einsatzdetailseite in Sätzen, wer noch beim selben Einsatz ist und was man voneinander sieht, und stellt offene Anfragen als Ja/Nein-Frage. Siehe [EinsatzManager: Einsatzdetails – Einsatzdaten teilen](/einsatzmanager/05_einsatzdetails#einsatzdaten-teilen).
