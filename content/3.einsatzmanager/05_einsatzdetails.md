---
title: Einsatzdetails
description: Die Einsatzdetailseite mit Karte, Einheitenverwaltung, Protokoll und Meldungen in Echtzeit
---

# Einsatzdetails

Die Einsatzdetailseite ist das Herzstück des EinsatzManagers. Sie vereint alle einsatzrelevanten Informationen in einer dreispaltigen Ansicht und aktualisiert sich in Echtzeit.

![Screenshot: Einsatzdetailseite in der Gesamtansicht (dreispaltig)](/images/einsatzmanager/05_details_gesamt.png)

---

## Aufbau der Seite

Die Seite ist in drei Bereiche unterteilt:

| Bereich | Inhalt |
|---|---|
| Linke Spalte | Einsatzkarte mit Fahrzeugpositionen, Kartenebenen und Anhang-Pins; Reiter „Info-Board" und „Dokumente" |
| Mittlere Spalte | Protokoll und Meldungen |
| Rechte Spalte | Zusammenfassung, Einsatzinformationen, Anhänge, zugeteilte Einheiten |

Am oberen Rand befinden sich Stichwort, Sachverhalt, Adresse, Laufzeitanzeige sowie der Alarmierungsbereich.

---

## Kopfzeile

Die Kopfzeile zeigt:
- **Stichwort** mit Hintergrundfarbe
- **Sachverhalt** (Freitext)
- **Einsatzadresse**
- **Laufzeit** (bei aktiven Einsätzen in Echtzeit)
- **Live-Status-Badge** (Verbindungsstatus)
- Schaltfläche **„Bearbeiten"** zum Öffnen der Bearbeitungsseite
- **„Ihr seht auch: …"** bzw. **„Bei diesem Einsatz"**, wenn weitere Einheiten mit derselben Einsatznummer alarmiert wurden, dazu die Zahl offener Fragen. Ein Klick öffnet die Übersicht zu [Einsatzdaten teilen](#einsatzdaten-teilen). Auf kleineren Bildschirmen erscheinen nur Symbol und Zahl.

---

## Einsatzkarte (linke Spalte)

Die interaktive Karte basiert auf OpenStreetMap und zeigt:
- **Einsatzort** als Marker
- **Fahrzeugpositionen** mit Statussymbolen (in Echtzeit aktualisiert)
- **Fahrzeugbilder als Pins** – individuelle Kartenmarkierungen pro Fahrzeug mit farblicher Umrandung entsprechend dem aktuellen Funkstatus

Wenn der Mauszeiger über einen Fahrzeug-Pin bewegt wird, erscheinen der Fahrzeugname und der Zeitstempel des letzten Positionsupdates.

![Screenshot: Einsatzkarte mit Fahrzeugmarkierungen](/images/einsatzmanager/05_details_karte.png)

### Reiter „Dokumente"

Ist am Standort eine Nextcloud verbunden, erscheint neben „Karte" und „Info-Board" der Reiter **„Dokumente"** mit der Dokumentenablage der Standort-Nextcloud (inkl. Suche und Vorschau). → [Anhänge & Dokumente – Reiter „Dokumente"](/einsatzmanager/11_anhaenge_und_dokumente#reiter-dokumente)

### Kartenebenen

Über das Ebenen-Menü können zusätzliche Informationsebenen ein- und ausgeblendet werden:

**Wasserkarte (wasserkarte.info)**

Zeigt Wasserentnahmestellen aus dem Löschwasserkataster von [wasserkarte.info](https://www.wasserkarte.info) an. Die Entnahmestellen werden rund um die Einsatzstelle geladen und mit entsprechenden Pins dargestellt. Fährt man mit der Maus über einen Pin, werden weitere Detailinformationen zu der jeweiligen Entnahmestelle geladen.

> Voraussetzung: Die Wasserkarte-Integration muss im Connect-Portal aktiviert sein.

**OSM-Ebene**

Auf Basis von OpenStreetMap-Daten können folgende Objekte eingeblendet werden, sofern sie in OSM gepflegt sind:
- Hydranten
- Wassertanks
- Saugstellen
- Wasserteiche
- Landeplätze
- Zufahrtspunkte / Rettungspunkte

**Navlog (Waldwege)**

NavLog stellt speziell für Feuerwehren detaillierte Wald- und Forstwegekarten bereit. Einsatzkräfte können damit auch abseits öffentlicher Straßen zuverlässig navigieren und geeignete Zufahrtswege für Einsatzfahrzeuge identifizieren. Besonders bei Waldbränden, Unwettereinsätzen oder vermissten Personen bietet NavLog einen entscheidenden Lage- und Zeitvorteil.

In der Karte wird eine **Legende** zu den Navlog-Kartensymbolen eingeblendet.

> Voraussetzung: Die Navlog-Schnittstelle muss im Connect-Portal aktiviert und die Zugangsdaten hinterlegt sein.

**Infrastruktur**

Im Menü **„Infrastruktur"** lassen sich zwei Gruppen von Ebenen einblenden:

- **Schienennetz** (Daten: DB InfraGO): Bahnstrecken sowie Bahnhöfe & Haltepunkte
- **Bundesweite Punkte** (Daten: BKG): Autobahnkilometer, Traumazentren, Hubschrauberlandeplätze, Flughäfen, Häfen, Haltestellen und Grenzübergänge

So seht ihr etwa bei Einsätzen auf der Autobahn oder an Bahnstrecken schnell, wo ihr euch befindet und wo der nächste Landeplatz liegt. Alle Ebenen sind zunächst ausgeschaltet und werden bei Bedarf einzeln eingeblendet.

![Screenshot: Einsatzkarte mit geöffnetem Menü „Infrastruktur" und eingeblendeten Ebenen](/images/einsatzmanager/05_infrastruktur.jpg)

### Fahrzeug auf Karte verschieben

Wenn Fahrzeuge keine Live-Position empfangen, kann die Position manuell gesetzt werden: Klicke auf die gewünschte Position auf der Karte und wähle dann **„Fahrzeug hierher bewegen"**, um das entsprechende Fahrzeug auszuwählen.

### Kartenformen zeichnen

Mit Kartenformen lassen sich Einsatzabschnitte, Bereitstellungsräume, Sperrbereiche oder Wege direkt auf der Einsatzkarte markieren. Die Formen werden in Connect gespeichert und sind für alle Betrachter des Einsatzes **sofort sichtbar** – im EinsatzManager und im [Connect Portal](/connect/07_einsaetze#kartenformen).

![Screenshot: Einsatzkarte mit Kartenformen und geöffnetem Menü „Form zeichnen"](/images/einsatzmanager/05_kartenformen.png)

**Form zeichnen:**

1. Oben rechts auf der Karte auf **„Form zeichnen"** klicken und ein Werkzeug wählen:

| Werkzeug | Bedienung |
|---|---|
| **Freihand (wird erkannt)** | Form frei zeichnen – Kreis, Rechteck, Fläche oder Linie wird automatisch erkannt |
| **Fläche** | Punkte setzen; zum Abschließen auf den ersten Punkt klicken, doppelklicken oder Enter drücken |
| **Rechteck** | Erste Ecke setzen, dann die gegenüberliegende |
| **Kreis** | Mittelpunkt setzen, dann einen Punkt auf dem Rand |
| **Linie** | Punkte setzen; zum Abschließen doppelklicken oder Enter drücken |

2. Im Dialog **„Neue Form"** festlegen:
   - **Name** (Pflichtfeld, z. B. „Abschnitt Nord") – muss innerhalb des Einsatzes eindeutig sein
   - **Farbe**
   - **Fahrzeuge** – markierte Fahrzeuge erhalten den Namen der Form sofort als Tag (siehe unten)
3. **„Speichern"** – oder **„Speichern und Benutzer informieren"**, um zusätzlich einen Eintrag im Protokoll zu erzeugen.

![Screenshot: Dialog „Neue Form" mit Name, Farbe und Fahrzeugen](/images/einsatzmanager/05_neue_form.png)

Der Name wird in der Mitte der Form in ihrer Farbe angezeigt.

> Formen können nur gezeichnet und bearbeitet werden, solange der Einsatz nicht beendet ist.

**Form bearbeiten:** Ein Klick auf eine Form (oder ihren Namen) öffnet ein Menü:

| Aktion | Beschreibung |
|---|---|
| **Fahrzeuge zuweisen** | Markierte Fahrzeuge erhalten den Tag dieses Bereichs, nicht markierte verlieren ihn |
| **Name und Farbe ändern** | Name und Farbe der Form anpassen |
| **Form ändern** | Eckpunkte ziehen; einen Zwischenpunkt ziehen fügt einen Punkt hinzu, Doppelklick entfernt ihn, der blaue Punkt verschiebt die ganze Form. Mit **„Fertig"** abschließen |
| **Löschen** | Entfernt die Form von der Karte und den zugehörigen Tag von allen damit markierten Fahrzeugen |

**Tags und Notizen an Fahrzeugen:** In der Detailansicht eines zugeteilten Fahrzeugs gibt es die Felder **„Tags"** und **„Notiz"**. Als Tag kann ein Kartenbereich oder ein eigener Begriff vergeben werden – so ist auf einen Blick sichtbar, welches Fahrzeug in welchem Abschnitt eingesetzt ist. Änderungen an Tags und Notizen sowie neu angelegte Kartenformen werden im Einsatzprotokoll vermerkt.

![Screenshot: Zugewiesene Einheiten mit Tags der Kartenbereiche](/images/einsatzmanager/05_fahrzeug_tags.png)

**Geteilte Kartenformen:** Werden über [Einsatzdaten teilen](#einsatzdaten-teilen) Kartenformen eines anderen Standorts geteilt, erscheinen diese **gestrichelt** und mit dem Standortnamen im Namen. Sie können nicht bearbeitet werden; über **„Zugeordnete Fahrzeuge anzeigen"** ist sichtbar, welche Fahrzeuge dem Bereich zugeordnet sind.

Kartenformen lassen sich außerdem als **Lagekarte** in den Einsatzbericht übernehmen → [Lagekarte im Einsatzbericht](/einsatzmanager/11_anhaenge_und_dokumente#lagekarte-im-einsatzbericht)

### Vollbildkarte

Die Karte kann über ein Steuerelement auf die gesamte Bildschirmfläche vergrößert werden.

---

## Protokoll (mittlere Spalte)

Das System dokumentiert automatisch alle Statuswechsel und Dispositionen, die von Connect empfangen werden. Zusätzlich können manuelle Einträge ergänzt werden.

![Screenshot: Protokoll mit verschiedenen Ereignistypen](/images/einsatzmanager/05_details_protokoll.png)

### Automatische Protokolleinträge

| Kategorie | Ereignisse |
|---|---|
| Einsatzdaten | Einsatz angelegt, Einsatz aktualisiert, Einsatz abgeschlossen |
| Fahrzeuge | Alarmiert, Zugewiesen, Abgerückt, Statuswechsel, Positionsupdate, Besatzungsänderung |
| Meldungen | Lagemeldung erstellt, Lagemeldung übermittelt |

### Manuelle Protokolleinträge

Zusätzlich können **freie Protokolleinträge** manuell erfasst werden, z. B. für Lagemeldungen, Führungsentscheidungen oder besondere Ereignisse. Die Eingabe erfolgt über das Textfeld am unteren Ende des Protokollbereichs.

### Protokoll filtern

Das Protokoll kann nach **Kategorien** und **Ereignistypen** gefiltert werden, um bei umfangreichen Einsätzen die Übersicht zu behalten.

### Herkunft der Protokolleinträge

Protokolleinträge zeigen zusätzlich, aus welcher Anwendung sie stammen: **EinsatzApp**, **ConnectPortal**, **EinsatzTablet**, **EinsatzManager** oder **Öffentliche Schnittstelle** (Änderungen über die öffentliche API, z. B. an der Einsatzdokumentation). Bei Einträgen aus dem EinsatzManager wird zusätzlich der Benutzername angezeigt.

### Einsatzbericht (PDF-Export)

Über den Reiter **„Bericht"** in der Einsatzdetailseite kann das Protokoll als PDF heruntergeladen werden. Welche Seiten der Bericht enthält (Einsatzdaten, ergänzende Informationen, Fahrzeugbesatzung, Lagemeldungen, Protokoll), wird zentral in den **Organisationseinstellungen im Connect-Portal** festgelegt.

Auf der Seite **Fahrzeugbesatzung** stehen je Fahrzeug auch die **gefahrene Strecke** (sofern eingetragen, siehe [Zugeteilte Einheiten](#zugeteilte-einheiten)) und die **„Gesamtzahl Personen"**. Ist Atemschutz aktiviert, steht dort zusätzlich die Zahl der PA-Träger, und auch **Fahrzeugführer** und **Maschinist** haben ein PA-Kästchen.

Liegen die Fotos der Bilddokumentation in einer Nextcloud, die gerade nicht antwortet, wird der Bericht trotzdem erstellt: Nach 30 Sekunden geht es ohne die Nextcloud weiter. Die fehlenden Fotos stehen dann im Bericht unter **„Bilder nicht verfügbar"**, und unter „Erstellte Berichte" wird in diesem Fall keine Kopie abgelegt.

Für die Protokollseite des Berichts lässt sich auswählen, welche Ereignisarten enthalten sind. Standardmäßig ausgewählt sind Änderungen der Besatzung, Anlegen, Ändern, Abbrechen und Beenden des Einsatzes, übermittelte Lagemeldungen und **manuelle Protokolleinträge**. Die Auswahl merkt sich der Browser. Eine früher gespeicherte Auswahl wurde mit dem Update einmal auf diesen Standard zurückgesetzt.

#### Vollständigkeits-Check und Assistent

Der Reiter zeigt zunächst eine Statusübersicht: Für jedes berichtsrelevante Feld sowie für jedes zugeordnete Fahrzeug ohne eingetragene Besatzung erscheint eine grüne (vorhanden) oder orange (fehlt) Kachel. Fehlen Pflichtangaben, kann über die Schaltfläche **„Einsatzdaten vervollständigen"** ein Assistent gestartet werden, der Schritt für Schritt durch alle offenen Punkte führt:

1. Enddatum (falls der Einsatz noch offen ist)
2. Einsatzleiter, Sachverhalt, Melder, Kategorie
3. Besatzung je Fahrzeug ohne vollständige Stärkeangabe
4. Protokollant sowie die erweiterten Berichtsfelder aus der Tabelle unten

Jeder Schritt kann übersprungen werden; Eingaben werden sofort gespeichert.

#### Erweiterte Berichtsfelder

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

Alle Felder sind optional – der Bericht kann auch ohne Zusatzangaben heruntergeladen werden. Die eingetragenen Werte werden gespeichert und stehen beim nächsten Öffnen wieder zur Verfügung.

Details zur Konfiguration der druckbaren Inhalte: [Connect: Organisationseinstellungen – Einsatzberichte](/connect/12_organisationseinstellungen#einsatzberichte).

> **Voraussetzung:** Der Einsatzbericht muss zuvor in den **Organisationseinstellungen im Connect-Portal** aktiviert werden. Ohne diese Aktivierung ist der Reiter nicht nutzbar.

---

## Meldungen

Im Meldungsbereich werden **Lagemeldungen** (Status Reports) erfasst und verwaltet.

| Status | Bedeutung |
|---|---|
| Offen | Meldung erstellt, noch nicht übermittelt |
| Gesendet | Meldung abgeschickt |
| Übermittelt | Empfang bestätigt |

Jede Meldung enthält Zeitstempel, Ersteller und Übermittlungshistorie.

**Lagemeldungen vom EinsatzTablet** bleiben wie im EinsatzManager geschriebene Meldungen gelb („Offen"), bis jemand sie mit **„Übermittelt"** als an die Leitstelle weitergegeben markiert. Bisher erschienen sie sofort als übermittelt. Dadurch werden auch ältere Tablet-Meldungen, die nie übermittelt wurden, jetzt als offen angezeigt.

---

## Zusammenfassung & Einsatzinformationen (rechte Spalte)

### Anhänge

Aufklappbarer Bereich für Einsatzfotos und -dateien inkl. Standort, Vorschau und gespeicherter Einsatzberichte. Anhänge mit Standort erscheinen als orange Pins auf der Einsatzkarte.

→ Ausführlich: [Anhänge & Dokumente](/einsatzmanager/11_anhaenge_und_dokumente)

### Aktive Betrachter

Anzeige, wie viele Benutzer die Einsatzseite gerade geöffnet haben. Über ein Modal können die einzelnen Benutzer eingesehen werden.

### Zugriffsprotokoll

Zusätzlich zur Live-Anzeige unter „Aktive Betrachter" lässt sich im **Zugriffsprotokoll** nachvollziehen, wer einen Einsatz **wann** und **wie lange** angesehen hat – auch rückwirkend für bereits beendete Sitzungen. Aufgerufen wird es über einen Link im Dialog „Aktive Betrachter".

- Wird eine Sitzung nicht sauber verlassen (z. B. Browser/Tab geschlossen), endet sie automatisch nach **2 Minuten Inaktivität**.
- Die Zugriffsdaten werden **90 Tage** aufbewahrt.

> **Voraussetzung:** Einsehbar ist das Zugriffsprotokoll nur für Benutzer mit der Berechtigung **„Einsätze verwalten"** (siehe [Connect: Rollen und Rechtekonzept](/connect/20_rechtekonzept_connect)).

### Einsatzinformationen

Aufklappbarer Bereich mit allen beim Anlegen erfassten Feldern:
- Stichwort, Priorität, Einsatznummer, Sachverhalt
- Adresse und Koordinaten
- Melder / Anrufer
- Zusatzinformationen (Schlüssel-Wert-Paare)
- Start-, End- und Aktualisierungszeitstempel

---

## Zugeteilte Einheiten

Dieser Bereich zeigt alle dem Einsatz zugewiesenen Fahrzeuge und Einheiten.

![Screenshot: Bereich „Zugeteilte Einheiten" mit Fahrzeugkarten](/images/einsatzmanager/05_details_einheiten.png)

Grundsätzlich werden alle Connect-Fahrzeuge automatisch geladen und stehen zur Verfügung. Für jede zugeteilte Einheit sind sichtbar:
- Fahrzeugbild
- Rufname und Beschreibung
- Aktuelle Besatzungszahl und Anzahl Atemschutzgeräteträger (AGT), z. B. „1/8 4 AGT"
- Funkstatus
- Zeitstempel der Alarmierung / Zuteilung / Abrückung

Die Liste lässt sich nach **Bereich** gruppieren, also nach den [Kartenbereichen](#kartenformen-zeichnen), denen die Fahrzeuge zugeordnet sind. Die gewählte Sortierung bleibt beim Wechsel auf eine andere Seite erhalten.

![Screenshot: Zugewiesene Einheiten, gruppiert nach Bereich](/images/einsatzmanager/05_einheiten_nach_bereich.png){style="max-width: 420px"}

### Einheit dem Einsatz zuweisen

Über den **+**-Button können weitere Fahrzeuge dem Einsatz hinzugefügt werden. Im Dropdown-Feld werden die Fahrzeuge der eigenen Organisation vorgeschlagen. Es handelt sich dabei um ein **Freitext-Feld**: Es kann auch ein beliebiger Funkrufname eingegeben werden, der dann als **temporäres Fahrzeug** zur Einsatzliste hinzugefügt wird. Dies ist insbesondere nützlich, um organisationsfremde Fahrzeuge übersichtlich im Einsatz zu erfassen und zu koordinieren.

### Besatzung & Funktionen

Ein Klick auf ein Fahrzeug in der Liste öffnet die Detailansicht. Dort können:
- **Besatzungsmitglieder** namentlich zugewiesen werden (inkl. PA-Tauglichkeit)
- **Funktionen** festgelegt werden: Maschinist, Fahrzeugführer u. a.
- die **gefahrene Strecke** des Fahrzeugs eingetragen werden. Sie erscheint im Einsatzbericht.

![Screenshot: Detailansicht eines Fahrzeugs mit dem Feld „Gefahrene Strecke"](/images/einsatzmanager/05_gefahrene_strecke.png)

Die Stärke (z. B. 1/8 4 AGT) wird im Einsatz hinterlegt und ist für alle Beteiligten sichtbar. Die namentliche Besatzung wird im **Einsatzbericht (PDF)** aufgeführt.

> **Hinweis:** Die Stärke kann für jedes am Einsatz beteiligte Fahrzeug festgelegt werden. Die namentliche Besatzung kann jedoch nur für Fahrzeuge des **eigenen Standortes** eingetragen werden. Geplant ist außerdem, dass die Stärkemeldung künftig direkt durch das Fahrzeug am EinsatzTablet eingegeben werden kann.

### Einheit beenden

Wenn eine Einheit den Einsatz beendet hat, kann sie über **„Einheit beenden"** als beendet markiert werden. Dabei wird ein Zeitstempel gesetzt. Mit **„Beenden rückgängig machen"** lässt sich das wieder zurücknehmen.

---

## Alarmierung

Im oberen Bereich der Seite befindet sich der Button **„Alarmieren"**. Dieser dient der gezielten Alarmierung von Benutzern, Alarmgruppen, Fahrzeug-Tablets oder Monitoren – z. B. für die direkte Übermittlung eines Einsatzauftrags an ein Fahrzeug.

Standardmäßig wird der Einsatz nach der im Connect-Portal hinterlegten **AAO (Alarm- und Ausrückeordnung)** alarmiert. Dabei greifen die konfigurierten AAO- bzw. Dyn.-AAO-Regeln. Wird der AAO-Haken entfernt, stehen weitere Möglichkeiten zur individuellen Alarmierung zur Verfügung:
- **Alarmgruppen** gezielt alarmieren
- **Einzelne Fahrzeuge** direkt alarmieren
- **Informationen** (ohne Alarmsignal) übermitteln

> **Hinweis:** Diese Funktion befindet sich derzeit noch in Entwicklung und ist noch nicht vollumfänglich aktiv.

---

## Einsatzdaten teilen

Wurden weitere Einheiten mit derselben Einsatznummer alarmiert, zeigt die Einsatzdetailseite, wer noch beim Einsatz ist und was ihr voneinander seht. Ausgetauscht werden können Fahrzeuge, Besatzungsstärke, Lagemeldungen, Protokolleinträge, Anhänge und Kartenbereiche, live und ohne Neuladen.

Im Einsatz wird nichts eingestellt: Welche Daten wie lange geteilt werden, kommt aus der Einrichtung im Portal unter [Organisationseinstellungen → Einsatzdaten teilen](/connect/12_organisationseinstellungen#einsatzdaten-teilen). Namen der Besatzung werden nie geteilt.

### Kopfzeile

In der Kopfzeile steht **„Ihr seht auch: …"** mit den Standorten, mit denen ihr gerade austauscht. Solange ihr mit niemandem austauscht, steht dort **„Bei diesem Einsatz"**. Daneben erscheint die Zahl offener Fragen. Ein Klick öffnet die Übersicht **„Bei diesem Einsatz"**.

### Offene Fragen

Fragt eine andere Einheit, ob ihr Einsatzdaten austauschen wollt, erscheint die Frage als kleine Karte in der rechten Spalte: **„… fragt, ob ihr gegenseitig … sehen wollt."** mit den Schaltflächen **„Ja, austauschen"** und **„Nein"**. Die Antwort gilt nur für diesen Einsatz. Gibt es keine offenen Fragen, zeigt die rechte Spalte dazu nichts an.

Ein **„Nein"** wird gespeichert: Die Frage verschwindet auf allen Geräten, und die andere Einheit kann bei diesem Einsatz nicht erneut fragen. Mit „Doch austauschen" lässt sich das Nein später zurücknehmen.

### Übersicht „Bei diesem Einsatz"

Die Übersicht hinter der Kopfzeile listet die Einheiten, die ebenfalls mit dieser Einsatznummer alarmiert wurden, jeweils mit einem Satz zum Stand und höchstens einer Aktion:

| Stand | Anzeige | Aktion |
|---|---|---|
| Ihr tauscht aus | „Ihr seht gegenseitig …" (bei automatischem Teilen mit dem Zusatz „Automatisch, wie im Portal eingerichtet") | **„Nicht mehr austauschen"** (unter „Mehr") |
| Die andere Einheit fragt | „… fragt, ob ihr gegenseitig … sehen wollt." | **„Ja, austauschen"** oder **„Nein"** |
| Ihr habt gefragt | „Wartet auf Antwort von …" | **„Zurückziehen"** |
| Ihr habt abgelehnt | „Ihr habt um … Nein gesagt." | **„Doch austauschen"** |
| Die andere Einheit hat abgelehnt | „Möchte bei diesem Einsatz nichts austauschen." | – |
| Kein Austausch | „Ihr seht nichts von …" | **„… fragen"** |

::callout{type="info"}
Standorte der **eigenen Organisation** stehen immer in der Liste und lassen sich direkt fragen. Einheiten **anderer Organisationen** erscheinen erst, wenn zwischen euch schon etwas läuft: eine Anfrage, ein Austausch oder ein Nein. Andere Organisationen bindet ihr über die Regeln im Portal oder über „Für diesen Einsatz ändern" ein.
::

Statt Bestätigungsdialogen erscheint nach jeder Aktion unten links ein Hinweis mit **„Rückgängig"**.

### Was andere von euch sehen

Unter der Liste nennt **„Was andere von euch sehen"** die Datenarten, die ihr teilt. Über **„Für diesen Einsatz ändern"** öffnet sich der Dialog, in dem sich Daten und Ziele nur für diesen Einsatz anpassen lassen. Nach Einsatzende zeigt die Übersicht nur noch diesen Bereich, z. B. um geteilte Daten zurückzusetzen.

### Geteilte Inhalte

Fahrzeuge, zugeteilte Einheiten, Anhänge, Kartenbereiche, Protokolleinträge und Lagemeldungen von anderen Einheiten tragen das Kennzeichen **„von {Standort}"**. Wird das Teilen eingerichtet, angenommen, geändert oder beendet, aktualisiert sich die Seite automatisch und es erscheint kurz der Hinweis **„Geteilte Einsatzdaten aktualisiert"**.

Freigabekriterien (gleiche Einsatznummer, beide Seiten wählen einander aus) sind beschrieben unter [Connect: Einsätze – Einsatzdaten teilen](/connect/07_einsaetze#einsatzdaten-teilen).

---

## Echtzeit-Aktualisierung

Alle Bereiche der Einsatzdetailseite werden bei eingehenden Ereignissen automatisch aktualisiert:
- Neue Protokolleinträge erscheinen sofort
- Fahrzeugpositionen und -status werden live nachgeführt
- Zugeteilte Einheiten aktualisieren sich bei Statusänderungen
- Kartenformen anderer Benutzer erscheinen sofort auf der Karte
- Änderungen an der Einsatz-Freigabe werden ohne Neuladen übernommen
