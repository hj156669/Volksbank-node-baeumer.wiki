# Normalisierung

These: 20% der Daten werden in Excel verwaltet.

## Was ist der Vorteil einer relationalen Datenbank gegenüber Excel?

* Mit Lese- und Schreibrechten kann der Zugriff in Datenbanken gesteuert werden.
* Datenbanken können viel größere Datenmengen effizienter verwalten. Excel ist begrenzt und wird ggf. langsam.
* Bei gleichzeitiger Bearbeitung sind in Excel ggf. Sperrungen der Datei möglich.
* In Excel sind die Daten unter Umständen redundant. Datenbanken vermeiden Redundanz. Redundanz bedeutet, dass Daten mehrfach gespeichert werden und sich dadurch eventuell widersprechen.
* In Datenbanken kann man verhindern, dass Daten (versehentlich) gelöscht werden, die an anderer Stelle noch benötigt werden.

Beispiel zur Redundanz in Excel: 

```
| Vorname | Nachname | PLZ   | Ort    |
| Pit     | Kiff     | 46325 | Borken | 
| Till    | Muster   | 46325 | Borken | 
```

In der Beispieltabelle widersprechen sich die Postleitzahlen. Es ist unklar, welche Postleitzahl richtig ist. In Datenbanken werden Daten widerspruchsfrei gespeichert. 

## Wie speichern wir Daten in einer Datenbank so ab, dass die Fehler oben vermieden werden?

### Beispiel CD-Sammlung 

![image](https://github.com/user-attachments/assets/96c3c6ee-2b12-4594-8f7d-1d611980b77b)

## Die Daten werden nun Schrittweise für die Datenbank aufbereitet. 

1. Die Daten werden in die erste Normalform (1NF) gebracht
2. Die Daten werden in die zweite Normalform (2NF) gebracht
3. Die Daten werden in die dritte Normalform (3NF) gebracht

Es gilt: 
Eine Tabelle ist in 3NF, wenn sie die Forderungen der 3NF erfüllt und bereits in 2NF ist.
Eine Tabelle ist in 2NF, wenn sie die Forderungen der 2NF erfüllt und bereits in 1NF ist.

## Forderungen der 1NF

* Jede Zeile muss eindeutig Identifizierbar sein. Das geschieht durch einen Primärschlüssel (primary key; PK)
* Werte in Zellen müssen atomar sein, D.h. nicht weiter teilbar.
* Keine Listen oder Tabellen oder Aufzählungen in einer Zelle. Keine mehrfach vorkommenden Spalten.

### Wir bringen die CD-Sammlung in Schritt 1 nach NF 

Problem #1: Die Liednamen werden hier aufgezählt.
Problem #2: Zeilen müssen eindeutig identifizierbar sein.

Lösung: Die Aufzählung wird aufgelöst, indem für jedes Lied eine weitere Zeile hinzugefügt wird. 
Lösung: Künstlername + CDTitel + Liedname werden zum zusammengesetzten PK.

```
| **Künstlername** | Geburtsdatum | **CDTitel** | Label | LandKürzel | Land      |** Liedname  **        | Spieldauer |
| Santana          | 20.07.47     | Best of     | TCM   | Bra        | Brasilien | Black Magic Woman     | 56:32      |
| Santana          | 20.07.47     | Best of     | TCM   | Bra        | Brasilien | Europa                | 56:32      |
| Santana          | 20.07.47     | Best of     | TCM   | Bra        | Brasilien | Aqua Marine           | 56:32      |
usw. 

CD-Sammlung (Künstlername, Geburtsdatum, CDTitel, Label, LandKürzel, Land, Liedname, Spieldauer)
```

## Forderungen der 2NF nach Codd

* Tabelle muss bereits in 1 NF sein 
* Alle Nichtschlüssel-Attribute müssen vollständig abhängig vom Primärschlüssel der Tabelle sein. 

### Wir bringen die CD-Sammlung in Schritt 2 nach NF

Für jedes Nichschlüssel-Attribut wird die Frage gestellt: "Können Sie mir den Wert nennen, wenn ich nur einen Teil des zusammengesetzten Primärschlüssels gebe?"

Konkret: "Können Sie mir das Geburtsdatum nennen, wenn ich den Künstlername "Santana" gebe?
Antwort: "Ja" --> Also hängt das Geburtsdatum nur vom Künstlernamen ab. 

Wenn die Antwort "Ja" ist, dann wird jetzt das Nichtschlüsselattribut in eine neue Tabelle verschoben. Der Künstlername wird zum Primärschlüsselattribut in der neuen Tabelle. Die Tabellen sehen jetzt so aus: 

´´´
CD-Sammlung (_Künstlername_, _CDTitel_, LandKürzel, _Liedname_)

Künstler (_Künstlername_, Geburtsdatum)

KünstlerCD (_Künstlername_, _CDTitel_, Label, Landkürzel, Land, Spieldauer)
´´´

## Forderungen der 3NF nach Codd

# Tabelle muss bereits in 2NF sein.
# Es darf keine Abhängigkeiten zwischen Nichtschlüsselattributen geben

Für jedes Nichtschlüsselattribut ist die Frage zu stellen: "Können Sie mir den Wert nennen, wenn ich den Wert eines anderen Nichtschlüsselattributs gebe?

Konkret: "Können Sie mir das Land nennen, wenn ich Ihnen "DE" gebe?"


´´´
3NF_CD-Sammlung (_Künstlername_, _CDTitel_, LandKürzel, _Liedname_)

3NF_Künstler (_Künstlername_, Geburtsdatum)

3NF_KünstlerCD (_Künstlername_, _CDTitel_, Label, Spieldauer)

3NF_Land (_Landkürzel_, Land)

3NF_Label (_Label_, Landkürzel)

´´´ 

Die Tabelle CD_Sammlung hat keine NS_Attribute. Also ist die Tabelle automatisch in 3NF, sobald sie in 2NF ist. 
Die Tabelle Künstler hat nur ein NS-Attribut. Also ist die Tabelle automatisch in 3NF, sobald sie in 2NF ist.
Das Land ist abhängig vom Landkürzel. Konkret: Wenn ich "DE" gebe, dann ist die Antwort eindeutig "Deutschland".
Das abhänige Attribut wird nun ausgeschnitten und in eine neue Tabelle eingefügt. 
Dasjenige Attribut, von dem das Abhängige abhängt, wird zum Schlüssel in der neuen Tabelle.

# Aufgabe Zeugnis

<img width="663" height="842" alt="image" src="https://github.com/user-attachments/assets/010d2a23-53cd-4f47-9eb7-59e94ceefa7e" />


1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_, _Halbjahr_, _Geburtsdatum_, Geburtsort, Beruf, Fachklasse, Fehlstd, UnetschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)

1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_, _Halbjahr_, _Geburtsdatum_,  Beruf, Fachklasse, Fehlstd, UnetschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)

Aufgabe 2
Student (_Nachname_, _Vorname_, _Geburtsdatum_, Geburtsort)


