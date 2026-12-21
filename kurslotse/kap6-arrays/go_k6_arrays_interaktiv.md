# Arrays in Go

Die Seite ist die neue Lektion 1 zu Kapitel 6. Sie zeigt das Array: den Typ aus Länge und Element-Typ, das Array-Literal, den Zugriff über den Index, das Durchlaufen mit der for-Klausel und mit der range-Klausel und die Fallstricke dabei. Schritt 6 ist ein Quiz mit fünf Fragen, Schritt 7 hat vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 6, 6.1 und 6.2 des Kurstexts.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Das begleitende Beispiel sind die Punktzahlen von sechs Einsendeaufgaben: `punkte := [6]int{18, 25, 9, 30, 22, 14}`. Die Summe ist 118, die beste Punktzahl 30, der Durchschnitt 19.7 bei einer Nachkommastelle.
- Ein Array ist eine Folge aus einer festen Zahl von Elementen desselben Typs. Der Typ `[6]int` besteht aus der Länge 6 und dem Element-Typ `int`. Die Länge gehört zum Typ und muss eine Konstante sein. `[4]int` und `[6]int` sind verschiedene Typen.
- Der Index beginnt bei 0. Das letzte Element hat den Index `len(a)-1`. Ein Element `a[i]` heißt indizierte Variable und lässt sich lesen und zuweisen wie jede Variable.
- `for i, v := range a` liefert den Index `i` vom Typ `int` und in `v` eine Kopie des Elements. Beide gelten nur im Schleifenrumpf. Eine Zuweisung an `v` ändert das Array nicht.
- Die Lektion verwendet eigene Beispiele statt der Beispiele des Kurstexts. Die Lottozahlen, das Array mit 11, 22, 33 und 44 und das Array mit 8, −5, 14 und 3 nennt nur der Reiter „Bezug zum Kurstext“.
- Zweidimensionale Arrays (Abschnitt 6.3) und Slices (Abschnitt 6.4) kommen in den Schritten nicht vor. Der Reiter „Bezug zum Kurstext“ nennt sie, die Slices in einem Kasten „Ausblick“. Zu Abschnitt 6.3 gibt es die eigene Lektion „Zweidimensionale Arrays“, mit Link unter „Nächste Schritte“ und im Reiter „Bezug zum Kurstext“. Fragt ein Student danach, verweist der Kurslotse auf diese Abschnitte im Kurstext.
- Was im Kurstext steht, die Lektion aber auslässt: das Literal über mehrere Zeilen mit einem Komma am Ende, ein Literal mit Variablen, das Array der Länge 0, Index-Positionen im Literal wie `[8]int{5, 2: 8, 4: -2}`, `for range a` ohne Variablen und die range-Klausel über eine ganze Zahl, `for i := range 10`, seit Go 1.22.
- Jeder Schritt 1 bis 5 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt der blaue Kasten „Teste dich“ mit zwei oder drei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Die Programme verwenden nur, was bis zu dieser Lektion eingeführt ist: Variablen, Konstanten, Zuweisungen, `if`, `switch`, beide Formen von `for` und `break`. Funktionen, Slices und `append` kommen nicht vor.
- Auf der Seite läuft kein Go. Der Browser rechnet. Die Demos zeigen Meldungen ohne Zeilen- und Spaltennummer.
- Wie ein Array im Hauptspeicher liegt, zeigt erst die nächste Lektion „Speichermodell: Arrays“.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektion „Die switch-Anweisung“, in der das Programm aus einer einzigen Punktzahl eine Note berechnet hat. Jetzt kommen mehrere Punktzahlen dazu, und eine for-Klausel läuft über alle.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Was gibt `for i := 0; i < 6; i++ { fmt.Println(i) }` aus? Die Zahlen 0 bis 5, der Rumpf läuft sechsmal, die siebte Prüfung `6 < 6` ergibt `false`. Link auf Schritt 2 der Lektion „Die for-Anweisung mit for-Klausel“.
  - Welchen Wert hat `n` nach `var n int`? 0, der Null-Wert. Bei `bool` ist er `false`, bei `string` der leere String. Link auf Schritt 1 der Lektion „Variablen“.
  - Was legt der Typ einer Variable fest? Welche Werte sie annehmen kann, wie viele Zellen sie belegt und wie ihre Bits zu lesen sind. Link auf Schritt 1 der Lektion „Speichermodell: Name, Typ und Adresse“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.5.3.2
- 3.3.3

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und zwei festen Codeblöcken. Eine Demo gibt es hier nicht.
- Der erste Codeblock legt sechs Variablen `p1` bis `p6` mit den Punktzahlen an und gibt ihre Summe aus. Der Text sagt: Keine Schleife kann über `p1` bis `p6` laufen, denn jeder Name muss einzeln im Programm stehen.
- Der zweite Codeblock zeigt `punkte := [6]int{18, 25, 9, 30, 22, 14}` und die Ausgabe `[18 25 9 30 22 14]`. Jeder Wert hat einen Index, über den eine Schleife ihn anspricht.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum ein Array?“ mit zwei Punkten: mehr Werte, gleicher Code, die Schleife bis `len(punkte)` bleibt; Grundlage für viele Verfahren, etwa das Sortieren in den Programmierübungen zu Kapitel 6.
- Eine Liste nennt die acht Schritte der Lektion, Schritt 8 ist der Bezug zum Kurstext. Ein Satz davor sagt, dass in Schritt 1 bis 5 zuerst ausprobiert wird, danach erklärt der Text, was zu sehen war, und „Teste dich“ fragt es ab.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 6

## Schritt 1: Typ und Literal

Reiter: literal

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Deklarationen“ mit einer kurzen Einleitung. Darin sechs Knöpfe:
  - `punkte := [6]int{18, 25, 9, 30, 22, 14}`, Typ `[6]int`.
  - `var punkte [6]int = [6]int{18, 25, 9, 30, 22, 14}`, die ausführliche Form, gleiches Ergebnis.
  - `werte := [5]float64{1.5, -2.25}`, Ausgabe `[1.5 -2.25 0 0 0]`.
  - `var leer [6]int`, Ausgabe `[0 0 0 0 0 0]`.
  - `namen := [3]string{"Anna", "Ben", "Cem"}`, Ausgabe `[Anna Ben Cem]`.
  - `drei := [...]int{7, 3, 5}`, Typ `[3]int`.
- Darunter die Deklaration mit `fmt.Println`, das Array als Reihe von Kästen mit dem Index über jedem Kasten, Typ, Länge und Ausgabe, dazu eine Erklärung.
- Nach der Demo unter „Der Array-Typ“: Eine Liste erklärt die zwei Teile des Typs `[6]int`: die Länge in eckigen Klammern, die beim Übersetzen feststeht und eine Konstante sein muss, und den Element-Typ. `[4]int` und `[6]int` sind verschiedene Typen.
- Unter „Das Array-Literal“: erst der Typ, dann die Werte in geschweiften Klammern. Fehlende Werte bekommen den Null-Wert, `var leer [6]int` hat sechs Nullen, `[...]int{7, 3, 5}` hat den Typ `[3]int`. `fmt.Println` gibt ein Array in eckigen Klammern aus.
- Am Ende der blaue Kasten „Teste dich“: `[...]int{4, 8}` hat den Typ `[2]int`. `var a [3]int` gibt `[0 0 0]` aus. `[4]int` und `[6]int` sind nicht der gleiche Typ.

### Handgriffe

- Eine der sechs Deklarationen wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 6

## Schritt 2: Index

Reiter: index

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: lesen und zuweisen“ mit einer kurzen Einleitung. Darin das Array `punkte` als Reihe von Kästen, die sich anklicken lassen. Das gewählte Element ist gelb, das Element nach einer Zuweisung grün. Darunter ein Eingabefeld „Neuer Wert“, der Knopf „punkte[i] = Wert“ und „Von vorn“.
- Ein Codeblock zeigt die Zeilen in Go mit der Ausgabe als Kommentar: das Literal, die letzte Zuweisung, `punkte[i]`, das ganze Array, `len(punkte)` und das letzte Element.
- Nach der Demo unter „Der Index“: Der Text erklärt: Der Index beginnt bei 0, wie bei den Bytes eines Strings. `punkte[i]` ist eine indizierte Variable. Ein Codeblock zeigt `punkte[2]` mit dem Wert 9, die Zuweisung `punkte[2] = 12` und die Ausgabe `[18 25 12 30 22 14]`.
- Unter „Die Länge“: `len(punkte)` ist 6, das letzte Element ist `punkte[len(punkte)-1]`, hier 14.
- Am Ende der blaue Kasten „Teste dich“: Das dritte Element hat den Index 2. `punkte[len(punkte)-1]` ist 14. `w := [4]int{5, 1, 7, 2}`, `w[0] = w[2]`, `w[3] = w[1] + 10` ergibt `[7 1 7 11]`.

### Handgriffe

- Ein Element anklicken.
- Im Feld „Neuer Wert“ eine ganze Zahl von −999 bis 999 eintragen und mit dem Knopf oder der Eingabetaste zuweisen.
- „Von vorn“ stellt das Array auf 18, 25, 9, 30, 22, 14 zurück.
- Einen Index außerhalb des Arrays kann der Student hier nicht wählen. Das zeigt Schritt 5.

### Abschnitte des Kurstexts

- 6.1
- 4.6.2.1

## Schritt 3: Durchlaufen mit der for-Klausel

Reiter: durchlaufen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile für Zeile“ mit einer kurzen Einleitung. Darin zwei Programme zur Wahl:
  - „Summe“: `summe := 0`, `for i := 0; i < len(punkte); i++ {`, `summe += punkte[i]`, `fmt.Println(i, punkte[i], summe)`, `}`, `fmt.Println("Summe:", summe)`. Ausgabe `0 18 18`, `1 25 43`, `2 9 52`, `3 30 82`, `4 22 104`, `5 14 118`, `Summe: 118`.
  - „Beste Punktzahl“: `beste := punkte[0]`, `for i := 1; i < len(punkte); i++ {`, `if punkte[i] > beste {`, `beste = punkte[i]`. Ausgabe `Beste Punktzahl: 30`.
- Darunter das Programm mit Zeilennummern, die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, das Array `punkte` als Kästen mit dem gelb markierten Element des Schleifendurchlaufs, die übrigen Variablen als blaue Kästen, ein Kasten mit dem Text zum Schritt und die Ausgabe.
- Hinter der Zeile mit der for-Klausel steht ein Schild: grau für Init- und Post-Anweisung, grün oder rot für das Ergebnis der Schleifenbedingung. Hinter der Zeile mit `if` steht das Ergebnis der Bedingung. Der Kasten `i` erscheint mit der Init-Anweisung und verschwindet hinter der Schleife.
- Nach der Demo unter „Das Muster der for-Klausel“: Ein Codeblock zeigt das Muster `for i := 0; i < len(punkte); i++`. Eine Liste erklärt die drei Teile: Der Index beginnt beim ersten Element, im Rumpf ist `i` höchstens `len(punkte)-1`, `i++` geht zum nächsten Element. Mit `len(punkte)` statt 6 bleibt die Schleife richtig, wenn sich die Länge ändert.
- Unter „Summe und beste Punktzahl“: `summe` beginnt bei 0, jedes Element kommt dazu. `beste` beginnt mit dem ersten Element, die Schleife beginnt deshalb beim Index 1 und übernimmt jedes größere Element.
- Am Ende der blaue Kasten „Teste dich“: Mit `i <= len(punkte)` bricht das Programm im siebten Durchlauf ab, `panic: runtime error: index out of range [6] with length 6`. Bei 6 Elementen läuft der Rumpf sechsmal, die Bedingung wird siebenmal geprüft. Bei `[5]int{4, 10, 3, 8, 6}` ist `summe` nach dem zweiten Durchlauf 14.

### Handgriffe

- Ein Programm wählen: Der Lauf beginnt bei Zeile 1.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Werte und Programme lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 6.2
- 5.5.3.2

## Schritt 4: Durchlaufen mit der range-Klausel

Reiter: range

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile für Zeile“ mit einer kurzen Einleitung. Darin drei Programme zur Wahl:
  - „i, v := range“: `summe := 0`, `for i, v := range punkte {`, `summe += v`, `fmt.Println(i, v, summe)`. Gleiche Ausgabe wie „Summe“ in Schritt 3, zuletzt `Summe: 118`.
  - „_, v := range“: `summe := 0`, `for _, v := range punkte {`, `summe += v`. Ausgabe `Summe: 118`.
  - „i := range“: `for i := range punkte {`, `punkte[i] += 2`, danach `fmt.Println(punkte)`. Ausgabe `[20 27 11 32 24 16]`. Die Kästen des Arrays ändern sich mit.
- Darunter die gleiche Anordnung wie in Schritt 3. Hinter der Zeile mit `range` steht ein graues Schild „range: Index 0“ bis „range: Index 5“, zuletzt ein rotes Schild „range: kein weiteres Element“.
- Nach der Demo unter „Die range-Klausel“: Ein Codeblock zeigt `for i, v := range punkte {`. Eine Liste erklärt: rechts von `range` das Array, `i` der Index vom Typ `int`, `v` vom Element-Typ mit dem Wert von `punkte[i]`. Beide gelten nur im Schleifenrumpf. `v` steht für „value“. Anfang, Bedingung und Schrittweite ergeben sich aus dem Array.
- Unter „Eine Variable weglassen“: nur der Wert mit `for _, v := range punkte`, denn eine ungenutzte Variable übersetzt Go nicht; nur der Index mit `for i := range punkte`, passend, wenn die Schleife die Elemente ändert.
- Danach ein zweiter Block „Ausprobieren: Wert oder Index ändern“ mit einer kurzen Einleitung. Beide Programme wollen jede Punktzahl verdoppeln. Darin zwei Programme zur Wahl:
  - „v = v * 2“: `for _, v := range punkte {`, `v = v * 2`, `}`, `fmt.Println(punkte)`. Der Kasten `v` zeigt den verdoppelten Wert, das Array bleibt unverändert. Ausgabe `[18 25 9 30 22 14]`.
  - „punkte[j] = punkte[j] * 2“: `for j := range punkte {`, `punkte[j] = punkte[j] * 2`, `}`, `fmt.Println(punkte)`. Das geänderte Element wird grün. Ausgabe `[36 50 18 60 44 28]`.
- Nach dieser Demo unter „Wert oder Index“: `v` ist eine eigene Variable mit einer Kopie des Elements, `v = v * 2` ändert nur die Kopie. `punkte[j]` ist das Element im Array selbst. Regel: Zum Lesen genügt `v`, zum Ändern braucht die Schleife den Index. Ein Satz verweist auf Kapitel 7: Auch eine Funktion bekommt nur eine Kopie ihres Arguments. Ein Absatz sagt: Über einen String liefert die range-Klausel den Index des Bytes, an dem ein Zeichen beginnt, für `"Tür"` die Indizes 0, 1 und 3, weil das ü zwei Bytes belegt. Link auf die Lektion „Strings in Go“.
- Thomas' Anlass für diesen Block: In Sitzung 6 am 19.12.2026 bereitete den Studenten Schwierigkeiten, dass `v` eine Kopie ist. Fragt ein Student nach Slices, wie in Thomas' Programm `range_beispiel.go` mit `[][]int`: Die Lektion bleibt bei Arrays, der Gedanke ist der gleiche.
- Am Ende der blaue Kasten „Teste dich“: Nur die Werte von `w` ausgeben mit `for _, v := range w {`. Zu `for i, v := range punkte { summe += v }` meldet Go `declared and not used: i`. `m := [3]int{5, 7, 9}` mit `for _, v := range m { v = v + 1 }` gibt `[5 7 9]` aus, mit `for i := range m { m[i] = m[i] + 1 }` stünde `[6 8 10]` im Array. Mit `v = 0` übersetzt Go die Schleife nicht (`declared and not used: v`), das sagt die Auflösung auch. Befund des Lektorats vom 2026-12-20, vorher stand dort `v = 0`.

### Handgriffe

- In jeder der zwei Demos ein Programm wählen: Der Lauf beginnt bei Zeile 1.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Werte und Programme lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 6.2
- 5.1.5

## Schritt 5: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was Go dazu sagt“ mit einer kurzen Einleitung. Darin sechs Knöpfe:
  - „Index als Konstante“: `fmt.Println(punkte[6])`. Meldung des Compilers `invalid argument: index 6 out of bounds [0:6]`.
  - „Index als Variable“: `i := 6`, `fmt.Println(punkte[i])`. Abbruch zur Laufzeit `panic: runtime error: index out of range [6] with length 6`.
  - „v ist eine Kopie“: `for _, v := range punkte { v += 2 }`, danach `fmt.Println(punkte)`. Ausgabe unverändert `[18 25 9 30 22 14]`.
  - „Länge aus einer Variable“: `n := 6`, `var punkte [n]int`. Meldung `invalid array length n`.
  - „Zu viele Werte“: `[6]int{18, 25, 9, 30, 22, 14, 27}`. Meldung `index 6 is out of bounds (>= 6)`.
  - „Andere Länge“: `var punkte [6]int = [4]int{18, 25, 9, 30}`. Meldung `cannot use [4]int{…} (value of type [4]int) as [6]int value in variable declaration`.
- Darunter das Programm mit der gelb markierten Zeile, die Art des Ergebnisses (Meldung des Compilers, Abbruch zur Laufzeit oder Ausgabe), das Ergebnis und eine Erklärung.
- Unter „Ein Index außerhalb des Arrays“: Ist der Index eine Konstante, übersetzt der Compiler das Programm nicht. Ist er eine Variable, übersetzt Go das Programm, und es bricht zur Laufzeit ab. Go prüft jeden Zugriff.
- Unter „v ist eine Kopie“: Ein Satz verweist auf die Demo „Wert oder Index ändern“ in Schritt 4. Eine Zuweisung an `v` ändert das Array nicht, richtig ist `punkte[i] += 2`.
- Unter „Die Länge ist eine Konstante“: Eine Variable als Länge übersetzt Go nicht. `[4]int` passt nicht in `[6]int`. Ein Literal darf nicht mehr Werte nennen, als das Array Elemente hat.
- Am Ende der blaue Kasten „Teste dich“: Mit `a := [3]int{1, 2, 3}` meldet `a[3]` beim Übersetzen `invalid argument: index 3 out of bounds [0:3]`, `a[k+1]` mit `k := 2` bricht ab mit `index out of range [3] with length 3`, `a[len(a)-1]` gibt 3 aus. `for _, v := range punkte { v = 0 }` übersetzt Go nicht, Meldung `declared and not used: v`; richtig ist `for i := range punkte { punkte[i] = 0 }`.

### Handgriffe

- Eines der sechs Programme wählen. Ein Eingabefeld gibt es nicht.
- Fragt der Student nach einem Programm, bekommt er erst einen Hinweis auf den Weg, wenn er die Erklärung noch nicht gelesen hat.

### Abschnitte des Kurstexts

- 6.1
- 6.2
- 6

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Fünf Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `z := [5]int{3, 8}`, `fmt.Println(z)`. A) `[3 8]`, B) `[3 8 0 0 0]`, richtig, C) `[0 0 0 3 8]`, D) Go übersetzt das Programm nicht.
  - Frage 2: `t := [...]int{4, 9, 2, 7}`, `fmt.Println(t[len(t)-2])`. A) 9, B) 2, richtig, C) 7, D) Go übersetzt das Programm nicht.
  - Frage 3: `w := [4]int{2, 5, 1, 6}`, Summe der Werte größer als 2 mit `for _, v := range w`. A) 14, B) 11, richtig, C) 6, D) 5.
  - Frage 4: Welche Deklaration übersetzt Go? A) `n := 3; var a [n]int`, B) `b := [3]int{1, 2, 3, 4}`, C) `c := [...]int{1, 2, 3}`, richtig, D) `var d [2]int = [3]int{1, 2, 3}`.
  - Frage 5: `m := [3]int{4, 6, 8}`, `for i := range m { m[i] = m[i] / 2 }`, `fmt.Println(m)`. A) `[4 6 8]`, B) `[2 3 4]`, richtig, C) `[0 1 2]`, D) Go übersetzt das Programm nicht.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 6
- 6.1
- 6.2

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt „Punkte auswerten“: Eine einzige Schleife berechnet Summe und beste Punktzahl. Für den Durchschnitt wandelt `float64(…)` Summe und Länge um (Link auf die Lektion „Typkonvertierung in Go“), sonst ergäbe 118 / 6 ganzzahlig 19. `%.1f` gibt eine Nachkommastelle aus.
- Vier Vorschläge: zählen, wie viele Aufgaben mindestens 15 Punkte haben (Ergebnis 4: 18, 25, 30 und 22); eine Variable `schlechteste` für die kleinste Punktzahl (Ergebnis 9); eine siebte Punktzahl ins Literal schreiben und dazu die Länge im Typ auf 7 ändern, die Schleife bleibt gleich, weil sie `range` oder `len(punkte)` benutzt; „Länge aus einer Variable“ reparieren, etwa mit `const n = 6`.
- Ein Kasten mit vier Programmen zur Auswahl, alle mit `punkte := [6]int{18, 25, 9, 30, 22, 14}` außer dem vierten:
  - „Punkte auswerten“: `for _, v := range punkte` mit Summe und bester Punktzahl, Ausgabe `Punktzahlen: [18 25 9 30 22 14]`, `Summe: 118`, `Durchschnitt: 19.7`, `Beste Punktzahl: 30`.
  - „Mit for-Klausel“: `for i := 0; i < len(punkte); i++` und `fmt.Println("Aufgabe", i+1, "Punkte:", punkte[i])`. Ausgabe `Aufgabe 1 Punkte: 18` bis `Aufgabe 6 Punkte: 14`.
  - „Bonuspunkte“: `for i := range punkte { punkte[i] += 2 }`. Ausgabe `[20 27 11 32 24 16]`.
  - „Länge aus einer Variable“: `n := 6`, `var punkte [n]int`, `fmt.Println(n, punkte)`. Go übersetzt das Programm nicht und meldet in Zeile 7 `invalid array length n`.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Speichermodell: Arrays“, die Lektion „Zweidimensionale Arrays“ für ein Array aus Arrays, danach die Programmierübung „Sortieren mit Bubble Sort“, die Lektion „Funktionen in Go“ aus Kapitel 7, in der aus der Summe und der besten Punktzahl zwei Funktionen werden, und das Quiz zu den Arrays.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 6.2
- 4.7
- 4.2.1

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Absatz sagt, dass die Lektion den Abschnitten 6, 6.1 und 6.2 folgt, eigene Beispiele verwendet und die Fallstricke ergänzt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 5.5.3.2, Seiten 142–146; 3.3.3, Seiten 29–30; 6, Seiten 151–154. Im Kurstext sind es die Lottozahlen 3, 17, 24, 31, 36 und 47. Die Gründe unter „Warum ein Array?“ ergänzt die Lektion.
  - 1 Typ und Literal: 6, Seiten 151–154. Literal über mehrere Zeilen, Literal mit Variablen und Array der Länge 0 lässt die Lektion aus.
  - 2 Index: 6.1, Seiten 154–155; 4.6.2.1, Seiten 105–107. Im Kurstext das Array mit 11, 22, 33 und 44. Index-Positionen im Literal lässt die Lektion aus.
  - 3 Durchlaufen mit der for-Klausel: 6.2, Seiten 156–159. Im Kurstext ein Programm mit 8, −5, 14 und 3.
  - 4 Durchlaufen mit der range-Klausel: 6.2, Seiten 156–159; 5.1.5, Seiten 122–123. `for range a` und `for i := range 10` aus Hinweis 6.1 lässt die Lektion aus.
  - 5 Fallstricke: 6.1, Seiten 154–155; 6.2, Seiten 156–159; 6, Seiten 151–154. Im Kurstext endet die Meldung des Compilers zum Array der Lottozahlen mit `[0:4]`, Go nennt `[0:6]`.
  - 6 Quiz: 6, 6.1 und 6.2, Seiten 151–159.
  - 7 Selbst ausprobieren: 6.2, Seiten 156–159; 4.7, Seiten 109–111; 4.2.1, Seiten 54–57.
- Ein gelber Kasten „Ausblick: Slices“: Ein Slice ist ein Array, dessen Länge wachsen kann. Der Kurstext zeigt Slices nur in Abschnitt 6.4, Seite 162. Alle Beispiele des Kurses verwenden Arrays.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2, Seiten 8–10, zusammengesetzte Typen; 4.6.2.1, Seiten 105–107, Index bei Strings; 6.1, Seiten 154–155, Arrays im Speicher mit Link auf „Speichermodell: Arrays“; 6.3, Seiten 160–162, höherdimensionale Arrays mit Link auf „Zweidimensionale Arrays“; 6.4, Seite 162, Slices; 7.2, Seiten 169–170, Array als Argument.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2
- 3.3.3
- 4.2.1
- 4.6.2.1
- 4.7
- 5.1.5
- 5.5.3.2
- 6
- 6.1
- 6.2
- 6.3
- 6.4
- 7.2
