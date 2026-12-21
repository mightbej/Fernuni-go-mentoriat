# Zweidimensionale Arrays in Go

Die Seite ist die neue Lektion 3 zu Kapitel 6. Sie zeigt das zweidimensionale Array: ein Array, dessen Element-Typ selbst ein Array-Typ ist, das Literal Zeile für Zeile, den Zugriff mit zwei Indizes und das Durchlaufen mit zwei verschachtelten Schleifen. Schritt 4 ist ein Quiz mit fünf Fragen, Schritt 5 hat vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zur Lektion „Arrays in Go“. Die Seite gehört zu Abschnitt 6.3 des Kurstexts.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext als Schritt 6. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Das begleitende Beispiel sind die Punktzahlen von drei Studenten, Anna, Ben und Cem, in sechs Einsendeaufgaben: `punkte := [3][6]int{{18, 25, 9, 30, 22, 14}, {20, 17, 28, 12, 26, 19}, {11, 30, 24, 27, 8, 21}}`. Annas Zeile ist das Array aus der Lektion „Arrays in Go“. Die Summen je Student sind 118, 122 und 121, die beste Summe hat Ben. Die Summen je Aufgabe sind 49, 72, 61, 69, 56 und 54.
- Jede Zeile ist ein Student, jede Spalte eine Aufgabe. `punkte[i][j]` ist das Element in Zeile `i` und Spalte `j`. `punkte[i]` ist die ganze Zeile `i`, ein Array vom Typ `[6]int`. `len(punkte)` ist 3, `len(punkte[i])` ist 6.
- Genau genommen hat jedes Array in Go eine Dimension. Ein zweidimensionales Array ist ein Array, dessen Elemente Arrays sind. Den Typ `[3][6]int` liest man von links: ein Array der Länge 3 mit dem Element-Typ `[6]int`.
- Die Lektion verwendet eigene Beispiele statt der Beispiele des Kurstexts. Die zwei Matrizen des Kurstexts, `[3][2]int` mit den Zeilen 1 2, 3 4 und 5 6 und die Matrix `b` vom Typ `[3][4]int`, deren negative Elemente ein Programm auf 0 setzt, nennt nur der Reiter „Bezug zum Kurstext“. Die Lektion spricht von Zeilen und Spalten. Das Wort „Matrix“ verwendet der Kurstext.
- Slices (Abschnitt 6.4) kommen in den Schritten nicht vor. Der Reiter „Bezug zum Kurstext“ nennt sie in einem Kasten „Ausblick“. `append` kommt auf der Seite nicht vor. Fragt ein Student danach, verweist der Kurslotse auf Abschnitt 6.4 im Kurstext.
- Was im Kurstext steht, die Lektion aber auslässt: Arrays mit mehr als zwei Dimensionen, die Ausgabe mit `fmt.Print` und dem Verb `%3v`.
- Jeder Schritt 1 bis 3 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt der blaue Kasten „Teste dich“ mit drei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Die Programme verwenden nur, was bis zu dieser Lektion eingeführt ist: Variablen, Konstanten, Zuweisungen, `if`, `switch`, beide Formen von `for`, `break` und Arrays mit einer Dimension. Funktionen, Slices und `append` kommen nicht vor.
- Auf der Seite läuft kein Go. Der Browser rechnet. Die Demos zeigen Meldungen ohne Zeilen- und Spaltennummer.
- Die verschachtelten Schleifen bereiten die Programmierübung „Sortieren mit Bubble Sort“ vor.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektion „Arrays in Go“, in der ein Array die sechs Punktzahlen eines einzigen Studenten aufgenommen hat. Jetzt kommen zwei weitere Studenten dazu.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Welchen Typ hat `punkte := [6]int{18, 25, 9, 30, 22, 14}`, und aus welchen zwei Teilen besteht er? `[6]int`, aus der Länge 6 und dem Element-Typ `int`. Link auf Schritt 1 der Lektion „Arrays in Go“.
  - Mit welchem Ausdruck liest man das letzte Element, ohne die Zahl 5 zu schreiben? `punkte[len(punkte)-1]`, hier 14. Link auf Schritt 2 der Lektion „Arrays in Go“.
  - Was gibt die Summe über `w := [4]int{3, 7, 2, 8}` mit `for i := 0; i < len(w); i++` aus? 20. Link auf Schritt 3 der Lektion „Arrays in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 6
- 6.1
- 6.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text, einer Tabelle und zwei festen Codeblöcken. Eine Demo gibt es hier nicht.
- Die Tabelle zeigt die Punktzahlen von Anna, Ben und Cem in den Aufgaben 1 bis 6.
- Der erste Codeblock legt drei Arrays `anna`, `ben` und `cem` vom Typ `[6]int` an. Der Text sagt: Über jedes Array kann eine Schleife laufen, über die drei Namen nicht. Das ist das gleiche Problem wie bei `p1` bis `p6` in der Lektion „Arrays in Go“.
- Der zweite Codeblock zeigt das Literal `punkte := [3][6]int{…}` über fünf Zeilen und die Ausgabe `[[18 25 9 30 22 14] [20 17 28 12 26 19] [11 30 24 27 8 21]]`.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum ein zweidimensionales Array?“ mit drei Punkten: Tabellen aller Art wie Stundenplan, Spielfeld oder Sitzplan; Matrizen aus der linearen Algebra; nach Zeilen und nach Spalten auswerten, die Summe einer Spalte sind die Punkte aller Studenten in einer Aufgabe.
- Eine Liste nennt die sechs Schritte der Lektion, Schritt 6 ist der Bezug zum Kurstext. Ein Satz davor sagt, dass in Schritt 1 bis 3 zuerst ausprobiert wird, danach erklärt der Text, was zu sehen war, und „Teste dich“ fragt es ab.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 6.3

## Schritt 1: Typ und Literal

Reiter: literal

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Deklarationen“ mit einer kurzen Einleitung. Darin fünf Knöpfe:
  - `punkte := [3][6]int{…}` über fünf Zeilen, Typ `[3][6]int`, 3 Zeilen mit je 6 Spalten.
  - `var leer [3][6]int`, Ausgabe `[[0 0 0 0 0 0] [0 0 0 0 0 0] [0 0 0 0 0 0]]`.
  - `teil := [3][6]int{{18, 25}, {20}}`, Ausgabe `[[18 25 0 0 0 0] [20 0 0 0 0 0] [0 0 0 0 0 0]]`.
  - `noten := [2][3]float64{{1.3, 2.0, 1.7}, {3.3, 2.7, 4.0}}`, Ausgabe `[[1.3 2 1.7] [3.3 2.7 4]]`.
  - „Ohne Komma am Ende“: das Literal über fünf Zeilen, die letzte Zeile ohne Komma. Go übersetzt das Programm nicht und meldet `syntax error: unexpected newline in composite literal; possibly missing comma or }`. Das Gitter bleibt leer.
- Darunter die Deklaration mit `fmt.Println`, das Array als Gitter mit dem Index der Zeile links und dem Index der Spalte oben, Typ, Größe und Ausgabe oder Meldung, dazu eine Erklärung.
- Nach der Demo unter „Ein Array aus Arrays“: Der Text erklärt: Der Element-Typ eines Arrays darf selbst ein Array-Typ sein. Eine Liste liest `[3][6]int` von links: die erste Länge 3 sind die Zeilen, der Element-Typ `[6]int` ist eine Zeile mit sechs Spalten, zusammen 3 · 6 = 18 Elemente. Beide Längen gehören zum Typ und müssen Konstanten sein.
- Unter „Das Literal Zeile für Zeile“: Jede Zeile steht in eigenen geschweiften Klammern, ihr Typ `[6]int` muss dort nicht noch einmal stehen. Steht jede Zeile in einer eigenen Programmzeile und die schließende Klammer in einer eigenen Zeile, verlangt Go nach jeder Zeile ein Komma, auch nach der letzten. Das Literal in einer einzigen Zeile legt das gleiche Array an. Fehlende Zeilen und Werte bekommen den Null-Wert. `fmt.Println` gibt jede Zeile in eckigen Klammern aus und das ganze Array noch einmal in eckigen Klammern.
- Am Ende der blaue Kasten „Teste dich“: `[4][5]int` hat 4 Zeilen mit je 5 Spalten, 20 Elemente. Eine Zeile von `punkte` hat den Typ `[6]int`. `var x [2][3]int` gibt `[[0 0 0] [0 0 0]]` aus.

### Handgriffe

- Eine der fünf Deklarationen wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 6.3
- 6

## Schritt 2: Index

Reiter: index

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile und Spalte“ mit einer kurzen Einleitung. Darin das Gitter von `punkte`, dessen Elemente sich anklicken lassen. Das gewählte Element ist gelb, die übrigen Elemente seiner Zeile sind hellblau. Darunter ein Codeblock mit `fmt.Println(punkte[i][j])`, `fmt.Println(punkte[i])` und `fmt.Println(len(punkte), len(punkte[i]))`, die Ausgabe jeweils als Kommentar, und ein Text mit Zeile, Spalte, Student und Aufgabe.
- Nach der Demo unter „Zwei Indizes“: Der Text erklärt: `punkte[i][j]` ist das Element in Zeile `i` und Spalte `j`, beide Indizes beginnen bei 0. `punkte[i]` ist die ganze Zeile, ein Array vom Typ `[6]int`. `punkte[i][j]` liest man in zwei Schritten: erst die Zeile, dann darin das Element. Ein Codeblock zeigt `punkte[1][3]` mit dem Wert 12, `punkte[1]` mit `[20 17 28 12 26 19]`, die Zuweisung `punkte[1][3] = 15` und danach `[20 17 28 15 26 19]`.
- Unter „Die zwei Längen“: `len(punkte)` ist die Zahl der Zeilen, 3. `len(punkte[i])` ist die Zahl der Spalten, 6. Alle Zeilen haben den gleichen Typ und deshalb die gleiche Länge. Das letzte Element einer Zeile ist `punkte[i][len(punkte[i])-1]`.
- Am Ende der blaue Kasten „Teste dich“: Die letzte Punktzahl des zweiten Studenten ist `punkte[1][5]`, hier 19. Zu `fmt.Println(punkte[3][0])` meldet der Compiler `invalid argument: index 3 out of bounds [0:3]`. `m := [2][3]int{{1, 2, 3}, {4, 5, 6}}`, `m[1][0] = m[0][2]`, `m[0][1] = m[1][2] + 10` ergibt `[[1 16 3] [3 5 6]]`.

### Handgriffe

- Ein Element im Gitter anklicken. Eine Zuweisung lässt sich in der Demo nicht ausführen, die Werte bleiben fest.

### Abschnitte des Kurstexts

- 6.3

## Schritt 3: Durchlaufen

Reiter: durchlaufen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile für Zeile“ mit einer kurzen Einleitung. Darin zwei Programme zur Wahl, beide mit dem Literal in den Zeilen 1 bis 5:
  - „Summe je Student“: Zeile 6 `for i := 0; i < len(punkte); i++ {`, Zeile 7 `summe := 0`, Zeile 8 `for j := 0; j < len(punkte[i]); j++ {`, Zeile 9 `summe += punkte[i][j]`, Zeile 11 `fmt.Println(i, summe)`. Ausgabe `0 118`, `1 122`, `2 121`.
  - „Summe je Aufgabe“: Die Rollen sind getauscht. Zeile 6 `for j := 0; j < len(punkte[0]); j++ {`, Zeile 8 `for i := 0; i < len(punkte); i++ {`, Zeile 9 wieder `summe += punkte[i][j]`, Zeile 11 `fmt.Println(j, summe)`. Ausgabe `0 49`, `1 72`, `2 61`, `3 69`, `4 56`, `5 54`.
- Darunter das Programm mit Zeilennummern, die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“, „Bis zur nächsten Ausgabe“ und „Von vorn“, das Gitter von `punkte`, die Variablen `i`, `j` und `summe` als Kästen, ein Kasten mit dem Text zum Schritt und die Ausgabe.
- Im Gitter ist das Element gelb, das gerade zur Summe kommt. Hellblau ist die Zeile oder Spalte, über die die innere Schleife gerade läuft. Hinter den Zeilen mit einer for-Klausel steht ein Schild: grau für Init- und Post-Anweisung, grün oder rot für das Ergebnis der Schleifenbedingung. Der Kasten `summe` verschwindet am Ende jedes Durchlaufs der äußeren Schleife, der Kasten der inneren Laufvariable hinter der inneren Schleife.
- Nach der Demo unter „Verschachtelte Schleifen“: Ein Codeblock zeigt das Muster mit zwei verschachtelten for-Klauseln: außen `for i := 0; i < len(punkte); i++`, innen `for j := 0; j < len(punkte[i]); j++`. Eine Liste erklärt: Die äußere Schleife läuft über die Zeilen, die innere über die Spalten der Zeile `i`. Für jeden Wert von `i` läuft die innere Schleife einmal ganz durch, ihr Rumpf läuft 3 · 6 = 18-mal.
- Unter „Die Summe je Student“: `summe` steht im Rumpf der äußeren Schleife und beginnt für jede Zeile neu bei 0. Hinter der inneren Schleife gibt `fmt.Println` die Summe aus.
- Unter „Mit der range-Klausel“ ein Codeblock mit `for i, zeile := range punkte` und darin `for _, v := range zeile`. `zeile` bekommt eine Kopie der Zeile `i` vom Typ `[6]int`. Zum Ändern schreibt man über die Indizes: `punkte[i][j] = 0`.
- Am Ende der blaue Kasten „Teste dich“: Bei `[4][5]int` läuft der äußere Rumpf 4-mal, der innere 20-mal. Mit `m := [2][3]int{{1, 2, 3}, {4, 5, 6}}` und der äußeren Schleife über die Spalten gibt das Programm 5, 7 und 9 aus. Steht `summe := 0` vor der äußeren Schleife, gibt „Summe je Student“ `0 118`, `1 240` und `2 361` aus.

### Handgriffe

- Ein Programm wählen: Der Lauf beginnt beim Literal in Zeile 1 bis 5.
- „Nächster Schritt“, „Einen Schritt zurück“, „Bis zur nächsten Ausgabe“ und „Von vorn“ klicken. Werte und Programme lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 6.3
- 6.2
- 5.5.3.2

## Schritt 4: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Fünf Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `t := [2][4]int{{1, 2}, {3}}`, `fmt.Println(t)`. A) `[[1 2] [3]]`, B) `[[1 2 0 0] [3 0 0 0]]`, richtig, C) `[[1 2 3 0] [0 0 0 0]]`, D) Go übersetzt das Programm nicht.
  - Frage 2: `var g [5][2]int`, `fmt.Println(len(g), len(g[0]))`. A) 2 5, B) 5 2, richtig, C) 10 10, D) 5 5.
  - Frage 3: Welcher Ausdruck hat den Typ `[6]int`, wenn `punkte` den Typ `[3][6]int` hat? A) `punkte[2][0]`, B) `punkte[2]`, richtig, C) `len(punkte[2])`, D) `punkte[0][6]`.
  - Frage 4: `d := [3][3]int{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}`, eine Schleife addiert `d[i][i]`. A) 15, richtig, B) 6, C) 12, D) 45.
  - Frage 5: `n := 0`, außen `for i := 0; i < 4; i++`, innen `for j := 0; j < i; j++ { n++ }`. A) 16, B) 6, richtig, C) 10, D) 4. Die Grenze der inneren Schleife hängt von `i` ab, wie bei Bubble Sort.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 6.3

## Schritt 5: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt „Summe je Student“: Es gibt die Summe jedes Studenten aus und merkt sich die beste Summe. Das Array `namen := [3]string{"Anna", "Ben", "Cem"}` enthält die Namen in der Reihenfolge der Zeilen, `namen[i]` ist der Name zur Zeile `i`. Punktzahlen sind nie negativ, deshalb darf `beste` bei 0 beginnen.
- Vier Vorschläge: die beste einzelne Punktzahl aller 18 Elemente ermitteln (Ergebnis 30, zweimal vorhanden); einen vierten Studenten ergänzen, dazu `[3][6]int` in `[4][6]int` und `[3]string` in `[4]string` ändern, die Schleifen bleiben gleich, weil sie `len` benutzen; den Durchschnitt je Aufgabe mit einer Nachkommastelle über `float64(…)` und `%.1f` ausgeben wie in der Lektion „Arrays in Go“; das Programm „Fehlendes Komma“ reparieren, mit einem Komma hinter der letzten Zeile des Literals.
- Ein Kasten mit vier Programmen zur Auswahl, alle mit dem Literal von `punkte`:
  - „Summe je Student“: zwei verschachtelte for-Klauseln, `fmt.Println(namen[i], "Summe:", summe)`, dazu `beste` und `wer`. Ausgabe `Anna Summe: 118`, `Ben Summe: 122`, `Cem Summe: 121`, `Beste Summe: 122 von Ben`.
  - „Mit der range-Klausel“: `for i, zeile := range punkte` und `for _, v := range zeile` zählen die Aufgaben mit mindestens 15 Punkten. Ausgabe `Anna hat 4 …`, `Ben hat 5 …`, `Cem hat 4 Aufgaben mit mindestens 15 Punkten`.
  - „Summe je Aufgabe“: außen `j` über die Spalten, innen `i` über die Zeilen. Ausgabe `Aufgabe 1 Summe: 49` bis `Aufgabe 6 Summe: 54`.
  - „Fehlendes Komma“: Das Literal endet in der letzten Zeile ohne Komma. Go übersetzt das Programm nicht und meldet in Zeile 9 `syntax error: unexpected newline in composite literal; possibly missing comma or }`.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die Programmierübung „Sortieren mit Bubble Sort“, in der wieder zwei verschachtelte Schleifen laufen, die Lektion „Speichermodell: Arrays“ für den, der sie noch nicht bearbeitet hat, und das Quiz zu den Arrays.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 6.3
- 6.2
- 4.7

## Schritt 6: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Absatz sagt, dass die Lektion dem Abschnitt 6.3 folgt und eigene Beispiele verwendet.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 6, Seiten 151–154; 6.1, Seiten 154–155; 6.2, Seiten 156–159; 6.3, Seiten 160–162. Unter „Warum ein zweidimensionales Array?“ stammt die Matrix aus der linearen Algebra aus dem Kurstext (Seite 160). Die Tabellen und das Auswerten nach Zeilen und Spalten unter „Warum ein zweidimensionales Array?“ ergänzt die Lektion.
  - 1 Typ und Literal: 6.3, Seiten 160–162. Aus dem Kurstext: Ein Array ist per Definition eindimensional, ein Array-Typ als Element-Typ ergibt ein zweidimensionales Array, der Typ `[3][2]int`, das Literal in einer und in mehreren Zeilen, die Ausgabe mit `fmt.Println`, der Vergleich mit Vektor und Matrix der linearen Algebra, die Matrix mit den Zeilen 1 2, 3 4 und 5 6. Die Lektion lässt Arrays mit mehr als zwei Dimensionen aus.
  - 2 Index: 6.3, Seiten 160–162. Aus dem Kurstext: `a[i][j]` mit einem Paar eckiger Klammern je Dimension und `len(a[i])`. Im Kurstext erscheint die Zeile als Variable `zeile` der range-Klausel.
  - 3 Durchlaufen: 6.3, Seiten 160–162; 6.2, Seiten 156–159. Aus dem Kurstext: verschachtelte Schleifen mit for-Klauseln und mit range-Klauseln, ein Programm, das die Matrix 1 2, 3 4, 5 6 Zeile für Zeile ausgibt, und ein Programm, das in einer Matrix mit 3 Zeilen und 4 Spalten alle negativen Elemente auf 0 setzt. Die Lektion lässt `fmt.Print` und `%3v` aus.
  - 4 Quiz: 6.3, Seiten 160–162.
  - 5 Selbst ausprobieren: 6.3, Seiten 160–162; 6.2, Seiten 156–159.
- Ein gelber Kasten „Ausblick: Slices“: Die Länge eines Arrays steht fest, ein Slice ist ein Array, dessen Länge wachsen kann, während das Programm läuft. Der Kurstext behandelt Slices nur kurz in Abschnitt 6.4, Seite 162. Alle Beispiele des Kurses verwenden Arrays.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 6 bis 6.2, Seiten 151–159, mit Link auf „Arrays in Go“; 6.1, Seiten 154–155, Arrays im Speicher mit Link auf „Speichermodell: Arrays“; 6.4, Seite 162, Slices.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 6
- 6.1
- 6.2
- 6.3
- 6.4
