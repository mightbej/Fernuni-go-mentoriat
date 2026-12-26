# Speichermodell: Verbund in Go

Die Seite zeigt im Modell, wie ein Verbund im Hauptspeicher liegt und wie der Rechner die Zellen eines Felds findet. Schritt 1 zeigt den Bauplan des Typs `eintrag` mit dem Abstand jedes Felds vom Anfang. Schritt 2 zeigt die Rechnung Adresse des Verbunds + Abstand des Felds. Schritt 3 führt ein Programm mit zwei Verbünden in Teilschritten aus. Schritt 4 ist ein Quiz mit fünf Fragen, Schritt 5 bietet vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 8 und zu den Abschnitten 8.2 und 8.2.3 des Kurstexts. Sie ist die vierte von vier HTML-Seiten mit dem gleichen Modell.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-26 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben. Die Reiterfolge ist die aller neuen Lektionen.

Für alle Schritte gilt:

- Der Hauptspeicher ist eine Reihe von Zellen. Jede Zelle fasst 8 Bit, also 1 Byte. Jede Zelle hat eine Nummer, ihre Adresse.
- Neben dem Hauptspeicher zeigt die Seite eine Namenstabelle im Modell. In jeder Zeile stehen ein Name, ein Typ und eine Adresse. Der Wert einer Variable steht nur im Hauptspeicher.
- Die Seite sagt dazu wörtlich: „Diese Tabelle gibt es so nicht. Sie ist ein Modell dafür, wie der Compiler einem Namen einen Typ und eine Adresse zuordnet. Das laufende Programm kennt nur noch Adressen.“ Der Rechner führt keine solche Tabelle und schlägt beim Lauf keinen Namen nach. Auch die kleinen Adressen 100 bis 115 gibt es so nicht.
- Der Typ der Lektion heißt `eintrag` und hat vier Felder: `matrikel int32`, `semester int16`, `note int8`, `versuch int8`. Der Typ `student` aus der Lektion „Verbund in Go“ kommt hier nicht vor, weil er für die Darstellung zu groß ist.
- Der Bauplan des Typs gehört zum Modell. Er steht für das, was der Compiler über die Felder eines Typs weiß: `matrikel` Abstand 0 und 4 Zellen, `semester` Abstand 4 und 2 Zellen, `note` Abstand 6 und 1 Zelle, `versuch` Abstand 7 und 1 Zelle. Eine Variable vom Typ `eintrag` belegt im Modell 8 Zellen.
- Im Modell liegen die Felder lückenlos hintereinander, in der Reihenfolge der Deklaration. Der Abstand eines Felds ist die Summe der Zellen aller Felder davor.
- Die Formel der Lektion: Adresse des Felds = Adresse des Verbunds + Abstand des Felds. Die Adresse des Verbunds steht im Modell in der Namenstabelle, der Abstand im Bauplan. Beide stehen im Modell schon beim Übersetzen fest. Für die Adresse eines Felds liest der Rechner keine Zelle.
- In der Namenstabelle im Modell hat ein Verbund eine einzige Zeile, wie ein Array. Die Felder haben keine eigenen Zeilen.
- Der Unterschied zum Array: Dort sind alle Elemente gleich groß, der Rechner rechnet Index · Zellen je Element, oft erst beim Lauf, weil der Index eine Variable sein darf. Beim Verbund steht der Abstand fertig im Bauplan, weil der Name eines Felds fest im Programm steht.
- Ein echter Compiler darf zwischen zwei Feldern Zellen frei lassen, damit jedes Feld an einer Adresse liegt, auf die der Prozessor schnell zugreifen kann. Beim Typ `eintrag` bleibt keine Zelle frei, weil die Felder von groß nach klein geordnet sind. Das Modell kennt keine freien Zellen. Das Programm „Andere Reihenfolge“ in Schritt 5 zeigt einen Typ, bei dem Go Zellen frei lässt. Die Wörter „Padding“ und „Alignment“ stehen nicht auf der Seite.
- Die Darstellung in Schritt 3 ist die der Lektion „Speichermodell: Zeiger“: Eine Markierung umschließt alle Zellen, die der letzte Teilschritt gelesen oder beschrieben hat. An der Markierung hängt ein Schild: „gelesen“ auf blauem Grund oder „beschrieben“ auf magentafarbenem Grund. Über dem Hauptspeicher steht dazu eine Legende. Je Klick geschieht höchstens eines: Der Rechner liest eine Variable, oder er beschreibt eine.
- In den Schritten 1 und 2 umschließt eine gestrichelte schwarze Linie die Zellen des gewählten Felds. An ihr hängt ein Schild mit dem Ausdruck, zum Beispiel `s.note`.
- Die Variable `s` ist grün, `t` gelb. Die Felder einer Variable sind abwechselnd hell und dunkel getönt, damit ihre Grenzen zu sehen sind.
- Das Modell vereinfacht. Die Adressen sind erfunden. Ein Wert aus mehreren Zellen steht im Modell so, dass die vorderen Bits in der Zelle mit der kleineren Adresse stehen. Ein echter Rechner mit Intel- oder AMD-Prozessor legt die Zellen in umgekehrter Reihenfolge ab. Das steht nicht auf der Seite und nicht im Kurstext.
- Zellen, die Adressen 100 bis 115, die Namenstabelle im Modell und der Bauplan stehen nicht im Kurstext. Unter „Das Modell“ sagt die Lektion, dass es Namenstabelle und kleine Adressen so nicht gibt und dass der Bauplan zum Modell gehört. Im Kurstext steht in Abschnitt 8.2.3: Jedes Feld einer Verbund-Variable ist selbst eine Variable, und Verbund und Felder sind adressierbar.
- Fachwörter wie in der Lektion „Verbund in Go“: Verbund, Verbünde, Verbund-Typ, Verbund-Variable, Feld, Punkt-Notation, Null-Wert.
- Zeiger auf Verbünde behandelt diese Lektion nicht. Sie stehen in der Lektion „Zeiger auf Verbünde“.
- Die Lektion setzt das Modell aus den Lektionen „Speichermodell: Name, Typ und Adresse“ zu Kapitel 4 und „Speichermodell: Arrays“ zu Kapitel 6 voraus, dazu aus der Lektion „Verbund in Go“ den Verbund-Typ, die Punkt-Notation und die Kopie bei der Zuweisung.
- Jeder Schritt 1 bis 3 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt den blauen Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung.
- Die Abschnitte des Kurstexts nennt die Seite nur im Reiter „Bezug zum Kurstext“ und im gelben Kasten unter „Worum es geht“.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. In den Schritten 1 bis 3 kann der Student keinen eigenen Code eingeben.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf den Lektionen „Speichermodell: Name, Typ und Adresse“, „Speichermodell: Arrays“ und „Verbund in Go“ aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - `var a [4]int16` beginnt an der Adresse 100. Wie findet der Rechner `a[2]`? Adresse des Arrays + Index · Zellen je Element, also 100 + 2 · 2 = 104. Das gelingt, weil alle Elemente gleich groß sind. Link auf Schritt 2 der Lektion „Speichermodell: Arrays“.
  - Wie viele Zellen belegt ein `int16`? 2 Zellen. Ein `int8` belegt 1 Zelle, ein `int32` belegt 4. Link auf Schritt 1 der Lektion „Speichermodell: Name, Typ und Adresse“.
  - Was steht in der Namenstabelle im Modell für ein Array? Eine einzige Zeile mit Name, Typ und der Adresse, an der das Array beginnt. Die Auflösung sagt, dass es die Tabelle so nicht gibt.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text stellt die Frage der Lektion: Wie findet der Rechner die Zellen von `s.note`?
- Ein Absatz sagt, warum die Rechnung mit dem Index nicht gelingt: Die Felder sind verschieden groß, und ein Feld hat keinen Index, sondern einen Namen.
- Unter „Das Modell“ steht das Modell mit Zellen, Adressen und der Namenstabelle im Modell, danach, dass es die Tabelle und die kleinen Adressen so nicht gibt. Neu ist der Bauplan eines Verbund-Typs, auch er gehört zum Modell.
- Unter „Der Typ dieser Lektion“ steht die Deklaration von `eintrag` als Code und der Grund für den eigenen Typ: Das Feld `punkte` von `student` allein belegt 48 Zellen.
- Unter „Was die Darstellung zeigt“ steht: Teilschritte, Markierung, Schilder „gelesen“ und „beschrieben“, mit Verweis auf die Lektion „Speichermodell: Zeiger“.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum das Speichermodell eines Verbunds?“ mit zwei Punkten: Kopien vorhersagen, `t = s` kopiert alle Zellen, eine Änderung an `t` lässt `s` unverändert; den Aufwand einschätzen, jede Zuweisung und jede Übergabe an eine Funktion kopiert alle Zellen, `student` belegt im Modell mehr als 48 Zellen, ein Zeiger nur eine Adresse.
- Unter „Wie die Lektion vorgeht“ nennt eine Liste die fünf Schritte. Der Reiter „Bezug zum Kurstext“ zählt nicht als Schritt.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.2
- 8.2.3

## Schritt 1: Der Bauplan des Typs

Reiter: bauplan

### Aufbau der Darstellung

- Oben steht „Ausprobieren: wo beginnt jedes Feld?“ mit einer kurzen Einleitung.
- Darunter eine Reihe mit vier Knöpfen: `matrikel`, `semester`, `note`, `versuch`. Der gewählte Knopf ist grün. Zu Beginn ist `note` gewählt.
- Links der „Hauptspeicher, Zellen 100 bis 107“: acht grüne Zellen der Variable `s`, alle mit dem Bitmuster 00000000. Die Felder sind abwechselnd hell und dunkel getönt. Eine gestrichelte Linie mit dem Schild `s.` und dem Feldnamen umschließt die Zellen des gewählten Felds: `matrikel` 100 bis 103, `semester` 104 und 105, `note` 106, `versuch` 107.
- Rechts der „Bauplan des Typs eintrag im Modell“ als Tabelle mit den Spalten Feld, Typ des Felds, Abstand vom Anfang in Zellen, Zellen des Felds. Die Zeile des gewählten Felds ist gelb hervorgehoben.
- Darunter der Kasten „Was der Bauplan über das Feld sagt“: Typ und Zellen des Felds, welche Felder davor liegen und wie daraus der Abstand entsteht, und welche Zellen das in der Variable `s` ab der Adresse 100 sind.
- Die Zellen lassen sich in diesem Schritt nicht anklicken und nicht ändern.
- Darunter die Unterweisung in vier Abschnitten: „Die Felder liegen hintereinander“ (4 + 2 + 1 + 1 = 8 Zellen), „Der Abstand vom Anfang“ (Summe der Zellen aller Felder davor, das erste Feld hat den Abstand 0), „Der Bauplan gehört zum Typ“ (die Deklaration des Typs reserviert keine Zelle, erst `var s eintrag` reserviert 8), „Was ein echter Compiler anders macht“ (freie Zellen zwischen Feldern, bei `eintrag` keine).
- Im Kasten „Teste dich“ stehen drei Fragen:
  - Abstand von `versuch`: 7, denn davor liegen 4 + 2 + 1 Zellen.
  - Zellen eines Arrays `[3]eintrag` im Modell: 3 · 8 = 24.
  - Ein anderer Typ `termin` mit `jahr int16`, `monat int8`, `tag int8`, `minute int32`: `minute` hat den Abstand 4, eine Variable belegt 8 Zellen.

### Handgriffe

- Ein Feld wählen: Die Zeile im Bauplan, der Kasten und die gestrichelte Linie wechseln.
- Die Auflösungen in „Teste dich“ aufklappen.

### Abschnitte des Kurstexts

- 8.2
- 4.3.4

## Schritt 2: Die Adresse eines Felds

Reiter: adresse

### Aufbau der Darstellung

- Oben steht „Ausprobieren: an welcher Adresse beginnt das Feld?“ mit einer kurzen Einleitung. Der Student soll die Rechnung lesen und voraussagen, welche Zellen die gestrichelte Linie umschließt.
- Darunter zwei Reihen mit Knöpfen: „Variable“ mit `s` und `t`, „Feld“ mit den vier Feldern. Zu Beginn sind `s` und `semester` gewählt.
- Links der „Hauptspeicher, Zellen 100 bis 115“: `s` in den Zellen 100 bis 107 grün, `t` in den Zellen 108 bis 115 gelb, alle mit dem Bitmuster 00000000. Eine gestrichelte Linie mit dem Schild, zum Beispiel `t.note`, umschließt die Zellen des gewählten Felds.
- Rechts die „Namenstabelle im Modell“ mit zwei Zeilen: `s`, `eintrag`, 100, 8 und `t`, `eintrag`, 108, 8. Die Zeile der gewählten Variable ist gelb hervorgehoben.
- Darunter „Die Rechnung“ als Zeile, zum Beispiel „Adresse von t.note = 108 + 6 = 114“, und ein Kasten, der sagt, woher die zwei Zahlen stammen und welche Zellen das Feld belegt.
- Die acht möglichen Rechnungen: `s.matrikel` 100 + 0 = 100, `s.semester` 100 + 4 = 104, `s.note` 100 + 6 = 106, `s.versuch` 100 + 7 = 107, `t.matrikel` 108 + 0 = 108, `t.semester` 108 + 4 = 112, `t.note` 108 + 6 = 114, `t.versuch` 108 + 7 = 115.
- Darunter die Unterweisung: „Die Formel“ als Kasten (Adresse des Felds = Adresse des Verbunds + Abstand des Felds) mit dem Beispiel `s.semester`, „Eine Zeile für den ganzen Verbund“, „Der Unterschied zum Array“, „Ein Feld ist selbst eine Variable“.
- Im Kasten „Teste dich“ stehen drei Fragen:
  - Adresse von `t.versuch`: 108 + 7 = 115.
  - `u` vom Typ `eintrag` beginnt an 200, welche Zellen belegt `u.semester`: 204 und 205.
  - Welcher Ausdruck führt zur Zelle 106: `s.note`, denn 106 − 100 = 6.

### Handgriffe

- Eine Variable und ein Feld wählen: Rechnung, Kasten, Namenstabelle und gestrichelte Linie wechseln.
- Die Auflösungen in „Teste dich“ aufklappen.

### Abschnitte des Kurstexts

- 8.2.3

## Schritt 3: Ein Programm im Speicher

Reiter: programm

### Aufbau der Darstellung

- Oben steht „Ausprobieren: welche Zellen liest und beschreibt das Programm?“ mit einer kurzen Einleitung. Der Student soll vor jedem Klick voraussagen, welche Zellen die Markierung umschließt und welches Schild daran hängt.
- Darunter das Programm mit neun nummerierten Zeilen. Zeile 1 ist die Deklaration des Typs über sechs Textzeilen und steht vor `main`, die Zeilen 2 bis 9 stehen im Rumpf von `main`:
  1. `type eintrag struct { matrikel int32; semester int16; note int8; versuch int8 }`
  2. `var s eintrag`
  3. `s.matrikel = 1234567`
  4. `s.semester = 3`
  5. `s.note = 2`
  6. `var t eintrag`
  7. `t = s`
  8. `t.note = 1`
  9. `fmt.Println(s, t)`
- Die zuletzt ausgeführte Zeile ist hell hinterlegt.
- Das Programm hat 11 Teilschritte. Die Zeilen 7 und 9 haben je zwei, alle anderen einen:
  - Zeile 1: keine Markierung, die Zeile reserviert keine Zelle und legt nur den Bauplan fest.
  - Zeile 2: Markierung „beschrieben“ um die Zellen 100 bis 107, die Namenstabelle bekommt die Zeile für `s`.
  - Zeile 3: Markierung „beschrieben“ um die Zellen 100 bis 103.
  - Zeile 4: Markierung „beschrieben“ um die Zellen 104 und 105.
  - Zeile 5: Markierung „beschrieben“ um die Zelle 106.
  - Zeile 6: Markierung „beschrieben“ um die Zellen 108 bis 115, die Namenstabelle bekommt die Zeile für `t`.
  - Zeile 7, Teilschritt 1: Markierung „gelesen“ um die Zellen 100 bis 107. Teilschritt 2: Markierung „beschrieben“ um die Zellen 108 bis 115.
  - Zeile 8: Markierung „beschrieben“ um die Zelle 114.
  - Zeile 9, Teilschritt 1: Markierung „gelesen“ um die Zellen 100 bis 107. Teilschritt 2: Markierung „gelesen“ um die Zellen 108 bis 115, dazu die Ausgabe `{1234567 3 2 0} {1234567 3 1 0}`.
- Links der „Hauptspeicher, Zellen 100 bis 115“ mit der Legende für die zwei Schilder. Jede Zelle zeigt ihre Adresse und ihr Bitmuster. Freie Zellen sind weiß, die Zellen von `s` grün, die von `t` gelb.
- Unter dem Hauptspeicher zeigt ein Feld eine Zelle groß, mit der Wertigkeit über jedem Bit. Es sagt, zu welchem Feld die Zelle gehört, zum Beispiel „die 2. von 2 Zellen von s.semester mit dem Typ int16“, und liest die Zellen des Felds als Zahl.
- Rechts die „Namenstabelle im Modell“ mit den Spalten Name, Typ, Adresse, Zellen.
- Darunter der Kasten „Was der Rechner in dieser Zeile tut“: oben Zeile und Teilschritt, darunter die Teilschritte der Zeile als Liste, frühere Teilschritte grau. Bei einer Zuweisung an ein Feld nennt er Adresse des Verbunds, Abstand des Felds, die Rechnung und die beschriebenen Zellen.
- Darunter die Unterweisung: „Eine Zuweisung an ein Feld beschreibt nur das Feld“, „Go füllt jedes Feld mit Nullen“ (das Feld `versuch` behält seinen Null-Wert 0), „Die Zuweisung t = s kopiert alle Zellen“ (Zelle für Zelle, ohne die Felder zu unterscheiden), „Zwei Variablen, zwei Bereiche“.
- Im Kasten „Teste dich“ stehen drei Fragen:
  - Markierung bei `t.matrikel = 7654321` nach Zeile 8: Zellen 108 bis 111, Schild „beschrieben“, denn `t` beginnt an der Adresse 108.
  - Welche Zellen beschreibt `t.semester = 5`: 112 und 113.
  - Ein Programm mit `e.semester = 5`, `e.versuch = 2`, `f := e`, `f.semester++`: Ausgabe `{0 5 0 2} {0 6 0 2}`.

### Handgriffe

- „nächster Teilschritt“ führt einen Teilschritt aus.
- „einen Teilschritt zurück“ nimmt den letzten Teilschritt zurück.
- „von vorn“ leert Hauptspeicher und Namenstabelle.
- Ein Klick auf eine Zelle zeigt sie groß. Ein Klick auf eine Zeile der Namenstabelle zeigt die letzte Zelle des ersten Felds groß.
- Ein Klick auf ein Bit der groß gezeigten Zelle schaltet es um. Der Wert des Felds ändert sich sofort, die Namenstabelle bleibt gleich.
- Das Programm selbst lässt sich nicht ändern.

### Abschnitte des Kurstexts

- 8.2
- 8.2.3

## Schritt 4: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Fünf Fragen mit je vier Antworten. Nach einem Klick ist die richtige Antwort grün, eine falsch gewählte rot, darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die Fragen verwenden einen anderen Typ: `termin` mit `jahr int16`, `monat int8`, `tag int8`, `minute int32`.
  1. Wie viele Zellen reserviert die Deklaration des Typs? Keine.
  2. `v` vom Typ `termin` beginnt an 300, wo beginnt `v.tag`? 303.
  3. Welche Zellen beschreibt `v.minute = 615`? 304 bis 307.
  4. Ausgabe nach `u := v` und `u.tag = 16`: `{2027 1 9 0} {2027 1 16 0}`.
  5. Warum lässt sich die Adresse eines Felds nicht wie beim Array aus einer Nummer berechnen? Weil die Felder verschieden groß sein dürfen.

### Handgriffe

- Eine Antwort anklicken.
- Die Leiste nennt die Lösung einer noch nicht beantworteten Frage nicht, sie gibt einen Hinweis.

### Abschnitte des Kurstexts

- 8.2
- 8.2.3

## Schritt 5: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Kasten zum Ausprobieren mit vier Programmen:
  - „Ein Programm im Speicher“: das Programm aus Schritt 3. Ausgabe `{1234567 3 2 0} {1234567 3 1 0}`.
  - „Zellen zählen“: `unsafe.Sizeof(s)` und `unsafe.Offsetof` für die vier Felder. Ausgabe `8` und `0 4 6 7`, wie im Bauplan.
  - „Andere Reihenfolge“: der Typ mit den Feldern in der Reihenfolge `note`, `matrikel`, `versuch`, `semester`. Ausgabe `12` und `0 4 8 10`. Go lässt hinter `note` drei Zellen und hinter `versuch` eine Zelle frei.
  - „Ein Array von Einträgen“: `var liste [3]eintrag`, `liste[1].note = 2`. Ausgabe `24` und `[{0 0 0 0} {0 0 2 0} {0 0 0 0}]`.
- Darüber stehen vier Vorschläge zum Ausprobieren.
- Darunter steht, dass `unsafe.Sizeof` die Zahl der Byte einer Variable und `unsafe.Offsetof` den Abstand eines Felds angibt und dass das Paket `unsafe` im Kurstext nicht vorkommt. Ein weiterer Absatz erklärt die 12 Zellen im Programm „Andere Reihenfolge“.
- Der Kasten „Nächste Schritte“ nennt die Lektion „Zeiger auf Verbünde“ und die drei Lektionen mit dem gleichen Modell in den Kapiteln 4, 6 und 7.
- Ohne Editorlotsen zeigt der Kasten das Programm und die festgehaltene Ausgabe. Mit Editorlotsen lässt sich das Programm ändern und ausführen.

### Handgriffe

- Ein Programm wählen, ändern, ausführen, zurücksetzen.

### Abschnitte des Kurstexts

- 8.2

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Eine Tabelle nennt zu jedem Schritt den Abschnitt und die Seiten im Kurstext, was aus dem Kurstext stammt und was nicht: 8.2 auf den Seiten 199 bis 200, 8.2.3 auf den Seiten 204 bis 205, 4.3.4 auf Seite 63 für die Größe der ganzzahligen Typen.
- Aus dem Kurstext stammen der Verbund-Typ, die Punkt-Notation, die Zuweisung eines ganzen Verbunds und die Aussage, dass jedes Feld selbst eine Variable und adressierbar ist. Bauplan, Abstände, Formel, Zellen, Adressen, Namenstabelle, Teilschritte und das Paket `unsafe` sind Ergänzungen. Unter „Warum das Speichermodell eines Verbunds?“ stammt der Aufwand des Kopierens aus Abschnitt 8.2.7, Seiten 210–211. Das Vorhersagen der Kopien ergänzt die Lektion.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen Abschnitt 2.2 mit dem Datenverbund, Kapitel 6 mit den Arrays und die Abschnitte 8.1 bis 8.2.3 mit ihren Lektionen.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.2
- 8.2.3
- 4.3.4
- 2.2
