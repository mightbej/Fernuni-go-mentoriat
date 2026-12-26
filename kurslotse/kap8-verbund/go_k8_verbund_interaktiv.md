# Verbund in Go

Die Seite ist die neue Lektion 1 zu Kapitel 8. Sie führt den Verbund von Grund auf ein: wozu er dient, wie ein Verbund-Typ deklariert und ein Verbund-Literal geschrieben wird, wie ein Programm auf ein Feld zugreift, was Zuweisung und Vergleich mit einem ganzen Verbund tun und wie ein Array von Verbünden durchlaufen wird. Schritt 6 zeigt vier Fallstricke, Schritt 7 ist ein Quiz mit fünf Fragen, Schritt 8 hat vier Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 8.1, 8.2, 8.2.1, 8.2.2, 8.2.3 und 8.2.5 des Kurstexts.

Die Seite hat elf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 8 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-26 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das begleitende Beispiel ist der Typ `student` mit den Feldern `name string`, `matrikel int` und `punkte [6]int`, in dieser Reihenfolge. `punkte` enthält die Punktzahlen von sechs Einsendeaufgaben.
- Die drei Studenten stammen aus der Lektion „Zweidimensionale Arrays“: Anna, Matrikelnummer 4711, Punktzahlen 18, 25, 9, 30, 22, 14, Summe 118. Ben, 4712, Punktzahlen 20, 17, 28, 12, 26, 19, Summe 122. Cem, 4713, Punktzahlen 11, 30, 24, 27, 8, 21, Summe 121.
- Die Funktion `summe(a [6]int) int` stammt aus der Lektion „Funktionen in Go“ und addiert die sechs Punktzahlen.
- Fachwörter wie im Kurstext: Verbund, Plural „Verbünde“, Verbund-Typ, Verbund-Variable, Feld, Feldname, Feld-Variable, Verbund-Literal, Punkt-Notation, Verbund-Array, Null-Wert. In Go heißt der Verbund `struct`.
- In den Demos hat ein Verbund eine Zeile je Feld: links der Feldname, rechts der Wert. Das Feld `punkte` ist eine Reihe von Elementen, über jedem steht sein Index. Die Variablen stehen in einem Rahmen „Funktion main“. Den Hauptspeicher und Adressen zeigt diese Lektion nicht, das tut die Lektion „Speichermodell: Verbund“.
- In den Demos im Einzelschritt gilt: Gelb markiert ist die Zeile, die das Programm gerade ausführt. Ein grüner Strich links zeigt eine Zeile, die schon gelaufen ist. Grün ist das Feld oder das Element, das die Zeile geändert hat. Gelb ist, was die Zeile liest oder neu anlegt.
- Die Zuweisung eines Verbunds kopiert alle Felder, auch das Array im Feld `punkte`. Das Gleiche gilt für die Übergabe an eine Funktion und für die Variable `v` in `for _, v := range kurs`.
- Zeiger auf Verbünde kommen in dieser Lektion nicht vor. Fragt ein Student, wie eine Funktion einen Verbund von `main` ändert, verweist der Kurslotse auf die Lektion „Zeiger auf Verbünde“.
- Die Lektion verwendet eigene Beispiele statt der Beispiele des Kurstexts. Den Typ `person`, die Lochkarte und das Array `personArr` nennt nur der Reiter „Bezug zum Kurstext“.
- Was im Kurstext steht, die Lektion aber auslässt: der Verbund-Typ ohne Namen, mehrere Felder des gleichen Typs in einer Zeile, die Regel zur Groß- und Kleinschreibung der Feldnamen, die Ausgabe mit `%#v`, der Zeiger auf ein einzelnes Feld mit der Variable `pHeimat`, der Begriff „vergleichbar“ und der Vergleich zweier Adressen. Fragt ein Student danach, verweist der Kurslotse auf Abschnitt 8.2 bis 8.2.5 im Kurstext.
- Jeder Schritt 1 bis 6 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt der blaue Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als die Demo.
- Die Programme verwenden nur, was bis zu dieser Lektion eingeführt ist: Variablen, Zuweisungen, `if`, beide Formen von `for`, Arrays und Funktionen. Slices kommen nicht vor.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos lassen `package main` und `import "fmt"` weg und zeigen Meldungen ohne Zeilen- und Spaltennummer.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektionen „Zweidimensionale Arrays“ und „Funktionen in Go“. In dieser Lektion kommen der Name und die Matrikelnummer zu den Punktzahlen dazu.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Welchen Typ hat ein Array mit den Punktzahlen von drei Studenten in je sechs Einsendeaufgaben? `[3][6]int`. Link auf Schritt 1 der Lektion „Zweidimensionale Arrays“.
  - Dürfen die Elemente eines Arrays verschiedene Typen haben? Nein, alle Elemente haben denselben Element-Typ. Link auf Schritt 1 der Lektion „Arrays in Go“.
  - Was übergibt der Aufruf `summe(punkte)` an die Funktion, wenn `punkte` den Typ `[6]int` hat? Eine Kopie des Arrays. Link auf Schritt 6 der Lektion „Funktionen in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 6.2
- 6.3
- 7.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und zwei festen Codeblöcken. Eine Demo gibt es hier nicht.
- Der erste Codeblock zeigt zwei Arrays: `namen := [3]string{"Anna", "Ben", "Cem"}` und `punkte := [3][6]int{…}` mit den Punktzahlen der drei Studenten. Der Text sagt: Nur der gleiche Index hält den Namen und die Punktzahlen zusammen, und für die Matrikelnummer bräuchte das Programm ein drittes Array.
- Der Text führt die Begriffe Verbund und Feld ein: Ein Verbund fasst Werte verschiedener Typen unter einem Namen zusammen, jedes Feld hat einen Namen und einen Typ.
- Der zweite Codeblock zeigt die Deklaration `type student struct { name string; matrikel int; punkte [6]int }`, je Feld eine Zeile.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum ein Verbund?“ mit drei Punkten: Tauschen in einem Zug, mit einem Verbund genügt eine Tupel-Zuweisung statt getrennter Tausche in zwei Arrays; Suchen in einer Schleife, die im gleichen Element die Matrikelnummer von Ben liest, statt mehrere Arrays mit dem gleichen Index zu lesen; ein Parameter statt vieler, die Parameterliste bleibt gleich, wenn ein Feld dazukommt.
- Unter „Wie die Lektion vorgeht“ nennt eine Liste die acht Schritte. Der Reiter „Bezug zum Kurstext“ zählt nicht als Schritt. Ein Satz davor sagt, dass in Schritt 1 bis 6 zuerst ausprobiert wird, danach erklärt der Text, was zu sehen war, und „Teste dich“ fragt es ab.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.1

## Schritt 1: Wozu ein Verbund

Reiter: wozu

### Aufbau der Darstellung

- Unter „Ausprobieren: zu wem gehören die Punktzahlen nach dem Tausch?“ steht eine Demo im Einzelschritt mit zwei Programmen zur Wahl, „Zwei Arrays“ und „Ein Array von Verbünden“. Beide sollen die Studenten nach dem Namen ordnen und tauschen dazu die ersten zwei Plätze, Cem und Anna.
- Oben steht das Programm mit Zeilennummern, darunter stehen die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, der Rahmen „Funktion main“ mit den Variablen, ein Satz zur Zeile und die Ausgabe.
- „Zwei Arrays“ hat zehn Zeilen: `namen := [3]string{"Cem", "Anna", "Ben"}`, `punkte := [3][6]int{…}` mit den Punktzahlen in der Reihenfolge Cem, Anna, Ben, in Zeile 8 `namen[0], namen[1] = namen[1], namen[0]`, in Zeile 9 `fmt.Println(namen[0], punkte[0])`. Die Ausgabe ist `Anna [11 30 24 27 8 21]`. Das sind die Punktzahlen von Cem.
- „Ein Array von Verbünden“ hat fünfzehn Zeilen: die Deklaration von `student`, `kurs := [3]student{…}` mit Cem, Anna und Ben, in Zeile 13 `kurs[0], kurs[1] = kurs[1], kurs[0]`, in Zeile 14 `fmt.Println(kurs[0].name, kurs[0].punkte)`. Die Ausgabe ist `Anna [18 25 9 30 22 14]`.
- Im Rahmen steht das Array `kurs` mit drei Elementen nebeneinander, über jedem sein Index. Jedes Element ist ein Verbund mit den Zeilen `name`, `matrikel` und `punkte`.
- Die Unterweisung hat zwei Teile. „Zwei Arrays: Nur der Index hält die Daten zusammen“: Zeile 8 tauscht nur die Namen, Go meldet nichts, und tauschst du die Namen, musst du an derselben Stelle auch die Punktzahlen tauschen. „Ein Verbund: Alles wechselt mit“: Zeile 13 tauscht zwei Verbünde als Ganzes.
- „Teste dich“ hat drei Fragen: welche Punktzahlen „Zwei Arrays“ für Anna ausgibt (`[11 30 24 27 8 21]`, die von Cem), welche Zeile hinter Zeile 8 fehlt (`punkte[0], punkte[1] = punkte[1], punkte[0]`), und wie viele Tupel-Zuweisungen ein Tausch bei drei Arrays braucht (drei, mit einem Array von Verbünden eine).

### Handgriffe

- Eines der zwei Programme wählen.
- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 8.1

## Schritt 2: Typ und Literal

Reiter: literal

### Aufbau der Darstellung

- Oben steht fest die Deklaration des Typs `student`.
- Unter „Ausprobieren: welchen Wert bekommt jedes Feld?“ stehen fünf Knöpfe. Jeder zeigt eine Deklaration der Variable `s`, danach die Zeilen `fmt.Println(s)` und `fmt.Printf("%+v\n", s)`. Darunter stehen die Variable `s` mit ihren drei Feldern, die zwei Ausgaben und ein Satz.
- Die fünf Deklarationen und ihre Ausgaben:
  1. `var s student`: `{ 0 [0 0 0 0 0 0]}` und `{name: matrikel:0 punkte:[0 0 0 0 0 0]}`.
  2. Das Literal mit allen Feldern über mehrere Zeilen, `name: "Anna"`, `matrikel: 4711`, `punkte: [6]int{18, 25, 9, 30, 22, 14}`: `{Anna 4711 [18 25 9 30 22 14]}` und `{name:Anna matrikel:4711 punkte:[18 25 9 30 22 14]}`.
  3. `s := student{name: "Anna", matrikel: 4711}`: `{Anna 4711 [0 0 0 0 0 0]}`. Das Feld `punkte` bekommt seinen Null-Wert.
  4. `s := student{matrikel: 4712, name: "Ben"}`: `{Ben 4712 [0 0 0 0 0 0]}`. Die Ausgabe folgt der Reihenfolge der Deklaration.
  5. `s := student{"Anna", 4711, [6]int{18, 25, 9, 30, 22, 14}}`, das Literal ohne Feldnamen: die gleichen Ausgaben wie bei 2.
- „Der Verbund-Typ“: Die Deklaration steht außerhalb von `main` und besteht aus dem Schlüsselwort `type`, dem Namen des Typs, dem Schlüsselwort `struct` und den Feldern in geschweiften Klammern, je Zeile erst der Feldname, dann der Typ, ohne Komma. `student` ist ein Typ und keine Variable. Eine Variable, deren Typ ein Verbund-Typ ist, heißt Verbund-Variable.
- „Das Verbund-Literal“: erst der Name des Typs, dann in geschweiften Klammern je Feld Feldname, Doppelpunkt und Wert. Die Reihenfolge ist frei, ein Feld darf fehlen und bekommt den Null-Wert, über mehrere Zeilen braucht auch die letzte Zeile ein Komma. Go erlaubt auch ein Literal ohne Feldnamen, dann müssen die Werte aller Felder in der Reihenfolge der Deklaration dastehen. Die Lektion verwendet die Schreibweise mit Feldnamen.
- „Die Ausgabe“: `fmt.Println` gibt die Werte der Felder in geschweiften Klammern aus, `fmt.Printf` mit `%+v` setzt vor jeden Wert den Feldnamen.
- „Teste dich“ hat drei Fragen: der Wert eines neuen Felds `aktiv bool` nach `var s student` (`false`), die Ausgabe von `fmt.Println(student{name: "Ben"})` (`{Ben 0 [0 0 0 0 0 0]}`), und welche der Zeilen `var s student` und `student.name = "Ben"` Go nicht übersetzt (die zweite, `student` ist ein Typ).

### Handgriffe

- Eine der fünf Deklarationen wählen.
- Die Auflösungen aufklappen.
- Eine eigene Zeile lässt sich nicht eingeben.

### Abschnitte des Kurstexts

- 8.2
- 8.2.1
- 8.2.2

## Schritt 3: Felder

Reiter: felder

### Aufbau der Darstellung

- Unter „Ausprobieren: welches Feld ändert sich in jeder Zeile?“ steht eine Demo im Einzelschritt: links das Programm, rechts Knöpfe, Rahmen, Satz und Ausgabe.
- Das Programm hat neun Zeilen: `var s student`, `s.name = "Anna"`, `s.matrikel = 4711`, `s.punkte = [6]int{18, 25, 9, 30, 22, 14}`, `s.punkte[2] = 10`, `fmt.Println(s.name, s.punkte[2])`, `fmt.Println(summe(s.punkte))`. Die Deklarationen von `student` und `summe` lässt die Demo weg.
- Die Ausgabe ist `Anna 10` und `119`. Die Summe ist 119 und nicht 118, weil Zeile 6 die dritte Punktzahl von 9 auf 10 gesetzt hat.
- In der Variable `s` ist grün, welches Feld oder Element die Zeile geändert hat. Beim Aufruf von `summe` zeigt eine gestrichelte Anzeige „Rückgabe“ den Wert 119.
- „Die Punkt-Notation“: erst der Name der Verbund-Variable, dann ein Punkt, dann der Feldname. `s.name` verhält sich wie eine Variable vom Typ des Felds und heißt im Kurstext Feld-Variable.
- „Ein Feld mit einem Array“: `s.punkte` ist ein Array vom Typ `[6]int`, `s.punkte[2]` sein Element mit dem Index 2. `summe(s.punkte)` übergibt das Feld wie jedes andere Array.
- „Index oder Name“: Ein Element eines Arrays spricht das Programm mit dem Index an, ein Feld eines Verbunds mit dem Namen.
- „Teste dich“ hat drei Fragen: der Typ von `s.punkte[0]` (`int`), die Ausgabe nach `u := student{name: "Ben", matrikel: 4712}` und `u.matrikel++` (4713), und die Meldung zu `s.alter = 20` (`s.alter undefined (type student has no field or method alter)`).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 8.2.3

## Schritt 4: Der Verbund als Ganzes

Reiter: ganzes

### Aufbau der Darstellung

- Unter „Ausprobieren: was ändert sich in t und was in s?“ steht eine Demo im Einzelschritt: links das Programm, rechts Knöpfe, Rahmen, Satz und Ausgabe.
- Das Programm hat dreizehn Zeilen: `s := student{…}` mit Anna, 4711 und ihren Punktzahlen über mehrere Zeilen, in Zeile 7 `t := s`, in Zeile 8 `fmt.Println(s == t)`, in Zeile 9 `t.name = "Ben"`, in Zeile 10 `t.punkte[0] = 0`, in Zeile 11 `fmt.Println(s == t)`, in Zeile 12 `fmt.Println(s.name, s.punkte[0])`.
- Die Ausgabe ist `true`, `false` und `Anna 18`.
- Im Rahmen stehen zwei Variablen untereinander, `s` und `t`. Nach Zeile 7 ist `t` gelb, weil die Variable neu entstanden ist. Nach Zeile 9 und 10 ist in `t` das geänderte Feld oder Element grün, `s` bleibt unverändert. Hinter den Zeilen 8 und 11 steht ein Schild mit dem Ergebnis des Vergleichs.
- „Die Zuweisung kopiert alle Felder“: `t := s` kopiert den Namen, die Matrikelnummer und alle sechs Punktzahlen. Danach sind `s` und `t` zwei getrennte Variablen. Das Gleiche gilt für die Übergabe an eine Funktion, mit Link auf die Lektion „Zeiger auf Verbünde“.
- „Der Vergleich“: `s == t` vergleicht Feld für Feld. Für Verbünde gibt es nur `==` und `!=`, `<` und `>` sind nicht erlaubt.
- „Deshalb genügt ein Tausch“: Rückblick auf Schritt 1.
- „Teste dich“ hat zwei Fragen: die Ausgabe eines Programms mit Cem, `t := s`, `t.punkte[4] = 10` (`true`, danach `8 false`), und wie viele einzelne Werte `t := s` kopiert (acht).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 8.2.3
- 8.2.5

## Schritt 5: Ein Array von Verbünden

Reiter: array

### Aufbau der Darstellung

- Unter „Ausprobieren: welche Schleife ändert das Array?“ steht eine Demo im Einzelschritt mit zwei Programmen zur Wahl, „Name und Summe“ und „v oder kurs[i]“. Beide beginnen mit `kurs := [3]student{…}` mit Anna, Ben und Cem in den Zeilen 2 bis 6. Die Deklarationen von `student` und `summe` lässt die Demo weg.
- „Name und Summe“ hat fünfzehn Zeilen: `beste := 0`, die Schleife `for i := range kurs` mit `fmt.Println(kurs[i].name, summe(kurs[i].punkte))` und `if summe(kurs[i].punkte) > summe(kurs[beste].punkte) { beste = i }`, am Ende `fmt.Println("Beste Summe:", kurs[beste].name)`. Die Ausgabe ist `Anna 118`, `Ben 122`, `Cem 121` und `Beste Summe: Ben`.
- „v oder kurs[i]“ hat fünfzehn Zeilen: in Zeile 7 bis 9 die Schleife `for _, v := range kurs { v.matrikel = 0 }`, in Zeile 10 `fmt.Println(kurs[0].matrikel)`, in Zeile 11 bis 13 die Schleife `for i := range kurs { kurs[i].matrikel = 0 }`, in Zeile 14 noch einmal `fmt.Println(kurs[0].matrikel)`. Die Ausgabe ist `4711` und `0`.
- Im Rahmen steht das Array `kurs` mit drei Elementen nebeneinander. Gelb markiert ist der Student, bei dem die Schleife gerade steht. Im zweiten Programm steht darunter die Variable `v`, eine Kopie des Elements.
- „Das Array von Verbünden“: `[3]student` ist ein Array-Typ mit der Länge 3 und dem Element-Typ `student`. Im Kurstext heißt ein solches Array Verbund-Array. Der Typname darf vor den inneren Literalen fehlen.
- „Der Zugriff“: `kurs[1]` ist ein `student`, `kurs[1].name` ein `string`, `kurs[1].punkte` ein `[6]int`, `kurs[1].punkte[2]` ein `int`.
- „v ist wieder eine Kopie“: `v.matrikel = 0` ändert nur die Kopie, `kurs[i].matrikel = 0` ändert das Array. Link auf die Fallstricke der Lektion „Arrays in Go“.
- „Teste dich“ hat drei Fragen: der Ausdruck für die dritte Punktzahl des zweiten Studenten (`kurs[1].punkte[2]`, Wert 28), welche Schleife das Array ändert (die zweite), und der Typ von `kurs[2]` (`student`).

### Handgriffe

- Eines der zwei Programme wählen.
- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 8.1
- 6.2

## Schritt 6: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Unter „Ausprobieren: übersetzt Go das Programm?“ stehen vier Knöpfe mit je einem Programm. Darunter stehen die Zeilen des Programms, die Meldung des Compilers und ein Satz. Gelb markiert ist die Zeile, auf die es ankommt.
- Die vier Programme und ihre Meldungen:
  1. „Zu wenige Werte“: `s := student{"Anna", 4711}` ergibt `too few values in struct literal of type student`.
  2. „Feld gibt es nicht“: `s := student{name: "Anna", alter: 20}` ergibt `unknown field alter in struct literal of type student`.
  3. „Kleiner als“: `fmt.Println(s < t)` ergibt `invalid operation: s < t (operator < not defined on struct)`. Mit `s.name < t.name` übersetzt Go das Programm, und es gibt `true` aus.
  4. „Zwei Typen, gleiche Felder“: ein Typ `gast` mit den gleichen Feldern wie `student`, `var g gast = s` ergibt `cannot use s (variable of struct type student) as gast value in variable declaration`.
- Die Unterweisung hat vier Teile, je einen zu einem Fallstrick: „Literal ohne Feldnamen mit zu wenigen Werten“, „Ein Feld, das es nicht gibt“, „Kleiner oder größer“ und „Gleiche Felder, verschiedene Typen“.
- „Teste dich“ hat eine Frage mit vier Zeilen zum Typ `buch` mit den Feldern `titel string`, `jahr int` und `seiten int`: a) `fmt.Println(buch{"Go lernen", 2024})` übersetzt Go nicht, `too few values in struct literal of type buch`. b) `fmt.Println(b.autor)` übersetzt Go nicht, `b.autor undefined (type buch has no field or method autor)`. c) `fmt.Println(b > c)` übersetzt Go nicht, `invalid operation: b > c (operator > not defined on struct)`. d) `fmt.Println(b.seiten > c.seiten)` gibt `false` aus. Go meldet außerdem `declared and not used`: in a) für `b` und `c`, in b) für `c`.

### Handgriffe

- Eines der vier Programme wählen.
- Die Auflösung aufklappen.

### Abschnitte des Kurstexts

- 8.2.1
- 8.2.3
- 8.2.5

## Schritt 7: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Fünf Fragen mit je vier Antworten als Knöpfe. Alle Fragen verwenden den Typ `buch` mit den Feldern `titel string`, `jahr int` und `seiten int`. Nach einem Klick steht darunter, ob die Antwort stimmt und warum. Eine Antwort lässt sich nicht ändern, bis die HTML-Seite neu geladen wird.
- Die Fragen: 1. der Wert von `b.jahr` nach `var b buch`. 2. der Wert von `a.seiten`, nachdem eine Kopie `c` geändert wurde. 3. der Ausdruck für die Seitenzahl des dritten Buchs im Array `regal`. 4. das Ergebnis von `x == y` bei zwei Literalen mit gleichen Werten in verschiedener Schreibweise. 5. der Wert im Array, nachdem eine Schleife mit `for _, v := range regal` das Feld `v.seiten` auf 0 gesetzt hat.
- Solange eine Frage nicht beantwortet ist, nennt der Kurslotse die Lösung nicht. Er gibt einen Hinweis und verweist auf den Schritt, der die Frage erklärt.

### Handgriffe

- Zu jeder Frage eine Antwort wählen.

### Abschnitte des Kurstexts

- 8.2
- 8.2.1
- 8.2.3
- 8.2.5

## Schritt 8: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Editor mit vier Programmen zur Wahl und den Knöpfen „Ausführen“, „Stopp“, „Programm zurücksetzen“ und „Dieses Programm kopieren“. Ausgeführt wird ein Programm nur, wenn der Editorlotse auf dem Rechner des Studenten läuft.
- Die vier Programme:
  1. „Kurs auswerten“: das Programm „Name und Summe“ aus Schritt 5 mit den Deklarationen von `student` und `summe`. Ausgabe: `Anna 118`, `Ben 122`, `Cem 121`, `Beste Summe: Ben`.
  2. „Gerüst: das dickste Buch“: der Typ `buch` und ein Array `regal` mit vier Büchern: „Go von Anfang an“, 2021, 320 Seiten; „Algorithmen“, 2015, 610 Seiten; „Rechnernetze“, 2019, 480 Seiten; „Kurz und gut“, 2023, 150 Seiten. Die Schleife fehlt, das Programm gibt vorerst `Dickstes Buch: Go von Anfang an 320` aus. Mit der Schleife soll es `Dickstes Buch: Algorithmen 610` ausgeben.
  3. „Kopie und Vergleich“: das Programm aus Schritt 4 mit der Deklaration von `student`. Ausgabe: `true`, `false`, `Anna 18`.
  4. „Feld gibt es nicht“: `s := student{name: "Anna", matrikel: 4711}` und `s.alter = 20`. Go meldet `s.alter undefined (type student has no field or method alter)`.
- Eine Liste mit fünf Vorschlägen: das dickste Buch finden, das älteste Buch ausgeben („Algorithmen“ aus dem Jahr 2015), den Typ `student` um ein Feld `semester int` ergänzen, mit zwei Schleifen ineinander jede Punktzahl unter 10 auf 10 setzen, das Programm „Feld gibt es nicht“ reparieren.
- Bei den Vorschlägen nennt der Kurslotse nicht die fertige Lösung. Er gibt einen Hinweis, zum Beispiel auf die Schleife mit `beste` aus Schritt 5.
- Am Ende steht der Kasten „Nächste Schritte“ mit Links auf die Lektionen „Speichermodell: Verbund“ und „Zeiger auf Verbünde“ und auf drei Quizseiten, die die Beispiele des Kurstexts verwenden.

### Handgriffe

- Ein Programm wählen, ändern und ausführen.
- „Programm zurücksetzen“ stellt das ursprüngliche Programm wieder her.

### Abschnitte des Kurstexts

- 8.1
- 8.2.3

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 6.3, Seiten 160–162; 7.2, Seiten 169–170; 8.1, Seiten 195–198. Im Kurstext heißt der Verbund auch Datensatz, englisch Record, und in Go Struct. Unter „Warum ein Verbund?“ stammen das Tauschen in einem Zug und das Suchen in einer Schleife aus dem Kurstext, Seiten 195–198. Den einzelnen Parameter für einen ganzen Studenten ergänzt die Lektion.
  - 1 Wozu ein Verbund: 8.1, Seiten 195–198. Im Kurstext ist das Beispiel eine Lochkarte mit Personalnummer, Nachname, Vorname, Geburtsdatum und Gehalt.
  - 2 Typ und Literal: 8.2, Seiten 199–200; 8.2.1, Seiten 201–202; 8.2.2, Seiten 202–203; Hinweis 8.1, Seite 203. Im Kurstext heißt der Typ `person` und hat die Felder `vorname`, `nachname`, `gebJahr`, `ort` und `verheiratet`. Hinweis 8.1 rät zum Literal mit Feldnamen und nennt als Ausnahmen kleine Typen wie `koordinate` und `rgb`.
  - 3 Felder: 8.2.3, Seiten 204–205; 7.1 ohne 7.1.1 und 7.1.2, Seiten 163–165.
  - 4 Der Verbund als Ganzes: 8.2.3, Seiten 204–205; 8.2.5, Seite 208.
  - 5 Ein Array von Verbünden: 8.1, Seiten 195–198; 6.2, Seiten 156–159. Im Kurstext heißt das Array `personArr`.
  - 6 Fallstricke: 8.2.1, Seiten 201–202; 8.2.5, Seite 208. Die vier Programme und die Meldungen ergänzt die Lektion.
  - 7 Quiz und 8 Selbst ausprobieren: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen diese Abschnitte:
  - Abschnitt 2.2, Seiten 8–10, Datenverbund. Lektion: Variablen, Typen und Speicher, Schritt 3.
  - Kapitel 6, Seiten 151–154, Array-Literal. Lektion: Arrays in Go, Schritt 1.
  - Abschnitt 8.2.4, 8.2.6 und 8.2.7, Seiten 205–211, Zeiger auf Verbünde. Lektion: Zeiger auf Verbünde.
  - Abschnitt 8.3 ohne Unterabschnitte, Seiten 212–214, Hierarchische Verbünde. Lektion: Hierarchische Verbünde.
  - Abschnitt 8.4, Seiten 221–226, Algorithmen auf einem Verbund-Array. Lektionen: Binäre Suche und Bubblesort auf einem Verbund-Array.

### Handgriffe

- Mit den Reitern oben oder mit „Zurück zu Schritt 8“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2
- 6.2
- 6.3
- 7.1
- 7.2
- 8.1
- 8.2
- 8.2.1
- 8.2.2
- 8.2.3
- 8.2.5
