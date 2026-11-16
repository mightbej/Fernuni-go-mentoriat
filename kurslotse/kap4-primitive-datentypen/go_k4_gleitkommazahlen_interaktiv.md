# Gleitkommazahlen in Go

Die Seite nimmt zusammen, was der Kurstext zu Gleitkommazahlen sagt, und ergänzt es um das Rechnen mit Gleitkommazahlen und ihre Ausgabe. Schritt 1 zeigt Gleitkomma-Literale wie `3.14` und `1e3`. Schritt 2 zeigt Vorzeichen, Mantisse und Exponent an einem Modell mit 8 Bit Mantisse. Schritt 3 rechnet im Modell und zeigt, wie Fehler beim Rechnen entstehen und wachsen. Schritt 4 vergleicht `float32` und `float64`. Schritt 5 zeigt die Operatoren, dass es `%` nur für ganze Zahlen gibt und dass Go `float64` und `int` nicht mischt. Schritt 6 zeigt, warum 0.1 + 0.2 nicht 0.3 ergibt, den Vergleich mit Toleranz, Überlauf und Unterlauf. Schritt 7 zeigt die Ausgabe mit `%v`, `%f`, `%.2f` und `%8.3f`, Schritt 8 ein Quiz mit vier Fragen, Schritt 9 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 4.4 des Kurstexts mit 4.4.1 bis 4.4.5, dazu 4.1 für die Operatoren und 4.2.1 für die Ausgabe.

Die Seite hat zwölf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 9 und Bezug zum Kurstext als Schritt 10. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Eine Gleitkommazahl ist eine Näherung einer reellen Zahl mit endlich vielen Stellen. Go hat dafür die Typen `float32` und `float64`. Der Kurstext empfiehlt `float64` für die Praxis.
- Im Speicher besteht eine Gleitkommazahl aus Vorzeichen, Mantisse und Exponent. Die Mantisse ist eine Binärzahl, die mit 0,1 beginnt, ihr Wert liegt zwischen 1/2 und 1. Der Wert der Zahl ist Mantisse · 2^Exponent. Die Null ist eine Ausnahme.
- Das Modell der Seite hat 8 Bit Mantisse und Exponenten von −12 bis 12. Einen solchen Typ gibt es in Go nicht, die Seite sagt das. Das Modell mit 8 Bit Mantisse und die Zahlen 2/3 und 0,67 stammen aus Abschnitt 4.4.3, die Grenzen −12 bis 12 aus der Lektion. Das Modell schneidet überzählige Stellen ab wie die Beispiele im Kurstext, Go rundet zur nächsten darstellbaren Zahl.
- Jeder Schritt 1 bis 7 hat drei Teile: zuerst die Unterweisung, dann „Ausprobieren“ mit der Demo, zuletzt der blaue Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Die Fragen in „Teste dich“ nehmen andere Werte als Unterweisung und Demo.
- Abschnitte des Kurstexts nennt die Seite nur im Reiter „Bezug zum Kurstext“.
- Nicht im Kurstext zu Kapitel 4 stehen: das Beispiel 0.1 + 0.2, die Rechnung 100 + 0,2 im Modell, der Wert `+Inf` bei einem Überlauf, dass `0.1 + 0.2 == 0.3` mit Literalen `true` ergibt, das Beispiel `var y float64 = 7 / 2` und die Programme der Seite. Der Kurstext schreibt den Vergleich als |a − b| < ε. Die Lektion verwendet das Paket `math` nicht, Thomas' Beschluss vom 2026-11-05: Den Betrag prüft sie mit `&&`, die Kreiszahl steht als `const pi = 3.14159` im Programm. Eine Konstante mit `const` zeigt der Kurstext in Abschnitt 4.1.2.
- Der Kurstext nennt für `fmt.Printf` die Verben `%d`, `%b`, `%o`, `%O`, `%x`, `%X`, `%f`, `%v` und `%q`. Die Seite verwendet für Gleitkommazahlen nur `%v` und `%f` mit Mindestbreite und Genauigkeit. `%e` und `%g` zeigt sie nicht.
- Auf der Seite läuft kein Go. Der Browser rechnet. Alle Programme, Ausgaben und Meldungen sind mit Go 1.26 nachgeprüft.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf drei früheren aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - `fmt.Println(7 / 2)` gibt `3` aus, warum nicht 3,5? Die Division zweier ganzer Zahlen liefert eine ganze Zahl. Link auf die Lektion „Rechnen mit Ganzzahlen“.
  - Was gibt `fmt.Println(7 > 3)` aus, welcher Typ? `true`, Typ `bool`. Link auf die Lektion „Wahrheitswerte“.
  - Welchen Wert hat das Byte 0000 0101? 5. Link auf die Lektion „Bytes und Zeichen“, Schritt 1.

### Handgriffe

- Die Auflösungen aufklappen und dem Link folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.7.1
- 4.5.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text nennt Beispiele für Größen, die keine ganzen Zahlen sind: ein Radius von 2,5 Metern, eine Temperatur von −0,5 Grad, die Kreiszahl π. Eine Gleitkommazahl ist eine Näherung einer reellen Zahl.
- Er nennt die Typen `float32` und `float64`, `float64` für die Praxis, und dass 0.1 + 0.2 nicht genau 0.3 ergibt.
- Eine Liste nennt die neun Schritte der Lektion.
- Ein gelber Kasten sagt, dass auf der Seite kein Go läuft.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.3
- 3.3.3
- 4.4.2

## Schritt 1: Literale

Reiter: literale

### Aufbau der Darstellung

- Der Text erklärt: Ein Punkt trennt den ganzzahligen Anteil vom Nachkommaanteil, `3.14` bedeutet 3,14. Nach `e` oder `E` folgt ein Exponent zur Basis 10: `1e3` ist 1000, `28.5e6` ist 28.500.000, `2.5e-2` ist 0,025.
- Eine Liste sagt, woran Go ein Gleitkomma-Literal erkennt: Punkt, `e` oder `E`; `25` ist ein Integer-Literal, `25.0` und `25e0` sind Gleitkomma-Literale; `.25` und `867.`; Vorzeichen im Exponenten wie `2.5e+3`; Unterstrich wie `1_000.5`.
- Unter „Ausprobieren: den Punkt verschieben“ stehen drei Bedienelemente: eine Auswahl „Zahl vor e“ mit 1, 3.14, 28.5 und 0.25, ein Regler „Exponent“ von −6 bis 6 und eine Auswahl `e` oder `E`. Zu Beginn: 1, Exponent 3, `e`.
- Darunter steht die Gleichung, zum Beispiel „1e3 = 1 · 10^3 = 1000“, dann eine Zeile mit den Ziffern und dem blau markierten Punkt, darunter, um wie viele Stellen der Punkt gewandert ist. Schwarze Ziffern stammen aus der Zahl, graue Nullen füllen freie Stellen auf.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Welchen Wert hat `4.2e-3`? Welches von `100`, `100.` und `1e2` ist kein Gleitkomma-Literal? Die Auflösungen: 0,0042 und `100`.

### Handgriffe

- Zahl vor e, Exponent von −6 bis 6 und das Zeichen `e` oder `E` wählen. Die Anzeige verschiebt Dezimalziffern und speichert keine Gleitkommazahl.

### Abschnitte des Kurstexts

- 4.4.1

## Schritt 2: Mantisse und Exponent

Reiter: speichern

### Aufbau der Darstellung

- Der Text erklärt Vorzeichen, Mantisse mit den Wertigkeiten 1/2, 1/4, 1/8 nach dem Komma und Exponent. Der Wert ist Mantisse · 2^Exponent, Beispiel: 0,1 mit Exponent 1 ergibt 1. Der Exponent verschiebt das Komma, daher der Name Gleitkommazahl. Die Null ist eine Ausnahme.
- Der Teil „Das Modell dieser Lektion“ sagt: Im Modell hat die Mantisse 8 Bit, der Exponent reicht von −12 bis 12, einen solchen Typ gibt es in Go nicht. `float64` hat 52 Bit für die Mantisse. Das letzte Bit der Mantisse hat die Wertigkeit 1/256, zwei benachbarte darstellbare Zahlen liegen 1/256 · 2^Exponent auseinander, beim Exponenten 0 also 1/256. Darstellungsfehler: Liegt eine Zahl in einer Lücke, speichert das Modell eine Nachbarzahl. Das Modell schneidet ab, Go rundet.
- Unter „Ausprobieren: eine Zahl speichern“ stehen ein Eingabefeld „Zahl“ mit dem Knopf „speichern“ und fünf Knöpfe 2/3, 0,67, 0,1, 0,5 und 100,3. Zu Beginn ist 0,67 gespeichert.
- Darunter stehen nebeneinander das Vorzeichen als Knopf, die Mantisse als acht Bits mit der Wertigkeit über jedem Bit und der Exponent in einem blauen Feld zwischen den Knöpfen − und +. Ein Bit auf 1 ist grün hinterlegt.
- Unter den Bits steht die Rechnung: die Wertigkeiten der Bits auf 1 und ihre Summe, dann Mantisse · 2^Exponent und der Wert.
- Ein Kasten nennt: Eingegeben, Gespeichert, Darstellungsfehler mit Prozent der Eingabe, Abstand zur nächstgrößeren Zahl.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Welchen Wert hat die Mantisse 0,11000000 mit dem Exponenten 2? Wie weit liegen zwei benachbarte darstellbare Zahlen mit dem Exponenten 3 auseinander? Die Auflösungen: 3 und 1/32 = 0,03125.

### Handgriffe

- Eine Zahl eintragen, auch als Bruch wie 2/3, und „speichern“ wählen oder einen der fünf Knöpfe.
- Ein Bit der Mantisse umschalten. Das erste Bit ist immer 1 und lässt sich nicht umschalten.
- Das Vorzeichen umschalten, den Exponenten mit − und + von −12 bis 12 ändern.
- Gerechnet wird in diesem Schritt nicht, das zeigt Schritt 3.

### Abschnitte des Kurstexts

- 4.4.2
- 4.4.3

## Schritt 3: Im Modell rechnen

Reiter: modellrechnen

### Aufbau der Darstellung

- Der Text sagt: Ein Programm rechnet mit den gespeicherten Werten, nicht mit den eingegebenen Zahlen. Beim Speichern des Ergebnisses entsteht ein neuer Darstellungsfehler. Das Modell ist dasselbe wie in Schritt 2.
- Eine Liste nennt drei Fälle: Subtrahiert man zwei fast gleich große Zahlen, heben sich die vorderen Stellen auf, übrig bleibt vor allem der Fehler. Ist eine kleine Zahl kleiner als die Lücke beim Exponenten der großen Zahl, fällt sie beim Addieren ganz weg. Beim Vervielfachen wird der Darstellungsfehler mit vervielfacht, deshalb ergibt 3 · 2/3 im Modell nicht genau 2.
- Unter „Ausprobieren: im Modell rechnen“ stehen vier Knöpfe: 0,67 − 2/3, 0,67 + 2/3, 3 · 2/3 und 100 + 0,2. Zu Beginn ist 0,67 − 2/3 gewählt. Eine Tabelle zeigt beide Zahlen mit Mantisse, Exponent, gespeichertem Wert und Fehler, das Ergebnis im Modell gelb, das wahre Ergebnis und die Abweichung, bei 1 Prozent und mehr rot hinterlegt. Ein Kasten darunter beurteilt die Rechnung.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Was ergibt im Modell 3 · 1/3? Was ergibt im Modell 200 + 0,5? Die Auflösungen: 0,99609375 (1/3 ist als 0,10101010 · 2^−1 = 0,33203125 gespeichert) und 200 (beim Exponenten 8 liegen zwei darstellbare Zahlen 1 auseinander).

### Handgriffe

- Eine der vier Rechnungen wählen. Andere Rechnungen, eigene Zahlen und eine Division gibt es in diesem Schritt nicht. Eine eigene Zahl lässt sich in Schritt 2 speichern.

### Abschnitte des Kurstexts

- 4.4.3
- 4.4.4

## Schritt 4: float32 und float64

Reiter: typen

### Aufbau der Darstellung

- Eine Tabelle zeigt `float32` mit 32 Bit, 1 Bit Vorzeichen, 8 Bit Exponent, 23 Bit Mantisse, etwa 7 Dezimalziffern, `float64` mit 64 Bit, 1, 11 und 52 Bit, etwa 16 Dezimalziffern, und gelb das Modell aus Schritt 2 mit 8 Bit Mantisse und etwa 2 Dezimalziffern.
- Der Text empfiehlt `float64`, weil bei `float32` Rundungsfehler schnell anwachsen. Als eigene Aussage, nicht als Folge daraus: Ein Gleitkomma-Literal ohne Typangabe hat in Go den Typ `float64`, Beispiel `r := 2.5`. `fmt.Println` gibt so viele Ziffern aus, wie nötig sind, um den gespeicherten Wert in seinem Typ eindeutig zu bestimmen.
- Unter „Ausprobieren: ein Wert in zwei Typen“ stehen drei Knöpfe mit Literalen: `3.14159265358979`, `123456.789` und `0.1`. Eine Tabelle zeigt für `var x float32 = …` und `var x float64 = …`, was `fmt.Println` ausgibt und welcher Wert gespeichert ist, auf 20 Nachkommastellen. Ein Kasten darunter erklärt den Unterschied.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage: Was gibt `fmt.Println(x)` für `x` vom Typ `float32` mit dem Wert `2.718281828` aus? Die Auflösung: `2.7182817`.

### Handgriffe

- Eines der drei Literale wählen. Andere Werte lassen sich nicht einstellen.

### Abschnitte des Kurstexts

- 4.4.2

## Schritt 5: Rechnen

Reiter: rechnen

### Aufbau der Darstellung

- Der Text erklärt: Es gibt `+`, `-`, `*` und `/`, die Division liefert Nachkommastellen. Den Operator `%` gibt es nur für ganze Zahlen. Die Operanden müssen denselben Typ haben; ein ganzzahliges Literal wie `2` passt Go an `float64` an, eine Variable vom Typ `int` nicht. Wie man sie umwandelt, zeigt die Lektion „Typkonvertierung“, mit Link. `var y float64 = 7 / 2` ergibt 3, weil Go zuerst mit ganzen Zahlen rechnet.
- Unter „Ausprobieren: welche Rechnung übersetzt Go?“ stehen sieben Knöpfe für die Rechnung von `y`: `x / 2`, `x - 0.5`, `x * 1.5`, `7.0 / 2`, `7 / 2`, `x % 2`, `x * n`. Darunter steht das Programm: `var x float64 = 7`, wenn nötig `var n int = 2`, `var y float64 = …` und `fmt.Println(y)`. Darunter ein Kasten mit der Ausgabe von Go oder, rot umrandet, der Meldung von Go, und einem erklärenden Satz.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit drei Fragen zu `m` vom Typ `float64` mit dem Wert 9 und `k` vom Typ `int` mit dem Wert 4: Was ergibt `m / 4`? Übersetzt Go `m / k`? Welchen Wert hat `z` nach `var z float64 = 9 / 4`? Die Auflösungen: 2.25, nein, 2.

### Handgriffe

- Eine der sieben Rechnungen wählen. Das Programm lässt sich hier nicht ändern.

### Abschnitte des Kurstexts

- 4.1
- 4.3.7.1
- 4.7

## Schritt 6: Grenzen

Reiter: grenzen

### Aufbau der Darstellung

- Der Text erklärt: 0,1 ist im Binärsystem ein unendlicher periodischer Bruch, auch `float64` speichert nur eine Näherung. Mit `a` = 0.1 und `b` = 0.2 vom Typ `float64` ergibt `a + b` den Wert 0.30000000000000004.
- Der Teil „Vergleich mit Toleranz“: `==` vergleicht genau, `a + b == 0.3` liefert `false`. Stattdessen |a + b − 0,3| < ε, in Go zuerst `var d float64 = a + b - 0.3`, dann `d < 1e-9 && d > -1e-9`: Der Betrag von d ist kleiner als ε, wenn d zwischen −ε und ε liegt. Der Operator `&&` stammt aus der Lektion „Wahrheitswerte“, mit Link.
- Ein gelber Kasten sagt: `0.1 + 0.2 == 0.3` nur mit Literalen liefert `true`, weil Go Ausdrücke aus Konstanten beim Übersetzen genau ausrechnet.
- Der Teil „Zu groß und zu klein“: Überlauf ergibt `+Inf`, Unterlauf ergibt 0, mit einem festen Programm: `1e308 * 10` ergibt `+Inf`, `1e-300 / 1e100` ergibt `0`.
- Unter „Ausprobieren: a + b mit c vergleichen“ stehen drei Eingabefelder a, b und c, zu Beginn 0.1, 0.2 und 0.3, und der Knopf „vergleichen“. Eine Tabelle zeigt die gespeicherten Werte von a, b, a + b (gelb) und c auf 22 Ziffern. Darunter steht das Programm mit den Ausgaben von `fmt.Println(a + b)`, `fmt.Println(a+b == c)` und, nach der Zeile `var d float64 = a + b - c`, `fmt.Println(d < 1e-9 && d > -1e-9)` hinter `//`.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen zu `a` mit dem Wert 0.1: Was gibt `fmt.Println(a*3 == 0.3)` aus? Und was gibt `fmt.Println(d < 1e-9 && d > -1e-9)` aus, wenn `d` den Wert von `a*3 - 0.3` hat? Die Auflösungen: `false` und `true`.

### Handgriffe

- Drei Zahlen mit Punkt eintragen, Betrag bis 10^15, und „vergleichen“ wählen oder die Eingabetaste drücken. Die Seite prüft immer a + b gegen c.
- Im Programm schreibt die Seite Werte wie `fmt.Println` in Go: ab einem Betrag von 1000000 und unter 0.0001 in Exponentenschreibweise, zum Beispiel `1e+06` und `1e-05`.

### Abschnitte des Kurstexts

- 4.4.4
- 4.4.5

## Schritt 7: Ausgabe

Reiter: ausgabe

### Aufbau der Darstellung

- Eine Liste erklärt vier Formate: `%v` im Standardformat, 2.0 erscheint als `2`; `%f` mit sechs Nachkommastellen; `%.2f` mit der Genauigkeit 2, die letzte Stelle gerundet; `%8.3f` mit der Mindestbreite 8, links mit Leerzeichen aufgefüllt.
- Unter „Ausprobieren: ein Wert, viele Formate“ sagt ein Satz, dass der erste Wert die Kreiszahl π ist, auf fünf Nachkommastellen gerundet, als Konstante `const pi = 3.14159`. Eine Konstante hat einen festen Wert, den das Programm nicht ändern kann.
- Darunter stehen vier Zeilen mit Knöpfen: Wert von x (`pi`, im Programm `const pi = 3.14159` und `var x float64 = pi`; `1234.5678`, `2`, `a + b`; bei `a + b` stehen im Programm die Zeilen `var a float64 = 0.1`, `var b float64 = 0.2` und `var x float64 = a + b`, denn nur mit Variablen ergibt sich 0.30000000000000004), Verb (`%f`, `%v`), Mindestbreite (ohne, 8, 12) und Genauigkeit (ohne, .0, .2, .3). Bei `%v` sind die Knöpfe der Genauigkeit gesperrt. Zu Beginn: `pi` mit `%8.3f`.
- Darunter steht das Programm mit `fmt.Printf` und die Ausgabe von Go auf dunklem Grund, die Ausgabe grau hinterlegt, so dass Leerzeichen links zu sehen sind. Ein Kasten beschreibt das Format und zählt die Zeichen.
- Ein Link führt zur Lektion „Formatierte Ausgabe mit fmt.Printf“.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage: Was gibt `fmt.Printf("%.1f|%7.3f|\n", w, w)` mit `w` = 2.71828 aus? Die Auflösung: `2.7|  2.718|`.

### Handgriffe

- Wert, Verb, Mindestbreite und Genauigkeit wählen. Andere Formate lassen sich nicht einstellen.

### Abschnitte des Kurstexts

- 4.2.1

## Schritt 8: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: vier Fragen zu dieser Lektion, nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: Welches der vier Literale ist kein Gleitkomma-Literal? A) `2.5e3`, B) `.5`, C) `25`, richtig, D) `7.`.
  - Frage 2: `var q float64 = 10`, `fmt.Println(q / 4)`. A) 2, B) 2.5, richtig, C) 2.50, D) Go übersetzt das Programm nicht.
  - Frage 3: `fmt.Printf("%6.2f|\n", 3.14159)`. A) `3.14|`, B) zwei Leerzeichen und `3.14|`, richtig, C) `3.141590|`, D) drei Leerzeichen und `3.1|`.
  - Frage 4: Welche Zeile übersetzt Go nicht, davor `var x float64 = 9`? A) `x / 2`, B) `x % 2`, richtig, C) `x * 2.5`, D) `x - 1`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.4.1
- 4.4.2
- 4.2.1
- 4.3.7.1

## Schritt 9: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Drei Vorschläge zum Ausprobieren: im Programm „Kreis“ den Radius auf 10 setzen, Ausgabe dann `Fläche:  314.159` und `Umfang:   62.832`; dort beide `%8.3f` durch `%.2f` ersetzen; im Programm „Zehntel addieren“ die Schranke `1e-9` durch `1e-20` ersetzen, dann gibt die letzte Zeile `false` aus.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Kreis“: `const pi = 3.14159`, `var r float64 = 2.5`, Fläche `pi * r * r`, Umfang `2 * pi * r`, Ausgabe mit `fmt.Println` und mit `%8.3f`. Ausgabe `19.6349375 15.70795`, `Fläche:   19.635` und `Umfang:   15.708`.
  - „Zehntel addieren“: `a` = 0.1, `b` = 0.2, `var d float64 = a + b - 0.3`, Ausgabe von `a + b`, `a+b == 0.3` und `d < 1e-9 && d > -1e-9`. Ausgabe `0.30000000000000004`, `false`, `true`.
  - „float32 und float64“: `1.0 / 3` in beiden Typen, mit `fmt.Println` und `%.10f`. Ausgabe `0.33333334 0.3333333333333333` und `0.3333333433 0.3333333333`.
  - „int und float64 mischen“: `var r float64 = 2.5`, `var n int = 3`, `fmt.Println(r * n)`. Go übersetzt das Programm nicht und meldet in Zeile 8: `invalid operation: r * n (mismatched types float64 and int)`.
- Jedes Programm hat `package main`, `import` und `func main` und kommt ohne `if` und ohne Schleife aus. Alle Programme haben nur `import "fmt"`.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen, jeweils mit Link: die nächste Lektion „Strings“, die Lektion „Gleitkommazahlen: Mantisse, Exponent und Rundungsfehler“ als Vertiefung, die Lektion „Formatierte Ausgabe mit fmt.Printf“ zum Nachschlagen und das Quiz „float32 und float64“.
- In Kapitel 5 berechnet das Programm „Kreis“ in der Lektion „Die for-Anweisung mit for-Klausel“ Fläche und Umfang für die Radien 1 bis 10 als Tabelle, mit Link.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.4
- 4.2.1

## Schritt 10: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion Abschnitt 4.4 folgt und Stoff aus anderen Abschnitten aufnimmt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 2.3, Seiten 10–11, 3.3.3, Seiten 29–30, 4.4.2, Seiten 86–87.
  - 1 Literale: 4.4.1, Seiten 85–86.
  - 2 Mantisse und Exponent: 4.4.2, Seiten 86–87, und 4.4.3, Seiten 87–90. Das Modell mit 8 Bit, 2/3, 0,67 und der Abstand 1/256 beim Exponenten 0 stammen aus dem Kurstext.
  - 3 Im Modell rechnen: 4.4.3, Seiten 87–90, und 4.4.4, Seiten 90–91. Die Rechnungen 0,67 − 2/3 und 0,67 + 2/3 stammen aus 4.4.3, die Rechnung 3 · 2/3 aus 4.4.4. Nur 100 + 0,2 ergänzt die Lektion.
  - 4 float32 und float64: 4.4.2, Seiten 86–87. Dass `r := 2.5` den Typ `float64` ergibt, steht erst in 5.1.
  - 5 Rechnen: 4.1, Seiten 45–47, Tabelle 4.1 und Typanpassung; 4.3.7.1, Seiten 69–71; 4.7, Seiten 109–111.
  - 6 Grenzen: 4.4.4, Seiten 90–91, und 4.4.5, Seiten 91–92. 0.1 + 0.2, die Prüfung des Betrags mit `&&`, `+Inf` und der Hinweis zu Konstanten ergänzt die Lektion.
  - 7 Ausgabe: 4.2.1, Seiten 54–57. Im Kurstext an `%7.2f` gezeigt. Dazu 4.1.2, Seite 52, für `const`. Die Konstante `pi` mit dem Wert 3.14159 ergänzt die Lektion.
  - 8 Quiz und 9 Selbst ausprobieren: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.4 Typen und Konversionen mit der Lektion „Typkonvertierung“, 4.2 `fmt.Printf` mit der Lektion „Formatierte Ausgabe mit fmt.Printf“, 5.1 `float64` als Standardtyp.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.4.1
- 4.4.2
- 4.4.3
- 4.4.4
- 4.4.5
