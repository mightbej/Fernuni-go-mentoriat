# Zeiger in Go

Die Seite ist die neue Lektion 2 zu Kapitel 7. Sie zeigt den Zeiger: die Adresse einer Variable und den Zeiger-Typ, das Lesen und Schreiben über den Zeiger, den Zeiger als Parameter, den Zeiger auf ein Array und die Fallstricke dabei. Schritt 6 ist ein Quiz mit fünf Fragen, Schritt 7 hat vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 7.3, 7.4 und 7.4.1 des Kurstexts, Seiten 171–180.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Ein Zeiger ist die Adresse einer Variable. `&x` liefert die Adresse der Variable `x`, `&` heißt Adressoperator. Zu jedem Typ `T` gibt es den Zeiger-Typ `*T`. Der Null-Wert jedes Zeiger-Typs ist `nil`.
- `*p` ist die Variable, auf die der Zeiger `p` zeigt. Der Stern heißt hier Dereferenzierungsoperator. Der Zugriff über einen Zeiger heißt indirekt.
- Das begleitende Beispiel sind die Punktzahlen von sechs Einsendeaufgaben aus Kapitel 6: `punkte := [6]int{18, 25, 9, 30, 22, 14}`. Die Funktion `kulanz` hebt jede Punktzahl unter 10 auf 10 an, das Ergebnis ist `[18 25 10 30 22 14]`. In der Lektion „Funktionen in Go“ hat `kulanz` nur ihre Kopie geändert. Hier bekommt sie die Adresse des Arrays.
- Die Lektion verwendet eigene Beispiele statt der Beispiele des Kurstexts: `x`, `p`, `verdopple(p *int)` und `kulanz(pa *[6]int)`. Listing 7.2 mit `negToZeroPointer`, die Funktion `incr`, der Zeiger auf einen Zeiger mit dem Typ `**int`, die Ausgabe mit `%p` und der Sprachvergleich mit C und Java stehen nur im Reiter „Bezug zum Kurstext“.
- Die Demos im Einzelschritt sind zweispaltig: links das Programm mit Zeilennummern, rechts die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, darunter die Rahmen, ein Kasten mit dem Satz zum Schritt und die Ausgabe. Gelb ist die Zeile, die gerade läuft. Ein grüner Strich links zeigt eine Zeile, die schon gelaufen ist, ein blauer Strich die Zeile, in der `main` auf das Ende eines Aufrufs wartet.
- Für jeden laufenden Aufruf zeichnet die Demo einen Rahmen mit seinen Variablen. Eine gelb hinterlegte Variable ist eben entstanden oder hat sich geändert. Ein gestrichelter Rahmen gehört zu einer Funktion, die eben zu Ende gegangen ist.
- Ein Zeiger hat einen orangefarbenen Rand. In ihm steht „Adresse von“ und der Name der Variable, oder `nil`. Von ihm geht ein orangefarbener Pfeil zu der Variable, deren Adresse er enthält, auch von einem Rahmen in einen anderen. Im Zeiger steht eine Zahl, die Adresse. Das sagt Schritt 1 unter „Was in p steht“.
- Adressen als Zahlen zeigt die Lektion nicht, auch keinen Hauptspeicher mit Zellen. Das zeigt die nächste Lektion „Speichermodell: Zeiger“. Ein echtes Programm gibt für einen Zeiger eine Zahl wie `0xc00000a0a8` aus, bei jedem Lauf eine andere.
- Zeiger als Rückgabe, die Lebenszeit einer Variable und `new` stehen nicht mehr in dieser Lektion. Dafür gibt es die eigene Lektion „Zeiger als Rückgabe, Lebenszeit und new“, mit Link unter „Nächste Schritte“ in Schritt 7. Die alten Adressen `#rueckgabe`, `#lebenszeit` und `#new` führen auf Schritt 7.
- Jeder Schritt 1 bis 5 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt der blaue Kasten „Teste dich“ mit zwei oder drei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Die Programme verwenden Arrays und keine Slices.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos zeigen Meldungen ohne Zeilen- und Spaltennummer und lassen `package main` und `import "fmt"` weg.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektion „Funktionen in Go“: Dort sollte `kulanz` jede Punktzahl unter 10 auf 10 anheben und hat nur ihre Kopie des Arrays geändert. In dieser Lektion ändert sie das Array von `main`.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Was steht im Modell der Namenstabelle zu jeder Variable? Name, Typ und Adresse. Die Adresse sagt, bei welcher Zelle des Hauptspeichers die Variable beginnt. Link auf Schritt 1 der Lektion „Speichermodell: Name, Typ und Adresse“.
  - Was gibt `main` aus, wenn `kulanz(a [6]int)` das Array als Kopie bekommt? `[18 25 9 30 22 14]`, die Funktion ändert nur ihre Kopie. Link auf Schritt 6 der Lektion „Funktionen in Go“.
  - Wie viele Elemente kopiert das Programm beim Aufruf `kulanz(punkte)`? Sechs. Mit Rückgabe und Zuweisung kommen sechs weitere dazu. Link auf Schritt 6 der Lektion „Funktionen in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.2
- 4.3.4

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und zwei festen Codezeilen. Eine Demo gibt es hier nicht.
- Der Text sagt: Go übergibt jedes Argument als Kopie. Der Ausweg der letzten Lektion, „Funktionen in Go“ mit Link auf Schritt 6, war `punkte = kulanz(punkte)`, dabei kopiert das Programm zwölf Elemente. Ohne Kopie des Arrays geht es, wenn `main` der Funktion die Adresse des Arrays gibt: `kulanz(&punkte)`, dabei kopiert das Programm eine Adresse.
- Ein Wert, der die Adresse einer Variable ist, heißt Zeiger, englisch pointer.
- Unter „Ein Zeichen, das du schon benutzt hast“: Im Zahlenraten, mit Link auf die Programmierübung „Zahlenraten mit Statistik“ aus Kapitel 5, stand `fmt.Scan(&geratenZahl)`. `&geratenZahl` ist die Adresse der Variable. `fmt.Scan` bekommt die Adresse und legt die Eingabe in der Variable ab. Mit dem Wert allein ginge das nicht, denn der käme als Kopie an.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Zeiger?“ mit vier Punkten: die Größe spielt keine Rolle, eine Adresse ist gleich groß, im Kurstext kopiert jeder Aufruf mit `[1000][1000]int` ohne Zeiger 1.000.000 Elemente; Sortieren im Array von `main`, `swap` mit einem Zeiger tauscht in den Programmierübungen „Bubble Sort mit Zeigern“ und „Selection Sort mit Zeigern“, beide mit Link, ohne Rückgabe und Zuweisung; Verbünde in Kapitel 8, eine Funktion bekommt einen Zeiger auf einen Verbund, auch wenn sie nur liest; Datenstrukturen in Kapitel 9, verkettete Listen und binäre Bäume.
- Eine Liste nennt die sieben Schritte der Lektion. Ein Satz davor sagt, dass in Schritt 1 bis 5 zuerst ausprobiert wird, danach erklärt der Text, was zu sehen war, und „Teste dich“ fragt es ab.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3
- 7.2
- 7.4.1

## Schritt 1: Adresse und Zeiger-Typ

Reiter: adresse

### Aufbau der Darstellung

- Zuerst „Ausprobieren: was steht im Zeiger p?“ mit einer kurzen Einleitung. Die Demo führt dieses Programm aus:
  - Zeile 1 `func main() {`, Zeile 2 `x := 42`, Zeile 3 `var p *int`, Zeile 4 `fmt.Println(p == nil)`, Zeile 5 `p = &x`, Zeile 6 `fmt.Println(p == nil)`, Zeile 7 `}`.
  - Ausgabe: `true`, danach `false`.
- Im Rahmen von `main` stehen die Variablen `x` mit 42 und `p`. Nach Zeile 3 steht in `p` der Wert `nil`, ohne Pfeil. Nach Zeile 5 steht in `p` „Adresse von x“, und ein Pfeil geht von `p` zu `x`. Der Wert von `x` ändert sich dabei nicht.
- Nach der Demo unter „Der Adressoperator“: Jede Variable belegt Platz im Speicher, und der Platz hat eine Adresse. `&x` ist die Adresse von `x`. Der Operand ist eine Variable. Eine Ausnahme sind zusammengesetzte Literale, sie folgen in Kapitel 8 in der Lektion „Zeiger auf Verbünde“. Auch ein Element eines Arrays wie `punkte[2]` hat eine Adresse.
- Unter „Der Zeiger-Typ“: Zu jedem Typ `T` gibt es den Zeiger-Typ `*T`. `*int` heißt „Zeiger auf int“. `var p *int` nimmt die Adresse einer `int`-Variable auf. Der Null-Wert ist `nil`, der Zeiger zeigt dann auf keine Variable. In `p` passt nicht die Adresse einer `float64`-Variable.
- Unter „p zeigt auf x“: die Sprechweisen „`p` zeigt auf `x`“ und „`p` enthält die Adresse von `x`“. `x` und `p` sind zwei Variablen.
- Unter „Was in p steht“: In `p` steht eine Zahl, bei jedem Lauf eine andere, zum Beispiel `0xc00000a0a8`. Link auf die Lektion „Speichermodell: Zeiger“.
- Am Ende der blaue Kasten „Teste dich“: `&f` hat bei `f` vom Typ `float64` den Typ `*float64`. `var q *string` und `fmt.Println(q == nil)` gibt `true` aus. `f := 1.5` und `var p *int = &f` übersetzt Go nicht, Meldung `cannot use &f (value of type *float64) as *int value in variable declaration`.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Werte und Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.4

## Schritt 2: Über den Zeiger lesen und schreiben

Reiter: operatoren

### Aufbau der Darstellung

- Zuerst „Ausprobieren: welche Variable ändert die Zuweisung über *p?“ mit einer kurzen Einleitung. Die Demo führt dieses Programm aus:
  - Zeile 1 `func main() {`, Zeile 2 `x := 42`, Zeile 3 `p := &x`, Zeile 4 `fmt.Println(*p)`, Zeile 5 `*p = 33`, Zeile 6 `fmt.Println(x)`, Zeile 7 `x = 50`, Zeile 8 `fmt.Println(*p)`, Zeile 9 `}`.
  - Ausgabe: `42`, `33`, `50`.
- Im Rahmen von `main` stehen `x` und `p` mit dem Pfeil von `p` zu `x`. In Zeile 5 wird die Variable `x` gelb und zeigt 33, obwohl der Name `x` in der Zeile nicht vorkommt. In Zeile 7 bekommt `x` über den Namen den Wert 50, und Zeile 8 liest ihn über `*p`.
- Nach der Demo unter „Der Dereferenzierungsoperator“: `*p` steht für die Variable, auf die `p` zeigt. Im Modell folgt das Programm dem Pfeil. Lesen: In einem Ausdruck liefert `*p` den Wert dieser Variable. Schreiben: Links in einer Zuweisung bekommt diese Variable einen neuen Wert. Das ist der indirekte Zugriff. `*p` und `x` sind dieselbe Variable.
- Unter „p und *p“: `p` hat den Typ `*int`, sein Wert ist die Adresse von `x`. `*p` hat den Typ `int`, sein Wert ist der Wert von `x`.
- Unter „Zwei Bedeutungen des Sterns“: In einer Typangabe bildet der Stern den Namen des Zeiger-Typs. In einem Ausdruck vor einem Zeiger ist er der Dereferenzierungsoperator. Zwischen zwei Operanden multipliziert er wie bisher. In `*p * 2` stehen zwei verschiedene Sterne.
- Am Ende der blaue Kasten „Teste dich“: `a := 7`, `q := &a`, `*q = *q + 3`, `fmt.Println(a)` gibt 10 aus. `y := 5`, `r := &y`, `z := *r`, `z = 9`, `fmt.Println(y)` gibt 5 aus, denn `z` ist eine Kopie. Mit `w` gleich 4 und `s` als Zeiger auf `w` hat `*s * 2` den Typ `int` und den Wert 8.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Werte und Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.4

## Schritt 3: Zeiger als Parameter

Reiter: parameter

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wie ändert verdopple die Variable x von main?“ mit einer kurzen Einleitung. Die Demo führt dieses Programm aus:
  - Zeile 1 `func verdopple(p *int) {`, Zeile 2 `*p = *p * 2`, Zeile 3 `}`, Zeile 5 `func main() {`, Zeile 6 `x := 21`, Zeile 7 `verdopple(&x)`, Zeile 8 `fmt.Println("in main:", x)`, Zeile 9 `}`.
  - Ausgabe: `in main: 42`.
- Zu sehen sind zwei Rahmen. Beim Aufruf in Zeile 7 entsteht im Rahmen von `verdopple` der Parameter `p` mit „Adresse von x“, und ein Pfeil geht von dort zur Variable `x` im Rahmen von `main`. In Zeile 2 wird die Variable `x` im Rahmen von `main` gelb und zeigt 42. Nach Zeile 3 ist der Rahmen von `verdopple` gestrichelt, `x` bleibt 42.
- In der Lektion „Funktionen in Go“ hatte `verdopple(n int)` nur die Kopie verdoppelt, und `x` blieb 21.
- Nach der Demo unter „Ein Parameter vom Zeiger-Typ“: Die Parameterliste `(p *int)` verlangt die Adresse einer `int`-Variable, das Argument ist `&x`. Im Rumpf greift die Funktion mit `*p` auf die Variable `x` von `main` zu, obwohl deren Name in `verdopple` nicht gilt.
- Unter „Auch der Zeiger wird kopiert“: Die Wertübergabe gilt weiter. `p` bekommt eine Kopie der Adresse, und die Kopie zeigt auf dieselbe Variable.
- Unter „Seiteneffekt“: Ändert eine Funktion eine Variable, die außerhalb ihres Rumpfs deklariert ist, heißt das Seiteneffekt.
- Unter „fmt.Scan“: `fmt.Scan(&a, &b)` bekommt die Adressen von `a` und `b` und legt die Eingaben dort ab.
- Am Ende der blaue Kasten „Teste dich“: `setzeNull(p *int)` mit `*p = 0`, `x := 7`, `setzeNull(&x)` gibt 0 aus. `plus(p *int, n int)` mit `*p += n`, `a := 5`, zweimal `plus(&a, 3)` gibt 11 aus. Zu `verdopple(x)` meldet Go `cannot use x (variable of type int) as *int value in argument to verdopple`.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Werte und Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.4.1
- 7.2

## Schritt 4: Zeiger auf ein Array

Reiter: array

### Aufbau der Darstellung

- Zuerst „Ausprobieren: ändert kulanz jetzt das Array von main?“ mit einer kurzen Einleitung. Darin zwei Programme zur Wahl:
  - „kulanz mit Zeiger“: Zeile 1 `func kulanz(pa *[6]int) {`, Zeile 2 `for i := range *pa {`, Zeile 3 `if (*pa)[i] < 10 {`, Zeile 4 `(*pa)[i] = 10`, Zeile 9 `func main() {`, Zeile 10 `punkte := [6]int{18, 25, 9, 30, 22, 14}`, Zeile 11 `kulanz(&punkte)`, Zeile 12 `fmt.Println(punkte)`. Ausgabe `[18 25 10 30 22 14]`.
  - „zum Vergleich: kulanz mit Kopie“: das Programm aus der Lektion „Funktionen in Go“ mit `func kulanz(a [6]int)`, `kulanz(punkte)` und zwei Ausgaben. Ausgabe `in kulanz: [18 25 10 30 22 14]`, danach `in main:   [18 25 9 30 22 14]`.
- Im Programm mit Zeiger steht das Array nur im Rahmen von `main`. Im Rahmen von `kulanz` stehen `pa` mit „Adresse von punkte“ und `i`. Ein Pfeil geht von `pa` zum Array im Rahmen von `main`. Das Schild hinter Zeile 11 heißt „Aufruf: 1 Adresse kopiert“. Gelb ist das Element, das die Schleife prüft, grün das Element mit dem Index 2 nach der Zuweisung. Beide Markierungen stehen im Rahmen von `main`.
- Im Programm mit Kopie steht das Array in beiden Rahmen, ohne Pfeil. Das Schild heißt „Aufruf: 6 Elemente kopiert“. Das grüne Element steht im Rahmen von `kulanz`, im Rahmen von `main` bleibt die 9.
- Nach der Demo unter „Die Adresse eines Arrays“: `&punkte` hat den Typ `*[6]int`. Beim Aufruf kopiert Go eine Adresse und kein Element.
- Unter „Über den Zeiger zum Element“: `*pa` ist das Array, auf das `pa` zeigt. Für ein Element kommen Klammern dazu: `(*pa)[i]`. Sie sorgen dafür, dass das Programm zuerst dem Zeiger folgt und danach den Index anwendet.
- Unter „Kürzer geschrieben“: Go erlaubt `pa[i]` statt `(*pa)[i]` und `for i := range pa` statt `for i := range *pa`. Ein Codeblock zeigt `kulanz` in der kurzen Schreibweise. Ob `pa` ein Array ist oder ein Zeiger auf ein Array, steht nur in der Parameterliste.
- Am Ende der blaue Kasten „Teste dich“: `kulanz(&punkte)` kopiert kein Element. `erste(pa *[3]int)` mit `pa[0] = 99` und `w := [3]int{1, 2, 3}` gibt `[99 2 3]` aus. Zu `if *pa[i] < 10 {` meldet Go `invalid operation: cannot indirect pa[i] (variable of type int)`.

### Handgriffe

- Ein Programm wählen: Der Lauf beginnt von vorn.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Werte und Programme lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.3
- 7.4

## Schritt 5: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Zuerst „Ausprobieren: übersetzt Go das Programm, und was gibt es aus?“ mit einer kurzen Einleitung. Darin sechs Knöpfe. Die Zeilen stehen im Rumpf von `main`:
  - „*p bei nil“: `var p *int`, `fmt.Println(*p)`. Abbruch zur Laufzeit `panic: runtime error: invalid memory address or nil pointer dereference`.
  - „*x bei einem int“: `x := 42`, `fmt.Println(*x)`. Meldung des Compilers `invalid operation: cannot indirect x (variable of type int)`.
  - „p = x“: `x := 42`, `var p *int`, `p = x`. Meldung `cannot use x (variable of type int) as *int value in assignment`.
  - „&42“: `p := &42`. Meldung `invalid operation: cannot take address of 42 (untyped int constant)`.
  - „p + 1“: `x := 42`, `p := &x`, `p = p + 1`. Meldung `invalid operation: p + 1 (mismatched types *int and untyped int)`.
  - „Zeiger vergleichen“: `y, z := 5, 5`, `fmt.Println(y == z)`, `fmt.Println(&y == &z)`, `p, q := &y, &y`, `fmt.Println(p == q)`. Ausgabe `true`, `false`, `true`.
- Darunter das Programm mit der gelb markierten Zeile, die Art des Ergebnisses (Meldung des Compilers, Abbruch zur Laufzeit oder Ausgabe), das Ergebnis und eine Erklärung. Vom Abbruch zur Laufzeit zeigt die Demo die erste Zeile.
- Unter „Ein Zeiger mit dem Wert nil“: Go übersetzt `*p`, das Programm bricht zur Laufzeit ab. Bist du nicht sicher, prüfe vorher mit `p != nil`.
- Unter „Stern und & an der falschen Stelle“: Der Stern folgt nur einem Zeiger. In einen Zeiger passt nur eine Adresse, richtig ist `p = &x`. Ein einfaches Literal wie `42` hat keine Adresse. Eine Ausnahme sind zusammengesetzte Literale: `&[3]int{1, 2, 3}` übersetzt Go, darauf baut die Lektion „Zeiger auf Verbünde“ in Kapitel 8 auf.
- Unter „Mit einem Zeiger wird nicht gerechnet“: `p + 1` und `p++` übersetzt Go nicht. Gemeint ist fast immer `*p + 1`.
- Unter „Zeiger vergleichen“: Zwei Zeiger sind gleich, wenn sie auf dieselbe Variable zeigen oder beide `nil` sind. `&y == &z` ergibt `false`, auch wenn `y == z` den Wert `true` hat.
- Am Ende der blaue Kasten „Teste dich“: `var n *int` mit `if n != nil { fmt.Println(*n) } else { fmt.Println("kein Ziel") }` gibt `kein Ziel` aus. Mit `x := 3`, `f := 2.5` und `p := &x`: `p++` übersetzt Go nicht, Meldung `invalid operation: p++ (non-numeric type *int)`; `*p++` übersetzt Go, `x` hat danach den Wert 4; `p = &f` übersetzt Go nicht, Meldung `cannot use &f (value of type *float64) as *int value in assignment`.

### Handgriffe

- Eines der sechs Programme wählen. Ein Eingabefeld gibt es nicht.
- Fragt der Student nach einem Programm, bekommt er erst einen Hinweis auf den Weg, wenn er die Erklärung noch nicht gelesen hat.

### Abschnitte des Kurstexts

- 7.4

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Fünf Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `a := 3`, `b := a`, `p := &a`, `*p = 8`, `fmt.Println(a, b)`. A) `8 8`, B) `8 3`, richtig, C) `3 3`, D) `3 8`.
  - Frage 2: `wert` hat den Typ `float64`, der Aufruf heißt `halbiere(&wert)`. Welche Deklaration passt? A) `func halbiere(p float64)`, B) `func halbiere(p *float64)`, richtig, C) `func halbiere(p &float64)`, D) `func halbiere(*p float64)`.
  - Frage 3: `tausche(a, b int)` mit `a, b = b, a`, `x, y := 1, 2`, `tausche(x, y)`, `fmt.Println(x, y)`. A) `2 1`, B) `1 2`, richtig, C) `1 1`, D) Go übersetzt das Programm nicht.
  - Frage 4: `var p *int`, `*p = 5`, `fmt.Println(*p)`. A) Es gibt 5 aus, B) Es gibt 0 aus, C) Go übersetzt das Programm nicht, D) Go übersetzt das Programm, und es bricht zur Laufzeit ab, richtig.
  - Frage 5: `plusEins(pa *[3]int)` erhöht jedes Element um 1, `m := [3]int{4, 6, 8}`, zwei Aufrufe `plusEins(&m)`, `fmt.Println(m)`. A) `[4 6 8]`, B) `[5 7 9]`, C) `[6 8 10]`, richtig, D) Go übersetzt das Programm nicht.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 7.3
- 7.4
- 7.4.1

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt: „Tauschen“ vertauscht die Werte zweier Variablen von `main`, die Funktion `tausche` bekommt dafür zwei Adressen. Im „Gerüst für aufNull“ fehlt der Funktionsrumpf.
- Vier Vorschläge: den Rumpf von `aufNull` schreiben, Ergebnis `[0 0 0 0 0 0]`; „Tauschen“ ohne Zeiger umschreiben mit `(p, q int)`, `p, q = q, p` und `tausche(x, y)`, die Ausgabe ist dann `3 7`, weil die Funktion nur Kopien vertauscht; `kulanz` den Rückgabe-Typ `int` geben und zählen, wie viele Punktzahlen sie angehoben hat, Ergebnis 1; „Adresse vergessen“ reparieren mit `verdopple(&x)`, Ausgabe 42.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Tauschen“: `func tausche(p, q *int)` mit `*p, *q = *q, *p`, `x, y := 3, 7`, `tausche(&x, &y)`, `fmt.Println(x, y)`. Ausgabe `7 3`.
  - „Kulanz mit Zeiger“: `kulanz(pa *[6]int)` in der kurzen Schreibweise mit `pa[i]`, `kulanz(&punkte)`. Ausgabe `[18 25 10 30 22 14]`.
  - „Gerüst für aufNull“: `func aufNull(pa *[6]int)` mit einem Kommentar statt der Schleife, `aufNull(&punkte)`. Ausgabe unverändert `[18 25 9 30 22 14]`.
  - „Adresse vergessen“: `verdopple(p *int)`, in `main` steht `verdopple(x)`. Go übersetzt das Programm nicht und meldet in Zeile 11 `cannot use x (variable of type int) as *int value in argument to verdopple`.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Speichermodell: Zeiger“, die Programmierübung „Bubble Sort mit Zeigern“, danach die Lektion „Zeiger als Rückgabe, Lebenszeit und new“ und das Quiz zu Funktionen, Zeigern und Rekursion.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 7.3
- 7.4.1

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Absatz sagt, dass die Lektion den Abschnitten 7.3, 7.4 und 7.4.1 folgt, eigene Beispiele verwendet und die Fallstricke ergänzt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 7.2, Seiten 169–170; 7.3, Seiten 171–172; 7.4.1, Seiten 178–180. Unter „Warum Zeiger?“ stammen aus dem Kurstext: das Array `[1000][1000]int` (7.2, Seiten 169–170), der Zeiger auf einen Verbund für eine Funktion, die nur liest (8.2.7, Seiten 210–211), und die Datenstrukturen in Kapitel 9 (7.4.6, Seite 184). Das Sortieren mit `swap` ergänzt die Lektion.
  - 1 Adresse und Zeiger-Typ: 7.4, Seiten 173–178. Im Kurstext gibt das Programm die Adresse aus, zum Beispiel `0xc00000a0a8`. Den Zeiger auf einen Zeiger mit dem Typ `**int` und die Ausgabe von Typ und Wert mit `fmt.Printf` lässt die Lektion aus.
  - 2 Über den Zeiger lesen und schreiben: 7.4, Seiten 173–178. Hinweis 7.3 nennt die zwei Bedeutungen des Sterns.
  - 3 Zeiger als Parameter: 7.4.1, Seiten 178–180. Im Kurstext erhöht die Funktion `incr` eine Variable um 1 und liefert den neuen Wert zurück. Den Vergleich von `x++` mit `incr(&x)` lässt die Lektion aus.
  - 4 Zeiger auf ein Array: 7.3, Seiten 171–172; Hinweis 7.4, Seiten 176–177. Im Kurstext setzt `negToZeroPointer` in Listing 7.2 die negativen Elemente eines Arrays auf 0. Die Adressen der Elemente mit `%p` lässt die Lektion aus.
  - 5 Fallstricke: 7.4, Seiten 173–178. Der Vergleich `&y == &z` stammt aus dem Kurstext. Den Sprachvergleich 7.5 mit C und Java lässt die Lektion aus: In C lässt sich mit Zeigern rechnen, in Java sind Zeiger hinter Referenzen versteckt, Go hat Zeiger als Datentypen, aber keine Zeiger-Arithmetik.
  - 6 Quiz: 7.3, 7.4 und 7.4.1.
  - 7 Selbst ausprobieren: 7.3, Seiten 171–172; 7.4.1, Seiten 178–180.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2, Seiten 8–10, Speicherplatz; 4.3.4, Seite 63, Zellen und Adressen mit Link auf „Speichermodell: Name, Typ und Adresse“; 7.2, Seiten 169–170, Wertübergabe mit Link auf „Funktionen in Go“; 7.4, der Zeiger im Speicher mit Link auf „Speichermodell: Zeiger“; 7.4.2 bis 7.4.6, Seiten 180–184, mit Link auf „Zeiger als Rückgabe, Lebenszeit und new“; 8.2.4, Seiten 205–207, Zeiger auf Verbünde; 9.2, Seiten 229–236, verkettete Listen.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2
- 4.3.4
- 7.2
- 7.3
- 7.4
- 7.4.1
- 7.4.2
- 7.4.3
- 7.4.4
- 7.4.5
- 7.4.6
- 8.2.4
- 9.2
