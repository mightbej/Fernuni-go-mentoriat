# Programmierübung: Quicksort Schritt für Schritt

Die Seite ist eine Programmierübung und der Abschluss von Kapitel 7. Sie baut Quicksort in vier Schritten auf: mit einem Array und einer Schleife, als Funktion, mit Zeiger und Bereich und am Ende als rekursive Funktion. Danach folgen „Selbst ausprobieren“ und der Bezug zum Kurstext. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 7 des Kurstexts, Abschnitt 7.5, Seiten 185–193.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Quicksort kommt im Kurstext nicht vor. Sie verwendet nur, was der Kurs bis Abschnitt 7.5 gezeigt hat.
- Das Verfahren: Ein Element wird zum Vergleichswert, dem Pivot. Das Aufteilen, englisch partition, bringt alle kleineren Elemente links neben das Pivot und alle größeren oder gleichen rechts daneben. Danach steht das Pivot an seinem endgültigen Platz. Der linke und der rechte Teil werden auf die gleiche Weise sortiert, bis jeder Teil höchstens ein Element hat.
- Das Pivot ist immer das erste Element des Bereichs.
- Das Aufteilen der Übung arbeitet mit einem einzigen Index `left`. `left` ist eine Grenze: Links davon, ab dem Element hinter dem Pivot, stehen nur Elemente, die kleiner sind als das Pivot. Die Schleife geht mit `i` über den Bereich. Ist `a[i]` kleiner als das Pivot, tauscht es mit dem Element am Index `left`, und `left` rückt um eins weiter. Nach der Schleife tauscht das Pivot mit dem Element am Index `left-1`. Die Funktion liefert `left-1`, den Index des Pivots.
- `left` ist ein Index und kein Zeiger. Der einzige Zeiger der Übung ist `pa` ab Schritt 3.
- Die Werte: In Schritt 1 und 2 sind es die fünf Werte 42, 7, 19, 88, 3. Ab Schritt 3 ist es das Array der Bubble-Sort-Übungen, `[10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`. Die ersten fünf Werte sind die gleichen.
- Die Funktionen ab Schritt 3: `swap(pa *[10]int, i, j int)` tauscht zwei Elemente. `partition(pa *[10]int, start, end int) int` teilt den Bereich von `start` bis `end` auf, beide gehören dazu. `quickSort(pa *[10]int, start, end int)` sortiert den Bereich.
- Die Seite nennt den Zweig von `quickSort` mit `start >= end` den „Zweig ohne Aufruf“, wie die Lektion „Rekursion in Go“.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Jeder Schritt 1 bis 4 hat die gleiche Folge: zuerst „Ausprobieren“ mit einer kurzen Einleitung und der Demo, dann die Erklärung, am Ende ein blauer Kasten „Teste dich“ mit zwei oder drei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt.
- Die Demos in Schritt 1, 3 und 4 haben oben zwei Spalten. Links steht das Programm in einem Kasten, der zur hervorgehobenen Zeile rollt, lange Zeilen brechen dort um. Rechts stehen die Knöpfe, darunter der Satz zum letzten Schritt und die Ausgabe. Die Rahmen mit den Variablen stehen darunter über die volle Breite. Ist die Seite schmal, zum Beispiel auf einem Telefon, steht alles untereinander.
- Jeder laufende Aufruf hat eigenen Speicherplatz für seine Variablen. Die Demo zeichnet ihn als Rahmen.
- Auf der Seite läuft kein Go. Die Demos stellen im Browser nach, was das Programm tut. Programm und Werte der Demos lassen sich nicht ändern. Ausführen lässt sich ein Programm nur in Schritt 5, wenn der Editorlotse die Lektion ausliefert.
- Die Lektionen, auf die die Seite verweist: „Funktionen in Go“ (Schritt 4, zwei Rückgabewerte, und Schritt 6, Übergabe eines Arrays als Kopie mit der Funktion `kulanz`), „Zeiger in Go“ (Schritt 4, Zeiger auf ein Array), „Rekursion in Go“ (Schritt 2 mit `summeBis`, Schritt 3 zum Ende der Rekursion, Schritt 4 Fibonacci-Zahlen, Schritt 5 Türme von Hanoi), „Arrays in Go“, der Exkurs „Das Kopier-Problem“ und der Exkurs zur Laufzeit.
- Fragt der Student nach der Lösung einer eigenen Aufgabe, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung drei Dinge aus den Lektionen „Funktionen in Go“, „Zeiger in Go“ und „Rekursion in Go“ voraussetzt.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - `teile(n int) (int, int)` mit `return n / 10, n % 10`. `main` schreibt `z, e := teile(42)` und gibt beide aus: Ausgabe `4 2`. Die Funktion hat zwei Rückgabewerte. Link auf Schritt 4 der Lektion „Funktionen in Go“.
  - `setze(pa *[3]int)` mit `pa[0] = 7`. `main` ruft `setze(&a)` mit `a := [3]int{1, 2, 3}` auf: Ausgabe `[7 2 3]`. `pa[0]` ist die Kurzschreibweise für `(*pa)[0]`. Link auf Schritt 4 der Lektion „Zeiger in Go“.
  - `summeBis(n int) int` mit dem Zweig `if n == 0 { return 0 }` und `return n + summeBis(n-1)`: `summeBis(4)` liefert 10. Die zwei Teile sind der Zweig ohne Aufruf und der Aufruf mit einem kleineren Argument. Link auf Schritt 2 der Lektion „Rekursion in Go“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 7.1
- 7.4
- 7.5

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Der Text führt das Pivot und das Aufteilen ein. Pivot ist das englische Wort für Drehpunkt.
- Zwei Reihen mit Kärtchen zeigen das Array vor und nach dem ersten Aufteilen um 42. Vorher: 42 7 19 88 3 25 71 14 60 9. Nachher: 9 7 19 3 25 14 42 88 60 71. Gelb ist das Pivot, grün sind die kleineren Werte, blau die größeren.
- Danach sind zwei kleinere Aufgaben übrig: den linken und den rechten Teil sortieren.
- Der Teil „Womit das Programm auskommt“ nennt mit Links: „Arrays in Go“, „Funktionen in Go“ mit Schritt 4 und 6, „Zeiger in Go“ mit Schritt 4, „Rekursion in Go“.
- Vor „Die fünf Schritte“ ein Block „Warum Quicksort?“ mit drei Punkten: schnell bei großen Arrays, Bubble Sort und Selection Sort vergleichen n · (n − 1) / 2-mal, Quicksort im Durchschnitt viel seltener, ihre Zahl wächst im Durchschnitt wie n · log n, die Kurve dazu zeigt der Exkurs zur Laufzeit; ein Verfahren aus der Praxis, das Paket `sort` von Go sortiert seit Version 1.19 mit einer Variante von Quicksort; Kapitel 7 in einem Programm, Funktionen, Zeiger und Rekursion zugleich.
- Der Teil „Die fünf Schritte“ sagt, dass in jedem Schritt zuerst ausprobiert wird, danach der Text das Programm erklärt und „Teste dich“ es abfragt. Eine Liste nennt die Schritte 1 bis 5.
- Ein gelber Kasten sagt: Quicksort stammt von Tony Hoare, 1959. Die Übung verwendet nur, was der Kurs bis Abschnitt 7.5 gezeigt hat.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- Den Links zu den Lektionen folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.5

## Schritt 1: Ein Array

Reiter: array

### Aufbau der Darstellung

- Der Schritt fasst die früheren Schritte „Fünf Variablen“ und „Ein Array“ zusammen. Die frühere Adresse `#variablen` führt hierher.
- Oben steht „Ausprobieren: wo landet das Pivot nach einmal Aufteilen?“ mit einer kurzen Einleitung und der Demo.
- Die Demo zeigt `main` mit 15 Zeilen: `a := [5]int{42, 7, 19, 88, 3}`, `pivot := a[0]`, `left := 1`, die Schleife `for i := 1; i < len(a); i++` mit `if a[i] < pivot`, dem Tausch `a[i], a[left] = a[left], a[i]` und `left++`, danach `a[0], a[left-1] = a[left-1], a[0]` und zwei Ausgaben. Die Demo hat 22 Schritte.
- Im Rahmen von `main` stehen `a`, `pivot`, `left` und `i`. Grün ist im Array, was links von der Grenze `left` steht. Gelb ist das Element am Index `i`. Nach dem letzten Tausch ist das Pivot gelb und die kleineren Elemente an den Indizes 0 bis 2 sind grün.
- Der Ablauf: i = 1, 7 < 42, tauscht mit sich selbst, left = 2. i = 2, 19 < 42, tauscht mit sich selbst, left = 3. i = 3, 88 nicht kleiner. i = 4, 3 < 42, tauscht mit a[3], das Array ist `[42 7 19 3 88]`, left = 4. i = 5, die Schleife endet. Das Pivot tauscht mit a[3].
- Die Ausgabe: `Vorher:  [42 7 19 88 3]`, `Nachher: [3 7 19 42 88]`, `Das Pivot steht am Index 3`.
- Unter „Die Grenze left“ erklärt eine Liste `i` und `left`.
- Unter „Warum ein Array“: Mit fünf einzelnen Variablen `a` bis `e` genügen für diese Werte zwei Tupel-Zuweisungen, `d, e = e, d` und `a, d = d, a`. Welche Variablen tauschen, hat dann aber der Student entschieden, das Programm vergleicht nichts. Dieses Programm steht in Schritt 5 unter „Fünf Variablen“.
- Unter „Was diesem Schritt fehlt“: Das Aufteilen steht mitten in `main` und müsste für jeden Teil noch einmal dastehen.
- Am Ende steht „Teste dich“ mit drei Fragen: was der Wert 4 von `left` am Ende der Schleife bedeutet (an den Indizes 1 bis 3 stehen die drei kleineren Elemente, das Pivot gehört an den Index 3), wo das Pivot für `[5]int{3, 7, 19, 42, 88}` landet (am Index 0, das Array bleibt gleich), und wie `[5]int{50, 80, 20, 90, 10}` nach dem Aufteilen lautet (`[10 20 50 90 80]`, das Pivot 50 am Index 2).

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 6.1
- 6.2
- 5.3

## Schritt 2: Eine Funktion

Reiter: funktion

### Aufbau der Darstellung

- Oben steht „Ausprobieren: welcher der drei Aufrufe teilt das Array von main auf?“. Darunter steht die Funktion `partition(a [5]int) ([5]int, int)`. Sie liefert das aufgeteilte Array und den Index des Pivots.
- In `main` steht `a := [5]int{42, 7, 19, 88, 3}`. Eine Auswahl hat drei Möglichkeiten für die zwei Zeilen danach:
  - `b, p := partition(a)` und `fmt.Println(a, b, p)`. Ausgabe: `[42 7 19 88 3] [3 7 19 42 88] 3`.
  - `partition(a)` und `fmt.Println(a)`. Ausgabe: `[42 7 19 88 3]`. Go übersetzt den Aufruf, obwohl niemand die Ergebnisse auffängt.
  - `a, p := partition(a)` und `fmt.Println(a, p)`. Ausgabe: `[3 7 19 42 88] 3`. `:=` ist erlaubt, weil `p` neu ist. `a` bekommt nur einen neuen Wert.
- Unter „Warum die Funktion das Array zurückliefert“: die Wertübergabe aus Abschnitt 7.2, mit Link auf Schritt 6 der Lektion „Funktionen in Go“ und die Funktion `kulanz`.
- Unter „Was diesem Schritt fehlt“ stehen zwei Punkte: Jeder Aufruf kopiert das Array hin und zurück, mit Link auf den Exkurs „Das Kopier-Problem“. Die Funktion teilt immer das ganze Array auf und keinen Bereich.
- Am Ende steht „Teste dich“ mit zwei Fragen: Was geschieht bei `b := partition(a)`? Go meldet `assignment mismatch: 1 variable but partition returns 2 values`. Und wie lautet der Aufruf, wenn `main` nur den Index braucht? `_, p := partition(a)`, `fmt.Println(p)` gibt `3` aus.

### Handgriffe

- Eine der drei Möglichkeiten wählen. Eine eigene Zeile lässt sich nicht eingeben.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 7.1
- 7.2

## Schritt 3: Zeiger und Bereiche

Reiter: zeiger

### Aufbau der Darstellung

- Oben steht „Ausprobieren: wo landet das Pivot bei jedem der drei Aufrufe?“ mit einer kurzen Einleitung und der Demo.
- Die Demo zeigt `main` mit zehn Zeilen. `main` ruft `partition` dreimal auf: `partition(&a, 0, 9)`, `partition(&a, 0, p-1)`, `partition(&a, p+1, 9)`. Ein Schritt der Demo ist ein ganzer Aufruf. Die Demo hat acht Schritte.
- Im Array ist gelb der Bereich des letzten Aufrufs, grün sind die Pivots, deren Platz feststeht.
- Die Ausgabe:
  - `Start:        [42 7 19 88 3 25 71 14 60 9]`
  - `Ganz:         [9 7 19 3 25 14 42 88 60 71] Pivot am Index 6`
  - `Linker Teil:  [3 7 9 19 25 14 42 88 60 71] Pivot am Index 2`
  - `Rechter Teil: [3 7 9 19 25 14 42 71 60 88] Pivot am Index 9`
- Unter der Demo steht „Was sich gegenüber Schritt 2 ändert“ mit drei Punkten: ein Zeiger `pa *[10]int`, die Funktion `swap` wie in der Programmierübung „Bubble Sort mit Zeigern“, ein Bereich mit `start` und `end`. Darunter stehen `swap` und `partition` als Codeblock. Die Schleife läuft bis `i <= end`, weil `end` zum Bereich gehört. `pa[i]` ist die Kurzschreibweise für `(*pa)[i]`, mit Link auf Schritt 4 der Lektion „Zeiger in Go“.
- Unter „Was diesem Schritt fehlt“: Nach drei Aufrufen stehen 9, 42 und 88 fest. Die Bereiche 0 bis 1, 3 bis 5 und 7 bis 8 brauchen weitere Aufrufe. Wie viele, hängt von den Werten ab.
- Am Ende steht „Teste dich“ mit drei Fragen: wie viele Elemente kleiner als 42 sind (sechs: 7, 19, 3, 25, 14, 9), warum das Array nach drei Aufrufen noch nicht sortiert ist, und was `partition(&a, 3, 5)` danach liefert (den Index 4, der Bereich lautet dann 14, 19, 25).

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 7.3
- 7.4

## Schritt 4: Rekursion

Reiter: rekursion

### Aufbau der Darstellung

- Oben steht „Ausprobieren: welchen Bereich bekommt jeder Aufruf von quickSort?“ mit einer kurzen Einleitung und der Demo. Die Einleitung sagt, dass jeder Aufruf eigenen Speicherplatz für `pa`, `start`, `end` und `p` belegt und die Demo ihn als Rahmen zeichnet.
- Die Demo zeigt 15 Zeilen: `quickSort` in den Zeilen 1 bis 8 und `main` in den Zeilen 10 bis 15. `partition` und `swap` zeigt sie nicht.
- Jeder laufende Aufruf hat einen Rahmen mit `pa`, `start`, `end` und `p`, zum Beispiel „quickSort, Bereich 3 bis 5“. `pa` steht in Worten da: „Adresse von a“. Im Array ist gelb der Bereich des jüngsten Aufrufs, grün sind die Elemente, deren Platz feststeht.
- Ein Schritt der Demo ist ein Aufruf, ein Aufteilen oder eine Rückkehr. Die Demo hat 35 Schritte.
- Die 13 Aufrufe in ihrer Reihenfolge: 0 bis 9 (Pivot 42 an Index 6), 0 bis 5 (Pivot 9 an Index 2), 0 bis 1 (Pivot 3 an Index 0), 0 bis −1 (leer), 1 bis 1, 3 bis 5 (Pivot 19 an Index 4), 3 bis 3, 5 bis 5, 7 bis 9 (Pivot 88 an Index 9), 7 bis 8 (Pivot 71 an Index 8), 7 bis 7, 9 bis 8 (leer), 10 bis 9 (leer). Sechs Aufrufe teilen auf, sieben kehren sofort zurück. Höchstens vier Aufrufe laufen gleichzeitig.
- Die Ausgabe: `Start:    [42 7 19 88 3 25 71 14 60 9]` und `Sortiert: [3 7 9 14 19 25 42 60 71 88]`.
- Unter „Die drei Teile von quickSort“: der Zweig ohne Aufruf in den Zeilen 2 bis 4 bei `start >= end`, das Aufteilen in Zeile 5, die zwei rekursiven Aufrufe in den Zeilen 6 und 7. Ein Satz verbindet das mit der Lektion „Rekursion in Go“: ein Zweig ohne Aufruf und ein Aufruf mit einer kleineren Aufgabe. Bei `summeBis` wird das Argument kleiner, hier der Bereich.
- Unter „Einordnung nach Abschnitt 7.5 im Kurstext“ stehen drei Punkte: kaskadenartige Rekursion wie bei den Fibonacci-Zahlen, mit Link auf Schritt 4 der Lektion „Rekursion in Go“, keine Endrekursion, Terminierung, weil das Pivot jedes Mal aus dem Bereich fällt.
- Unter „Ausblick: Aufteilen nach Hoare“ steht ein zweites `partition` mit zwei Indizes `left` und `right`, die von beiden Seiten aufeinander zulaufen und Paare tauschen, die beide auf der falschen Seite stehen. Nach dem ersten Aufteilen steht dort `[14 7 19 9 3 25 42 71 60 88]`, das Pivot ebenfalls am Index 6. `quickSort` bleibt gleich. Die Übung teilt mit einem Index auf, weil das leichter zu durchschauen ist.
- Unter „Wie schnell ist Quicksort?“ steht ein Link auf den Exkurs zur Laufzeit. Die Lektion selbst zählt keine Vergleiche. Fragt der Student danach: Im Mittel braucht Quicksort etwa n log n Vergleiche. Mit dem ersten Element als Pivot ist ein schon sortiertes Array der schlechteste Fall: Jedes Aufteilen trennt nur ein Element ab, und Quicksort braucht dann so viele Vergleiche wie Bubble Sort, etwa n²/2. Der Kurstext sagt zur Laufzeit von Quicksort nichts, auch nicht in Abschnitt 7.5.5. Eine Antwort dazu nennt keinen Abschnitt des Kurstexts als Quelle, sondern den Exkurs zur Laufzeit.
- Am Ende steht „Teste dich“ mit drei Fragen: was `quickSort(pa, 3, 3)` zu tun hat (nichts), wie ein Aufruf mit `start` größer als `end` entsteht (das Pivot landet ganz links, der linke Teil ist leer), und welche zwei Aufrufe aus `quickSort(&a, 0, 9)` mit `p` gleich 6 folgen (`quickSort(pa, 0, 5)` und `quickSort(pa, 7, 9)`, der linke läuft mit allen seinen Aufrufen zuerst zu Ende).

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.
- Den Links folgen.

### Abschnitte des Kurstexts

- 7.5.3
- 7.5.5
- 7.5.2

## Schritt 5: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort wählt der Student ein Programm und sieht das Programm und seine Ausgabe.
- Sieben vollständige Programme: „Fünf Variablen“, „Schritt 1: Array und Schleife“, „Schritt 2: b, p := partition(a)“, „Schritt 2: Ergebnis nicht aufgefangen“, „Schritt 3: dreimal von Hand“, „Schritt 4: Quicksort“, „Schritt 4 mit Ausgabe jedes Aufrufs“.
- „Fünf Variablen“ teilt `a, b, c, d, e := 42, 7, 19, 88, 3` mit `d, e = e, d` und `a, d = d, a` auf, die Entscheidungen stehen in Kommentaren. Die Ausgabe: `Vorher:  42 7 19 88 3` und `Nachher: 3 7 19 42 88`.
- Das letzte Programm gibt bei jedem Aufruf `quickSort(pa, start, end)` aus und nach jedem Aufteilen das Array mit Pivot und Index.
- Unter „Zum Weiterdenken“ stehen vier Vorschläge: andere Werte in Schritt 1, zum Beispiel `{50, 80, 20, 90, 10}`, ein Array mit gleichen Werten in Schritt 4, die Aufrufe zählen, bei denen der Zweig ohne Aufruf greift (sieben), die drei Zeilen mit `if start >= end` löschen.
- Zum letzten Vorschlag: Ohne diesen Zweig ruft der Aufruf für den Bereich 0 bis −1 sich immer wieder mit dem gleichen Bereich auf. Go bricht ab mit `fatal error: stack overflow`.
- Am Ende des Schritts unter „Nächste Schritte“: die Programmierübungen „Bubble Sort mit Zeigern“, „Bubble Sort rekursiv“ und „Insertion Sort“, der Exkurs zur Laufzeit, das Quiz zu Funktionen, Zeigern und Rekursion und aus Kapitel 8 die Lektion „Binäre Suche in einem Verbund-Array“.

### Handgriffe

- Ein Programm wählen, im Editor ändern und ausführen, wenn der Editorlotse die Lektion ausliefert.

### Abschnitte des Kurstexts

- 7.5

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Eine Tabelle nennt zu jedem Schritt den Abschnitt im Kurstext, was daraus stammt und was nicht im Kurstext steht: 5.3 Tupel-Zuweisung, 6.1 und 6.2 Array und Durchlaufen, 7.1 und 7.2 Funktion und Wertübergabe, 7.3 und 7.4 Zeiger auf ein Array, 7.5 Rekursion.
- Die Fragen in „Wo wir stehen“ und „Teste dich“ und alle Programme sind eigene Beispiele. Unter „Warum Quicksort?“ stammt die Zahl der Vergleiche von Bubble Sort aus dem Kurstext (8.4.2, Seiten 225–226). Die übrigen Gründe ergänzt die Übung.
- Unter „Wo das Thema im Kurstext noch vorkommt“: Abschnitt 2.6 Unterprogramme, die Türme von Hanoi in Abschnitt 7.5.4 mit Link auf Schritt 5 der Lektion „Rekursion in Go“, die binäre Suche in Abschnitt 8.4.1, Bubblesort in Abschnitt 8.4.2, je mit Lektion.

### Handgriffe

- Den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.5
