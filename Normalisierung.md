# Normalisierung

These: 20% der Daten werden in Excel verwaltet.

## Was ist der Vorteil einer relationalen Datenbank gegenüber Excel?

* Mit Lese- und Schreibrechten kann der Zugriff in Datenbanken gesteuert werden.
* Datenbanken können viel größere Datenmengen effizienter verwalten. Excel ist begrenzt und wird ggf. langsam.
* Bei gleichzeitiger Bearbeitung sind in Excel ggf. Sperrungen der Datei möglich.
* In Excel sind die Daten unter Umständen redundant. Datenbanken vermeiden Redundanz. Redundanz bedeutet, dass Daten mehrfach gespeichert werden und sich dadurch eventuell widersprechen.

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



