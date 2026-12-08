---
title: Organisationseinstellungen
description: Zentrale Einstellungen der Organisation im Connect Portal – Allgemein, Lizenzen, Einsätze, HelferApp und Datenlöschung
---

# Organisationseinstellungen

Die Organisationseinstellungen sind ausschließlich auf **Organisations-Ebene** verfügbar und erfordern Administrator-Berechtigungen. Hier werden die grundlegenden Parameter der gesamten Organisation konfiguriert.

**Seitenleiste (Organisations-Ebene) → Organisationseinstellungen**

---

## Allgemein

![Screenshot: Organisationseinstellungen – Allgemein](/images/connect/12_org_allgemein.png)

| Einstellung | Beschreibung |
|---|---|
| **Organisations-Name** | Der angezeigte Name der Organisation |
| **Sprache** | Standard-Sprache des Portals (Deutsch / Englisch) |
| **Leitstellen-Name** | Name der zuständigen Leitstelle (wird in der App angezeigt) |
| **Standard-Verfügbarkeit** | Welcher Verfügbarkeitsstatus beim ersten Login eines Nutzers voreingestellt ist |
| **Land (Unwetterwarnungen)** | Land, aus dem die Unwetterwarnungen kommen. Aktuell steht nur **Deutschland (Deutscher Wetterdienst)** zur Auswahl |
| **Unwetterregion** | Geografische Region für die Unwetterwarnung |
| **Partner-Modus** | Ob die PartnerApp für diese Organisation aktiviert ist |

Welche Datenquellen Connect für Unwetterwarnungen nutzt, steht im Portal im Impressum unter **„Datenquellen Unwetterwarnungen"**.

### Organisation löschen

Am Ende der Seite **Allgemein** lässt sich die gesamte Organisation mit allen zugehörigen Daten dauerhaft löschen. Zur Bestätigung muss der Name der Organisation eingegeben werden. Der Vorgang ist **nicht umkehrbar**; eine gelöschte Organisation lässt sich nicht wiederherstellen.

---

## Dienstausweis

**Organisationseinstellungen → Dienstausweis**

Der digitale Dienstausweis zeigt den Mitgliedern der Organisation in der **EinsatzApp** einen persönlichen Ausweis – mit Profilbild, Name, Organisation und Personalnummer sowie wahlweise einem Barcode, einem QR-Code und der FeuerSoftware-Verifizierung. Auf dieser Seite legst du fest, welche Angaben und Codes der Ausweis enthält. Details zur Nutzung in der App: [EinsatzApp: Weitere Funktionen – Dienstausweis](/einsatzapp/14_weiteres#dienstausweis).

> **Hinweis:** Der neue Dienstausweis mit Profilbild, Barcode, QR-Code und Personalnummer ist aktuell nur in der **Beta-Version der EinsatzApp** enthalten und wird mit dem nächsten regulären Update für alle verfügbar. So kommt ihr an die Beta: [EinsatzApp – Betaversionen](/einsatzapp/01_produktuebersicht#betaversionen)

![Screenshot: Organisationseinstellungen – Dienstausweis](/images/connect/12_org_dienstausweis.png)

| Einstellung | Beschreibung |
|---|---|
| **Aktiviert** | Schaltet den Dienstausweis für alle Mitglieder der Organisation frei |
| **Profilbild anzeigen** | Zeigt das Profilbild des Mitglieds auf dem Ausweis |
| **Profilbild erforderlich** | Nur Benutzer mit Profilbild können den Dienstausweis öffnen. Ohne Profilbild werden sie in der App aufgefordert, eines hochzuladen |
| **FeuerSoftware-Verifizierung (QR-Code)** | Ein zeitlich begrenzt gültiger QR-Code, über den Dritte die Person und ihre Organisation prüfen können (siehe unten) |
| **Barcode** | Zeigt zusätzlich einen Barcode, z. B. für Zutrittssysteme, Tankkarten oder Ausleihsysteme |
| **Barcode-Typ** | Format des Barcodes (siehe Tabelle unten) |
| **Inhalt des Barcodes** | Inhalt mit Platzhaltern, z. B. `{StaffNumber}`. Ist der Inhalt für einen Benutzer leer oder lässt er sich nicht in den gewählten Barcode umwandeln, wird für ihn kein Barcode angezeigt |
| **QR-Code** | Zeigt zusätzlich einen QR-Code mit frei festgelegtem Inhalt |
| **Inhalt des QR-Codes** | Inhalt mit Platzhaltern, z. B. `{FirstName} {LastName} {StaffNumber}` |

Änderungen mit **„Änderungen speichern"** übernehmen.

### Platzhalter

In den Inhalten von Barcode und QR-Code können folgende Platzhalter verwendet werden. Sie werden für jedes Mitglied durch dessen Daten ersetzt:

| Platzhalter | Wird ersetzt durch |
|---|---|
| `{FirstName}` | Vorname |
| `{LastName}` | Nachname |
| `{StaffNumber}` | Personalnummer (wird in der [Benutzerverwaltung](/connect/04_benutzerverwaltung#tab-allgemein) gepflegt) |

**Beispiel:** Barcode-Typ „Code 128" mit dem Inhalt `FW-{StaffNumber}` ergibt für ein Mitglied mit der Personalnummer 4711 den Barcode „FW-4711".

### Barcode-Typen

| Barcode-Typ | Erlaubter Inhalt |
|---|---|
| **Code 128** | Buchstaben, Ziffern und Sonderzeichen – für die meisten Inhalte geeignet |
| **Code 39** | Großbuchstaben, Ziffern sowie die Zeichen `- . $ / + %` und Leerzeichen |
| **Interleaved 2 of 5 (I 2/5)** | Nur Ziffern, in gerader Anzahl |
| **EAN-128 (GS1-128)** | Inhalt im GS1-Format mit Application Identifiers, z. B. `(01)12345678901231` |
| **EAN-13** | Nur Ziffern: 12 Ziffern (Prüfziffer wird ergänzt) oder 13 Ziffern |
| **EAN-8** | Nur Ziffern: 7 Ziffern (Prüfziffer wird ergänzt) oder 8 Ziffern |
| **UPC-A** | Nur Ziffern: 11 Ziffern (Prüfziffer wird ergänzt) oder 12 Ziffern |
| **UPC-E** | Nur Ziffern: 7 oder 8 Ziffern, beginnend mit 0 oder 1 |
| **Codabar** | Ziffern und die Zeichen `- $ : / . +`, optional mit den Start-/Stopp-Zeichen A bis D |

> **Tipp:** Welcher Barcode-Typ benötigt wird, gibt in der Regel das System vor, das den Code lesen soll (z. B. Zutrittskontrolle oder Tankstelle).

### FeuerSoftware-Verifizierung

Mit der Verifizierung können sich Mitglieder – z. B. bei örtlichen Einrichtungen wie Schwimmbädern für vergünstigte Eintritte – als aktive Einsatzkraft der Organisation ausweisen. Der QR-Code verweist auf eine öffentliche Prüfseite im Connect Portal, die beim Scannen Name und Organisation der Einsatzkraft anzeigt (oder einen Fehler, falls der Code ungültig oder abgelaufen ist). Ein einzelner Code ist **15 Minuten** gültig.

> Die Verifizierung steht aus regulatorischen Gründen nur Organisationen mit einer regulären (bezahlten) Lizenz zur Verfügung. Während der kostenlosen 90-tägigen Teststellung (siehe [Lizenzierung](/connect/14_lizenzierung)) kann sie nicht aktiviert werden.

### Dienstausweis deaktivieren

Wird **„Aktiviert"** abgewählt, erscheint die Sicherheitsabfrage **„Dienstausweis deaktivieren"**: Beim Deaktivieren werden **alle Einstellungen des Dienstausweises gelöscht**. Bei einer erneuten Aktivierung müssen Barcode, QR-Code usw. neu eingerichtet werden.

---

## Lizenzen & Buchungen

![Screenshot: Organisationseinstellungen – Lizenzen](/images/connect/12_org_lizenzen.png)

**Organisationseinstellungen → Lizenzen**

Zeigt die aktuell gebuchten Lizenzen der Organisation:

- Anzahl der lizenzierten Benutzer
- Lizenz-Typ (z. B. Normal, Free)
- Gültigkeitsdatum

Hier können Lizenzen erweitert oder neue gebucht werden. Gebuchter zusätzlicher Speicher für den Connect Storage erscheint hier ebenfalls (Produkt „Connect Storage").

---

## Connect Storage

![Screenshot: Organisationseinstellungen – Connect Storage](/images/connect/23_connect_storage.png)

**Organisationseinstellungen → Connect Storage**

Übersicht über den Standard-Dateispeicher der Organisation: Speichernutzung (Belegt, Kostenlos enthalten, Gebucht, Gesamtlimit), **„Speicher aufräumen"**, **„Speicher buchen"** sowie die Liste der zusätzlichen Speicherbuchungen.

→ Ausführlich beschrieben unter [Dateispeicher & Anhänge](/connect/23_dateispeicher#connect-storage).

---

## Dokumente

![Screenshot: Organisationseinstellungen – Dokumente](/images/connect/12_org_dokumente.png)

**Organisationseinstellungen → Dokumente**

Verwaltung von Dokumenten auf Organisationsebene, die allen Mitgliedern zur Verfügung stehen.

---

## HelferApp-Einstellungen

![Screenshot: Organisationseinstellungen – HelferApp](/images/connect/12_org_helferapp.png)

**Organisationseinstellungen → HelferApp**

Die HelferApp kann grundsätzlich ohne gesonderte Freischaltung genutzt werden. Die **Verarbeitung von Patientendaten** ist jedoch nur nach Aktivierung durch den **Feuersoftware Support** möglich. Voraussetzung dafür ist das Vorliegen eines **Auftragsverarbeitungsvertrags (AVV)** nach DSGVO mit der Feuer Software GmbH.

| Einstellung | Beschreibung |
|---|---|
| **Status** | Zeigt an, ob die vollständige HelferApp (inkl. Patientendaten) aktiv ist (Aktivierung durch Support) |
| **Aktivierung ohne Verarbeitung von Gesundheitsdaten** | Nutzung der HelferApp ohne Patientendatenverarbeitung – kein AVV erforderlich, schränkt den Funktionsumfang ein |
| **Bezeichnung der Verfahrenstätigkeit** | Bezeichnung der Organisation für den Auftragsverarbeitungsvertrag |

---

## Einsätze

![Screenshot: Organisationseinstellungen – Einsätze](/images/connect/12_org_einsaetze.png)

**Organisationseinstellungen → Einsätze**

| Einstellung | Beschreibung |
|---|---|
| **Einsatz-Sichtbarkeit** | Wie lange abgeschlossene Einsätze für Mitglieder sichtbar sind |
| **Einsatz-Sharing** | Ob Einsätze zwischen Standorten geteilt werden können |
| **Einsatz-Reports** | Einsatzberichte aktivieren und deren Inhalt festlegen (siehe [Einsatzberichte](#einsatzberichte) unten) |
| **Fahrzeugzuordnung** | Automatische Fahrzeugzuordnung bei eingehenden Alarmen (z. B. bei Status 3) |
| **Einsatzhistorie anhand Alarmgruppen filtern** | Schränkt die sichtbare Einsatzhistorie auf Einsätze ein, bei denen der jeweilige Benutzer einer alarmierten oder informierten Gruppe angehört. Standardmäßig deaktiviert — alle Mitglieder sehen alle Einsätze. Standortverantwortliche und Benutzer mit der Berechtigung „Einsätze verwalten" sind von dieser Filterung ausgenommen und sehen stets alle Einsätze. |
| **Fahrzeugzuweisungsmodus** | Legt fest, wie Fahrzeuge einem laufenden Einsatz zugeordnet werden: **Automatisch** — Connect weist Fahrzeuge anhand eingehender Funkstatusmeldungen (Status 3/4) selbstständig dem aktuellen Einsatz zu. **Manuell** — Fahrzeuge müssen explizit dem Einsatz hinzugefügt werden; eingehende Statusmeldungen werden nur für bereits manuell zugewiesene Fahrzeuge erfasst. |
| **Kräfteerfassung einschließlich PA** | Erweitert die Kräfteerfassung um ein separates Feld für Atemschutzgeräteträger (AGT/PA). Ist diese Option aktiviert, kann pro Fahrzeugeinsatz zusätzlich zur Gesamtstärke die Anzahl der eingesetzten PA-Träger erfasst werden. Bei der personenbezogenen Kräfteerfassung wird pro Person hinterlegt, ob sie PA trägt. Die PA-Anzahl erscheint im Einsatzbericht und im Einsatzprotokoll. |
| **PA automatisch zuweisen anhand Funktion** | Legt fest, welche Funktionen (z. B. AGT) als PA-Träger gelten. Benutzer, denen eine dieser Funktionen zugewiesen ist, werden in der EinsatzApp und der FahrzeugApp bei der Kräfteerfassung automatisch als PA-Träger vorausgewählt. Die Funktionen werden aus den unter **Funktionen** angelegten Einträgen ausgewählt. Voraussetzung: **Kräfteerfassung einschließlich PA** muss aktiviert sein. |

### Einsatzberichte

**Organisationseinstellungen → Einsätze → Einsatzberichte**

Legt fest, ob und mit welchem Inhalt der PDF-Einsatzbericht (siehe [Einsätze → Einsatzbericht herunterladen](./07_einsaetze#einsatzbericht-herunterladen)) erzeugt werden kann.

| Feld | Beschreibung |
|---|---|
| **Aktiviert** | Schaltet die Einsatzbericht-Funktion für die Organisation frei |
| **Einsatzdaten drucken** | Nimmt eine Seite mit den Basisdaten (Stichwort, Adresse, Zeiten, Melder …) in den Bericht auf |
| **Ergänzende Informationen drucken** | Nimmt die erweiterten Berichtsfelder (Lage, Tätigkeit, Schadensinformationen, Materialien, Nachbereitung) auf |
| **Fahrzeugbesatzung drucken** | Listet die zugeordneten Fahrzeuge inkl. Besatzung im Bericht auf |
| **Lagemeldungen drucken** | Nimmt alle Lagemeldungen des Einsatzes auf |
| **Protokoll drucken** | Nimmt das Protokoll auf; zusätzlich müssen die zu druckenden **Protokoll-Kategorien** ausgewählt werden |

> **Achtung:** Der Bericht wird ggf. per E-Mail versendet, was einen unsicheren Übertragungsweg darstellt. Vor der Aktivierung des Drucks von Lagemeldungen bzw. des Einsatzprotokolls sollte geprüft werden, ob dabei schützenswerte Informationen enthalten sein können.

### Einsatz Update Push Nachrichten

Konfiguriert, bei welchen Änderungen an einem laufenden Einsatz eine Push-Benachrichtigung an alle alarmierten Benutzer gesendet wird. Standardmäßig werden Benachrichtigungen für alle Änderungstypen verschickt.

| Änderungstyp | Beschreibung |
|---|---|
| **Stichwort** | Das Einsatzstichwort wurde geändert |
| **Bemerkungen** | Der Freitext-Bemerkungsbereich wurde aktualisiert |
| **Adresse** | Die Einsatzadresse wurde angepasst |
| **Position** | Die GPS-Koordinaten der Einsatzstelle haben sich geändert |
| **RIC** | Der Alarmierungscode (Radio Identification Code) wurde geändert |
| **Einsatzeigenschaft** | Ein benutzerdefiniertes Einsatzfeld (Custom Property) wurde geändert |
| **Melder** | Angaben zum Meldenden (Name, Telefon) wurden aktualisiert |

> **Hinweis:** Deaktivierte Typen lösen keine Push-Benachrichtigung aus — die Änderung wird jedoch weiterhin im Einsatz gespeichert und im Einsatzprotokoll vermerkt.

---

## Einsatzdaten teilen

**Organisationseinstellungen → Einsatzdaten teilen**

![Screenshot: Organisationseinstellungen – Einsatzdaten teilen](/images/connect/12_org_einsatzdaten_teilen.png)

Werden mehrere Einheiten mit derselben Einsatznummer alarmiert, sieht jede, was die anderen tun: Fahrzeuge, Besatzungsstärke, Lagemeldungen und mehr, live im EinsatzManager und auf dem EinsatzTablet. Auf dieser Seite wird einmal für die ganze Organisation festgelegt, mit wem automatisch geteilt wird. Pro Standort muss nichts eingerichtet werden. Wie das Teilen im Einsatz abläuft, ist unter [Einsätze → Einsatzdaten teilen](/connect/07_einsaetze#einsatzdaten-teilen) beschrieben.

### Startseite

Solange nichts eingerichtet ist, erklärt die Startseite die Funktion und zeigt die Voraussetzung: **Die Leitstelle liefert Einsatznummern.** Connect erkennt einen gemeinsamen Einsatz an derselben Einsatznummer. Manuell angelegte Einsätze haben keine Einsatznummer und werden nicht automatisch geteilt.

Mit **„Einrichtung starten"** beginnt die geführte Einrichtung.

### Einrichtung in vier Schritten

#### 1. Ziel

![Screenshot: Einrichtung – Schritt 1: Ziel](/images/connect/12_org_einsatzdaten_teilen_ziel.png)

Hier wird das Bild gewählt, das am besten zur Organisation passt:

| Ziel | Wer sieht wen | Voraussetzung |
|---|---|---|
| **Eine Zentrale sieht alles** | Ein Standort (z. B. Führungsdienst, FEZ oder ELW) sieht die Daten aller alarmierten Standorte. Die Standorte sehen die Zentrale, aber nicht einander. | Mindestens zwei Standorte |
| **Alle eigenen Standorte sehen alles** | Jeder alarmierte Standort sieht die Daten aller anderen alarmierten Standorte der Organisation. | Mindestens zwei Standorte |
| **Mit Nachbarorganisationen teilen** | Austausch mit anderen Feuerwehren, der DLRG oder dem Rettungsdienst, die dieselbe Leitstelle alarmiert. Lässt sich mit einem der beiden oberen Ziele kombinieren. | Leitstellenanbindung und mindestens eine weitere Organisation an dieser Leitstelle |
| **Nur von Fall zu Fall** | Nichts wird automatisch geteilt. Im Einsatz fragt eine Einheit im EinsatzManager oder auf dem EinsatzTablet, und die andere Seite muss zustimmen. | – |

#### 2. Beteiligte

![Screenshot: Einrichtung – Schritt 2: Beteiligte mit „So wird verbunden"](/images/connect/12_org_einsatzdaten_teilen_beteiligte.png)

Je nach Ziel wird hier festgelegt:

- **Zentrale:** welcher Standort die Zentrale ist und welche Standorte mit ihr teilen. Standorte ohne Haken teilen nichts automatisch, auch nicht mit Nachbarorganisationen.
- **Alle eigenen Standorte:** Es muss nichts ausgewählt werden.
- **Nachbarorganisationen:** mit welchen Organisationen geteilt wird und welche eigenen Standorte mit ihnen teilen (alle Standorte, nur die Zentrale oder nur ein Standort). Zur Auswahl stehen die Organisationen derselben Leitstelle.

Neue Standorte machen automatisch mit. Der Kasten **„So wird verbunden"** zeigt in Sätzen, wer wen sieht.

#### 3. Daten und Dauer

![Screenshot: Einrichtung – Schritt 3: Daten und Dauer](/images/connect/12_org_einsatzdaten_teilen_daten.png)

Alle Standorte der Organisation teilen dieselben Datenarten:

| Datenart | Inhalt |
|---|---|
| **Fahrzeuge und Status** | Welche Fahrzeuge im Einsatz sind, mit Status und Position |
| **Besatzungsstärke** | Die Stärke der Besatzung, ohne Namen. Nur zusammen mit den Fahrzeugen |
| **Lagemeldungen** | Meldungen aus EinsatzManager und EinsatzTablet |
| **Kartenbereiche** | Auf der Einsatzkarte gezeichnete Bereiche, etwa Sperrzonen |
| **Protokolleinträge** | Von Hand geschriebene Einträge im Einsatzprotokoll |
| **Anhänge** | Fotos und Dokumente zum Einsatz |

**Nie geteilt** werden die Namen der Besatzung und automatische Protokolleinträge wie „Besatzung zugewiesen".

Die **Höchstdauer** (1, 2, 6, 12 oder 24 Stunden) begrenzt das Teilen: Neue Einträge werden ab der Alarmierung bis zum Einsatzende geteilt, höchstens aber für die gewählte Dauer. Das Teilen beginnt mit der Alarmierung, nicht erst mit Status 3. Was in dieser Zeit geteilt wurde, bleibt für die anderen sichtbar.

Bei **„Nur von Fall zu Fall"** gilt die Auswahl für Einsätze, in denen eine Einheit eine andere fragt oder einer Anfrage zustimmt.

#### 4. Prüfen

![Screenshot: Einrichtung – Schritt 4: Prüfen](/images/connect/12_org_einsatzdaten_teilen_pruefen.png)

Der letzte Schritt fasst Ziel, Standorte, Nachbarorganisationen, Daten und Dauer zusammen. Jeder Punkt lässt sich über **„Ändern"** korrigieren. Gespeichert wird mit **„Teilen aktivieren"** (bei „Nur von Fall zu Fall" mit **„Speichern"**).

> **Achtung: Bisherige Regeln werden ersetzt.** Die Einrichtung gilt für die ganze Organisation. Eigene Regeln einzelner Standorte und eine bisherige eigene Regel der Organisation werden dabei überschrieben. Der Prüfschritt nennt die betroffenen Standorte.

> Die Einrichtung gilt für Einsätze, die **nach dem Speichern alarmiert** werden. Laufende Einsätze ändern sich durch das Speichern nicht.

### Übersicht

![Screenshot: Übersicht „So teilt deine Organisation"](/images/connect/12_org_einsatzdaten_teilen_uebersicht.png)

Nach der Einrichtung zeigt die Seite unter **„So teilt deine Organisation"**, welche Standorte miteinander verbunden werden, welche Daten geteilt werden und die Höchstdauer. Darunter stehen die Nachbarorganisationen und gegebenenfalls **„Standorte mit eigener Regel"**. Über **„Einrichtung ändern"** wird die Einrichtung erneut durchlaufen.

### Beide Seiten müssen einander auswählen

Mit einer anderen Organisation wird **nur verbunden, wenn beide Organisationen einander ausgewählt haben**. Wählt nur eine Seite die andere aus, wird nichts verbunden, unabhängig davon, wer zuerst alarmiert wird. Haben beide einander ausgewählt, verbindet Connect jeden gemeinsamen Einsatz automatisch, egal in welcher Reihenfolge alarmiert wird.

- Die Administratoren der anderen Organisation richten dazu unter **Einsatzdaten teilen** ebenfalls das Teilen mit Nachbarorganisationen ein und wählen die eigene Organisation aus.
- Ob die andere Seite das schon getan hat, kann das Portal noch nicht anzeigen. Partnerorganisationen sollten sich daher absprechen.
- Fehlt eine Organisation in der Auswahl, wird sie von einer anderen Leitstelle alarmiert.
- Ausgetauscht wird nur, was **beide Seiten** teilen: Teilt die eigene Organisation Lagemeldungen und die andere nicht, sind auch keine Lagemeldungen der anderen zu sehen.

Ohne gegenseitige Auswahl können die Einheiten eine andere alarmierte Einheit im Einsatz trotzdem fragen, siehe [Einsätze → Einsatzdaten teilen](/connect/07_einsaetze#einsatzdaten-teilen).

### Eigene Regel (für Fortgeschrittene)

Passt keines der vier Ziele, lässt sich über **„Eigene Regel einrichten (für Fortgeschrittene)"** am Ende der Seite die Regel direkt bearbeiten. Die Regel der Organisation gilt für jeden Standort ohne eigene Regel. Eigene Regeln einzelner Standorte werden in den [Standort-Einstellungen](/connect/05_standorte#standort-einstellungen) unter **Einsätze** bearbeitet.

| Feld | Beschreibung |
|---|---|
| **Aktivieren** | Schaltet das automatische Teilen nach dieser Regel ein |
| **Ebene** | **Organisation** – nur Standorte der eigenen Organisation kommen als Ziel infrage. **Leitstelle** – zusätzlich Organisationen derselben Leitstelle (nur wählbar, wenn eine Leitstellenanbindung besteht) |
| **Freigegebene Daten** | Zugewiesene Fahrzeuge, Besatzung (nur zusammen mit Fahrzeugen), Lagemeldungen, Protokoll, Einsatzanhänge, Kartenformen |
| **Freigabedauer** | Höchstdauer ab Alarmierung (1 / 2 / 6 / 12 / 24 Stunden) |
| **Zielorganisation** | **Genau eine** Organisation oder **„Keine"**. Gemeint sind **alle Standorte** dieser Organisation, auch solche, die später hinzukommen |
| **Zielstandorte** | Ergänzend: beliebig viele einzelne Standorte, auch aus anderen Organisationen derselben Leitstelle oder aus der eigenen Organisation |

Ein Einsatz wird verbunden, wenn er **zur Zielorganisation gehört ODER an einem der Zielstandorte** angelegt wurde und die Regel der Gegenseite ebenfalls auf den eigenen Standort zeigt.

- **Mehrere Organisationen:** Als Zielorganisation kann nur eine Organisation gewählt werden. Weitere Organisationen werden erreicht, indem ihre Standorte unter **Zielstandorte** ausgewählt werden.
- **Eigene Standorte:** Ist eine fremde Organisation als Zielorganisation gewählt, sind die eigenen Standorte **nicht** automatisch enthalten. Sollen auch die eigenen Standorte untereinander Daten austauschen, müssen sie zusätzlich unter Zielstandorte ausgewählt werden. Zielt die Regel auf die eigene Organisation, ist sie automatisch gegenseitig.
- **Standortregel ersetzt Organisationsregel:** Hat ein Standort eine eigene Regel, gilt für diesen Standort **ausschließlich** diese Regel.

---

## EinsatzManager-Einstellungen

![Screenshot: Organisationseinstellungen – EinsatzManager](/images/connect/12_org_einsatzmanager.png)

**Organisationseinstellungen → EinsatzManager**

| Einstellung | Beschreibung |
|---|---|
| **SDS-Nachrichten** | Aktiviert den Empfang von SDS-Nachrichten im EinsatzManager |
| **Eingeschränkter Zugriff auf beendete Einsätze** | Benutzer ohne Vollzugriff können beendete Einsätze nur eingeschränkt einsehen |
| **Gruppen mit Vollzugriff auf beendete Einsätze** | Benutzergruppen, die auch auf beendete Einsätze vollen Zugriff haben |

### Externe Fahrzeuge

Fahrzeuge externer Organisationen können hier gepflegt werden. Über **„Externes Fahrzeug hinzufügen"** können einzelne Fahrzeuge manuell eingetragen werden. Alternativ können Fahrzeuglisten per **Import** hochgeladen oder per **Herunterladen** exportiert werden.

---

## Automatisches Datenlöschen

![Screenshot: Automatisches Datenlöschen](/images/connect/12_org_datenschutz.png)

**Seitenleiste → Automatisches Datenlöschen**

Aus Datenschutzgründen empfehlen wir, die automatische Datenlöschung in Connect einzurichten. Als Organisationsadministrator kann festgelegt werden, wann und welche Daten automatisch gelöscht werden sollen.

Die Datenlöschung läuft automatisiert jede Nacht auf den Servern von Feuersoftware und kann manuell nicht gestartet werden. Gelöschte Daten sind anschließend nicht mehr im Connect Portal, in der EinsatzApp oder am EinsatzMonitor verfügbar.

### Konfigurierbare Zeiträume

Für jeden Datentyp kann ein Löschintervall gewählt werden:

- Nie
- Nach einem Tag
- Nach einer Woche
- Nach einem Monat
- Nach sechs Monaten
- Nach einem Jahr
- Nach zwei Jahren

### Zu löschende Datentypen

| Datentyp | Beschreibung |
|---|---|
| **Einsatz löschen** | Löscht den kompletten Einsatz mit allen zugehörigen Details. |
| **Einsatzinformationen löschen** | Löscht im Einsatz alle Felder außer Stichwort, PLZ, Ort, Ortsteil, Einsatznummer und RIC. Datenschutzkritische Felder werden entfernt, die für die Einsatzstatistik relevanten Basisdaten bleiben erhalten. Empfehlung: eine Woche. |
| **Probealarme** | Löscht alle Einsätze, die der Kategorie Probealarm zugewiesen sind, um die Einsatzstatistik nicht zu verfälschen. |
| **Abgelaufene Termine** | Löscht alle vergangenen Termine in Kalendern. |
| **Abgelaufene News** | Löscht alle abgelaufenen Newseinträge. |
| **Nicht genutzte Geräte** | Löscht Mobiltelefone (EinsatzApp), die von Benutzern einmal angemeldet wurden, aber mittlerweile keinen gültigen Token mehr haben (z. B. nach Gerätewechsel). |
| **Abgelaufene Fahrzeugverfügbarkeiten** | Löscht Fahrzeugverfügbarkeiten, nachdem der eingetragene Zeitraum abgelaufen ist. |

> **Wichtig:** Die Daten werden automatisch und unwiederbringlich gelöscht. Die Einstellungen sorgfältig prüfen, bevor sie aktiviert werden.

