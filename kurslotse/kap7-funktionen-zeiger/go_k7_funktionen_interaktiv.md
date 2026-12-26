# Funktionen in Go

Die Seite ist die neue Lektion 1 zu Kapitel 7. Sie führt die Funktion von Grund auf ein: Deklaration und Aufruf, Parameter und Argument, Rückgabe, mehrere Rückgaben, den Typ `error` als Rückgabe und die Übergabe des Arguments als Kopie. Schritt 7 zeigt vier Fallstricke, Schritt 8 ist ein Quiz mit fünf Fragen, Schritt 9 hat vier Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 2.6, 3.4, 7.1, 7.1.1, 7.1.2 und 7.2 des Kurstexts.

Die Seite hat zwölf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 9 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das begleitende Beispiel sind die Punktzahlen von sechs Einsendeaufgaben aus der Lektion „Arrays in Go“: `punkte := [6]int{18, 25, 9, 30, 22, 14}`. Die Summe ist 118, die kleinste Punktzahl 9, die beste 30. Bestanden ist eine Aufgabe ab 15 von 30 Punkten, „sehr gut“ gibt es ab 25.
- Die Funktionen der Lektion: `begruesse()` ohne Parameter und Rückgabe, `zeigeNote(p int)` mit Parameter, `note(p int) string` und `summe(a [6]int) int` mit Rückgabewert, `kleinsteUndBeste(a [6]int) (int, int)` mit zwei Rückgabewerten, `verdopple(n int)` und `kulanz(a [6]int)` für die Kopie. `kulanz` hebt jede Punktzahl unter 10 auf 10 an.
- Fachwörter wie im Kurstext: Funktionsdeklaration, Funktionsrumpf, Funktionsaufruf, Parameterliste, Parameter, Argument, Rückgabewert, Rückgabe-Typ, return-Anweisung, Signatur, Wertübergabe oder call-by-value. Der Parameter steht in der Deklaration, das Argument im Aufruf.
- Parameter und eigene Variablen einer Funktion sind nur in dieser Funktion gültig. Bei jedem Aufruf stellt der Rechner Speicherplatz für sie bereit, bei der Rückkehr wird er wieder freigegeben, und die Variablen gibt es nicht mehr. Jeder Aufruf bekommt eigenen Speicherplatz. Darum geht es, Thomas am 2026-12-25: „Es geht doch nicht um den Rahmen, das ist lediglich die grafische Darstellung“. Der Rahmen neben dem Programm ist nur die Zeichnung der Variablen eines Aufrufs, auch für `main`. Der Kurslotse erklärt deshalb Speicherplatz und Gültigkeit und nennt den Rahmen nur als Darstellung. Adressen und Zellen des Hauptspeichers zeigt diese Lektion nicht.
- In den Demos im Einzelschritt gilt: Gelb markiert ist die Zeile, die das Programm gerade ausführt. Ein grüner Strich links zeigt eine Zeile, die schon gelaufen ist. Ein blauer Strich zeigt die Zeile, in der die aufrufende Funktion auf das Ende des Aufrufs wartet. Ein gestrichelter Rahmen gehört zu einer Funktion, die eben zu Ende gegangen ist. Eine gelb hinterlegte Variable im Rahmen ist im letzten Schritt entstanden oder hat sich geändert.
- Go übergibt jedes Argument als Kopie, auch ein Array. Eine Funktion ändert deshalb keine Variable von `main`. Der Ausweg in dieser Lektion ist die Rückgabe: `punkte = kulanz(punkte)`. Schritt 6 sagt, dass das Kopieren großer Arrays Rechenzeit und Speicherplatz kostet, und nennt den Zeiger als Lösung. Wie das geht, zeigt erst die Lektion „Zeiger in Go“, Schritt 4. Fragt ein Student danach, verweist der Kurslotse dorthin und auf den Exkurs „Das Kopier-Problem“.
- Die Lektion verwendet eigene Beispiele statt der Beispiele des Kurstexts. `divMitRest`, die Berechnung von Rechteck und Quader aus Listing 3.3 und `negToZeroValue` aus Listing 7.1 nennt nur der Reiter „Bezug zum Kurstext“.
- Was im Kurstext steht, die Lektion aber auslässt: benannte Rückgabewerte und das `return` ohne Ausdruck, zu denen Hinweis 7.1 Zurückhaltung rät, das Ergebnis einer Funktion als Argumentliste einer anderen Funktion mit zwei Parametern, die kurze Variablendeklaration mit einer schon deklarierten Variable `err` aus dem Expertenwissen 7.2 und call-by-reference in anderen Sprachen. Fragt ein Student danach, verweist der Kurslotse auf Abschnitt 7.1 und 7.2 im Kurstext.
- Jeder Schritt 1 bis 7 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt der blaue Kasten „Teste dich“ mit zwei oder drei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als die Demo.
- Die Programme verwenden nur, was bis zu dieser Lektion eingeführt ist: Variablen, Zuweisungen, `if`, `switch`, beide Formen von `for` und Arrays. Zeiger, Rekursion, Slices und Verbunde kommen nicht vor. Das Zeichen `&` in `fmt.Scan(&a, &b)` erklärt die Lektion „Zeiger“.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos lassen `package main` und `import "fmt"` weg und zeigen Meldungen ohne Zeilen- und Spaltennummer.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektion „Arrays in Go“, in der das Programm die Summe und die beste Punktzahl in `main` berechnet hat. In dieser Lektion bekommt jedes dieser Programmstücke einen eigenen Namen.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Wo gilt der Name einer Variable, die in einem Block deklariert wird? Von der Deklaration bis zum Ende dieses Blocks. Link auf Schritt 3 der Lektion „Variablen“.
  - Was gibt die Schleife `for _, v := range punkte { summe += v }` mit `fmt.Println(summe)` aus? 118. Link auf Schritt 4 der Lektion „Arrays in Go“.
  - Was liefert `len(punkte)`? 6, die Länge des Arrays. Link auf Schritt 2 der Lektion „Arrays in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.1.3
- 6.1
- 6.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und zwei festen Codeblöcken. Eine Demo gibt es hier nicht.
- Der erste Codeblock zeigt zwei Arrays, `punkte` und `mathe := [6]int{12, 30, 21, 8, 27, 16}`, und zweimal die gleiche Schleife für die Summe. Davor steht: Mit deinen bisherigen Kenntnissen würdest du für jeden Kurs die Schleife einmal schreiben, also insgesamt zweimal die gleiche Schleife. Danach: Falls sich später etwas an der Berechnung ändert, müsstest du die Änderung an jeder dieser Stellen einfügen.
- Der zweite Codeblock zeigt die Aufrufe `fmt.Println(summe(punkte))` mit 118 und `fmt.Println(summe(mathe))` mit 114. Davor steht: Mit einer Funktion gibst du einem Programmstück einen Namen. Damit steht das Programmstück nur einmal im Programm, und du kannst es immer dann aufrufen, wenn du es verwenden willst.
- Der Text erinnert daran, dass `fmt.Println`, `len` und `main` Funktionen sind.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Funktionen?“ mit sieben Punkten: eine Änderung an einer Stelle, nur in der Funktion; weniger Code, weil sich eine Funktion an vielen Stellen aufrufen und in anderen Programmen wiederverwenden lässt, wie `fmt.Println`; das Programm in Teile zerlegen, Modularisierung genannt, ein Grundzug der imperativen Programmierung, im Kurstext „sachgerechte Strukturierung“; Komplexität verbergen, der Aufrufer braucht nur Name, Parameter und Ergebnis; Lesbarkeit durch sprechende Namen wie `summe(punkte)`; einzeln testen und Fehler eingrenzen; Arbeit teilen.
- Eine Liste nennt die neun Schritte der Lektion. Ein Satz davor sagt, dass in Schritt 1 bis 7 zuerst ausprobiert wird, danach erklärt der Text, was zu sehen war, und „Teste dich“ fragt es ab.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.6

## Schritt 1: Deklaration und Aufruf

Reiter: deklaration

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wohin springt das Programm beim Aufruf?“ mit einer kurzen Einleitung, die mit „Dieses Programm hat zwei Funktionen“ beginnt. Die Demo ist zweispaltig: links das Programm mit Zeilennummern, rechts die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, die Rahmen, ein Kasten mit dem Satz zum Schritt und die Ausgabe. Auf einem schmalen Bildschirm stehen die Spalten untereinander.
- Das Programm: Zeile 1 bis 4 `func begruesse() {`, `fmt.Println("Hallo!")`, `fmt.Println("Schön, dass du da bist.")`, `}`. Zeile 6 bis 12 `func main() {`, `fmt.Println("Anfang")`, `begruesse()`, `fmt.Println("Mitte")`, `begruesse()`, `fmt.Println("Ende")`, `}`.
- Der Lauf hat 13 Schritte und beginnt bei Zeile 6. Bei den Aufrufen in Zeile 8 und 10 stellt der Rechner Speicherplatz für `begruesse` bereit, gezeichnet als Rahmen, das Programm springt nach Zeile 2, und Zeile 8 oder 10 trägt den blauen Strich. Nach Zeile 4 wird der Speicherplatz freigegeben, der Rahmen ist gestrichelt, und das Programm läuft hinter dem Aufruf weiter.
- Die Ausgabe am Ende: `Anfang`, `Hallo!`, `Schön, dass du da bist.`, `Mitte`, `Hallo!`, `Schön, dass du da bist.`, `Ende`.
- Die Rahmen sind in diesem Schritt leer, denn keine der beiden Funktionen hat eine Variable.
- Unter der Demo steht die Legende zu Gelb, grünem Strich und blauem Strich. Sie erklärt auch die Rahmen: Für jeden Aufruf steht ein Rahmen neben dem Programm, auch für `main`. In den Rahmen gehören die Parameter und die lokalen Variablen dieses Aufrufs. Endet der Aufruf, wird der Rahmen gestrichelt, im nächsten Schritt ist er verschwunden.
- Nach der Demo unter „Die Funktionsdeklaration“: die vier Teile der Deklaration, das Schlüsselwort `func`, der Name, für den die gleichen Regeln gelten wie für den Namen einer Variable (Link auf die Regeln in der Lektion „Bezeichner“), die Parameterliste in runden Klammern, hier noch leer, und der Funktionsrumpf. Die Deklaration steht außerhalb von `main`, davor oder dahinter.
- Unter „Der Funktionsaufruf“: Die Deklaration einer Funktion ist unabhängig von ihrer Ausführung, sie macht die Funktion im Programm nur bekannt. Ausgeführt wird sie durch einen Funktionsaufruf, hier `begruesse()`. Während der Programmausführung springt das Programm beim Aufruf in den Funktionsrumpf, am Ende des Rumpfs kehrt es zurück und läuft hinter dem Aufruf weiter. Eine Funktion lässt sich beliebig oft aufrufen. Der Compiler prüft jeden Aufruf, ob es die Funktion gibt und ob die Argumente zu den Parametern passen. Dafür muss die Funktion im Paket deklariert sein, sonst meldet Go `undefined: begruesse`. Wo im Paket die Deklaration steht, spielt keine Rolle: `main` darf eine Funktion aufrufen, die weiter unten steht. In Pascal muss eine Funktion vor ihrem ersten Aufruf stehen oder mit `forward` angekündigt werden. Eine Vorwärtsdeklaration gibt es in Go nicht.
- Unter „Welche Variablen wann gültig sind“, Thomas' Wortlaut vom 2026-12-25: Eine Funktion kann Parameter und eigene Variablen haben, sie sind nur in dieser Funktion gültig. Bei jedem Aufruf stellt der Rechner Speicherplatz für sie bereit. Endet der Aufruf, wird der Speicherplatz wieder freigegeben, die Variablen gibt es dann nicht mehr. Ruft `main` eine Funktion zweimal auf, bekommt jeder Aufruf eigenen Speicherplatz, der zweite Aufruf kennt die Werte aus dem ersten nicht. In der Demo zeigt der Rahmen neben dem Programm die Variablen eines Aufrufs. In Schritt 1 ist er leer, ab Schritt 2 stehen Parameter und Variablen darin.
- Am Ende der blaue Kasten „Teste dich“: Die Reihenfolge der Zeilen bis „Mitte“ ist 7, 8, 2, 3, 4, 9. Ohne die Zeilen 8 und 10 gibt das Programm nur `Anfang`, `Mitte` und `Ende` aus, und Go übersetzt es trotzdem. Eine Funktion `hallo`, die in einer Schleife mit drei Durchläufen aufgerufen wird, gibt dreimal `Hallo!` aus.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Das Programm lässt sich nicht ändern.

### Abschnitte des Kurstexts

- 2.6
- 3.4

## Schritt 2: Parameter und Argument

Reiter: parameter

### Aufbau der Darstellung

- Zuerst „Ausprobieren: welchen Wert hat der Parameter bei jedem Aufruf?“ mit einer kurzen Einleitung, Anordnung wie in Schritt 1.
- Das Programm: Zeile 1 bis 7 `func zeigeNote(p int) {`, `if p >= 15 {`, `fmt.Println(p, "Punkte: bestanden")`, `} else {`, `fmt.Println(p, "Punkte: nicht bestanden")`, `}`, `}`. Zeile 9 bis 14 `func main() {`, `zeigeNote(18)`, `zeigeNote(25)`, `x := 9`, `zeigeNote(x)`, `}`.
- Der Lauf hat 15 Schritte. Bei jedem Aufruf entsteht im Rahmen von `zeigeNote` die Variable `p` mit dem Wert des Arguments: 18, dann 25, dann 9. Hinter Zeile 2 steht ein Schild mit dem Ergebnis der Bedingung, grün für `true`, rot für `false`. Am Ende des Aufrufs ist der Rahmen gestrichelt und ohne Variablen. Vor dem dritten Aufruf steht `x` mit dem Wert 9 im Rahmen von `main`.
- Die Ausgabe am Ende: `18 Punkte: bestanden`, `25 Punkte: bestanden`, `9 Punkte: nicht bestanden`.
- Nach der Demo unter „Der Parameter“: `p int` in der Parameterliste ist ein Parameter, eine Variable der Funktion, die ihren Wert beim Aufruf bekommt. Mehrere Parameter stehen durch Kommas getrennt, `(a, b int)` bedeutet das Gleiche wie `(a int, b int)`.
- Unter „Das Argument“: Im Aufruf `zeigeNote(18)` steht ein Argument. Beim Aufruf entsteht der Parameter und bekommt den Wert des Arguments. Das Argument darf ein Literal, eine Variable oder eine Rechnung sein. Anzahl und Typen der Argumente müssen zur Parameterliste passen.
- Unter „Der Parameter gilt nur in der Funktion“: Ein Parameter ist eine lokale Variable, sein Name gilt nur im Funktionsrumpf. Jeder Aufruf legt eine neue Variable an.
- Am Ende der blaue Kasten „Teste dich“: Beim zweiten Aufruf hat `p` den Wert 25. Zu `zeigeNote("18")` meldet Go `cannot use "18" (untyped string constant) as int value in argument to zeigeNote`. Zu `fmt.Println(p)` in `main` meldet Go `undefined: p`.
- Weitere Meldungen, die auf der Seite nicht stehen: Zu `zeigeNote()` meldet Go `not enough arguments in call to zeigeNote`, zu `zeigeNote(18, 25)` meldet Go `too many arguments in call to zeigeNote`.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Das Programm und die Punktzahlen lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 2.6
- 3.4

## Schritt 3: Rückgabe

Reiter: rueckgabe

### Aufbau der Darstellung

- Zuerst „Ausprobieren: welcher Wert geht an main zurück?“ mit einer kurzen Einleitung, Anordnung wie in Schritt 1. Die Einleitung verweist für die Note aus einer Punktzahl zurück auf die Lektion „Die switch-Anweisung“, dort stand die switch-Anweisung in `main`. Zwischen den Rahmen und dem Satz zum Schritt erscheint bei einer return-Anweisung ein gestricheltes Feld „Rückgabe“ mit dem Wert, der zu `main` zurückgeht.
- Das Programm: Zeile 1 bis 9 `func note(p int) string {`, `switch {`, `case p >= 25:`, `return "sehr gut"`, `case p >= 15:`, `return "bestanden"`, `}`, `return "nicht bestanden"`, `}`. Zeile 11 bis 17 `func summe(a [6]int) int {`, `s := 0`, `for _, v := range a {`, `s += v`, `}`, `return s`, `}`. Zeile 19 bis 24 `func main() {`, das Literal von `punkte`, `n := note(18)`, `fmt.Println(n)`, `fmt.Println(summe(punkte))`, `}`.
- Der Lauf hat 19 Schritte. `note(18)`: Zeile 3 ergibt `false`, Zeile 5 ergibt `true`, Zeile 6 liefert `"bestanden"`, und `n` bekommt den Wert. `summe(punkte)`: Im Rahmen von `summe` stehen das Array `a` mit seinen Elementen in einer Reihe und dem Index darüber, `s` und `v`. Das Element, das die Schleife gerade liest, ist gelb. `s` wächst über 18, 43, 52, 82, 104 auf 118. Zeile 16 liefert 118.
- Die Ausgabe am Ende: `bestanden`, `118`.
- Nach der Demo unter „Rückgabe-Typ und return“: Der Rückgabewert geht an die Stelle des Aufrufs zurück. Der Rückgabe-Typ steht hinter der Parameterliste. Die return-Anweisung beendet die Funktion sofort. Eine Funktion darf mehrere return-Anweisungen haben. Die Typen der Parameter und die Rückgabe-Typen zusammen heißen die Signatur, die Namen zählen nicht dazu. Zwei Funktionen mit verschiedenen Namen können also die gleiche Signatur haben.
- Unter „Der Aufruf ist ein Ausdruck“: Der Aufruf darf rechts in einer Zuweisung, als Argument, in einer Rechnung wie `summe(punkte) / 6` und in einer Bedingung stehen.
- Unter „Aus einer Schleife wird eine Funktion“: Der Rumpf von `summe` ist die Schleife aus der Lektion „Arrays in Go“, mit Link. Der Typ eines Parameters darf ein Array-Typ sein.
- Am Ende der blaue Kasten „Teste dich“: `summe(punkte) / 6` hat den Typ `int` und den Wert 19. Steht `summe(punkte)` als eigene Zeile, geht der Rückgabewert verloren, und Go übersetzt das Programm. Zu einer Funktion `note`, die nur im if-Zweig ein `return` hat, meldet Go `missing return`.
- Weitere Meldungen, die auf der Seite nicht stehen: Zu `n := zeigeNote(18)` meldet Go `zeigeNote(18) (no value) used as value`. Zu `return p` in `note` meldet Go `cannot use p (variable of type int) as string value in return statement`. `note(25)` liefert `sehr gut`, `note(9)` liefert `nicht bestanden`.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Das Programm und die Punktzahlen lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 3.4
- 7.1

## Schritt 4: Mehrere Rückgaben

Reiter: tupel

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wie nimmt main zwei Rückgabewerte entgegen?“. Ein fester Codeblock zeigt die Funktion `kleinsteUndBeste(a [6]int) (int, int)`: `kleinste, beste := a[0], a[0]`, eine Schleife mit `for _, v := range a`, die `kleinste` bei `v < kleinste` und `beste` bei `v > beste` ersetzt, und `return kleinste, beste`.
- Darunter vier Knöpfe mit je einem Aufruf in `main`:
  - `k, b := kleinsteUndBeste(punkte)` mit `fmt.Println(k, b)`: Ausgabe `9 30`.
  - `_, b := kleinsteUndBeste(punkte)` mit `fmt.Println(b)`: Ausgabe `30`.
  - `fmt.Println(kleinsteUndBeste(punkte))`: Ausgabe `9 30`.
  - `x := kleinsteUndBeste(punkte)`: Meldung des Compilers `assignment mismatch: 1 variable but kleinsteUndBeste returns 2 values`.
- Unter den Knöpfen stehen die Zeilen von `main` mit der gelb markierten Zeile des Aufrufs, ein Feld mit Ausgabe oder Meldung und eine Erklärung. Eine Meldung des Compilers ist rot.
- Nach der Demo unter „Zwei Rückgabe-Typen“: Die Rückgabe-Typen stehen in runden Klammern hinter der Parameterliste. Hinter `return` steht für jeden Rückgabe-Typ ein Ausdruck. Die Reihenfolge zählt.
- Unter „Die Werte entgegennehmen“: Das ist die Tupel-Zuweisung aus der Lektion „Zuweisungen in Go“. Für einen Wert, der nicht gebraucht wird, steht der leere Bezeichner `_`. Der Aufruf darf allein als Argument eines anderen Aufrufs stehen.
- Am Ende der blaue Kasten „Teste dich“: Mit `w := [6]int{4, 8, 2, 9, 5, 7}` und `k, _ := kleinsteUndBeste(w)` gibt `fmt.Println(k)` 2 aus. `x := kleinsteUndBeste(punkte)` übersetzt Go nicht, weil die Funktion zwei Werte liefert und links nur eine Variable steht.
- Eine weitere Meldung, die auf der Seite nicht steht: Steht der Aufruf neben einem weiteren Argument, etwa `fmt.Println("Werte:", kleinsteUndBeste(punkte))`, meldet Go `multiple-value kleinsteUndBeste(punkte) (value of type (int, int)) in single-value context`.

### Handgriffe

- Einen der vier Aufrufe wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 7.1
- 7.1.1
- 5.3.2

## Schritt 5: Fehler als Rückgabe

Reiter: fehler

### Aufbau der Darstellung

- Zuerst „Ausprobieren: was meldet fmt.Scan bei einer falschen Eingabe?“. Das Programm steht über den Knöpfen: `var a, b int`, `n, err := fmt.Scan(&a, &b)`, `fmt.Println(n, err)`, `fmt.Println(a, b)`. Zeile 2 ist gelb markiert.
- Drei Knöpfe mit je einer Eingabe:
  - „Eingabe: 6 8“: Ausgabe `2 <nil>` und `6 8`.
  - „Eingabe: 7 ups“: Ausgabe `1 expected integer` und `7 0`.
  - „Eingabe: ups 7“: Ausgabe `0 expected integer` und `0 0`.
- Darunter ein Feld mit Eingabe und Ausgabe und eine Erklärung. Eine Legende sagt, dass die Lektion „Zeiger“ das Zeichen `&` erklärt.
- Nach der Demo unter „Der Typ error“: Eine Funktion meldet ein Scheitern über einen zusätzlichen Rückgabewert vom Typ `error`, nach Konvention an letzter Stelle. Ohne Fehler ist der Wert `nil`, `fmt.Println` gibt ihn als `<nil>` aus.
- Unter „fmt.Scan liefert zwei Werte“: zuerst die Zahl der gelesenen Eingaben, danach der Fehler. Beim ersten Wert, der nicht passt, hört `fmt.Scan` auf, die übrigen Variablen behalten ihren Wert. Ein fester Codeblock zeigt die Prüfung mit `if err != nil { fmt.Println("Eingabe ungültig:", err); return }`. Das `return` ohne Wert beendet `main`. Im Zahlenraten stand `fmt.Scan(&geratenZahl)` als eigene Zeile, dort gingen beide Rückgabewerte verloren.
- Am Ende der blaue Kasten „Teste dich“: Nach der Eingabe `12 5` ist `err` gleich `nil` und `n` gleich 2. Nach `5 x 7` ist `n` gleich 1, `a` hat den Wert 5, und `b` bleibt 0, weil `fmt.Scan` bei `x` aufhört.
- Auf der Seite nicht gezeigt: Tippt der Benutzer nur eine Zahl und drückt die Eingabetaste, wartet `fmt.Scan` auf die zweite Zahl, denn ein Zeilenwechsel zählt wie ein Leerzeichen. Endet die Eingabe nach der ersten Zahl ganz, liefert `fmt.Scan` die Zahl 1 und den Fehler `EOF`.

### Handgriffe

- Eine der drei Eingaben wählen. Eine eigene Eingabe lässt sich nicht eintippen.

### Abschnitte des Kurstexts

- 7.1.2

## Schritt 6: Das Argument ist eine Kopie

Reiter: kopie

### Aufbau der Darstellung

- Zuerst „Ausprobieren: ändert die Funktion die Variable von main?“ mit einer kurzen Einleitung. Über der Demo stehen drei Knöpfe zur Wahl des Programms, darunter die Anordnung wie in Schritt 1, mit dem Feld „Rückgabe“ wie in Schritt 3.
  - „verdopple“: `func verdopple(n int) {`, `n = n * 2`, `fmt.Println("in verdopple:", n)`, `}`, in `main` `x := 21`, `verdopple(x)`, `fmt.Println("in main:", x)`. Der Lauf hat 8 Schritte. Ausgabe `in verdopple: 42`, `in main: 21`.
  - „kulanz ohne Rückgabe“: `func kulanz(a [6]int) {`, `for i := range a {`, `if a[i] < 10 {`, `a[i] = 10`, `}`, `}`, `fmt.Println("in kulanz:", a)`, `}`, in `main` das Literal von `punkte`, `kulanz(punkte)` in Zeile 12, `fmt.Println("in main:  ", punkte)` in Zeile 13. Der Lauf hat 14 Schritte. Ausgabe `in kulanz: [18 25 10 30 22 14]`, `in main:   [18 25 9 30 22 14]`.
  - „kulanz mit Rückgabe“: `func kulanz(a [6]int) [6]int {` mit der gleichen Schleife und `return a` in Zeile 7, in `main` `punkte = kulanz(punkte)` in Zeile 12 und `fmt.Println(punkte)`. Der Lauf hat 14 Schritte. Ausgabe `[18 25 10 30 22 14]`.
- Beim Aufruf stehen zwei Rahmen nebeneinander: `main` mit `x` oder `punkte`, die Funktion mit `n` oder `a`. Hinter der Zeile des Aufrufs steht bei `kulanz` das Schild „Aufruf: 6 Elemente kopiert“, bei der Zuweisung des Ergebnisses „Zuweisung: 6 Elemente kopiert“. Gelb ist das Element, das die Schleife gerade prüft, grün das Element, das die Zeile geändert hat. Grün sind auch alle Elemente eines Arrays, das im letzten Schritt entstanden ist, so sagt es die Legende in Schritt 3 und 6. Im Rahmen von `kulanz` wird das Element mit dem Index 2 zu 10, im Rahmen von `main` bleibt es 9, bis die Zuweisung im dritten Programm das Array zurückkopiert.
- Nach der Demo unter „Go übergibt eine Kopie“: Nach dem Aufruf sind Parameter und Argument zwei getrennte Variablen. Diese Übergabe heißt Wertübergabe, englisch call-by-value. Go übergibt jedes Argument so.
- Unter „Auch ein Array wird kopiert“: Beim Aufruf `kulanz(punkte)` kopiert Go alle sechs Elemente. Der Text vergleicht das mit `v` in der range-Klausel, mit Link auf die Fallstricke der Lektion „Arrays in Go“.
- Unter „Der Ausweg: das Ergebnis zurückgeben“: `punkte = kulanz(punkte)` kopiert zweimal sechs Elemente. Bei sechs Elementen fällt das nicht ins Gewicht.
- Unter „Große Arrays zu kopieren ist teuer“: Bei einem großen Array kostet jede Kopie Rechenzeit und Speicherplatz. Das Beispiel aus dem Kurstext ist ein Array vom Typ `[1000][1000]int`, jeder Aufruf kopiert eine Million Elemente. Die Lösung ist ein Zeiger: Die Funktion bekommt die Adresse des Arrays und ändert es ohne Kopie. Links auf „Zeiger in Go“, Schritt 4, und auf den Exkurs „Das Kopier-Problem“, der zählt, wie viel ohne und mit Zeiger kopiert wird.
- Am Ende der blaue Kasten „Teste dich“: Zeile 13 im Programm „kulanz ohne Rückgabe“ gibt `in main:   [18 25 9 30 22 14]` aus. `punkte = kulanz(punkte)` kopiert zwölf Elemente. `setzeNull(x)` mit `n = 0` lässt `x` bei 7.

### Handgriffe

- Eines der drei Programme wählen: Der Lauf beginnt von vorn.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Programme und Werte lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.2

## Schritt 7: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Zuerst „Ausprobieren: übersetzt Go das Programm, und was gibt es aus?“ mit einer kurzen Einleitung. Darin vier Knöpfe:
  - „Rückgabe nicht zugewiesen“: `func verdoppelt(n int) int { return n * 2 }`, in `main` `x := 21`, `verdoppelt(x)`, `fmt.Println(x)`. Ausgabe `21`. Go meldet nichts. Richtig ist `x = verdoppelt(x)`.
  - „return fehlt“: `func note(p int) string` mit `return "bestanden"` nur im if-Zweig. Meldung des Compilers `missing return`.
  - „Zwei Rückgaben, eine Variable“: `func geordnet(a, b int) (int, int)` liefert die zwei Zahlen aufsteigend, in `main` `q := geordnet(7, 3)`. Meldung `assignment mismatch: 1 variable but geordnet returns 2 values`. Mit `k, g := geordnet(7, 3)` gibt `fmt.Println(k, g)` `3 7` aus.
  - „Variable der Funktion in main“: `summe` mit der lokalen Variable `s`, in `main` `summe(punkte)` und `fmt.Println(s)`. Meldung `undefined: s`.
- Darunter das Programm mit der gelb markierten Zeile, ein Feld mit Ausgabe oder Meldung und eine Erklärung.
- Nach der Demo vier kurze Abschnitte mit je einer Überschrift: „Die Rückgabe nicht zugewiesen“, „return fehlt“, „Zwei Rückgaben, eine Variable“ und „Eine Variable der Funktion gilt in main nicht“. Der letzte sagt: Werte gehen nur auf zwei Wegen von einer Funktion zur anderen, als Argument hinein und als Rückgabewert hinaus.
- Am Ende der blaue Kasten „Teste dich“ mit `func quadrat(n int) int { return n * n }`: `fmt.Println(quadrat(3) + quadrat(4))` gibt 25 aus. `var t string = quadrat(4)` übersetzt Go nicht, Meldung `cannot use quadrat(4) (value of type int) as string value in variable declaration`. `quadrat(4)` als eigene Zeile gibt nichts aus. Zu `func zeige(n int) { return n }` meldet Go `too many return values`.

### Handgriffe

- Eines der vier Programme wählen. Ein Eingabefeld gibt es nicht.
- Fragt der Student nach einem Programm, bekommt er erst einen Hinweis auf den Weg, wenn er die Erklärung noch nicht gelesen hat.

### Abschnitte des Kurstexts

- 3.4
- 7.1.1

## Schritt 8: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Fünf Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `plusEins(n int) int` liefert `n + 1`, in `main` `x := 5`, `plusEins(x)`, `fmt.Println(x)`. A) 5, richtig, B) 6, C) nichts, D) Go übersetzt das Programm nicht.
  - Frage 2: In `main` steht `l, b := masse(3)`. Welche Deklaration passt? A) `func masse(n int) int`, B) `func masse(n int) (int, int)`, richtig, C) `func masse(l, b int) int`, D) `func masse() (int, int)`.
  - Frage 3: `erste(a [3]int)` setzt `a[0] = 99`, in `main` `w := [3]int{1, 2, 3}`, `erste(w)`, `fmt.Println(w)`. A) `[99 2 3]`, B) `[1 2 3]`, richtig, C) `[99 99 99]`, D) Go übersetzt das Programm nicht.
  - Frage 4: `a()` gibt A aus, `b()` gibt B aus und ruft `a()` auf, `main` ruft `b()` und dann `a()` auf. A) AB, B) BA, C) BAA, richtig, D) ABA.
  - Frage 5: `f(n int) int` liefert 10, wenn `n > 10`, sonst `n`. Welchen Wert hat `y := f(7) + f(12)`? A) 19, B) 17, richtig, C) 20, D) 10.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 3.4
- 7.1
- 7.2

## Schritt 9: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt: „Punkte auswerten“ ruft die drei Funktionen der Lektion auf, im „Gerüst für zwei Funktionen“ fehlen zwei Funktionsrümpfe, beide Funktionen liefern vorerst 0.
- Fünf Vorschläge: den Rumpf von `durchschnitt` schreiben (Ergebnis 19.666666666666668, mit `float64(…)`, Link auf die Lektion „Typkonvertierung in Go“); den Rumpf von `anzahlAb` schreiben (für die Grenze 15 ist das Ergebnis 4: 18, 25, 30 und 22); in `durchschnitt` die Funktion `summe` aufrufen; in „Kulanz“ die Zuweisung weglassen (Ausgabe dann `[18 25 9 30 22 14]`); „return fehlt“ reparieren, etwa mit `return "nicht bestanden"` vor der schließenden Klammer.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Punkte auswerten“: `note`, `summe` und `kleinsteUndBeste`, in `main` die Summe, die kleinste und beste Punktzahl und eine Schleife über alle Aufgaben. Ausgabe `Summe: 118`, `Kleinste: 9 Beste: 30`, `Aufgabe 1 18 bestanden`, `Aufgabe 2 25 sehr gut`, `Aufgabe 3 9 nicht bestanden`, `Aufgabe 4 30 sehr gut`, `Aufgabe 5 22 bestanden`, `Aufgabe 6 14 nicht bestanden`.
  - „Gerüst für zwei Funktionen“: `func durchschnitt(a [6]int) float64` und `func anzahlAb(a [6]int, grenze int) int`, beide mit `return 0`. Ausgabe `Durchschnitt: 0`, `Ab 15 Punkten: 0`. Mit richtigen Rümpfen: `Durchschnitt: 19.666666666666668`, `Ab 15 Punkten: 4`.
  - „Kulanz“: das Programm „kulanz mit Rückgabe“ aus Schritt 6. Ausgabe `[18 25 10 30 22 14]`.
  - „return fehlt“: das Programm aus Schritt 7. Go übersetzt es nicht und meldet in Zeile 9 `missing return`.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Beim Gerüst gibt der Kurslotse zuerst einen Hinweis auf den Weg und nicht den fertigen Funktionsrumpf.
- Unter „Nächste Schritte“ stehen: die Programmierübung „Bubble Sort mit Funktionen“, der Exkurs „Das Kopier-Problem“, die nächste Lektion „Zeiger“ und das Quiz zu Funktionen, Zeigern und Rekursion.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 7.1
- 7.2
- 4.7

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Absatz sagt, dass die Lektion den Abschnitten 2.6, 3.4, 7.1 und 7.2 folgt, eigene Beispiele verwendet und die Fallstricke ergänzt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 3.4, Seiten 37–41; 6.2, Seiten 156–159; 2.6, Seiten 15–17; 7.5, Seite 185. Aus dem Kurstext stammen unter „Warum Funktionen?“ die Änderung an einer Stelle, weniger Code und Wiederverwendung (Seite 15) und die sachgerechte Strukturierung (Seite 185). Komplexität verbergen, Lesbarkeit, Testen und geteilte Arbeit ergänzt die Lektion.
  - 1 Deklaration und Aufruf: 2.6, Seiten 15–17; 3.4, Seiten 37–41. Im Kurstext zeigt Listing 3.3 die Deklaration an der Berechnung eines Rechtecks und eines Quaders. Die Meldung `undefined`, die freie Reihenfolge der Deklarationen und der Vergleich mit `forward` in Pascal ergänzt die Lektion.
  - 2 Parameter und Argument: 2.6, Seiten 15–17; 3.4, Seiten 37–41.
  - 3 Rückgabe: 3.4, Seiten 37–41; 7.1, Seiten 163–165. Benannte Rückgabewerte und das `return` ohne Ausdruck lässt die Lektion aus.
  - 4 Mehrere Rückgaben: 7.1, Seiten 163–164; 7.1.1, Seite 166; 5.3.2, Seiten 128–129. Im Kurstext liefert `divMitRest` Quotient und Rest.
  - 5 Fehler als Rückgabe: 7.1.2, Seiten 166–168. Die Prüfung mit `if err != nil` und die Eingabe `7 ups` stehen auch im Kurstext, auf Seite 167.
  - 6 Das Argument ist eine Kopie: 7.2, Seiten 169–170. Im Kurstext setzt `negToZeroValue` in Listing 7.1 die negativen Elemente eines Arrays auf 0. Das Beispiel `[1000][1000]int` mit einer Million Elementen steht dort auf Seite 170.
  - 7 Fallstricke: 3.4, Seiten 37–41; 7.1.1, Seite 166.
  - 8 Quiz: 3.4, 7.1 und 7.2.
  - 9 Selbst ausprobieren: 7.1, Seiten 163–165; 7.2, Seiten 169–170; 4.7, Seiten 109–111.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.6, Seiten 15–17, Unterprogramme und Funktionen; 3.4, Seiten 37–41, Funktionen in einem Go-Programm; 5.1.3, Seiten 119–120, Gültigkeitsbereich mit Link auf „Variablen“; 7.3 bis 7.4.1, Seiten 171–180, Zeiger mit Link auf die Lektion „Zeiger“; 7.5, Seiten 185–193, Rekursion mit Link auf die Lektion „Rekursion“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.6
- 3.4
- 4.7
- 5.1.3
- 5.3.2
- 6.2
- 7.1
- 7.1.1
- 7.1.2
- 7.2
- 7.3
- 7.4
- 7.5
