# Mitgliederliste

### Allgemein

Das Fenster der Mitglieder-Suche besteht aus zwei Teilen: Filter (oben) und Mitgliedertabelle (unten). Die angezeigten Mitglieder können nach verschiedenen Kriterien gefiltert werden:

Im Allgemein Tab:

* Mitgliedschaft Status "Angemeldet", "Abgemeldet" und "Beide"
* Externe Mitgliedsnummer (optional)
* Name
* Beitragsgruppe
* Eigenschaften
* Zusatzfelder (optional)
* Geschlecht
* Mail
* Stichtag

Im Erweitert Tab Datum:

* Geburtsdatum von/bis
* Eintrittsdatum von/bis
* Austrittsdatum von/bis

Im Erweitert Tab Mitgliedskonto:

* Differenz
* Differenz Limit (Filter nach Fehlbetrag oder Überzahlung größer als das Limit)
* Datum von/bis (Datumsbereich für die Sollbuchungen die betrachtet werden)


Jeweils beim Verlassen eines Feldes mit pull down Menüs wird die Suche ausgelöst. Änderungen in Eingabefeldern für Text oder Datum lösen erst eine Suche aus wenn der Suchen Button gedrückt wird oder alternativ durch drücken des Enter auf der Tastatur.

Nach einem Doppelklick auf das Mitglied werden die kompletten Daten angezeigt. Mit einem Rechtsklick auf ein Mitglied öffnet sich ein Kontextmenü. Damit kann das Mitglied bearbeitet oder gelöscht werden. Außerdem ist die Ausstellung einer [Spendenbescheinigung](../spendenbescheinigung.md) möglich.

Die Filterkriterien können für eine spätere Verwendung in einem [Suchprofil](suchprofil.md) gespeichert werden.

Mit dem Reset Button können die Filter Felder auf Defaultwerte zurückgesetzt werden.

## Liste der Mitglieder

<picture><img src="https://github.com/openjverein/jverein-Book/raw/master/assets/403_MitgliedListeView.png" alt="" /></picture>

Erweiterte Filter:

<picture><img src="https://github.com/openjverein/jverein-Book/raw/master/assets/320_MitgliedListeView2.png" alt="" /></picture>

<picture><img src="https://github.com/openjverein/jverein-Book/raw/master/assets/320_MitgliedListeView3.png" alt="" /></picture>

Mit dem Button "Neu" lässt sich ein neues Mitglied anlegen. Siehe [Stammdaten](grunddaten.md)

Mit dem Button "Import" lassen sich neue Mitglieder aus CSV Dateien importieren. Siehe [Mitglieder Import](../import.md)

Mit dem Button "Export" lassen sich Mitglieder Auswertungen als CSV bzw. PDF Dateien exportieren. Folgende Reports sind verfügbar:
* Adressbuch CSV
* Adressliste PDF
* Alterjubilare CSV
* Alterjubilare PDF
* Geburtstagsliste PDF
* Jahrgangsstatistik CSV
* Jahrgangsstatistik PDF
* Mitgliederliste CSV
* Mitgliederliste PDF
* Mitgliederstatistik PDF
* Mitgliedschaftsjubilare CSV
* Mitgliedschaftsjubilare PDF

PS: Diese Reports waren in früheren Versionen unter dem globalen Eintrag "Auswertungen" zu finden.

In 3.1.0 wurde in der Tabelle eine weitere Spalte "Status" eingeführt. Sie liefert das Ergebnis der Checks die auch beim Speichern eines Mitglieds ausgeführt werden. Es kann nützlich sein diese Spalte für einen Check zu aktivieren, weil z.B. weitere Checks implementiert wurden. Z.B. wurde in 3.0.0 ein genauerer Check der Kontodaten eingeführt. Wenn alles OK ist kann man sie wieder entfernen.

### Geburtstagsliste

Über **Mitglieder → Mitglieder → Export → Geburtstagsliste PDF** kann eine Geburtstagsliste der aktuell gefilterten Mitglieder erstellt werden. Im Dialog für die Auswertungsparameter wird das Jahr ausgewählt; ein zuvor gespeichertes Jahr wird wiederverwendet, andernfalls wird das aktuelle Jahr vorgeschlagen.

Die Liste enthält alle Monate von Januar bis Dezember. Die Geburtstage sind innerhalb jedes Monats nach Tag sortiert und in drei Spalten von oben nach unten und anschließend von links nach rechts angeordnet. Jeder Eintrag enthält Geburtsdatum, Namen und das Alter, das das Mitglied im ausgewählten Jahr erreicht.

Mitglieder ohne Geburtsdatum erscheinen nicht in der Liste; falls vorhanden, wird ihre Anzahl am Ende angegeben. Titel, Untertitel und Dateiname können unter [Administration → Einstellungen → Vorlagen](../../administration/einstellungen/vorlagen.md) angepasst werden. Im PDF-Exportdialog lassen sich unter anderem die Schriftarten festlegen.

### Filterung nach Eigenschaften

Es können eine oder mehrere Eigenschaften ausgewählt werden.

Folgende Eigenschaften-Verknüpfungen sind möglich:

* "und": D.h. es werden nur die Mitglieder angezeigt, die alle ausgewählten Eigenschaften erfüllen.
* "oder": D.h. es werden die Mitglieder angezeigt, die mindestens eine der ausgewählten Eigenschaften erfüllen.

Auswahl einer Eigenschaft:

* "+": Hier ist die Eigenschaft ausgewählt.
* "-": Es ist die inverse Eigenschaft ausgewählt. Z.B. Gymnastik in Bild unten. Dies bedeutet diese Eigenschaft darf nicht enthalten sein.

Durch klicken auf die Eigenschaft kann zwischen den Werten umgeschaltet werden.

Bedeutung des Symbols bei der Eigenschaften Gruppe:

* "P": Bei der Eigenschaften Gruppe ist die Pflicht Checkbox ausgewählt.
* "I": Bei der Eigenschaften Gruppe ist die Maximal 1 Eigenschaft Checkbox ausgewählt.
* "PI": Bei der Eigenschaften Gruppe ist die Pflicht und die Maximal 1 Eigenschaft Checkbox ausgewählt.

<picture><img src="https://github.com/openjverein/jverein-Book/raw/master/assets/320_EigenschaftenFilterDialog.png" alt="" /></picture>

### Filterung nach Zusatzfeldern

Soll nach Zusatzfelder gefiltert werden, kommt es auf den Datentyp des jeweiligen Zusatzfeldes an. Bei einem Ja/Nein Feld kann nur nach Ja-Einträgen gefiltert werden. Bei einem Textfeld gelten zur Filterung die SQL-Regeln für einen Textvergleich: Hier können die Wildcards % (0...n beliebige Zeichen) und \_ (genau 1 beliebiges Zeichen) eingesetzt werden. Durch die Verwendung der Kombination \_% kann man nach allen nicht leeren Textfeldern filtern.

<picture><img src="https://github.com/openjverein/jverein-Book/raw/master/assets/320_ZusatzfelderFilterDialog.png" alt="" /></picture>

## Kontextmenu

<picture><img src="https://github.com/openjverein/jverein-Book/raw/master/assets/402_MitgliedMenu.png" alt="" /></picture>

### Bearbeiten

Mitglied bearbeiten. Identisch mit Doppelklick auf das Mitglied.

Siehe [Mitglied](grunddaten.md).

### Duplizieren

Es wird ein neuer Datensatz mit den Daten des Mitgliedes angelegt. Dieser kann dann vor der Speicherung verändert werden.

### Eigenschaften

Für alle markierten Mitglieder können die Eigenschaften gleichzeitig gesetzt oder gelöscht werden.

Die Icons haben fünf Zustände:

* Quadrat: Kein Mitglied hat die Eigenschaft gesetzt und sie wird bei niemanden geändert.
* Haken: Alle selektierten Mitglieder haben die Eigenschaft gesetzt und sie wird bei niemanden geändert.
* Gestrichelter Haken: Mindestens ein selektiertes Mitglieder hat die Eigenschaft gesetzt und sie wird bei niemanden geändert.
* Plus Zeichen: Die Eigenschaft wird nach OK bei allen selektierten Mitgliedern gesetzt.
* Minus Zeichen: Die Eigenschaft wird nach OK bei allen selektierten Mitgliedern gelöscht.

<picture><img src="https://github.com/openjverein/jverein-Book/raw/master/assets/320_EigenschaftenAuswahlDialog.png" alt="" /></picture>

### Arbeitseinsatz zuordnen

Für alle markierten Mitglieder werden Arbeitseinsätze erzeugt.

<picture><img src="https://github.com/openjverein/jverein-Book/raw/master/assets/320_ArbeitseinsatzDialog.png" alt="" /></picture>

PS: Zur Nutzung der Arbeitseinsätze ist die Option unter Administration->Einstellungen->Anzeige zu aktivieren.

### Zusatzbetrag zuordnen

Für alle markierten Mitglieder werden Zusatzbeiträge erzeugt.

<picture><img src="https://github.com/openjverein/jverein-Book/raw/master/assets/401_ZusatzbetragDialog.png" alt="" /></picture>

PS: Zur Nutzung der Zusatzbeträge ist die Option unter Administration->Einstellungen->Anzeige zu aktivieren.

### Zu Nicht-Mitglied umwandeln

Ein Mitglied in ein Nicht-Mitglied umwandeln.

### Löschen

Löscht das Mitglied.

### Manuelle Lastschrift

Generierung einer manuellen Lastschrift in Hibiscus.

### Forderung erstellen

Öffnet den Dialog zum Erstellen von Forderungen. Siehe [Forderung](../forderung.md)

### Gutschrift erstellen

Öffnet den Dialog zum Erstellen von Gutschriften. Siehe [Gutschrift](../gutschrift.md)

### Mail senden

Es wird eine Mail an das Mitglied versandt. Dabei wird eine Auswahl von Mailvorlagen zur Verfügung gestellt.

### vCard-Datei

Die Daten des Mitgliedes lassen sich als vCard exportieren.

### vCard-QR-Code

Zeigt eine QR-Code mit den Daten des Mitgliedes an.

### Spendenbescheinigung

Automatische Erstellung von Spendenbescheinigungen, die direkt dem Mitglied zugeordnet sind. Werden mehrere Buchungen gefunden, wird eine Sammelbestätigung erzeugt. Bei Sachspenden wird für jede Buchung eine eigene Sachspendenbescheinigung erzeugt.

Beim Aufruf erscheint ein Dialog bei dem das Jahr ausgewählt werden muss. Es werden dann nur Buchungen des ausgewählten Jahres berücksichtigt.

PS: Zur Nutzung der Spendenbescheinigungen ist die Option unter Administration->Einstellungen->Anzeige zu aktivieren.

### Kontoauszug

Für einen vorgegebenen Zeitraum werden alle Buchungen des Mitgliedskontos ausgegeben. Es wird in den Dialog [Kontoauszug](../../druckmail/kontoauszug.md) gewechselt.

### Personalbogen

Ausgabe aller zu einem Mitglied gespeicherten Daten (Ausnahme: Ggfls. gespeicherte Dokumente). Es wird in den Dialog [Personalbogen](../../druckmail/personalbogen.md) gewechselt.

### Freie Formulare

Wenn unter Administration->Mitglieder->Formulare mindestens ein Formular vom Typ "Freies Formular" angelegt wurde, so wird dieser Menüpunkt angezeigt. Beim Auswählen eine Eintrags wird in den Dialog [Freie Formulare](../../druckmail/freiesformular.md) gewechselt.
