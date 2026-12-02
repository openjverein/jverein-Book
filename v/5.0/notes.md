# Release Notes

## Allgemeines

Die Version 5.0 ist eine Major Version und nicht rückwärts kompatibel mit einer 4.x.

Man kann also mit einer migrierten Datenbank nicht mehr auf eine ältere Version von JVerein zurück. Es empfiehlt sich ein Backup der Datenbank vor dem Update anzulegen. Mit diesem kann auch wieder eine ältere Version benutzt werden.

Gründe für die Inkompatibilität:
* Für die Belegverwaltung musste die Datenbank Struktur geändert werden
* Löschung des Supports für Kursteilnehmer
* Umwandlung der Datenbank Attribute für Beträge von Double nach Decimal. Dies erlaubt eine exakte Speicherung von Beträgen ohne die Rundungsprobleme die mit der Format bedingten Umwandlung von Beträgen in das Fließkomma Format entstehen
* Unterstützung der neueren H2DB Version


## The Big Ones

### Support für Kursteilnehmer entfernt !!!

* Das Feature Kursteilnehmer ist veraltet und wurde aus dem Code entfernt
* Werden Kursteilnehmer als Nicht-Mitglieder weiter benötigt, müssen sie in der 4.3 in Nicht-Mitglieder umgewandelt werden
* Sollten Listen der Daten benötigt werden, so müssen sie noch mit der 4.3 generiert werden

### Unterstützung einer aktuellen H2DB version

Da die alte Version der H2 Datenbank fehlerhaft war und immer wieder zu Problemen führte, wird jetzt die Migration zu einer aktuellen Version der Datenbank unterstützt.

Die Datenbank Version wird von Jameica bereitgestellt. Sie ist dort in einer Version höher als 2.12 enthalten, also ab der 2.13.0-nightly.

Die Option einer Migration wird beim Start von JVerein als Message Box angezeigt, falls eine entsprechende Jameica Version installiert ist. Über einen Button lässt sich die Migration starten. Es wird dabei eine neue Datenbank mit neuem Namen erzeugt. Die alte Datenbank bleibt unverändert.

### Lokale Dokumentspeicherung

Neben der Speicherung von Dokumenten über Jameica Messaging (bisherige Methode) kann in den Einstellungen diese Option abgewählt werden. Dann erfolgt die Speicherung der Dokumente lokal.

Unter Administration->Einstellungen->Belege können die Wurzelverzeichnisse für die Dokumentspeicherung gesetzt werden. Diese können geändert werden wenn die Dokumente verschoben werden bzw. auf einen anderen Benutzer übertragen werden. Die Verzeichnisse stehen nicht in der Datenbank sondern sind lokal gespeichert.

Unter Administration->Einstellungen->Vorlagen lassen sich die relativen Pfade für die Belege mit Variablen definieren. Ein Beleg wird unter dem  Wurzelverzeichnis und dem relativen Pfad zusammengesetzt.


### Belegverwaltung

 Alle hinterlegten Belege werden in einem neuen View (Buchführung->Belege) angezeigt. Hier gibt es auch eine Filter Möglichkeit.
 
Belege (Dokumente) lassen sich bei den Konten, Buchungen und Mitgliedern erstellen, aber auch direkt aus der Anzeige der Liste. Erstellte Belege lassen sich auch nachträglich einem Konto, einer Buchung bzw. einem Mitglied zuordnen. Es ist z.B. auch möglich, einen Beleg mehreren Buchungen zuzuordnen. Ein Beleg kann auch von Konten, Mitgliedern und Buchungen entfernt werden ohne ihn zu löschen.

Über die Kontextmenüs von Konten, Buchungen und Mitglieder lassen sich bestehende Beleg zuordnen.

Über einen Menüpunkt Eintrag lassen sich die Belege auf Konsistenz prüfen.

Datenbank bereinigen löscht auch Belege.

## Kleinere Korrekturen, Erweiterungen oder Modifikationen

### Tastaturbedienung und Löschen

* Entf zum Löschen eines Tabelleneintrags funktioniert nur noch, wenn die Tabelle den Fokus hat.
* Alt + Enter öffnet das Kontextmenü des ausgewählten Tabelleneintrags, wenn die Tabelle den Fokus hat.
* Ctrl + Alt + M, Ctrl + Alt + B und Ctrl + Alt + A öffnen die Mitglieder-, Buchungs- bzw. Abrechnungslaufliste, wählen den Navigationseintrag aus und fokussieren die Haupttabelle.
* Im Bestätigungsdialog beim Löschen ist „Abbrechen“ statt „Ja“ standardmäßig ausgewählt.

Weitere Informationen: [Tastaturkürzel](allgemeines.md#tastaturkürzel-shortcuts).

### Weitere PDF Export Optionen

Im Export Dialog für PDF Reports gibt es einen neuen Reiter "Optionen". Er wird nur angezeigt wenn auch eine Option für den Report vorhanden ist.

Dieser bietet folgende Schalter:
* Filterparameter ausgeben: Für Reports die gefilterte Tabellen ausgeben, kann ausgewählt werden ob am Ende des Reports eine Tabelle mit den aktiven Filtern ausgegeben wird. Die Tabelle wird nur gezeichnet wenn auch mindesten ein Filter aktiv ist
* Zeige Kontonummer in Buchungsliste: Diese Option wird bei, Buchungsexport "PDF Einzelbuchungen" angeboten
* Wirtschaftsplan Ist-Beträge von laufendem Zeitraum ausgeben: Diese Option wird beim PDF Export der Wirtschaftspläne angeboten

### Gesperrt Spalte

Bei Tabellen gibt es eine neue Spalte "Gesperrt" bzw. "Abgeschlossen". Sie ist standardmäßig ausgeblendet. Sie zeigt ein Schlosssymbol wenn der Eintrag nicht gelöscht werden kann. 

### Weitere Variablen bei Zusatzbeträgen

Bei den Buchungstext Variablen von Zusatzbeträgen werden weitere Variablen unterstützt.
* Abrechnungslauf Variablen
* Variablen aus Feldern des Zusatzbetrags wie z.B. die Fälligkeit des Zusatzbetrags

### Buchungsreport als Beleg

Der Buchungsreport lässt sich bei aktivierter Dokumentenspeicherung direkt als Buchungsdokument hinterlegen.

Auch kann die Belegnummer direkt im Formular als Variable eingefügt werden.

### Mitgliederimport mit Verweisen

Beim Import von Mitgliedern lassen lassen sich jetzt Verweise auf Vollzahler im Familienverband und auf abweichende Zahler direkt importieren.

Folgendes wurde geändert:
* Das Attribut zahlerid wurde in voll_zahlerid umbenannt (Es ist der Verweis auf den Vollzahler im Familienverband)
* Das Attribut alternativer_zahlerid wurde in abweichende_zahlerid umbenannt
* Das Attribut externeZahlerId welches in 4.3 eingeführt wurde, wurde wieder entfernt
* voll_zahlerid und abweichende_zahlerid referenzieren immer die Id eines Mitglieds oder Nicht-Mitglieds. Bei bereits in JVerein vorhandenen Mitgliedern oder Nicht-Mitgliedern ist es eine positive Zahl wie in der Spalte Mitgliedsnummer angezeigt. Soll auf ein Mitglied verwiesen werden welches erst in der Importdatei erzeugt wird, dann werden negative Zahlen verwendet. Diese Id muss beim referenzierten Eintrag in der Spalte "id" eingefügt werden
* Die Reihenfolge der Einträge in der Importdatei ist egal

## Sonstiges

* Bei Rechnungsformularen sind in den Variablen jetzt auch die Attribute des Zahlers verfügbar
* Im Filterbereich der Zusatzbeträge sind weite Filter Optionen bereitgestellt
* Mitgliedskonto Tab bei den Mitgliedern und Nicht-Mitgliedern in Sollbuchung umbenannt
* Zahlung Tab bei den Mitgliedern wurde umstrukturiert um Missverständnisse zu vermeiden
* Eigener Defaultwert für den Zahlungsweg von Nicht-Mitgliedern unter Einstellungen->Abrechnung
* Im Rechnung View gibt es einen neuen Button um die Rechnung anzuzeigen
* Bei den Listenanzeigen wurden neue Spalten optional hinzugefügt, wenn das entsprechende Objekt diese Attribute hatte, aber bisher nicht als Spalte angeboten wurden
* Die MandatId wird auf gültige Zeichen überprüft (es können nur gültige Zeichen eingegeben werden)
* Überweisungen werden jetzt als bankseitige Sammelüberweisung mit Ausführungsdatum übergeben
* Eine Rechnung kann über einen neuen Button direkt angezeigt werden
