# Speichermodell: Name, Typ und Adresse in Go

Die Seite zeigt, dass eine Variable ein Stück Hauptspeicher mit einem Namen ist. Der Typ legt fest, wie viele Zellen zur Variable gehören und wie ihre Bits zu lesen sind. Schritt 1 erklärt Zellen, Adressen und die Namenstabelle im Modell und führt ein Programm mit acht Zeilen aus. Schritt 2 zeigt, dass verschiedene Literale den gleichen Wert und damit das gleiche Bitmuster ergeben können. Schritt 3 liest ein Bitmuster mit vier verschiedenen Typen. Schritt 4 ist ein Quiz mit vier Fragen, Schritt 5 bietet vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen aus der Lektion „Das erste eigene Programm“. Die Seite gehört zu Abschnitt 2.2 und zu den Abschnitten 4.3.1 bis 4.3.5 des Kurstexts.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext als Schritt 6. Sichtbar ist immer nur ein Reiter. Die Reiterfolge ist die aller neuen Lektionen, Thomas' Beschluss vom 2026-11-04, für diese Lektion bestätigt am 2026-11-05.

Für alle Schritte gilt:

- Der Hauptspeicher ist eine Reihe von Zellen. Jede Zelle fasst 8 Bit, also 1 Byte. Jede Zelle hat eine Nummer, ihre Adresse.
- Neben dem Hauptspeicher zeigt die Seite eine Namenstabelle im Modell. In jeder Zeile stehen ein Name, ein Typ und eine Adresse. Der Wert einer Variable steht nur im Hauptspeicher, in der Namenstabelle steht er nicht.
- Die Seite sagt dazu wörtlich: „Diese Tabelle gibt es so nicht. Sie ist ein Modell dafür, wie der Compiler einem Namen einen Typ und eine Adresse zuordnet. Das laufende Programm kennt nur noch Adressen.“ Der Rechner führt keine solche Tabelle und schlägt beim Lauf keinen Namen nach.
- Das Modell der Seite hat 32 Zellen mit den Adressen 100 bis 131. Die Adressen sind erfunden.
- Das Modell vereinfacht. In Go ordnet der Compiler jedem Namen beim Übersetzen einen Typ und eine Adresse zu und setzt die Adressen fest in das Programm ein. Ein laufendes Go-Programm schlägt keinen Namen mehr nach.
- `int8` belegt 1 Zelle, `int16` 2 Zellen, `int32` 4 Zellen, `int64` und `float64` 8 Zellen, `bool` 1 Zelle.
- Ein Wert aus mehreren Zellen steht im Modell so, dass die vorderen Bits in der Zelle mit der kleineren Adresse stehen. Ein echter Rechner mit Intel- oder AMD-Prozessor legt die Zellen in umgekehrter Reihenfolge ab. Das steht nicht auf der Seite und nicht im Kurstext.
- Über jedem Bit steht seine Wertigkeit. Bei einem Typ mit Vorzeichen hat das linke Bit eine negative Wertigkeit, bei `int8` ist sie −128.
- Die Lektion setzt aus der Lektion „Das erste eigene Programm“ Variablen mit `var x int = 5` und `x := 5`, die Zuweisung mit `=` und `fmt.Println` voraus. Den Null-Wert setzt sie nicht voraus: Schritt 1 nennt ihn, die Regeln dazu bringt erst die Lektion „Variablen“ in Kapitel 5. Wahrheitswerte als eigenes Thema kommen erst in der nächsten Lektion „Wahrheitswerte“, Zeichen in der Lektion „Bytes und Zeichen“.
- Jeder Schritt 1 bis 3 hat drei Teile, Thomas' Beschluss vom 2026-11-04: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt den blauen Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. Die Fragen in „Teste dich“ nehmen andere Werte als Unterweisung und Demo.
- Die Abschnitte des Kurstexts nennt die Seite nur im Reiter „Bezug zum Kurstext“, nicht im Text der Schritte.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. In den Schritten 1 bis 3 kann der Student keinen eigenen Code eingeben.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Ob das Speichermodell in der Klausur vorkommt, lässt sich deshalb nicht sagen. Verbindlich sind der Kurstext und Moodle der FernUniversität.
- Die Wörter „Zelle“ und „Namenstabelle im Modell“ gehören zum Modell der Seite. Im Kurstext heißt es in Abschnitt 2.2 „Speicherplatz“ und „Speicherelement“.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf der Lektion „Das erste eigene Programm“ aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung und einem Link auf die Stelle in der Lektion „Das erste eigene Programm“:
  - Was tut die Zeile `var x int = 5`? Sie deklariert eine Variable mit dem Namen `x` und dem Typ `int` und gibt ihr den Anfangswert 5. Link auf Schritt 3 „Variablen“.
  - Welchen Typ hat `preis` nach `preis := 2.5`? `float64`. Der Wert hat einen Punkt, deshalb bekommt `preis` den Typ `float64`. Link auf Schritt 3 „Variablen“.
  - Was gibt `a := 4`, `b := 9`, `a = a + b`, `fmt.Println(a, b)` aus? `13 9`. `b` behält seinen Wert, `fmt.Println` setzt ein Leerzeichen zwischen die Werte. Link auf Schritt 4 „Rechnen und ausgeben“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.3.3
- 3.3.5

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text knüpft an die Lektion „Das erste eigene Programm“ an und sagt, was diese Lektion zeigt: wo der Wert einer Variable liegt, wie viel Platz er braucht und warum dasselbe Bitmuster je nach Typ etwas anderes bedeutet.
- Ein Absatz sagt, dass die Lektion ein Modell des Hauptspeichers verwendet, das den echten Rechner vereinfacht.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum das Speichermodell?“ mit drei Punkten: den Platzbedarf abschätzen, ein `int8` belegt eine Zelle, ein `int64` acht, eine Million `int64` also acht Millionen Zellen; unerwartete Ausgaben erklären, 1111 1111 ist als `uint8` 255 und als `int8` −1; Kopien verstehen, nach `c = a` behält `c` seinen Wert, wenn sich `a` ändert.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die sechs Schritte, Schritt 6 ist der Bezug zum Kurstext.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2

## Schritt 1: Name, Typ und Adresse

Reiter: speicher

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Programm Zeile für Zeile“ mit einer kurzen Einleitung. Darin steht das Programm als nummerierte Liste mit acht Zeilen: `var a int8`, `var b int32`, `a = 17`, `a = a + 4`, `b = 1000`, `var c int8`, `c = a`, `fmt.Println(a, b, c)`. Die Zeilen stehen im Rumpf von `main`.
- Die zuletzt ausgeführte Zeile steht weiß auf dunklem Grund. Die Zeilen davor sind blass.
- Darunter stehen drei Knöpfe: „nächste Zeile ausführen“, „eine Zeile zurück“ und „von vorn“.
- Links liegt der Hauptspeicher: 32 Zellen mit den Adressen 100 bis 131. In jeder Zelle steht oben klein die Adresse und darunter das Bitmuster aus acht Bits.
- Eine freie Zelle ist weiß mit grauer Schrift. Die Zellen einer Variable haben eine Farbe, jede Variable eine andere. Die gleiche Farbe steht vor dem Namen in der Namenstabelle.
- Eine Zelle mit blauem Rand hat die letzte Zeile gelesen. Eine Zelle mit rotem Rand hat die letzte Zeile beschrieben.
- Unter dem Hauptspeicher steht eine Zelle groß: acht Bits als Knöpfe, über jedem Bit seine Wertigkeit. Darüber steht, zu welcher Variable die Zelle gehört. Darunter steht, wie der Typ die Zellen der Variable zusammen als Zahl liest.
- Rechts steht die „Namenstabelle im Modell“ mit den Spalten Name, Typ, Adresse und Zellen. Mit jeder Deklaration zeigt sie eine Zeile mehr. Die Demo sagt dazu, dass der Compiler diese Zuordnung beim Übersetzen festgelegt hat.
- Darunter steht der Kasten „Was der Rechner in dieser Zeile tut“ mit den Handlungen des Rechners als nummerierte Liste.
- Nach dem ganzen Programm gilt: `a` hat die Adresse 100 und den Wert 21. `b` belegt die Zellen 101 bis 104 und hat den Wert 1000. `c` hat die Adresse 105 und den Wert 21. Die Ausgabe ist `21 1000 21`.
- 1000 hat das Bitmuster 11 1110 1000, das sind 10 Bit. Die vorderen Bits 00000011 stehen in Zelle 103, die hinteren Bits 11101000 in Zelle 104. Die Zellen 101 und 102 enthalten 00000000.
- `c = a` kopiert das Bitmuster aus Zelle 100 in Zelle 105. Danach sind `a` und `c` zwei Variablen mit dem gleichen Wert. Wer in Zelle 100 ein Bit umschaltet, ändert `c` nicht.
- Schaltet der Student ein Bit von Hand um, ändert sich der Wert der Variable. Die Namenstabelle bleibt gleich. Die folgenden Zeilen des Programms rechnen mit dem geänderten Wert. Ein Beispiel: Steht nach `a = 17` in Zelle 100 das Bitmuster 01111111, also 127, dann liefert `a = a + 4` den Wert −125. Die Summe 131 passt nicht in einen `int8`. Das ist der Überlauf.
- Nach der Demo unter „Speicherplatz“: Die Unterweisung beginnt mit dem Gedanken aus Abschnitt 2.2: Jede Variable belegt Speicherplatz aus binären Speicherelementen, von denen jedes genau zwei Werte annehmen kann, 0 oder 1. Ein solches Speicherelement heißt Bit.
- Unter „Zellen und Adressen“ steht: Der Hauptspeicher ist eine lange Reihe von Zellen, jede fasst 8 Bit, jede hat eine Adresse, und der Rechner findet eine Zelle nur über ihre Adresse.
- Unter „Wie viele Zellen ein Typ braucht“ steht eine Tabelle mit sechs Typen: `int8`, `int16`, `int32`, `int64`, `float64` und `bool`. Spalten: Typ, Bits, Zellen im Hauptspeicher und was in den Zellen steht. Die Zeilen von `int8` und `int32` sind hervorgehoben, weil das Programm diese zwei Typen benutzt.
- Unter „Die Namenstabelle im Modell“ erklärt der Text die Tabelle mit dem Satz, dass es sie so nicht gibt. Eine nummerierte Liste nennt, was die Namenstabelle zum Namen `a` angibt: die Adresse und den Typ. Der Wert steht nur im Hauptspeicher.
- Unter „Deklarieren, zuweisen, kopieren“ erklärt eine Liste: `var a int8` reserviert Zellen und füllt sie mit Nullen. Den Wert, mit dem Go die Zellen einer Variable ohne Anfangswert füllt, nennt man Null-Wert. Die Regeln dazu bringt die Lektion „Variablen“ in Kapitel 5, mit Link. Die Form `var a int8` ohne Anfangswert kennt der Student aus der Lektion „Das erste eigene Programm“ nicht, dort steht nur `var x int = 5`. `a = 17` schreibt den Wert als Bitmuster in alle Zellen der Variable, der alte Inhalt geht verloren. `c = a` liest das Bitmuster von `a` und schreibt es in die Zellen von `c`.
- Ein gelber Kasten sagt, dass das Modell vereinfacht, und nennt Python als Sprache, die Namen beim Lauf nachschlägt.
- Am Ende steht der blaue Kasten „Teste dich“ mit zwei Fragen:
  - `var x int16` und danach `var y int8`, die nächste freie Zelle hat die Adresse 200: Wo beginnt `y`, wie viele Zellen sind reserviert? `y` beginnt bei 202, reserviert sind 3 Zellen, `x` belegt 200 und 201.
  - `m` vom Typ `int8` enthält 0001 0100, also 20. Das Bit mit der Wertigkeit 8 wird angeschaltet: Welchen Wert hat `m`, was ändert sich in der Namenstabelle? 28. In der Namenstabelle ändert sich nichts.

### Handgriffe

- „nächste Zeile ausführen“ wählen: Der Rechner führt die nächste Zeile aus.
- „eine Zeile zurück“ wählen: Der Stand vor der letzten Zeile kommt zurück, auch von Hand umgeschaltete Bits.
- „von vorn“ wählen: Alle Zellen sind wieder frei, die Namenstabelle zeigt noch keine Zeile.
- Eine Zelle im Hauptspeicher anklicken: Sie erscheint unten groß.
- Eine Zeile der Namenstabelle anklicken: Die erste Zelle des Wertes erscheint unten groß. Der Mauszeiger über einer Zeile hebt die Zellen der Variable hervor.
- Ein Bit der groß gezeigten Zelle anklicken: Es wechselt zwischen 0 und 1.
- Das Programm lässt sich nicht ändern.
- Fragt der Student nach einer Frage aus „Teste dich“, deren Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich das Ergebnis.

### Abschnitte des Kurstexts

- 2.2
- 3.3.3
- 4.3.4

## Schritt 2: Ein Wert, mehrere Schreibweisen

Reiter: schreibweisen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: fünf Literale, eine Zelle“ mit einer kurzen Einleitung. Darin stehen fünf Knöpfe: `123`, `0x7b`, `0o173`, `0b0111_1011` und `0x7c`. Der gewählte Knopf ist grün. Darunter steht die Programmzeile `var x uint8 = …` mit dem gewählten Literal, darunter die Zelle von `x` mit acht Bits und ihren Wertigkeiten. Bits auf 1 sind grün hinterlegt. Die Bits lassen sich hier nicht anklicken.
- Ein Kasten unter der Zelle rechnet das Literal vor und nennt Wert und Bitmuster. Die ersten vier Literale haben den Wert 123 und das Bitmuster 0111 1011. `0x7c` hat den Wert 124 und das Bitmuster 0111 1100.
- Nach der Demo unter „Literale“: Die Unterweisung erklärt: Ein Wert, der direkt im Quelltext steht, heißt Literal. `123` und `0x7b` sind zwei Literale für denselben Wert, 7 · 16 + 11 = 123. Das Präfix `0x` steht für hexadezimal, `0o` für oktal, `0b` für binär.
- Ein Absatz sagt: Der Compiler rechnet jedes Literal in das Bitmuster seines Werts um. In der Zelle steht nur dieses Bitmuster, die Schreibweise merkt sich Go nicht.
- Ein Link führt zu Schritt 2 „Literale“ der Lektion „Bytes und Zeichen“, die die vier Zahlensysteme ausführlich behandelt.
- Am Ende steht der blaue Kasten „Teste dich“ mit zwei Fragen:
  - Welche der Zeilen `var x int8 = 0x1a`, `var x int8 = 0b11010` und `var x int8 = 26` geben `x` den Wert 26? Alle drei, die Zelle enthält jedes Mal 0001 1010.
  - Stehen bei `var a uint8 = 0x10` und `var b uint8 = 16` verschiedene Bitmuster in den Zellen? Nein, beide enthalten 0001 0000.

### Handgriffe

- Eines der fünf Literale wählen. Eigene Literale lassen sich nicht eingeben.
- Dem Link zur Lektion „Bytes und Zeichen“ folgen.

### Abschnitte des Kurstexts

- 4.3.1
- 4.3.3

## Schritt 3: Ein Bitmuster, mehrere Werte

Reiter: typen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: eine Zelle, vier Lesarten“ mit einer kurzen Einleitung. Darin stehen vier Knöpfe mit Beispielen: 01111011, 01000001, 11111111 und 00000001.
- Darunter steht eine einzelne Zelle mit acht Bits als Knöpfen. Darüber steht: „Ein Klick auf ein Bit schaltet es um.“
- Unter den Bits stehen vier Knöpfe für die Lesart: „als int8“, „als uint8“, „als Zeichen“ und „als bool“. Die gewählte Lesart ist grün.
- Darunter steht, welchen Wert das Bitmuster in dieser Lesart hat.
- Bei `int8` hat das linke Bit die Wertigkeit −128 und ist blau hinterlegt, wenn es auf 1 steht. Bei `uint8` hat es die Wertigkeit 128. Bei `bool` stehen keine Wertigkeiten über den Bits.
- Als Zeichen gelesen ist ein Bitmuster von 32 bis 126 ein sichtbares Zeichen. Unter 32 und bei 127 ist es ein Steuerzeichen. Ab 128 steht das Byte in einem Go-String nicht allein für ein Zeichen. Viele solche Bytes sind Teil eines Zeichens aus mehreren Bytes, wie beim ü in Tür. Bei 192, 193 und ab 245, also auch bei 1111 1111, sagt die Demo: In UTF-8 kommt dieses Byte in keinem Zeichen vor.
- Der Typ `bool` kennt nur 00000000 für `false` und 00000001 für `true`. Bei jedem anderen Bitmuster sagt die Seite, dass es in einer Variable vom Typ `bool` nicht vorkommt.
- Nach der Demo unter „Der Typ entscheidet“: Die Unterweisung sagt: Eine Zelle enthält 8 Bit. Welcher Wert gemeint ist, steht nicht in der Zelle. Erst der Typ legt fest, wie die Bits zu lesen sind.
- Eine Liste erklärt vier Lesarten: `uint8` als ganze Zahl ohne Vorzeichen von 0 bis 255; `int8` als ganze Zahl mit Vorzeichen, das linke Bit zählt −128, der Wert reicht von −128 bis 127; als Zeichen, der Wert ist die Nummer eines Zeichens, 65 ist `A`; `bool` als Wahrheitswert, Go verwendet nur 0000 0000 für `false` und 0000 0001 für `true`.
- Eine Tabelle zeigt 01000001 und 11111111 in den drei Lesarten `int8`, `uint8` und Zeichen. 01000001 ist 65, 65 und `A`. 11111111 ist −1, 255 und kein einzelnes Zeichen.
- Ein gelber Kasten sagt: In einem Go-Programm legt die Deklaration den Typ einer Variable fest, und er bleibt unverändert. Nur in dieser Demo lässt er sich für eine Zelle wechseln. Am nächsten kommt dem in Go die Konvertierung, zum Beispiel `int8(u)`. Ein Link führt zur Lektion „Typkonvertierung in Go“.
- Am Ende steht der blaue Kasten „Teste dich“ mit zwei Fragen:
  - Welchen Wert hat 1111 1110 als `uint8` und als `int8`? 254 und −2.
  - Das große `C` hat die Nummer 67, das Bitmuster 0100 0011. Welches Bitmuster ergibt das kleine `c`? 0110 0011, die Nummer 99. Zwischen großem und kleinem Buchstaben liegt immer 32.

### Handgriffe

- Ein Bit anklicken: Es wechselt zwischen 0 und 1.
- Einen der vier Knöpfe mit Beispielen wählen.
- Eine der vier Lesarten wählen. Die Bits bleiben stehen, der Wert ändert sich.

### Abschnitte des Kurstexts

- 2.2
- 4.3.5

## Schritt 4: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D: was der Typ einer Variable im Modell festlegt; was `var p int8 = 5`, `var q int8`, `q = p`, `p = p + 1`, `fmt.Println(p, q)` ausgibt; wo im Modell der Wert einer Variable steht; welchen Wert 1000 0000 als `uint8` und als `int8` hat.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die übergreifenden Quizseiten stehen nicht hier, sondern unter „Nächste Schritte“ in Schritt 5.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 2.2
- 4.3.4
- 4.3.5

## Schritt 5: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz sagt: vier kleine Programme, das erste legt Variablen vom Typ `int8` und `int32` an, kopiert `a` nach `c` und ändert danach `a`. Der Student soll vorab die Ausgabe oder die Meldung von Go überlegen.
- Drei Vorschläge: im Programm „Kopieren“ `a = 21` durch `a = 99` ersetzen und prüfen, was für `c` ausgegeben wird; dort `int32` durch `int8` ersetzen und die Meldung zu 1000 ansehen; im Programm „Zu groß für int8“ die Werte 127 und 128 einsetzen.
- Ein Kasten mit vier Programmen zur Auswahl. Dort steht ein Editor mit „Ausführen“, wenn die Lektion im Editorlotsen läuft:
  - „Kopieren“: `var a int8 = 17`, `var b int32 = 1000`, `var c int8`, `fmt.Println(a, b, c)`, `c = a`, `a = 21`, `fmt.Println(a, b, c)`. Ausgabe `17 1000 0` und `21 1000 17`. Mit `a = 99` lautet die zweite Zeile `99 1000 17`. Mit `int8` statt `int32` übersetzt Go das Programm nicht und meldet in Zeile 7: `cannot use 1000 (untyped int constant) as int8 value in variable declaration (overflows)`.
  - „Drei Schreibweisen“: `var x uint8 = 0x7b`, `var y uint8 = 123`, `var z uint8 = 0b0111_1011`, `fmt.Println(x, y, z)`. Ausgabe `123 123 123`.
  - „Zu groß für int8“: `var a int8 = 200`, `fmt.Println(a)`. Go übersetzt das Programm nicht und meldet in Zeile 6: `cannot use 200 (untyped int constant) as int8 value in variable declaration (overflows)`. Mit 127 lautet die Ausgabe `127`. Mit 128 meldet Go `cannot use 128 (untyped int constant) as int8 value in variable declaration (overflows)`.
  - „Der Typ bleibt“: `var a int8 = 17`, `a = true`, `fmt.Println(a)`. Go übersetzt das Programm nicht und meldet in Zeile 7: `cannot use true (untyped bool constant) as int8 value in assignment`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus.
- Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Wahrheitswerte“, der Exkurs „Speichern und Rechnen im Rechner“, die drei späteren Seiten mit demselben Modell zu Arrays in Kapitel 6, Zeigern in Kapitel 7 und Verbund in Kapitel 8, die Quiz „Selbsttest: Speichermodell“ mit 12 Fragen und „Grundlagen der primitiven Datentypen“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 3.3.3
- 4.3.4
- 4.3.8

## Schritt 6: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion von der Reihenfolge des Kurstexts abweicht und den Speicherplatz aus Abschnitt 2.2 mit den Ganzzahl-Typen aus Abschnitt 4.3 verbindet.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
- Aus dem Kurstext stammen: Deklaration und Zuweisung (3.3.3, Seiten 29–30, und 3.3.5, Seiten 33–35), in der Zeile zu „Wo wir stehen“; der Null-Wert (3.3.3, Seiten 29–30), in der Zeile zu Schritt 1; die Variable als Speicherplatz aus binären Speicherelementen, die Zuweisung an alle Speicherelemente und dass der Typ bestimmt, wie eine Folge von 0 und 1 als Wert gelesen wird (2.2, Seiten 8–10); die Größe der Ganzzahl-Typen (4.3.4, Seite 63); die Präfixe und der Unterstrich (4.3.1, Seiten 59–61); das Beispiel `123` und `0x7b` (4.3.3, Seite 63); die Codierung von `uint8` und `int8` mit −128 für das linke Bit (4.3.5, Seiten 64–66); ASCII (4.6, Seite 99); die Meldung „overflows“ zu `200 + 80` (4.3.8, Seiten 78–84).
- Nicht im Kurstext stehen: Zellen mit Adressen, die Namenstabelle im Modell, das Programm Zeile für Zeile, die Größe von `bool` und seine zwei Bitmuster, das Lesen derselben Zelle unter vier Typen, alle Fragen und Programme.
- In der Zeile zu „Wo wir stehen und Worum es geht“: Die Gründe unter „Warum das Speichermodell?“ ergänzt die Lektion.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2 mit der Lektion „Variablen, Typen und Speicher“, Schritt 4; 4.3.5 Zweierkomplement mit der Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“, Schritt 2; 4.6 ASCII und Unicode mit der Lektion „Bytes und Zeichen“, Schritt 4.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2
- 3.3.3
- 3.3.5
- 4.3.1
- 4.3.3
- 4.3.4
- 4.3.5
- 4.3.8
- 4.6
