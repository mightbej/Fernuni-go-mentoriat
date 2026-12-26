# Rekursion in Go

Die Seite ist die neue Lektion 5 zu Kapitel 7. Sie zeigt, was geschieht, wenn eine Funktion sich selbst aufruft: an `countdown`, an `summeBis` rekursiv und mit Schleife, an vier Programmen zur Terminierung, an den Fibonacci-Zahlen mit `fibo` und an den Türmen von Hanoi mit `bewege`. Schritt 6 ist ein Quiz mit fünf Fragen, Schritt 7 hat vier Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 7.5 des Kurstexts, Seiten 185–193.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Eine Funktion, die sich selbst aufruft, heißt rekursiv, der Aufruf heißt rekursiver Aufruf. Im Kurstext heißt der Selbstaufruf im eigenen Rumpf direkte Rekursion.
- Jede rekursive Funktion hat zwei Teile: den Zweig ohne Aufruf und den rekursiven Aufruf mit einem kleineren Argument. „Zweig ohne Aufruf“ ist das Wort dieser Lektion, im Kurstext hat dieser Zweig keinen eigenen Namen. Die Lektion verwendet kein anderes Wort dafür, auch nicht „Abbruchbedingung“ oder „Basisfall“.
- Jeder Aufruf hat einen eigenen Parameter `n`. Ein Aufruf, der auf das Ende eines rekursiven Aufrufs wartet, behält sein `n`, bis er weiterläuft.
- Jeder Aufruf, der noch nicht zu Ende ist, hat eigenen Speicherplatz für seine Variablen. Die Demo zeichnet ihn als Rahmen. Wann Speicherplatz bereitgestellt und freigegeben wird, steht in Schritt 1 der Lektion „Funktionen in Go“ unter „Welche Variablen wann gültig sind“. Die Wörter „Rahmen“ und „Aufrufstapel“ kommen im Kurstext nicht vor.
- Eine Funktion, die mit einer Schleife arbeitet und sich nicht selbst aufruft, heißt iterativ.
- Lineare Rekursion: Ein Aufruf ruft die Funktion höchstens einmal auf (`countdown`, `summeBis`). Kaskadenartige Rekursion: Ein Aufruf ruft die Funktion mehrmals auf (`fibo`, `bewege`).
- Die Lektion verwendet eigene Beispiele statt der Beispiele des Kurstexts. Die Funktionen des Kurstexts, `fakultätIte`, `fakultätRek`, `fakultätEnd` mit `iter`, `fibonacciIter`, `fibonacciRek`, `move`, `moveAB` und `zahlenfolge`, nennt nur der Reiter „Bezug zum Kurstext“.
- Was im Kurstext steht, die Lektion aber auslässt: die Fakultät als Hauptbeispiel (sie kommt nur in „Teste dich“ zu Schritt 2 vor), die Endrekursion (7.5.2), die indirekte Rekursion mit sechs Funktionen (7.5.4) und die Abstiegsfunktion mit dem Beweis in vier Fällen (7.5.5). Fragt ein Student danach, verweist der Kurslotse auf diese Abschnitte im Kurstext. Der Go-Compiler nutzt die Endrekursion zurzeit nicht aus.
- Jeder Schritt 1 bis 5 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt der blaue Kasten „Teste dich“ mit zwei oder drei Fragen und aufklappbarer Auflösung.
- Die Programme verwenden keine Arrays und keine Zeiger. Sie brauchen nur Funktionen, `if`, `for`, `fmt.Println` und in der ersten Quizfrage `fmt.Print`.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos lassen `package main` und `import "fmt"` weg.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektion „Funktionen in Go“, in der `main` die Funktionen `note`, `summe` und `kulanz` aufgerufen hat und jeder Aufruf eigenen Speicherplatz für seine Variablen hatte. Jetzt ruft eine Funktion sich selbst auf.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Was geschieht beim Aufruf `zeigeNote(x)` mit dem Argument `x`? Der Parameter `p` entsteht und bekommt eine Kopie des Werts von `x`. Link auf Schritt 2 der Lektion „Funktionen in Go“.
  - Wohin kehrt das Programm zurück, wenn `note` in `n := note(18)` eine return-Anweisung ausführt? Zu der Zeile mit dem Aufruf, der Aufruf hat dort den Rückgabewert. Link auf Schritt 3.
  - Was zeigt ein Rahmen in den Demos? Den Speicherplatz eines laufenden Aufrufs mit seinen Variablen. Er verschwindet, wenn der Aufruf endet, denn dann wird der Speicherplatz freigegeben. Link auf Schritt 1.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.4
- 7.1
- 7.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einem festen Codeblock. Eine Demo gibt es hier nicht.
- Der Text sagt: Eine Funktion darf jede Funktion aufrufen, auch sich selbst. Eine solche Funktion heißt rekursiv, der Aufruf rekursiver Aufruf.
- Der Codeblock ist kein Go. Er zeigt fünf Zeilen einer Rechnung: Summe bis 4 = 4 + Summe bis 3, weiter bis Summe bis 1 = 1 + Summe bis 0, zuletzt Summe bis 0 = 0. Jede Zeile führt die Aufgabe auf eine kleinere der gleichen Art zurück, nur die letzte kennt ihr Ergebnis sofort.
- Ein Link führt auf Schritt 4 der Lektion „Unterprogramme und Funktionen“ aus Kapitel 2.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Rekursion?“ mit drei Punkten: Sortieren, Quicksort sortiert beide Teile eines Arrays mit demselben Verfahren, die Programmierübung am Ende von Kapitel 7 schreibt dafür eine rekursive Funktion; Suchen, die binäre Suche in Kapitel 8 halbiert den Suchbereich und sucht in einer Hälfte weiter; Bäume, in Kapitel 9 besteht ein binärer Baum aus kleineren Bäumen, Funktionen zum Suchen und Einfügen rufen sich selbst auf.
- Eine Liste nennt die sieben Schritte der Lektion. Ein Satz davor sagt, dass in Schritt 1 bis 5 zuerst ausprobiert wird.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.5
- 2.6

## Schritt 1: Eine Funktion ruft sich selbst auf

Reiter: selbst

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wie viele Aufrufe von countdown laufen zugleich?“ mit einer kurzen Einleitung. Die Demo führt dieses Programm im Einzelschritt aus, in 18 Schritten:
  - Zeile 1 bis 8: `func countdown(n int) {`, `if n == 0 {`, `fmt.Println("Start")`, `} else {`, `fmt.Println(n)`, `countdown(n - 1)`, `}`, `}`.
  - Zeile 10 bis 12: `func main() {`, `countdown(3)`, `}`.
  - Ausgabe: `3`, `2`, `1`, `Start`.
- Links steht das Programm mit Zeilennummern. Gelb ist die Zeile, die gerade läuft. Ein grüner Strich zeigt Zeilen, die schon gelaufen sind. Ein blauer Strich zeigt Zeilen, in denen ein Aufruf wartet: Zeile 11 in `main` und Zeile 6 in `countdown`. Hinter der gelben Zeile steht bei Bedarf ein Schild: „Aufruf“, „Bedingung: false“ in Rot, „Bedingung: true“ in Grün, „zurück zu Zeile 6“.
- Rechts stehen die Knöpfe, ein Kasten mit dem Satz zum Schritt und die Ausgabe.
- Darunter, über die ganze Breite, stehen die Rahmen in der Reihenfolge der Aufrufe, der jüngste rechts: „Funktion main“, dann „Aufruf countdown(3)“, „Aufruf countdown(2)“, „Aufruf countdown(1)“, „Aufruf countdown(0)“. In jedem Rahmen eines Aufrufs steht die Variable `n` mit dem Wert. Ein wartender Rahmen ist blau und trägt die Zeile „wartet in Zeile 6“, bei `main` „wartet in Zeile 11“. Der Rahmen des laufenden Aufrufs trägt „läuft“. Ein gestrichelter Rahmen gehört zu einem Aufruf, der eben zu Ende gegangen ist. Im Moment der Ausgabe „Start“ stehen fünf Rahmen nebeneinander: `main` und vier Aufrufe von `countdown`.
- Auf dem Rückweg endet in Zeile 8 ein Aufruf nach dem anderen: erst `countdown(0)`, dann `countdown(1)`, `countdown(2)`, `countdown(3)`.
- Nach der Demo unter „Der rekursive Aufruf“: Für Go ist `countdown(n - 1)` ein Aufruf wie jeder andere. Der Aufrufer wartet in Zeile 6.
- Unter „Jeder Aufruf hat ein eigenes n“: Bei `countdown(3)` gibt es vier Variablen `n` mit den Werten 3, 2, 1 und 0. Jeder Aufruf bekommt eigenen Speicherplatz für sein `n`. Er bleibt erhalten, solange der Aufruf wartet, und wird freigegeben, wenn der Aufruf endet. Ein zweiter Absatz verweist auf Schritt 1 der Lektion „Funktionen in Go“, „Welche Variablen wann gültig sind“, und sagt, dass die Demo den Speicherplatz jedes Aufrufs als Rahmen zeichnet.
- Unter „Die zwei Teile einer rekursiven Funktion“: der Zweig ohne Aufruf, hier `n == 0` mit Zeile 3, und der rekursive Aufruf mit einem kleineren Argument, hier Zeile 6.
- Am Ende der blaue Kasten „Teste dich“: Bei `countdown(5)` gibt es sechs Rahmen für `countdown`, wenn „Start“ erscheint. Die Funktion `hoch` hat die Ausgabe hinter dem rekursiven Aufruf, `hoch(2)` gibt `Start`, `1`, `2` aus. `countdown(0)` gibt nur `Start` aus und läuft einmal.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.
- Das Programm und das Argument 3 lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.5
- 7.5.1

## Schritt 2: Rechnen auf dem Rückweg

Reiter: rueckweg

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wann gibt summeBis den ersten Wert zurück?“ mit einer kurzen Einleitung. Darin zwei Programme zur Wahl, gleiche Anordnung wie in Schritt 1, dazu ein gestricheltes Feld „Rückgabe“ über dem Satz zum Schritt:
  - „rekursiv“, 18 Schritte: `func summeBis(n int) int {`, `if n == 0 {`, `return 0`, `}`, `return n + summeBis(n-1)`, `}`, in `main` die Zeile 9 `fmt.Println(summeBis(4))`. Ausgabe `10`. Auf dem Hinweg entstehen die Rahmen `summeBis(4)` bis `summeBis(0)`, vier Aufrufe warten in Zeile 5, `main` wartet in Zeile 9. Auf dem Hinweg rechnet niemand. Der Aufruf `summeBis(0)` gibt 0 zurück. Auf dem Rückweg zeigt das Feld „Rückgabe“ der Reihe nach 0, 1, 3, 6 und 10, und hinter Zeile 5 steht die Rechnung als Schild, zum Beispiel „3 + 3 = 6“.
  - „mit Schleife“, 15 Schritte: `func summeBisIter(n int) int {`, `s := 0`, `for i := 1; i <= n; i++ {`, `s += i`, `}`, `return s`, `}`, in `main` die Zeile 10 `fmt.Println(summeBisIter(4))`. Ausgabe `10`. Neben `main` gibt es nur einen Rahmen, „Aufruf summeBisIter(4)“, mit den Variablen `n`, `s` und `i`. Rückgabe 10.
- Nach der Demo unter „Hinweg und Rückweg“: Auf dem Hinweg ruft jeder Aufruf den nächsten auf und wartet in Zeile 5. Auf dem Rückweg rechnet jeder Aufruf und gibt zurück.
- Unter „Die wartenden Aufrufe behalten ihr n“: Jeder Aufruf rechnet mit seinem eigenen `n`. Der Rechner bewahrt das `n` jedes wartenden Aufrufs auf, bei `summeBis(1000)` tausend Werte.
- Unter „Iterativ und rekursiv“: ein fester Codeblock mit `summeBisIter`. Iterativ: ein Aufruf mit drei Variablen. Rekursiv: `n + 1` Aufrufe. Für die Summe ist die Schleife die bessere Wahl.
- Am Ende der blaue Kasten „Teste dich“: Bei `summeBis(6)` warten sechs Aufrufe, während der Aufruf mit `n` gleich 0 läuft, und der Aufruf mit `n` gleich 5 gibt 15 zurück. Für die Fakultät ändern sich Zeile 3 (`return 1`) und Zeile 5 (`return n * fakultaet(n-1)`), `fakultaet(5)` liefert 120. `summeBisIter(4)` hat höchstens einen Rahmen, `summeBis(4)` fünf.

### Handgriffe

- Ein Programm wählen: Der Lauf beginnt von vorn.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.
- Programme und Argumente lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.5.1

## Schritt 3: Wenn die Rekursion nicht endet

Reiter: ende

### Aufbau der Darstellung

- Zuerst „Ausprobieren: welches der vier Programme kommt zu einem Ende?“ mit einer kurzen Einleitung. Darin vier Knöpfe:
  - „summeBis aus Schritt 2“: das Programm aus Schritt 2, Ausgabe `10`. Argumente 4, 3, 2, 1, 0.
  - „Zweig ohne Aufruf fehlt“: Der Rumpf besteht nur aus `return n + summeBis(n-1)`. Abbruch zur Laufzeit. Argumente 4, 3, 2, 1, 0, −1, −2 und so weiter.
  - „n+1 statt n-1“: Zeile 5 lautet `return n + summeBis(n+1)`. Abbruch zur Laufzeit. Argumente 4, 5, 6, 7 und so weiter.
  - „summeBis(-1)“: die Funktion aus Schritt 2, `main` ruft `summeBis(-1)` auf. Abbruch zur Laufzeit. Argumente −1, −2, −3 und so weiter. Mit `n <= 0` in Zeile 2 liefert `summeBis(-1)` den Wert 0.
- Darunter das Programm mit der gelb markierten Zeile, das Ergebnis und eine Erklärung. Bei einem Abbruch zeigt die Demo drei Zeilen: `runtime: goroutine stack exceeds 1000000000-byte limit`, `runtime: sp=… stack=[…]` und `fatal error: stack overflow`. Die zweite Zeile nennt bei Go Adressen, die bei jedem Lauf anders sind, die Demo schreibt dafür „…“. Dahinter folgt bei Go eine lange Liste der wartenden Aufrufe, die Demo zeigt sie nicht.
- Nach der Demo unter „Zwei Bedingungen für das Ende“: Terminierung heißt, dass die rekursiven Aufrufe zu einem Ende kommen. Dafür braucht es einen Zweig ohne Aufruf, und jeder rekursive Aufruf muss ihm näher kommen. Auch das Argument des ersten Aufrufs zählt.
- Unter „Was Go tut, wenn die Rekursion nicht endet“: Go übersetzt alle vier Programme, der Compiler prüft die Terminierung nicht. Go bricht ab, wenn der Speicher für die wartenden Aufrufe über eine Grenze von 1 000 000 000 Bytes wachsen müsste. Belegt sind beim Abbruch etwa 512 MiB, weil Go diesen Speicher jeweils verdoppelt. `stack` ist der Speicherbereich für die Variablen der laufenden Aufrufe. Eine Schleife ohne Ende läuft weiter, eine Rekursion ohne Ende bricht ab.
- Am Ende der blaue Kasten „Teste dich“: `zaehle` ruft sich mit `n - 2` auf und endet bei `n == 0`. `zaehle(6)` endet mit der Ausgabe `fertig`, `zaehle(5)` endet nicht (5, 3, 1, −1). `halb(8)` mit `n <= 1` und `1 + halb(n/2)` endet und liefert 3.

### Handgriffe

- Eines der vier Programme wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 7.5.5

## Schritt 4: Zwei Aufrufe: Fibonacci-Zahlen

Reiter: fibonacci

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wie schnell wächst die Zahl der Aufrufe von fibo?“ mit einer kurzen Einleitung: Die Fibonacci-Zahlen beginnen mit 1 und 1, jede weitere ist die Summe der beiden davor: 1, 1, 2, 3, 5, 8, 13. Ein fester Codeblock zeigt `func fibo(n int) int {`, `if n <= 2 {`, `return 1`, `}`, `return fibo(n-1) + fibo(n-2)`, `}`.
- Zehn Knöpfe „n = 1“ bis „n = 10“. Darunter ein Kasten mit dem Wert, der Zahl der Aufrufe und der Zahl der Durchläufe von `fiboSchleife`, eine Tabelle mit der Zahl der Aufrufe je Argument und bis `n` gleich 6 der Baum der Aufrufe als eingerückte Zeilen.
- Werte und Zahl der Aufrufe: n = 1: 1 und 1; n = 2: 1 und 1; n = 3: 2 und 3; n = 4: 3 und 5; n = 5: 5 und 9; n = 6: 8 und 15; n = 7: 13 und 25; n = 8: 21 und 41; n = 9: 34 und 67; n = 10: 55 und 109.
- Bei n = 5 läuft die Funktion je einmal mit 5 und 4, zweimal mit 3, dreimal mit 2 und zweimal mit 1.
- Nach der Demo unter „Lineare und kaskadenartige Rekursion“: die zwei Begriffe mit den Funktionen der Lektion als Beispiel.
- Unter „Die Funktion rechnet das Gleiche mehrmals“: `fibo(4)` ruft noch einmal `fibo(3)` auf. Für `fibo(40)` sind es mehr als 200 Millionen Aufrufe, genau 204 668 309. Link auf den Exkurs „Laufzeit und Datenmenge“.
- Unter „Mit einer Schleife“: ein fester Codeblock mit `fiboSchleife`: `a, b := 1, 1`, `for i := 3; i <= n; i++ {`, `a, b = b, a+b`, `}`, `return b`. Link auf die Tupel-Zuweisung in der Lektion „Zuweisungen in Go“. Für n = 40 läuft der Schleifenrumpf 38-mal.
- Am Ende der blaue Kasten „Teste dich“: Bei `fibo(5)` läuft die Funktion dreimal mit dem Argument 2. Für n = 30 ist `fiboSchleife` schneller: 28 Durchläufe gegen 1 664 079 Aufrufe. `hoch` aus Schritt 1 ist linear rekursiv.

### Handgriffe

- Ein Argument von 1 bis 10 wählen. Andere Werte lassen sich nicht eingeben.

### Abschnitte des Kurstexts

- 7.5.3

## Schritt 5: Türme von Hanoi

Reiter: hanoi

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wo liegen die kleineren Scheiben, wenn die größte wandert?“ mit einer kurzen Einleitung zur Aufgabe und den zwei Regeln.
- Vier Knöpfe für 1 bis 4 Scheiben, darunter „Nächster Zug“, „Einen Zug zurück“ und „Von vorn“. Das Bild zeigt drei Stangen mit den Scheiben als Balken, die Zahl auf einer Scheibe ist ihre Größe, 1 ist die kleinste. Braun ist die Scheibe, die der letzte Zug bewegt hat. Darunter ein Kasten mit dem Satz zum Zug und die Ausgabe des Programms.
- Die Demo führt `bewege(1, 3, n)` aus. Zahl der Züge: 1 Scheibe 1 Zug, 2 Scheiben 3 Züge, 3 Scheiben 7 Züge, 4 Scheiben 15 Züge.
- Ausgabe für 3 Scheiben: `Scheibe 1 von 1 nach 3`, `Scheibe 2 von 1 nach 2`, `Scheibe 1 von 3 nach 2`, `Scheibe 3 von 1 nach 3`, `Scheibe 1 von 2 nach 1`, `Scheibe 2 von 2 nach 3`, `Scheibe 1 von 1 nach 3`.
- Der Satz zum Zug nennt den Aufruf, der die Zeile ausgibt: Den Zug von Scheibe k von Stange a nach Stange b gibt der Aufruf `bewege(a, b, k)` aus.
- Nach der Demo unter „Die Aufgabe und ihre zwei Regeln“ und „Die Zerlegung in drei Teile“: n − 1 Scheiben zur dritten Stange, die größte Scheibe zur Zielstange, n − 1 Scheiben zur Zielstange. Teil 1 und 3 sind die rekursiven Aufrufe, eine einzige Scheibe ist der Zweig ohne Aufruf.
- Unter „Die Funktion bewege“ ein fester Codeblock: Zeile 1 `func bewege(start, ziel, n int) {`, Zeile 2 `if n == 1 {`, Zeile 3 `fmt.Println("Scheibe 1 von", start, "nach", ziel)`, Zeile 4 `} else {`, Zeile 5 `hilf := 6 - start - ziel`, Zeile 6 `bewege(start, hilf, n-1)`, Zeile 7 `fmt.Println("Scheibe", n, "von", start, "nach", ziel)`, Zeile 8 `bewege(hilf, ziel, n-1)`, Zeile 9 `}`, Zeile 10 `}`. `6 - start - ziel` ist die Nummer der dritten Stange. Jede zusätzliche Scheibe verdoppelt die Zahl der Züge und fügt einen hinzu.
- Unter „Kurz mit Rekursion, schwer mit Schleifen“: Hier ist die rekursive Lösung die bessere Wahl. Eine Lösung nur mit Schleifen müsste selbst festhalten, welche Teilaufgaben noch offen sind.
- Am Ende der blaue Kasten „Teste dich“: `bewege(1, 3, 5)` braucht 31 Züge, 15 + 1 + 15. Bei `bewege(1, 3, 4)` bewegt der erste Aufruf selbst in Zeile 7 die größte Scheibe, im achten Zug. Der Aufruf in Zeile 6 bringt die drei kleineren Scheiben auf Stange 2.

### Handgriffe

- 1 bis 4 Scheiben wählen, „Nächster Zug“, „Einen Zug zurück“, „Von vorn“.
- Der Student kann keine Scheibe selbst bewegen. Die Demo zeigt die Züge, nicht die Rahmen der Aufrufe.

### Abschnitte des Kurstexts

- 7.5.4

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Fünf Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `zeige(n)` ruft für `n > 0` erst `zeige(n - 1)` auf und gibt danach `n` mit `fmt.Print` aus, `main` ruft `zeige(3)` auf. A) 3 2 1, B) 1 2 3, richtig, C) 3, D) 0 1 2 3.
  - Frage 2: `doppelt(n)` liefert für 0 den Wert 0, sonst `2 + doppelt(n-1)`. Welchen Wert liefert `doppelt(5)`? A) 5, B) 7, C) 10, richtig, D) 32.
  - Frage 3: `h(n)` liefert für 1 den Wert 1, sonst `n * h(n-2)`. Welcher Aufruf endet nicht? A) `h(1)`, B) `h(5)`, C) `h(6)`, richtig, D) `h(7)`.
  - Frage 4: Wie oft läuft `fibo` für `fibo(6)`? A) 6-mal, B) 8-mal, C) 15-mal, richtig, D) 25-mal.
  - Frage 5: Welche Funktionen dieser Lektion sind kaskadenartig rekursiv? A) nur `fibo`, B) `fibo` und `bewege`, richtig, C) `summeBis` und `fibo`, D) alle vier.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 7.5
- 7.5.3
- 7.5.5

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt das Programm „Gerüst für potenz“: `potenz(basis, n)` soll `basis` hoch `n` liefern, vorerst liefert sie 0.
- Fünf Vorschläge: den Rumpf von `potenz` rekursiv schreiben (jede Zahl hoch 0 ist 1, `basis` hoch `n` ist `basis` mal `basis` hoch `n - 1`, das fertige Programm gibt 1024, 81 und 1 aus); in „countdown“ Ausgabe und Aufruf vertauschen (Ausgabe dann `Start`, `1`, `2`, `3`); in „summeBis“ das Argument −1 einsetzen und danach die Bedingung zu `n <= 0` ändern; „fibo“ bis 40 laufen lassen und mit `fiboSchleife` vergleichen; `fakultaet` schreiben, `fakultaet(10)` ist 3628800.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „countdown“: das Programm aus Schritt 1, Ausgabe `3`, `2`, `1`, `Start`.
  - „summeBis“: `summeBis` und `summeBisIter`, `main` gibt `summeBis(4), summeBisIter(4)` und `summeBis(100), summeBisIter(100)` aus. Ausgabe `10 10` und `5050 5050`.
  - „fibo“: `for n := 1; n <= 10; n++ { fmt.Println(n, fibo(n)) }`. Ausgabe `1 1`, `2 1`, `3 2`, `4 3`, `5 5`, `6 8`, `7 13`, `8 21`, `9 34`, `10 55`.
  - „Gerüst für potenz“: `func potenz(basis, n int) int { return 0 }`, `main` gibt `potenz(2, 10)`, `potenz(3, 4)` und `potenz(7, 0)` aus. Ausgabe dreimal `0`.
- Eine mögliche Lösung für `potenz`: `if n == 0 { return 1 }` und `return basis * potenz(basis, n-1)`. Der Kurslotse nennt sie nicht von sich aus, er gibt zuerst einen Hinweis auf die zwei Teile.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe.
- Unter „Nächste Schritte“ stehen: die Programmierübungen „Bubble Sort rekursiv“ und „Quicksort“, die Lektion „Binäre Suche“ aus Kapitel 8 und das Quiz zu Funktionen, Zeigern und Rekursion.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 7.5.1
- 7.5.3

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Absatz sagt, dass die Lektion Abschnitt 7.5 folgt, eigene Beispiele verwendet und einige Stücke auslässt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 3.4, Seiten 37–41; 7.1, Seiten 163–165; 7.2, Seiten 169–170; 7.5, Seite 185; 2.6, Seiten 15–17. Unter „Warum Rekursion?“ stammen aus dem Kurstext die rekursive binäre Suche (8.4.1, Seiten 221–225) und die rekursiven Funktionen für binäre Bäume (9.3, Seiten 237–244). Das Beispiel Quicksort ergänzt die Lektion.
  - 1 Eine Funktion ruft sich selbst auf: 7.5, Seite 185; 7.5.1, Seiten 185–187. `countdown`, die Demo, die Rahmen und das Wort „Zweig ohne Aufruf“ ergänzt die Lektion.
  - 2 Rechnen auf dem Rückweg: 7.5.1, Seiten 185–187. Im Kurstext ist das Beispiel die Fakultät mit `fakultätIte` und `fakultätRek`.
  - 3 Wenn die Rekursion nicht endet: 7.5.5, Seiten 191–193. Die vier Programme und die Meldung `stack overflow` ergänzt die Lektion.
  - 4 Zwei Aufrufe: Fibonacci-Zahlen: 7.5.3, Seiten 188–189. Im Kurstext heißen die Funktionen `fibonacciRek` und `fibonacciIter`, die Schleife gewinnt dort die vorletzte Zahl über eine Differenz zurück.
  - 5 Türme von Hanoi: 7.5.4, Seiten 189–191. Im Kurstext heißt die Funktion `move` und gibt „Zug von 1 nach 3“ aus.
  - 6 Quiz: 7.5, Seiten 185–193.
  - 7 Selbst ausprobieren: 7.5.1, Seiten 185–187.
- Unter „Was im Kurstext steht und die Lektion auslässt“: 7.5.1, Seiten 185–187, die Fakultät; 7.5.2, Seiten 187–188, Endrekursion mit `fakultätEnd` und `iter`; 7.5.4, Seiten 189–191, indirekte Rekursion mit `moveAB` bis `moveCB`; 7.5.5, Seiten 191–193, die Funktion `zahlenfolge` und ihre Abstiegsfunktion mit dem Beweis in vier Fällen.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.6, Seiten 15–17, mit Link auf „Unterprogramme und Funktionen“; 7.1, Seiten 163–165, mit Link auf „Funktionen in Go“; 8.4.1, Seiten 221–225, binäre Suche; 9.3, Seiten 237–244, binäre Bäume.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.6
- 3.4
- 7.1
- 7.2
- 7.5
- 7.5.1
- 7.5.2
- 7.5.3
- 7.5.4
- 7.5.5
- 8.4.1
- 9.3
