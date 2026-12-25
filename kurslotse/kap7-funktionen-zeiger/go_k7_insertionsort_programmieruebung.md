# Programmierübung: Insertion Sort Schritt für Schritt

Die Seite ist eine Programmierübung. Sie baut Insertion Sort in drei Schritten auf: mit einem Array und zwei Schleifen, als Funktion und als Funktion mit einem Zeiger auf ein Array. Danach folgen „Selbst ausprobieren“ und der Bezug zum Kurstext. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 7 des Kurstexts, Abschnitt 7.3, Seiten 171–172, und Abschnitt 7.4, Seiten 173–178.

Die Seite hat sieben Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 4 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Insertion Sort kommt im Kurstext nicht vor. Sie verwendet nur, was der Kurs bis Abschnitt 7.4 gezeigt hat.
- Der Kurstext sagt nichts zu Insertion Sort und nichts zu seiner Laufzeit, auch nicht in Abschnitt 7.3, 7.4 oder 8.4.2. Abschnitt 7.3 und 7.4 erklären nur den Zeiger als Parameter. Eine Antwort zur Laufzeit oder zum Vergleich mit Bubble Sort nennt deshalb keinen Abschnitt des Kurstexts als Quelle. Sie nennt die Zahlen dieser Seite und verweist auf den Exkurs zur Laufzeit.
- Das Verfahren: Links steht ein sortierter Teil, zu Beginn nur das erste Element. Das nächste Element wird von rechts mit dem sortierten Teil verglichen. Jedes größere Element rückt einen Platz nach rechts. Steht links ein kleineres oder gleiches Element oder ist der Anfang erreicht, kommt das neue Element in die Lücke. So wie man Spielkarten in der Hand einsortiert.
- Die Variablen heißen wie in Thomas' Vorlage: `i` für das Element, das eingefügt wird, `key` für seinen Wert, `j` für den Index, mit dem die innere Schleife vergleicht. `i` und `j` sind Indizes und keine Zeiger. Der einzige Zeiger der Übung ist `pa` in Schritt 3.
- Die innere Schleife heißt `for j >= 0 && a[j] > key`. `j >= 0` muss links stehen: Wegen der Kurzschluss-Auswertung aus Abschnitt 4.5.1 wertet Go `a[j]` nicht aus, wenn `j` gleich −1 ist. Umgedreht bricht das Programm ab mit `panic: runtime error: index out of range [-1]`.
- Das Programm verschiebt und tauscht nicht: Der Wert ist in `key` gesichert, das größere Element links davon überschreibt ihn. Während die innere Schleife läuft, steht ein Wert doppelt im Array.
- Die Werte: In Schritt 1 und 2 sind es die fünf Werte 42, 7, 19, 88, 3. In Schritt 3 ist es das Array der Bubble-Sort-Übungen, `[10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`. Die ersten fünf Werte sind die gleichen.
- Zahl der Vergleiche `a[j] > key`: fünf Werte der Übung 8, fünf sortierte Werte 4, zehn Werte der Übung 30, zehn sortierte Werte 9, zehn umgekehrt sortierte Werte 45. Das Programm mit fünf einzelnen Variablen vergleicht immer zehnmal.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Auf der Seite läuft kein Go. Die Demos stellen im Browser nach, was das Programm tut. Programm und Werte der Demos lassen sich nicht ändern. Ändern und ausführen lässt sich ein Programm nur in Schritt 4, wenn der Editorlotse die Lektion ausliefert. Schlägt eine Antwort eine Änderung vor, verweist sie auf Schritt 4.
- Jeder Schritt 1 bis 3 hat die gleiche Folge: zuerst „Ausprobieren“ mit einer kurzen Einleitung und der Demo, dann die Erklärung, am Ende ein blauer Kasten „Teste dich“ mit zwei oder drei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt.
- Die Demos in Schritt 1 und 3 stehen in zwei Spalten. Links steht das Programm in einem Kasten, der von selbst zur hervorgehobenen Zeile rollt, lange Zeilen brechen dort um. Rechts stehen die Knöpfe, darunter der Satz zum letzten Schritt, die Rahmen mit den Variablen und die Ausgabe. Ist die Seite schmal, zum Beispiel auf einem Telefon, steht das alles unter dem Programm.
- Für jeden laufenden Aufruf zeichnet die Demo einen Rahmen mit seinen Variablen.
- Die Demos zeigen keine Zahl der Vergleiche. Mitgezählt wird nur im Programm „Schritt 3 mit Ausgabe jedes Einfügens“ in Schritt 4.
- Die Lektionen, auf die die Seite verweist: „Funktionen in Go“ (Schritt 6, Übergabe eines Arrays als Kopie, Funktion `kulanz`), „Zeiger in Go“ (Schritt 3, Zeiger als Parameter, und Schritt 4, Zeiger auf ein Array), „Arrays in Go“, „Die for-Anweisung mit Bedingung“, „Wahrheitswerte in Go“, der Exkurs „Das Kopier-Problem“ und der Exkurs zur Laufzeit.
- Fragt der Student nach der Lösung einer eigenen Aufgabe, zum Beispiel absteigend sortieren, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung drei Dinge aus den Lektionen „Funktionen in Go“ und „Zeiger in Go“ voraussetzt.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - `kulanz(a [6]int)` setzt `a[2] = 10`. `main` ruft `kulanz(punkte)` mit `punkte := [6]int{18, 25, 9, 30, 22, 14}` auf und gibt `punkte` aus: Ausgabe `[18 25 9 30 22 14]`. Go übergibt ein Array als Kopie. Link auf Schritt 6 der Lektion „Funktionen in Go“.
  - `verdopple(p *int)` mit `*p = *p * 2`. `main` ruft `verdopple(&x)` mit `x := 21` auf: Ausgabe `42`. Die Funktion ändert über den Zeiger die Variable von `main`. Link auf Schritt 3 der Lektion „Zeiger in Go“.
  - `pa` hat den Typ `*[6]int` und zeigt auf `punkte`. Die Zuweisung an das Element mit dem Index 2 heißt `(*pa)[2] = 10`, kürzer `pa[2] = 10`. Die Klammern sind nötig, weil der Index-Ausdruck stärker bindet als der Stern. Link auf Schritt 4 der Lektion „Zeiger in Go“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 7.2
- 7.3
- 7.4

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Der Text führt Insertion Sort mit den Spielkarten in der Hand ein und nennt in einer Liste: den sortierten Teil, das Einfügen, das Ende.
- Fünf Reihen mit Kärtchen zeigen die fünf Werte vor dem Sortieren und nach jedem Einfügen. Grün ist der sortierte Teil, gelb das gerade eingefügte Element. Vorher: 42 7 19 88 3. Nach „7 einfügen“: 7 42 19 88 3. Nach „19 einfügen“: 7 19 42 88 3. Nach „88 einfügen“: 7 19 42 88 3. Nach „3 einfügen“: 3 7 19 42 88.
- Der Teil „Womit das Programm auskommt“ nennt mit Links: „Arrays in Go“ und „Die for-Anweisung mit Bedingung“, „Wahrheitswerte in Go“, „Funktionen in Go“ mit Schritt 6, „Zeiger in Go“ mit Schritt 4.
- Vor „Die vier Schritte“ ein Block „Warum Insertion Sort?“ mit drei Punkten: fast sortierte Daten, für zehn sortierte Werte 9 Vergleiche statt 45 bei Bubble Sort; Werte, die nach und nach kommen, ein neuer Wert wird an seinem Platz eingefügt, die Werte davor bleiben sortiert; üben an einem neuen Verfahren, ob Funktionen und Zeiger sitzen.
- Der Teil „Die vier Schritte“ sagt, dass in Schritt 1 bis 3 zuerst ausprobiert wird, danach der Text das Programm erklärt und „Teste dich“ es abfragt. Eine Liste nennt die Schritte 1 bis 4. Ein letzter Punkt sagt, dass der Reiter „Bezug zum Kurstext“ nicht als Schritt zählt.
- Ein gelber Kasten sagt: Die Übung verwendet nur, was der Kurs bis Abschnitt 7.4 gezeigt hat.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- Den Links zu den Lektionen folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3

## Schritt 1: Ein Array

Reiter: array

### Aufbau der Darstellung

- Der Schritt fasst die früheren Schritte „Fünf Variablen“ und „Ein Array“ zusammen. Die frühere Adresse `#variablen` führt hierher.
- Oben steht „Ausprobieren: wie fügen zwei Schleifen ein Element ein?“ mit einer kurzen Einleitung und der Demo.
- Die Demo zeigt `main` mit 14 Zeilen: `a := [5]int{42, 7, 19, 88, 3}`, die äußere Schleife `for i := 1; i < len(a); i++`, darin `key := a[i]`, `j := i - 1`, die innere Schleife `for j >= 0 && a[j] > key` mit `a[j+1] = a[j]` und `j--`, danach `a[j+1] = key`. Die Demo hat 42 Schritte.
- Im Rahmen von `main` stehen `a`, `i`, `key` und `j`. Grün ist der sortierte Teil, so weit er vor dem Einfügen reichte. Gelb ist das Element am Index `j`, mit dem die innere Schleife vergleicht. Gelb ist auch der Platz, an den `key` kommt.
- Die Ausgabe: `Vorher:  [42 7 19 88 3]` und `Nachher: [3 7 19 42 88]`.
- Unter „Warum ein Array und zwei Schleifen“: Mit fünf einzelnen Variablen `a` bis `e` braucht jedes Einfügen eigene if-Anweisungen. Ein Codeblock zeigt den Teil für `c`: `if c < b { b, c = c, b }` und `if b < a { a, b = b, a }`. Für fünf Werte sind es zehn if-Anweisungen, für zehn Werte 45. Das ganze Programm steht in Schritt 4 unter „Fünf Variablen“. Eine Liste erklärt die äußere Schleife, die innere Schleife und das Einfügen.
- Unter „Verschieben statt tauschen“: Das Programm verschiebt, `key` sichert den Wert. `j >= 0` muss links von `&&` stehen, mit Link auf „Wahrheitswerte in Go“. Für die fünf Werte wertet das Programm achtmal `a[j] > key` aus, mit fünf Variablen waren es zehn Vergleiche.
- Unter „Was diesem Schritt fehlt“: Das Sortieren steht mitten in `main`.
- Am Ende steht „Teste dich“ mit drei Fragen: warum die innere Schleife bei `i` gleich 3 nicht läuft (42 ist nicht größer als 88), was bei umgedrehter Bedingung passiert (Abbruch mit `index out of range [-1]`), und wie oft `a[j] > key` für `[5]int{1, 2, 3, 4, 5}` ausgewertet wird (viermal).

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 6.1
- 6.2
- 5.5.3.1
- 4.5.1
- 5.3

## Schritt 2: Eine Funktion

Reiter: funktion

### Aufbau der Darstellung

- Oben steht „Ausprobieren: welcher der drei Aufrufe sortiert das Array von main?“. Darunter steht die Funktion `insertionSort(a [5]int) [5]int`. Sie sortiert ihre Kopie und liefert sie zurück.
- In `main` steht `a := [5]int{42, 7, 19, 88, 3}`. Eine Auswahl hat drei Möglichkeiten für die zwei Zeilen danach:
  - `b := insertionSort(a)` und `fmt.Println(a, b)`. Ausgabe: `[42 7 19 88 3] [3 7 19 42 88]`.
  - `insertionSort(a)` und `fmt.Println(a)`. Ausgabe: `[42 7 19 88 3]`. Go übersetzt den Aufruf, obwohl niemand das Ergebnis auffängt.
  - `a = insertionSort(a)` und `fmt.Println(a)`. Ausgabe: `[3 7 19 42 88]`.
- Unter „Warum die Funktion das Array zurückliefert“: die Wertübergabe aus Abschnitt 7.2, mit Link auf Schritt 6 der Lektion „Funktionen in Go“ und die Funktion `kulanz`.
- Unter „Was diesem Schritt fehlt“ stehen zwei Punkte: Jeder Aufruf kopiert das Array hin und zurück, mit Link auf den Exkurs „Das Kopier-Problem“. Die Funktion sortiert nur den Typ `[5]int`. Die feste Länge bleibt auch in Schritt 3, dort `[10]int`.
- Am Ende steht „Teste dich“ mit zwei Fragen: wie oft Go das Array bei `a = insertionSort(a)` kopiert (zweimal), und was geschieht, wenn `main` mit `var z [10]int` `insertionSort(z)` aufruft. Go meldet `cannot use z (variable of type [10]int) as [5]int value in argument to insertionSort`.

### Handgriffe

- Eine der drei Möglichkeiten wählen. Eine eigene Zeile lässt sich nicht eingeben.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 7.1
- 7.2

## Schritt 3: Ein Zeiger

Reiter: zeiger

### Aufbau der Darstellung

- Oben steht „Ausprobieren: an welchen Index kommt key in jeder Runde?“ mit einer kurzen Einleitung und der Demo.
- Die Demo zeigt 19 Zeilen: `insertionSort(pa *[10]int)` in den Zeilen 1 bis 12, `main` in den Zeilen 14 bis 19. `main` ruft `insertionSort(&a)` auf. Ein Schritt der Demo ist eine ganze Runde der äußeren Schleife, hervorgehoben ist dann Zeile 10, `pa[j+1] = key`. Die Demo hat 14 Schritte.
- Im Rahmen von `insertionSort` stehen `pa` als „Adresse von a“, `i`, `key` und `j` nach der Runde. Im Array `a` von `main` ist grün der sortierte Teil, gelb der Platz, an den `key` gekommen ist.
- Die neun Runden: 7 an Index 0, 19 an Index 1, 88 bleibt an Index 3, 3 an Index 0, 25 an Index 3, 71 an Index 5, 14 an Index 2, 60 an Index 6, 9 an Index 2.
- Die Ausgabe: `Start:    [42 7 19 88 3 25 71 14 60 9]` und `Sortiert: [3 7 9 14 19 25 42 60 71 88]`.
- Unter „Was sich gegenüber Schritt 2 ändert“: der Parameter vom Typ `*[10]int`, keine Rückgabe, der Aufruf mit `&a`. Im Rumpf steht `pa[i]` statt `(*pa)[i]`, mit Link auf Schritt 4 der Lektion „Zeiger in Go“. `len(pa)` liefert 10.
- Unter „Wie schnell ist Insertion Sort?“: 30 Vergleiche für das Array der Übung, 9 für ein sortiertes, 45 für ein umgekehrt sortiertes Array. Im schlechtesten Fall wächst die Zahl mit dem Quadrat der Anzahl der Elemente, wie bei Bubble Sort. Link auf den Exkurs zur Laufzeit. Der Kurstext sagt zur Laufzeit von Insertion Sort nichts.
- Am Ende steht „Teste dich“ mit drei Fragen: in welcher Runde ein Element am weitesten wandert (bei `i` gleich 9 rückt die 9 an sieben Elementen vorbei zum Index 2), wie viele Vergleiche ein schon sortiertes Array braucht (neun), und was bei `insertionSort(a)` statt `insertionSort(&a)` geschieht. Go meldet `cannot use a (variable of type [10]int) as *[10]int value in argument to insertionSort`.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.
- Den Links folgen.

### Abschnitte des Kurstexts

- 7.3
- 7.4

## Schritt 4: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort wählt der Student ein Programm und sieht das Programm und seine Ausgabe.
- Sieben vollständige Programme: „Fünf Variablen“, „Fünf Variablen mit der Funktion ordne“, „Schritt 1: Array und Schleifen“, „Schritt 2: b := insertionSort(a)“, „Schritt 2: Ergebnis nicht aufgefangen“, „Schritt 3: Zeiger“, „Schritt 3 mit Ausgabe jedes Einfügens“.
- „Fünf Variablen“ ist Insertion Sort ohne Array: `a, b, c, d, e := 42, 7, 19, 88, 3`, zehn if-Anweisungen mit Tupel-Zuweisungen, nach jedem Einfügen eine Ausgabe. Die Ausgabe: `Vorher:      42 7 19 88 3`, `b eingefügt: 7 42 19 88 3`, `c eingefügt: 7 19 42 88 3`, `d eingefügt: 7 19 42 88 3`, `e eingefügt: 3 7 19 42 88`.
- „Fünf Variablen mit der Funktion ordne“: `ordne(x, y int) (int, int)` liefert die zwei Werte geordnet, `main` ruft sie zehnmal auf, zum Beispiel `b, c = ordne(b, c)`.
- „Schritt 3 mit Ausgabe jedes Einfügens“ gibt nach jeder Runde `i`, `key` und das Array aus und am Ende `Vergleiche: 30`. Damit es jeden Vergleich zählen kann, steht der Vergleich dort in `if pa[j] <= key { break }`.
- Unter „Zum Weiterdenken“ stehen vier Vorschläge: die Bedingung umdrehen (Abbruch mit `index out of range [-1]`), absteigend sortieren (in der inneren Schleife `a[j] < key` statt `a[j] > key`), Vergleiche für ein sortiertes und ein umgekehrt sortiertes Array zählen (9 und 45), `pa[j] >= key` statt `pa[j] > key` (das Ergebnis bleibt richtig, gleiche Werte rücken jetzt aneinander vorbei).
- Am Ende des Schritts unter „Nächste Schritte“: die Programmierübungen „Bubble Sort mit Zeigern“ und „Selection Sort mit Zeigern“, die Lektion „Rekursion in Go“ und die Programmierübung Quicksort als Abschluss des Kapitels, der Exkurs zur Laufzeit und das Quiz zu Funktionen, Zeigern und Rekursion.

### Handgriffe

- Ein Programm wählen, im Editor ändern und ausführen, wenn der Editorlotse die Lektion ausliefert.

### Abschnitte des Kurstexts

- 7.3
- 7.4

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Eine Tabelle nennt zu jedem Schritt den Abschnitt im Kurstext, was daraus stammt und was nicht im Kurstext steht: 4.5.1 Kurzschluss-Auswertung, 5.3 Tupel-Zuweisung, 5.5.3 for-Anweisung, 6.1 und 6.2 Array und Durchlaufen, 7.1 und 7.2 Funktion und Wertübergabe, 7.3 und 7.4 Zeiger auf ein Array.
- Die Fragen in „Wo wir stehen“ und „Teste dich“ und alle Programme sind eigene Beispiele. Auch die Gründe unter „Warum Insertion Sort?“ ergänzt die Übung.
- Unter „Wo das Thema im Kurstext noch vorkommt“: Abschnitt 4.5.1 Kurzschluss-Auswertung, Abschnitt 5.5.3.1 for mit Bedingung, Bubblesort in Abschnitt 8.4.2, je mit Lektion.

### Handgriffe

- Den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3
