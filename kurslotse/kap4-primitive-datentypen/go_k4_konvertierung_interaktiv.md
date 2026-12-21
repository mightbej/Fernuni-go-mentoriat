# Typkonvertierung in Go

Die Seite fasst zusammen, was der Kurstext zur Typkonvertierung sagt, und folgt dabei nicht der Reihenfolge des Kurstexts. Schritt 1 zeigt, dass beide Operanden eines Operators denselben Typ haben müssen und Go nur den Typ eines Literals anpasst, nie den einer Variable. Schritt 2 zeigt die explizite Typkonvertierung `T(x)` und das Verb `%T`. Schritt 3 zeigt, was beim Konvertieren von `float64` zu `int` und von `int` zu `int8` verloren geht. Schritt 4 zeigt die Division mit `float64(a) / float64(b)` und den Denkfehler `float64(a / b)`. Schritt 5 zeigt `byte('A')` und `string(rune(n))`. Schritt 6 zeigt fünf Fallstricke, Schritt 7 ein Quiz mit vier Fragen, Schritt 8 fünf kleine Programme zum Ausführen, darunter den Durchschnitt aus drei ganzen Zahlen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit vier Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 2.4 und 4.7 des Kurstexts.

Die Seite hat elf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 8 und Bezug zum Kurstext als Schritt 9. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- In Go müssen beide Operanden eines binären Operators denselben Typ haben. Einer Variable vom Typ `T` lässt sich nur ein Ausdruck vom Typ `T` zuweisen. Das steht in Abschnitt 4.1 und 4.7 des Kurstexts. Go ist nach Abschnitt 2.4 eine streng typisierte Programmiersprache.
- Implizite Typanpassung gibt es nach Abschnitt 4.7 nur für konstante Ausdrücke: ein konstanter Integer-Ausdruck neben einem Floating-Point-Typ und ein ganzzahliger, konstanter Floating-Point-Ausdruck für eine Integer-Variable. Den Typ einer Variable passt Go nie an. Dass ein Literal sich auch an `int8` anpasst, wie in `k * 2`, steht so nicht im Kurstext; dahinter steckt, dass ein Literal zunächst keinen festen Typ hat, Abschnitt 5.2.
- Die explizite Typkonvertierung `T(x)` liefert den Wert von `x` als Wert vom Typ `T`. Sie ist ein Ausdruck, keine Anweisung, und ändert die Variable nicht. Das steht in Abschnitt 4.7.
- Bei `float64` zu `int` schneidet Go die Nachkommastellen ab und rundet nicht, Abschnitt 4.7. Bei `int` zu `int8` behält Go die rechten acht Bits und liest sie im Zweierkomplement. Das steht so nicht im Kurstext; Abschnitt 4.3.7.2.2 zeigt nur `uint8(c)` für die Ausgabe eines `int8` im Zweierkomplement.
- Das Verb `%T` gibt den Typ eines Werts aus. Es steht nicht im Kurstext, der Kurstext nennt für `fmt.Printf` die Verben `%d`, `%b`, `%o`, `%O`, `%x`, `%X`, `%f`, `%v` und `%q`.
- `byte('A')`, `string(rune(n))` und das Zeichen in einfachen Anführungszeichen stehen nicht im Kurstext. Der Kurstext nennt in Abschnitt 4.3.6 `rune` als Alias für `int32` und `byte` als Alias für `uint8`, in Abschnitt 4.6 die Unicode-Nummer eines Zeichens.
- Jeder Schritt 1 bis 5 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt den blauen Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Die Fragen in „Teste dich“ nehmen andere Werte als Unterweisung und Demo. Schritt 6 besteht aus fünf Programmen mit Auflösung.
- Schritt 2 und 3 zeigen dasselbe `f`, Schritt 2 und 4 dasselbe `a`. Was der Student in einem Schritt einstellt, steht im anderen wieder da.
- Auf der Seite läuft kein Go. Der Browser rechnet.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf den Lektionen zu den einzelnen Typen aufbaut und der Student die vier Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit aufklappbarer Auflösung:
  - `a` hat den Wert 7, `b` den Wert 2, beide `int`. Was gibt `fmt.Println(a / b)` aus? `3`, ganzzahlige Division. Link auf die Lektion „Rechnen mit Ganzzahlen“.
  - Welche Werte kann ein `int8` annehmen? −128 bis 127. Link auf die Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“.
  - Welchen Typ gibt man einer Variable für den Wert 2.5? `float64`. Link auf die Lektion „Gleitkommazahlen“.
  - Welche Nummer hat der Buchstabe A? 65. Link auf die Lektion „Bytes und Zeichen“, Schritt 4.

### Handgriffe

- Die Auflösungen aufklappen und dem Link folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.7.1
- 4.4

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text erklärt am Beispiel von Noten, dass ein Programm oft mit Werten verschiedener Typen rechnet: Die Summe ist eine ganze Zahl, der Durchschnitt eine Gleitkommazahl. Go wandelt den Wert einer Variable nie von selbst in einen anderen Typ um. Eine Typkonvertierung macht aus einem Wert einen Wert eines anderen Typs, in Go steht sie immer ausdrücklich im Programm.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Typkonvertierung?“ mit zwei Punkten: Bytes und Zahlen verbinden, `s[0]` ist ein `byte` und wird für eine Rechnung mit `int` erst mit `int(s[0])` umgewandelt; mit Zeichen rechnen, ein Kleinbuchstabe hat eine um 32 größere Nummer, `string(rune('a' - 32))` ergibt `"A"`.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die neun Schritte der Lektion, Schritt 9 ist der Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.4
- 4.7

## Schritt 1: Warum Go nicht mischt

Reiter: mischen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: welche Zeile übersetzt Go?“ mit einer kurzen Einleitung. Darunter steht ein Satz mit den drei Variablen `var a int = 7`, `var k int8 = 3` und `var f float64 = 0.5`. Darunter sieben Knöpfe mit Zeilen: `a + a`, `a + k`, `a + f`, `f * 2`, `k * 2`, `a * 2.5`, `var n int = f`. Zu Beginn ist `a + f` gewählt.
- Darunter stehen zwei Kästen für die Operanden mit Name und Typ, dazwischen der Operator. Blau ist ein Operand mit einem Typ für ganze Zahlen, grün einer vom Typ `float64`, gestrichelt grau ein Literal.
- Ein Kasten darunter sagt, ob Go die Zeile übersetzt. Grün umrandet mit Wert und Typ, wenn ja; rot umrandet mit der Meldung des Compilers, wenn nein. Darunter ein Satz mit dem Grund.
- Die Meldungen: `a + k` ergibt `invalid operation: a + k (mismatched types int and int8)`, `a + f` ergibt `invalid operation: a + f (mismatched types int and float64)`, `a * 2.5` ergibt `2.5 (untyped float constant) truncated to int`, `var n int = f` ergibt `cannot use f (variable of type float64) as int value in variable declaration`. `a + a` ergibt 14 vom Typ `int`, `f * 2` ergibt 1 vom Typ `float64`, `k * 2` ergibt 6 vom Typ `int8`.
- Nach der Demo unter „Gleiche Typen“: Der Text erklärt: Beide Operanden müssen denselben Typ haben, auch `int` und `int8` sind verschiedene Typen. Go ist streng typisiert; manche Sprachen wandeln stillschweigend um, das ergibt versteckte Fehler.
- Der Teil „Die Ausnahme: Literale“ erklärt: Go passt den Typ eines Literals an den anderen Operanden an, wenn der Wert hineinpasst. In `f * 2` rechnet Go mit `2.0`. Den Typ einer Variable passt Go nie an.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Übersetzt Go `x * y` mit `x` vom Typ `int16` und `y` vom Typ `int`? Übersetzt Go `y * 3`, und welchen Typ hat das Ergebnis?

### Handgriffe

- Eine der sieben Zeilen wählen: Kästen und Urteil ändern sich sofort.
- Die Werte der Variablen lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 2.4
- 4.1
- 4.7

## Schritt 2: Explizite Typkonvertierung

Reiter: konvertierung

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: vier Konvertierungen“ mit einer kurzen Einleitung. Darunter stehen zwei Eingabefelder für `a` und `f` und drei Knöpfe mit Beispielen: a = 7 und f = 2.5, a = 3 und f = 1.1, a = -4 und f = -2.8. Zu Beginn ist a = 7 und f = 2.5.
- Darunter eine Tabelle mit vier Zeilen: `float64(a)`, `float64(a) * f`, `int(f)` und `a * int(f)`. Die Spalten: Ausdruck, was Go rechnet, Ausgabe mit `%v`, Ausgabe mit `%T`.
- Darunter ein gelber Kasten. Weicht `float64(a) * f` vom Ergebnis von Hand ab, nennt er den Rundungsfehler, zum Beispiel 3.3000000000000003 bei 1.1 · 3, mit Link auf die Lektion „Gleitkommazahlen“. Liefern `float64(a) * f` und `a * int(f)` den gleichen Zahlenwert, weil `f` keine Nachkommastellen hat oder `a` den Wert 0, sagt er das. Sonst sagt er, dass die zwei Wege verschiedene Werte liefern, weil `a * int(f)` die Nachkommastellen vorher abschneidet. Zuletzt sagt er, dass `f` seinen Wert behält.
- Nach der Demo unter „Die Schreibweise T(x)“: Der Text erklärt die Schreibweise `T(x)` und das Beispiel `float64(a)`: Hat `a` den Wert 7, liefert `float64(a)` den Wert 7.0. Eine Typkonvertierung sieht aus wie ein Funktionsaufruf, ist aber keine Anweisung. Sie liefert einen Wert und ändert die Variable nicht.
- Der Teil „Wert und Typ ausgeben“ erklärt: `fmt.Println` gibt 7.0 als `7` aus. `%v` gibt den Wert aus wie `fmt.Println`, `%T` den Typ. Ein Programmstück zeigt `fmt.Printf("%v %T\n", float64(a), float64(a))` mit der Ausgabe `7 float64`.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen zu `m` = 4 und `g` = 0.25: Was gibt `fmt.Printf("%v %T\n", float64(m)*g, float64(m)*g)` aus? Welchen Wert hat `m * int(g)`?

### Handgriffe

- a: ganze Zahlen von −99 bis 99. f: −9.9 bis 9.9 mit einer Nachkommastelle.
- Ein Beispiel wählen: Die Tabelle rechnet sofort mit. Ein geändertes `a` gilt auch in Schritt 4, ein geändertes `f` auch in Schritt 3.

### Abschnitte des Kurstexts

- 4.7

## Schritt 3: Abschneiden

Reiter: abschneiden

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: int(f)“ mit einer kurzen Einleitung. Darunter ein Eingabefeld und ein Regler für `f` und vier Beispiele: 3.9, -3.9, 0.7, 5.0. Darunter ein Zahlenstrahl von −10 bis 10: Ein grüner Punkt ist `f`, ein blauer Ring `int(f)`, ein Pfeil führt vom Punkt zum Ring, immer in Richtung 0. Ein Kasten darunter beschreibt das Ergebnis und nennt bei negativen Werten, was Abrunden ergäbe.
- Gleich danach „Ausprobieren: int8(n)“: ein Eingabefeld für `n` und vier Beispiele: 100, 250, 300, -129. Darunter eine Zeile mit den rechten 16 Bits von `n`: die linken acht durchgestrichen und grau, die rechten acht grün hinterlegt. Darunter „n = … → int8(n) = …“. Ein Kasten sagt, ob `n` in den Wertebereich von `int8` passt, und erklärt das Ergebnis über das linke Bit. Rot umrandet, wenn sich der Wert ändert.
- Nach den beiden Demos unter „Was verloren geht“: Eine Liste erklärt zwei Fälle: Bei `float64` zu `int` schneidet Go die Nachkommastellen ab, 3.9 wird 3, −3.9 wird −3. Bei `int` zu `int8` behält Go die rechten acht Bits und liest sie im Zweierkomplement, 300 wird 44.
- Ein Absatz sagt: Bei einem Literal prüft der Compiler schon beim Übersetzen. `int(3.7)` ergibt `cannot convert 3.7 (untyped float constant) to type int`, `int8(300)` ergibt `constant 300 overflows int8`.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Was liefert `int(f)` bei −0.5? Was liefert `int8(n)` bei 129?

### Handgriffe

- f: −9.9 bis 9.9 mit einer Nachkommastelle, auch mit dem Regler. n: ganze Zahlen von −999 bis 999.
- Ein Beispiel wählen: Zahlenstrahl, Bits und Kästen ändern sich sofort.

### Abschnitte des Kurstexts

- 4.7
- 4.3.5
- 4.3.7.2.2

## Schritt 4: Division

Reiter: division

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: drei Rechnungen“ mit einer kurzen Einleitung. Darunter zwei Eingabefelder für `a` und `b` und vier Beispiele: 7 und 2, 10 und 4, 9 und 3, -7 und 2. Zu Beginn 7 und 2.
- Darunter drei Rechnungen nebeneinander, jede von innen nach außen: `a / b` blau umrandet, `float64(a) / float64(b)` grün, `float64(a / b)` rot, wenn die Division nicht aufgeht, sonst grün. Unter jeder Rechnung stehen Wert und Typ.
- Ein Kasten darunter erklärt das Ergebnis und nennt, was `fmt.Println` für die drei Werte ausgibt.
- Nach der Demo unter „Ganzzahlig oder rational“: Der Text erklärt: Bei zwei `int` teilt `/` ganzzahlig, `7 / 2` ergibt 3. Bei zwei `float64` liefert `/` den rationalen Quotienten, `7.0 / 2.0` ergibt 3.5. Für den rationalen Quotienten zweier `int` konvertiert man beide Operanden. `float64(a) / b` übersetzt Go nicht. `float64(a / b)` ist ein Denkfehler, weil Go zuerst in der Klammer ganzzahlig teilt.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage zu 5 und 4.

### Handgriffe

- a und b: ganze Zahlen von −99 bis 99, b nicht 0. Ein geändertes `a` gilt auch in Schritt 2.

### Abschnitte des Kurstexts

- 4.7
- 4.3.7.1

## Schritt 5: Zahl und Zeichen

Reiter: zeichen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: eine Nummer, vier Ausdrücke“ mit einer kurzen Einleitung. Darunter ein Eingabefeld für `n` und fünf Beispiele: 65, 90, 48, 32, 252. Zu Beginn 65.
- Darunter eine Tabelle mit vier Zeilen, jede steht für `fmt.Printf("%v %T\n", x, x)`: `n` mit Typ `int`, `byte(n)` mit `uint8`, `rune(n)` mit `int32`, `string(rune(n))` mit dem Zeichen und `string`. Bei einem Steuerzeichen oder dem Leerzeichen steht dort „(nicht sichtbar)“.
- Ein Kasten darunter nennt das Zeichen in Worten und, wenn es sich als Zeichen schreiben lässt, `byte('…')` mit der Nummer.
- Nach der Demo unter „Nummer und Zeichen“: Der Text erklärt: `'A'` steht für die Unicode-Nummer 65, `byte('A')` liefert 65 vom Typ `byte`. `rune` ist ein Alias für `int32`, `byte` für `uint8`, deshalb nennt `%T` `int32` und `uint8`.
- Der Teil „Von der Nummer zum String“ erklärt `string(rune(n))`: Zuerst wird `n` zu einer `rune`, dann liefert `string(…)` den String mit diesem Zeichen. `string(rune(65))` ergibt `"A"`, nicht `"65"`.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Welchen Wert liefert `byte('a')`? Was gibt `fmt.Println(string(rune(100)))` aus?

### Handgriffe

- n: ganze Zahlen von 0 bis 255.
- Ein Beispiel wählen: Tabelle und Kasten ändern sich sofort.

### Abschnitte des Kurstexts

- 4.3.6
- 4.6
- 4.6.2.1

## Schritt 6: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Fünf Kästen mit je einem kurzen Programm. Die Zeilen stehen im Rumpf von `main`. Unter jedem Programm steht eine aufklappbare „Auflösung“.
- „Eine Zahl als String“: `fmt.Println(string(65))`. Ausgabe `A`. Der Compiler übersetzt es ohne Meldung. Die Auflösung rät zu `string(rune(65))`, wenn das Zeichen gemeint ist.
- „Abschneiden bei einer negativen Zahl“: `var f float64 = -2.7`, `fmt.Println(int(f))`. Ausgabe `-2`.
- „Ein Wert, der nicht in int8 passt“: `var n int = 200`, `fmt.Println(int8(n))`. Ausgabe `-56`.
- „Ein Literal mit Nachkommastellen“: `fmt.Println(int(2.5))`. Go übersetzt es nicht: `cannot convert 2.5 (untyped float constant) to type int`.
- „Eine Gleitkommazahl ohne Punkt“: `var a int = 7`, `var x float64 = float64(a)`, `fmt.Println(x)`. Ausgabe `7`, mit `%v %T` `7 float64`.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 4.7
- 4.3.8

## Schritt 7: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `var a int = 9`, `var b int = 4`, `fmt.Println(float64(a) / float64(b))`. A) 2, B) 2.25, richtig, C) 2.0, D) Go übersetzt das Programm nicht.
  - Frage 2: `i` ist `int` mit Wert 3, `x` ist `float64` mit Wert 1.5. Welchen Ausdruck übersetzt Go nicht? A) `x * 2`, B) `float64(i) * x`, C) `i * x`, richtig, D) `i * int(x)`.
  - Frage 3: `var f float64 = 9.99`, `fmt.Println(int(f))`. A) 10, B) 9.99, C) 9, richtig, D) Go übersetzt das Programm nicht.
  - Frage 4: `fmt.Println(string(rune(66)))`. A) 66, B) B, richtig, C) b, D) Go übersetzt das Programm nicht.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die übergreifenden Quizseiten stehen nicht hier, sondern unter „Nächste Schritte“ in Schritt 8.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.7

## Schritt 8: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Vier Vorschläge zum Ausprobieren: im Programm „Durchschnitt“ die 8 durch 9 ersetzen; im Programm „Denkfehler“ die letzte Zeile so ändern, dass sie 6.333333333333333 ausgibt; im Programm „Gemischte Typen“ den Fehler mit einer Typkonvertierung beheben; im Programm „Zeichen aus Zahlen“ die 72 durch 104 ersetzen.
- Ein Kasten mit fünf Programmen zur Auswahl:
  - „Durchschnitt“: `var a int = 4`, `var b int = 7`, `var c int = 8`, `var summe int = a + b + c`, `fmt.Println(summe / 3)`, `fmt.Println(float64(summe) / 3)`, `fmt.Printf("%.2f\n", float64(summe)/3)`. Ausgabe `6`, `6.333333333333333` und `6.33`. Mit 9 statt 8: `6`, `6.666666666666667`, `6.67`.
  - „Denkfehler“: dieselben Zeilen, am Ende `fmt.Println(float64(summe / 3))`. Ausgabe `6`.
  - „Abschneiden“: `var f float64 = 3.99`, `var g float64 = -3.99`, `fmt.Println(int(f), int(g))`, `var n int = 300`, `fmt.Println(int8(n))`. Ausgabe `3 -3` und `44`.
  - „Zeichen aus Zahlen“: `var n int = 72`, `var m int = 105`, `fmt.Println(string(rune(n)) + string(rune(m)))`. Ausgabe `Hi`, mit 104 statt 72 `hi`.
  - „Gemischte Typen“: `var a int = 4`, `var f float64 = 0.5`, `fmt.Println(a * f)`. Go übersetzt es nicht und meldet in Zeile 8: `invalid operation: a * f (mismatched types int and float64)`. Mit `float64(a) * f` lautet die Ausgabe `2`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die Lektion „Variablen in Go“ als Beginn von Kapitel 5, als Vertiefung die Lektion „Konstanten in Go“, Schritt 2, die Quiz „Selbsttest: Typkonvertierung“ und „Go Quiz K4: Typkonvertierung“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.7
- 4.2

## Schritt 9: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion nicht der Reihenfolge des Kurstexts folgt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 2.4, Seiten 11–12, und 4.7, Seiten 109–111. Die Gründe unter „Warum Typkonvertierung?“ ergänzt die Lektion.
  - 1 Warum Go nicht mischt: 2.4, 4.1, Seiten 45–47, und 4.7, Seite 109. Die Zeilen, `int` und `int8`, die Meldungen und die Anpassung an `int8` ergänzt die Lektion.
  - 2 Explizite Typkonvertierung: 4.7, Seiten 109–110. `%T` ergänzt die Lektion.
  - 3 Abschneiden: 4.7, Seite 110, 4.3.5, Seiten 64–66, und 4.3.7.2.2, Seiten 75–78. `int` zu `int8` und die Meldungen ergänzt die Lektion.
  - 4 Division: 4.7, Seiten 110–111, und 4.3.7.1, Seiten 69–71.
  - 5 Zahl und Zeichen: 4.3.6, Seiten 66–68, 4.6, Seite 99, und 4.6.2.1, Seiten 105–107. `byte('A')` und `string(rune(n))` ergänzt die Lektion.
  - 6 Fallstricke, 7 Quiz, 8 Selbst ausprobieren: 4.7, dazu 4.3.8 und 4.2.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 4.4 Gleitkommazahlen mit der Lektion „Gleitkommazahlen“, 5.2 Konstanten mit der Lektion „Konstanten in Go“, Schritt 2.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.4
- 4.1
- 4.2
- 4.3.5
- 4.3.6
- 4.3.7.1
- 4.3.7.2.2
- 4.3.8
- 4.4
- 4.6
- 4.6.2.1
- 4.7
- 5.2
