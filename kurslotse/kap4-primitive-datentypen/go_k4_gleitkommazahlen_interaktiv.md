# Gleitkommazahlen in Go

Die Seite nimmt zusammen, was der Kurstext zu Gleitkommazahlen sagt, und ergänzt es um das Rechnen mit Gleitkommazahlen und ihre Ausgabe. Schritt 1 zeigt Gleitkomma-Literale wie `3.14` und `1e3` und ihren Typ `float64`. Schritt 2 zeigt Mantisse und Exponent im Dezimalsystem an einem Beispiel mit vier Ziffern. Schritt 3 zeigt im gleichen Aufbau Vorzeichen, Mantisse und Exponent im Binärsystem an einem Modell mit 8 Bit Mantisse. Schritt 4 rechnet im Modell und zeigt, wie Fehler beim Rechnen entstehen und wachsen. Schritt 5 vergleicht `float32` und `float64`. Schritt 6 zeigt die Operatoren, dass es `%` nur für ganze Zahlen gibt und dass Go `float64` und `int` nicht mischt. Schritt 7 zeigt, warum 0.1 + 0.2 nicht 0.3 ergibt, den Vergleich mit Toleranz, Überlauf und Unterlauf. Schritt 8 zeigt die Ausgabe mit `%v`, `%f`, `%.2f` und `%8.3f`, Schritt 9 ein Quiz mit vier Fragen, Schritt 10 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 4.4 des Kurstexts mit 4.4.1 bis 4.4.5, dazu 4.1 für die Operatoren und 4.2.1 für die Ausgabe.

Die Seite hat dreizehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 10 und Bezug zum Kurstext als Schritt 11. Seit 2026-11-16 hat das Dezimalsystem mit Schritt 2 einen eigenen Reiter (Anker `dezimal`), das Binärsystem folgt als Schritt 3 (Anker `speichern`), Thomas' Wort: „im Prinzip parallel zum Dezimalsystem“. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Eine Gleitkommazahl ist eine Näherung einer reellen Zahl mit endlich vielen Stellen. Go hat dafür die Typen `float32` und `float64`. Der Kurstext empfiehlt `float64` für die Praxis.
- Im Speicher besteht eine Gleitkommazahl aus Vorzeichen, Mantisse und Exponent. Die Mantisse ist eine Binärzahl mit genau einer 1 vor dem Komma, also der Form 1,…, wie im Dezimalsystem eine Ziffer ungleich 0 vor dem Komma steht. Ihr Wert ist mindestens 1 und kleiner als 2. Thomas am 2026-11-16: „Wir sagen, die Mantisse ist immer mit führender 1, und dann zeigen wir 0,1. Warum?“ Seitdem normiert die ganze Lektion so. Der Kurstext normiert in 4.4.2 binär auf 0,1…; das sagt die Seite nur im Reiter „Bezug zum Kurstext“. Der Wert der Zahl ist Mantisse · 2^Exponent. Die Null ist eine Ausnahme.
- Das Modell der Seite hat 8 Bit Mantisse, 1 Bit vor dem Komma und 7 danach, Vorzeichen und Exponent speichert es wie `float32`: ein Vorzeichenbit vorn (0 für Plus, 1 für Minus) und 8 Exponent-Bits mit dem Exponenten plus 127, Exponenten von −126 bis 127 (Thomas am 2026-11-16, „Verschiebung um 127“). Einen solchen Typ gibt es in Go nicht, die Seite sagt das. Das Modell mit 8 Bit Mantisse und die Zahlen 2/3 und 0,67 stammen aus Abschnitt 4.4.3, Vorzeichenbit, Verschiebung um 127 und die Grenzen −126 bis 127 aus der Lektion. Das Modell schneidet überzählige Stellen ab wie die Beispiele im Kurstext, Go rundet zur nächsten darstellbaren Zahl.
- Die Unterweisung steht auf der Seite Satz für Satz in eigenen Zeilen, Thomas am 2026-11-16: „jeder Gedanke eine Zeile“. Das gilt für die ganze Seite außer Tabellen, Code und Quiz.
- Die Seite sagt „korrektes Ergebnis“, nie „wahres Ergebnis“, Thomas am 2026-11-16: „es gibt auch kein wahres Ergebnis, sondern korrekt“.
- Jeder Schritt 1 bis 8 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Ausnahme seit 2026-11-17: Schritt 1 hat kein „Ausprobieren“ und keine Demo, das Verschieben des Kommas steht in Schritt 2. Die Fragen in „Teste dich“ nehmen andere Werte als Unterweisung und Demo.
- Abschnitte des Kurstexts nennt die Seite nur im Reiter „Bezug zum Kurstext“.
- Nicht im Kurstext zu Kapitel 4 stehen: das Beispiel 0.1 + 0.2, die Rechnung 100 + 0,2 im Modell, der Wert `+Inf` bei einem Überlauf, dass `0.1 + 0.2 == 0.3` mit Literalen `true` ergibt, das Beispiel `var y float64 = 7 / 2` und die Programme der Seite. Der Kurstext schreibt den Vergleich als |a − b| < ε. Die Lektion verwendet das Paket `math` nicht, Thomas' Beschluss vom 2026-11-05: Den Betrag prüft sie mit `&&`, die Kreiszahl steht als `const pi = 3.14159` im Programm. Eine Konstante mit `const` zeigt der Kurstext in Abschnitt 4.1.2.
- Der Kurstext nennt für `fmt.Printf` die Verben `%d`, `%b`, `%o`, `%O`, `%x`, `%X`, `%f`, `%v` und `%q`. Die Seite verwendet für Gleitkommazahlen nur `%v` und `%f` mit Mindestbreite und Genauigkeit. `%e` und `%g` zeigt sie nicht.
- Auf der Seite läuft kein Go. Der Browser rechnet.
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
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Gleitkommazahlen?“ mit drei Punkten: sehr große und sehr kleine Zahlen, derselbe Typ fasst `3e8` und `1e-9`, ein Ganzzahl-Typ keinen Wert zwischen 0 und 1; berechnete Werte richtig vergleichen, nicht mit `==`, sondern über den Abstand; Rechenfehler einschätzen, 1000-mal 0.1 ergibt nicht genau 100, der Fehler kann mit jeder Rechnung wachsen.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die elf Schritte der Lektion, Schritt 11 ist der Bezug zum Kurstext.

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

- Der Text ist Thomas' Wortlaut vom 2026-11-16, je Satz eine Zeile: Ein **Gleitkomma-Literal** (fett) steht direkt im Quelltext. Ein Punkt trennt den ganzzahligen Anteil vom Nachkommaanteil. Als Kernaussage steht abgesetzt, größer und fett in einem grün umrandeten Kasten: „`3.14` bedeutet 3,14.“ (Thomas am 2026-11-17). Unter „Alternative Schreibweise mit Exponent“: Nach `e` oder `E` folgt ein Exponent zur Basis 10: `1e3` bedeutet 1 · 10^3 = 1000, `28.5e6` bedeutet 28,5 · 10^6 = 28.500.000. Ein positiver Exponent verschiebt den Punkt nach rechts, ein negativer nach links, `2.5e-2` steht für 0,025.
- Unter „Wie Go ein Gleitkomma-Literal erkennt“: Punkt, `e` oder `E`. Ein Literal ohne Punkt und ohne `e` wie `7` oder `25` ist ein Integer-Literal. Ist der ganzzahlige Anteil oder der Nachkommaanteil null, darf er fehlen: `.25` und `867.`. Das Vorzeichen im Exponenten wie `2.5e+3` und den Unterstrich wie `1_000.5` zeigt die Seite seit 2026-11-16 nicht mehr.
- Unter „Literale in Deklarationen“ steht ein Codeblock: `var a = 10E5           // ohne Typangabe`, `var b float64 = 2.5e-2`, `c := 3.14              // ohne Typangabe`, `fmt.Println(a, b, c)`. Darunter steht die Ausgabe von Go: `1e+06 0.025 3.14`. Der Text sagt: Ohne Typangabe bekommt die Variable den Standardtyp des Literals, für ein Gleitkomma-Literal `float64`, für ein Integer-Literal `int`. Alle drei Variablen haben den Typ `float64`, nach `x := 7` hätte `x` den Typ `int`. `10E5` bedeutet 10 · 10^5 = 1.000.000, ab einer Million gibt `fmt.Println` eine Gleitkommazahl mit Exponent aus, `1e+06` bedeutet 1 · 10^6.
- Danach ein Satz: Wie der Exponent das Komma verschiebt, lässt sich in Schritt 2 ausprobieren. Seit 2026-11-17 hat Schritt 1 kein eigenes „Ausprobieren“, Thomas' Wort: Das Verschieben gehört zu Mantisse und Exponent.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit drei Fragen: Welchen Wert hat `4.2e-3`? Welches von `100`, `100.` und `1e2` ist kein Gleitkomma-Literal? Welchen Typ haben `x` und `y` nach `x := 7` und `y := 7.0`? Die Auflösungen: 0,0042, `100` sowie `int` und `float64`.

### Handgriffe

- In diesem Schritt lässt sich nichts einstellen. Die Antworten in „Teste dich“ aufklappen.

### Abschnitte des Kurstexts

- 4.4.1

## Schritt 2: Mantisse und Exponent im Dezimalsystem

Reiter: dezimal

### Aufbau der Darstellung

- Der Schritt hat zwei Demos, jede vor ihrer Unterweisung und jede mit einer kurzen Einleitung: zuerst „Ausprobieren: das Komma gleiten lassen“, dann „Mantisse und Exponent“, dann „Ausprobieren: eine Zahl mit vier Ziffern darstellen“, dann „Endlich viele Stellen“, zuletzt „Teste dich“.
- Unter „Ausprobieren: das Komma gleiten lassen“ stehen eine Auswahl „Mantisse“ mit 1,234, 3,14, 2,5 und 1 und ein Regler „Exponent“ von −6 bis 6. Zu Beginn: 1,234, Exponent 3. Darunter steht die Gleichung, zum Beispiel „1,234 · 10^3 = 1234“, dann eine Zeile mit den Ziffern und dem blau markierten Komma, darunter, um wie viele Stellen das Komma gewandert ist, und die gleiche Zahl als Gleitkomma-Literal in Go, etwa `1.234e3`. Schwarze Ziffern stammen aus der Mantisse, graue Nullen füllen freie Stellen auf. Diese Demo kennt keine Grenze von vier Ziffern, sie verschiebt nur das Komma. Bis 2026-11-16 stand sie als „den Punkt verschieben“ in Schritt 1.
- „Mantisse und Exponent“: 123,4 = 1,234 · 10^2. Die Ziffernfolge 1,234 heißt Mantisse, die Hochzahl 2 Exponent. Fett in einem gelben Kasten steht: „Vor dem Komma der Mantisse steht genau eine Ziffer, die nicht 0 ist.“ Thomas am 2026-11-16: Der Satz erläutert, warum Rundungsfehler entstehen. Der Exponent gibt an, um wie viele Stellen das Komma wandert, ein positiver nach rechts, ein negativer nach links. Mit dem Exponenten 3 wird aus derselben Mantisse 1234, mit −1 wird 0,1234. Das Komma gleitet mit dem Exponenten, daher der Name Gleitkommazahl. Die Null ist eine Ausnahme.
- Unter „Ausprobieren: eine Zahl mit vier Ziffern darstellen“ stehen ein Eingabefeld „Zahl“ mit dem Knopf „darstellen“ und fünf Knöpfe 123,4, 0,025, 12345, 2/3 und 0,1. Zu Beginn ist 123,4 dargestellt. Darunter stehen nebeneinander das Vorzeichen als Knopf, die Mantisse als vier Ziffern mit einem Komma nach der ersten und der Wertigkeit 1, 1/10, 1/100, 1/1000 über jeder Ziffer, und der Exponent in einem blauen Feld zwischen den Knöpfen − und +. Eine Ziffer ungleich 0 ist grün hinterlegt. Darunter steht die Rechnung, etwa „Mantisse: 1 + 2/10 + 3/100 + 4/1000 = 1,234“ und „Wert: 1,234 · 10^2 =“. Der Wert selbst, hier 123,4, steht in einer eigenen Zeile groß und fett in einem Rahmen. Ein Kasten nennt: Eingegeben, Mit vier Ziffern, Darstellungsfehler als Differenz mit ungefährer Prozentzahl, Abstand zur nächstgrößeren Zahl. Die Seite rechnet hier mit Brüchen, ohne binäre Rundung.
- „Endlich viele Stellen“, Thomas' Wortlaut: Die Mantisse wird im Rechner nur durch endlich viele Stellen dargestellt. Im Beispiel 4 Stellen für die Mantisse, der Exponent läuft von −6 bis 6. Überzählige Ziffern fallen weg: Aus 12345 wird 1,234 · 10^4 = 12340. Durch den Wegfall der fünften Ziffer entsteht ein Darstellungsfehler. Danach: Die letzte Ziffer hat die Wertigkeit 1/1000, zwei benachbarte Zahlen mit vier Ziffern liegen 1/1000 · 10^Exponent auseinander, beim Exponenten 4 also 10.
- Am Ende steht der blaue Kasten „Teste dich“ mit zwei Fragen: Wie lautet 0,025 mit Mantisse und Exponent? Welche Zahl ergibt sich mit vier Ziffern aus 98765, und wie groß ist der Darstellungsfehler? Die Auflösungen: 2,5 · 10^−2, mit vier Ziffern 2,500 · 10^−2, aus 2,5 wird 0,025, wenn das Komma um zwei Stellen nach links wandert; 98760 mit dem Darstellungsfehler 5.

### Handgriffe

- Im ersten „Ausprobieren“ eine der vier Mantissen und den Exponenten von −6 bis 6 wählen.
- Eine Zahl eintragen, auch als Bruch wie 2/3, und „darstellen“ wählen oder einen der fünf Knöpfe.
- Eine Ziffer anklicken zählt sie um 1 weiter, nach der 9 folgt die 0, bei der ersten Ziffer die 1.
- Das Vorzeichen umschalten, den Exponenten mit − und + von −6 bis 6 ändern. Die Null ist eine Ausnahme, bei ihr ändern nur die erste Ziffer und das Eingabefeld etwas.

### Abschnitte des Kurstexts

- 4.4.2

## Schritt 3: Mantisse und Exponent im Binärsystem

Reiter: speichern

### Aufbau der Darstellung

- Zuerst steht „Ausprobieren: eine Zahl mit 8 Bit Mantisse speichern“ mit einer kurzen Einleitung, dann die Unterweisung mit „Mantisse und Exponent“, „Endlich viele Stellen“ und „Vorzeichen und Exponent im Speicher“, zuletzt „Teste dich“.
- Unter „Ausprobieren: eine Zahl mit 8 Bit Mantisse speichern“ stehen ein Eingabefeld „Zahl“ mit dem Knopf „speichern“ und fünf Knöpfe 2/3, 0,67, 0,1, 0,5 und 100,3. Zu Beginn ist 0,67 gespeichert.
- Darunter stehen nebeneinander, wie bei `float32`: das Vorzeichenbit als Knopf mit 0 oder 1 und darunter + oder −; die 8 Exponent-Bits mit den Wertigkeiten 128 bis 1, darunter in einem blauen Feld zwischen den Knöpfen − und + die Rechnung wie „126 − 127 = −1“ (bei der Null „Sonderfall Null“ und 00000000); die Mantisse als acht Bits mit der Wertigkeit 1, 1/2 … 1/128 über jedem Bit und einem Komma nach dem ersten. Ein Bit auf 1 ist grün hinterlegt. Auf schmalem Bildschirm bricht jede Gruppe für sich um.
- Unter den Bits steht die Rechnung: die Wertigkeiten der Bits auf 1 und ihre Summe, dann „Wert: Mantisse · 2^Exponent =“. Der Wert selbst steht in einer eigenen Zeile groß und fett in einem Rahmen.
- Ein Kasten nennt: Eingegeben, Gespeichert, Darstellungsfehler mit Prozent der Eingabe, Abstand zur nächstgrößeren Zahl.
- „Mantisse und Exponent“: Im Speicher steht die Zahl im Binärsystem, das Prinzip ist das gleiche wie im Dezimalsystem, mit Zweierpotenzen. Das Bitmuster hat Vorzeichen, Mantisse und Exponent. Wie im Dezimalsystem steht vor dem Komma genau eine Ziffer ungleich 0, im Binärsystem immer eine 1: Die Mantisse hat die Form 1,…, die Bits nach dem Komma haben die Wertigkeiten 1/2, 1/4, 1/8, ihr Wert ist mindestens 1 und kleiner als 2. Fett in einem gelben Kasten: „Vor dem Komma der Mantisse steht genau eine Ziffer, die nicht 0 ist. Im Binärsystem ist das immer eine 1.“ Der Wert ist Mantisse · 2^Exponent. Der Exponent gibt an, um wie viele Stellen das Komma der Binärzahl wandert, ein positiver nach rechts, ein negativer nach links. Beispiel: 1,1 mit dem Wert 3/2 und dem Exponenten 2 ergibt 3/2 · 2^2 = 6, das Komma wandert zwei Stellen nach rechts, aus 1,1 wird 110. Die Null ist eine Ausnahme.
- „Endlich viele Stellen“, seit 2026-11-17 kürzer, Thomas' Wort: Auch im Binärsystem hat die Mantisse nur endlich viele Stellen. Die Lektion zeigt das an einem Modell mit 8 Bit Mantisse, die 1 vor dem Komma und 7 Bit danach. `float32` hat 23 Bit nach dem Komma, `float64` 52 Bit. Einen Typ wie das Modell gibt es in Go nicht, er hat bewusst so wenige Stellen, damit man die Lücken sieht. Fällt eine Zahl in eine Lücke, entsteht wie im Dezimalsystem ein Darstellungsfehler. Das Modell schneidet ab wie der Kurstext, Go rundet zur nächsten darstellbaren Zahl. Zwei benachbarte Zahlen liegen 1/128 · 2^Exponent auseinander, denn das letzte Bit hat die Wertigkeit 1/128. Die 1 vor dem Komma speichern `float32` und `float64` nicht mit, weil sie immer dort steht (bei IEEE 754 das „hidden bit“ normalisierter Zahlen). Die Demo zeigt sie trotzdem. Vorzeichen und Exponent speichert das Modell wie `float32`, mit dem Exponenten von −126 bis 127, das erklärt der nächste Abschnitt.
- „Vorzeichen und Exponent im Speicher“: Vorzeichen, Exponent und Mantisse belegen eigene Bits wie bei `float32`. Vorn das Vorzeichenbit, 0 für Plus, 1 für Minus. Danach der Exponent mit 8 Bit, gespeichert als Exponent plus 127: −4 wird 123 = 01111011, beim Lesen 123 − 127 = −4. Die Bitmuster 00000000 und 11111111 des Exponenten sind für Sonderfälle reserviert, etwa die Null und `+Inf` aus Schritt 7, deshalb −126 bis 127. Ein gelber Kasten mit Thomas' Wortlaut: Insgesamt kennt der Rechner drei Arten, negative Zahlen zu speichern: 1. Zweierkomplement bei den Ganzzahlen (`int8`, `int32` …), mit dem Zahlenkreis aus der Lektion zu den Ganzzahlen. 2. Vorzeichenbit und Betrag bei der Mantisse einer Gleitkommazahl: Ein eigenes Bit vorn sagt + oder −, die Mantisse selbst ist immer positiv. 3. Verschiebung beim Exponenten einer Gleitkommazahl: Gespeichert wird der Exponent plus 127 (bei `float32`), ohne eigenes Vorzeichenbit. Darunter: Gleitkommazahlen speichern ihr Vorzeichen also anders als Ganzzahlen. Das Zweierkomplement erklärt Schritt 2 der Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“, den Zahlenkreis zeigt dort Schritt 3, beide mit Link.
- Am Ende steht der blaue Kasten „Teste dich“ mit drei Fragen: Welchen Wert hat die Mantisse 1,1000000 mit dem Exponenten 1? Wie weit liegen zwei benachbarte darstellbare Zahlen mit dem Exponenten 2 auseinander? Welches Bitmuster steht für den Exponenten 3? Die Auflösungen: 3/2 · 2^1 = 3, 1/128 · 2^2 = 1/32 = 0,03125 und 3 + 127 = 130 = 10000010.

### Handgriffe

- Eine Zahl eintragen, auch als Bruch wie 2/3, und „speichern“ wählen oder einen der fünf Knöpfe.
- Ein Bit der Mantisse nach dem Komma umschalten. Die 1 vor dem Komma lässt sich nicht umschalten.
- Das Vorzeichenbit umschalten, den Exponenten mit − und + von −126 bis 127 ändern. Die Exponent-Bits selbst lassen sich nicht anklicken. Eingaben wie 1e30 sind möglich, sehr große und sehr kleine Werte zeigt die Seite gerundet als „ca. 9,953038 · 10²⁹“.
- Gerechnet wird in diesem Schritt nicht, das zeigt Schritt 4.

### Abschnitte des Kurstexts

- 4.4.2
- 4.4.3

## Schritt 4: Im Modell rechnen

Reiter: modellrechnen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: im Modell rechnen“ mit einer kurzen Einleitung. Darunter stehen vier Knöpfe: 0,67 − 2/3, 0,67 + 2/3, 3 · 2/3 und 100 + 0,2. Zu Beginn ist 0,67 − 2/3 gewählt. Eine Tabelle hat die Spalten „Dezimalsystem“, „Im Rechner (Modell)“ und „Fehler“ und die Zeilen „Erste Zahl“, „Zweite Zahl“ und „Ergebnis“. Links steht die Zahl im Dezimalsystem, bei einem Bruch wie 2/3 mit ihrem Dezimalwert, in der Zeile „Ergebnis“ das korrekte Ergebnis. In der Mitte stehen Mantisse und Exponent im Modell und der gespeicherte Wert, in der Zeile „Ergebnis“ das Ergebnis im Modell. Rechts steht der Fehler als Differenz und ungefähr in Prozent, etwa „0,67 − 0,66796875 = 0,00203125, ca. 0,3 %“. Die Zeile „Ergebnis“ ist gelb, bei einem Fehler von 1 Prozent und mehr rot hinterlegt. Die Seite rechnet Dezimalwerte und Fehler mit Brüchen. Ein Wert, der nicht abbricht, endet nach sieben gültigen Ziffern mit „…“.
- Die Werte der vier Rechnungen, mit Brüchen nachgerechnet: 0,67 − 2/3: gespeichert 0,66796875 = 1,0101011 · 2^−1 und 0,6640625 = 1,0101010 · 2^−1, Ergebnis im Modell 0,00390625 = 1,0000000 · 2^−8, korrekt 0,00333…, Fehler 0,000572916…, ca. 17 %. 0,67 + 2/3: Ergebnis im Modell 1,328125 = 1,0101010 · 2^0, korrekt 1,33666…, Fehler 0,008541666…, ca. 0,6 %. 3 · 2/3: 3 ist genau darstellbar, Ergebnis im Modell 1,9921875 = 1,1111111 · 2^0, korrekt 2, Fehler 0,0078125, ca. 0,4 %. 100 + 0,2: 0,2 ist als 0,19921875 gespeichert, Ergebnis im Modell 100, korrekt 100,2, Fehler 0,2, ca. 0,2 %. Ein Kasten darunter beurteilt die Rechnung.
- Nach der Demo unter „Fehler beim Rechnen“: Der Text sagt: Ein Programm rechnet mit den gespeicherten Werten, nicht mit den eingegebenen Zahlen. Beim Speichern des Ergebnisses entsteht ein neuer Darstellungsfehler. Das Modell ist dasselbe wie in Schritt 3.
- Eine Liste nennt drei Fälle: Subtrahiert man zwei fast gleich große Zahlen, heben sich die vorderen Stellen auf, übrig bleibt vor allem der Fehler. Ist eine kleine Zahl kleiner als die Lücke beim Exponenten der großen Zahl, fällt sie beim Addieren ganz weg. Beim Vervielfachen wird der Darstellungsfehler mit vervielfacht, deshalb ergibt 3 · 2/3 im Modell nicht genau 2.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Was ergibt im Modell 3 · 1/3? Was ergibt im Modell 200 + 0,5? Die Auflösungen: 0,99609375, das korrekte Ergebnis 1 erreicht das Modell nicht (1/3 ist als 1,0101010 · 2^−2 = 0,33203125 gespeichert, 0,99609375 = 1,1111111 · 2^−1) und 200 (200 hat den Exponenten 7, dort liegen zwei darstellbare Zahlen 1/128 · 2^7 = 1 auseinander).

### Handgriffe

- Eine der vier Rechnungen wählen. Andere Rechnungen, eigene Zahlen und eine Division gibt es in diesem Schritt nicht. Eine eigene Zahl lässt sich in Schritt 3 speichern.

### Abschnitte des Kurstexts

- 4.4.3
- 4.4.4

## Schritt 5: float32 und float64

Reiter: typen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Wert in zwei Typen“ mit einer kurzen Einleitung. Darunter stehen drei Knöpfe mit Literalen: `3.14159265358979`, `123456.789` und `0.1`. Eine Tabelle zeigt für `var x float32 = …` und `var x float64 = …`, was `fmt.Println` ausgibt und welcher Wert gespeichert ist, auf 20 Nachkommastellen. Ein Kasten darunter erklärt den Unterschied.
- Nach der Demo unter „Zwei Typen“: Eine Tabelle zeigt `float32` mit 32 Bit, 1 Bit Vorzeichen, 8 Bit Exponent, 23 Bit Mantisse, etwa 7 Dezimalziffern, `float64` mit 64 Bit, 1, 11 und 52 Bit, etwa 16 Dezimalziffern, und gelb das Modell aus Schritt 3 mit 8 Bit Exponent von −126 bis 127, 1 Bit vor dem Komma und 7 Bit danach und etwa 2 Dezimalziffern. Darunter: Die Spalte „Mantisse“ zählt bei `float32` und `float64` nur die Bits nach dem Komma, die 1 vor dem Komma speichern beide Typen nicht, das Modell zeigt sie als eigenes Bit.
- Der Text empfiehlt `float64`, weil bei `float32` Rundungsfehler schnell anwachsen. Als eigene Aussage, nicht als Folge daraus: Ein Gleitkomma-Literal ohne Typangabe hat in Go den Typ `float64`, Beispiel `r := 2.5`. `fmt.Println` gibt so viele Ziffern aus, wie nötig sind, um den gespeicherten Wert in seinem Typ eindeutig zu bestimmen.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage: Was gibt `fmt.Println(x)` für `x` vom Typ `float32` mit dem Wert `2.718281828` aus? Die Auflösung: `2.7182817`.

### Handgriffe

- Eines der drei Literale wählen. Andere Werte lassen sich nicht einstellen.

### Abschnitte des Kurstexts

- 4.4.2

## Schritt 6: Operatoren

Reiter: rechnen

Bis 2026-11-16 hieß der Reiter „6 Rechnen“, Thomas' Wort am 2026-11-17: Der Schritt handelt von den Operatoren. Der Anker `rechnen` bleibt.

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: welche Rechnung übersetzt Go?“ mit einer kurzen Einleitung. Darunter stehen sieben Knöpfe für die Rechnung von `y`: `x / 2`, `x - 0.5`, `x * 1.5`, `7.0 / 2`, `7 / 2`, `x % 2`, `x * n`. Darunter steht das Programm: `var x float64 = 7`, wenn nötig `var n int = 2`, `var y float64 = …` und `fmt.Println(y)`. Darunter ein Kasten mit der Ausgabe von Go oder, rot umrandet, der Meldung von Go, und einem erklärenden Satz.
- Nach der Demo unter „Die vier Operatoren“: Der Text erklärt: Es gibt `+`, `-`, `*` und `/`, die Division liefert Nachkommastellen. Den Operator `%` gibt es nur für ganze Zahlen. Die Operanden müssen denselben Typ haben; ein ganzzahliges Literal wie `2` passt Go an `float64` an, eine Variable vom Typ `int` nicht. Wie man sie umwandelt, zeigt die Lektion „Typkonvertierung in Go“, mit Link. `var y float64 = 7 / 2` ergibt 3, weil Go zuerst mit ganzen Zahlen rechnet.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit drei Fragen zu `m` vom Typ `float64` mit dem Wert 9 und `k` vom Typ `int` mit dem Wert 4: Was ergibt `m / 4`? Übersetzt Go `m / k`? Welchen Wert hat `z` nach `var z float64 = 9 / 4`? Die Auflösungen: 2.25, nein, 2.

### Handgriffe

- Eine der sieben Rechnungen wählen. Das Programm lässt sich hier nicht ändern.

### Abschnitte des Kurstexts

- 4.1
- 4.3.7.1
- 4.7

## Schritt 7: Grenzen

Reiter: grenzen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: a + b mit c vergleichen“ mit einer kurzen Einleitung. Darunter stehen drei Eingabefelder a, b und c, zu Beginn 0.1, 0.2 und 0.3, und der Knopf „vergleichen“. Eine Tabelle zeigt die gespeicherten Werte von a, b, a + b (gelb) und c auf 22 Ziffern. Darunter steht das Programm mit den Ausgaben von `fmt.Println(a + b)`, `fmt.Println(a+b == c)` und, nach der Zeile `var d float64 = a + b - c`, `fmt.Println(d < 1e-9 && d > -1e-9)` hinter `//`.
- Nach der Demo unter „Näherungen“: Der Text erklärt: 0,1 ist im Binärsystem ein unendlicher periodischer Bruch, auch `float64` speichert nur eine Näherung. Mit `a` = 0.1 und `b` = 0.2 vom Typ `float64` ergibt `a + b` den Wert 0.30000000000000004.
- Der Teil „Vergleich mit Toleranz“: `==` vergleicht genau, `a + b == 0.3` liefert `false`. Stattdessen |a + b − 0,3| < ε, in Go zuerst `var d float64 = a + b - 0.3`, dann `d < 1e-9 && d > -1e-9`: Der Betrag von d ist kleiner als ε, wenn d zwischen −ε und ε liegt. Der Operator `&&` stammt aus der Lektion „Wahrheitswerte“, mit Link.
- Ein gelber Kasten sagt: `0.1 + 0.2 == 0.3` nur mit Literalen liefert `true`, weil Go Ausdrücke aus Konstanten beim Übersetzen genau ausrechnet.
- Der Teil „Zu groß und zu klein“: Überlauf ergibt `+Inf`, Unterlauf ergibt 0, mit einem festen Programm: `1e308 * 10` ergibt `+Inf`, `1e-300 / 1e100` ergibt `0`.
- Der Teil „Wann eine Rechnung aufhören soll“: Ein Unterlauf kommt auch in richtigen Programmen vor, wenn ein Programm einen Wert immer weiter verkleinert und erst bei einer zu kleinen Schranke oder bei 0 aufhört. Die Schranke soll zur Aufgabe passen und sicher darstellbar sein. Ein Satz nennt das Beispiel des Kurstexts mit der Steigung einer Funktion und einer sehr kleinen Zahl ε. Ein festes Programm zeigt: Mit `h` gleich `1e-20` ist `h > 0` wahr und `1+h == 1` ebenfalls wahr. Eine kleinere Schranke liefert deshalb nicht von selbst ein genaueres Ergebnis.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen zu `a` mit dem Wert 0.1: Was gibt `fmt.Println(a*3 == 0.3)` aus? Und was gibt `fmt.Println(d < 1e-9 && d > -1e-9)` aus, wenn `d` den Wert von `a*3 - 0.3` hat? Die Auflösungen: `false` und `true`.

### Handgriffe

- Drei Zahlen mit Punkt eintragen, Betrag bis 10^15, und „vergleichen“ wählen oder die Eingabetaste drücken. Die Seite prüft immer a + b gegen c.
- Im Programm schreibt die Seite Werte wie `fmt.Println` in Go: ab einem Betrag von 1000000 und unter 0.0001 in Exponentenschreibweise, zum Beispiel `1e+06` und `1e-05`.

### Abschnitte des Kurstexts

- 4.4.4
- 4.4.5

## Schritt 8: Ausgabe

Reiter: ausgabe

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Wert, viele Formate“ mit einer kurzen Einleitung. Darunter sagt ein Satz, dass der erste Wert die Kreiszahl π ist, auf fünf Nachkommastellen gerundet, als Konstante `const pi = 3.14159`. Eine Konstante hat einen festen Wert, den das Programm nicht ändern kann.
- Darunter stehen vier Zeilen mit Knöpfen: Wert von x (`pi`, im Programm `const pi = 3.14159` und `var x float64 = pi`; `1234.5678`, `2`, `a + b`; bei `a + b` stehen im Programm die Zeilen `var a float64 = 0.1`, `var b float64 = 0.2` und `var x float64 = a + b`, denn nur mit Variablen ergibt sich 0.30000000000000004), Verb (`%f`, `%v`), Mindestbreite (ohne, 8, 12) und Genauigkeit (ohne, .0, .2, .3). Bei `%v` sind die Knöpfe der Genauigkeit gesperrt. Zu Beginn: `pi` mit `%8.3f`.
- Darunter steht das Programm mit `fmt.Printf` und die Ausgabe von Go auf dunklem Grund, die Ausgabe grau hinterlegt, so dass Leerzeichen links zu sehen sind. Ein Kasten beschreibt das Format und zählt die Zeichen.
- Ein Link führt zur Lektion „Formatierte Ausgabe mit fmt.Printf“.
- Nach der Demo unter „Die Verben“: Eine Liste erklärt vier Formate: `%v` im Standardformat, 2.0 erscheint als `2`; `%f` mit sechs Nachkommastellen; `%.2f` mit der Genauigkeit 2, die letzte Stelle gerundet; `%8.3f` mit der Mindestbreite 8, links mit Leerzeichen aufgefüllt.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage: Was gibt `fmt.Printf("%.1f|%7.3f|\n", w, w)` mit `w` = 2.71828 aus? Die Auflösung: `2.7|  2.718|`.

### Handgriffe

- Wert, Verb, Mindestbreite und Genauigkeit wählen. Andere Formate lassen sich nicht einstellen.

### Abschnitte des Kurstexts

- 4.2.1

## Schritt 9: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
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

## Schritt 10: Selbst ausprobieren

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
- Unter „Nächste Schritte“ stehen, jeweils mit Link: die nächste Lektion „Strings“, die Lektion „Formatierte Ausgabe mit fmt.Printf“ zum Nachschlagen und das Quiz „float32 und float64“.
- In Kapitel 5 berechnet das Programm „Kreis“ in der Lektion „Die for-Anweisung mit for-Klausel“ Fläche und Umfang für die Radien 1 bis 10 als Tabelle, mit Link.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.4
- 4.2.1

## Schritt 11: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion Abschnitt 4.4 folgt und Stoff aus anderen Abschnitten aufnimmt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 2.3, Seiten 10–11, 3.3.3, Seiten 29–30, 4.4.2, Seiten 86–87. Unter „Warum Gleitkommazahlen?“ stammen aus dem Kurstext: sehr große und sehr kleine Beträge (4.4.2, Seite 86), wachsende Rundungsfehler (4.4.3, Seiten 87–88) und der Vergleich über den Abstand (4.4.4, Seiten 90–91). Die Beispiele Lichtgeschwindigkeit, Nanosekunde und 1000-mal 0.1 ergänzt die Lektion.
  - 1 Literale: 4.4.1, Seiten 85–86.
  - 2 Mantisse und Exponent im Dezimalsystem: 4.4.2, Seiten 86–87. Die Beispiele 123,4 und 12345, die Demo mit vier Ziffern und die Exponenten von −6 bis 6 ergänzt die Lektion.
  - 3 Mantisse und Exponent im Binärsystem: 4.4.2, Seiten 86–87, und 4.4.3, Seiten 87–90. Das Modell mit 8 Bit, 2/3, 0,67 und der Abstand 1/256 stammen aus dem Kurstext. Der Kurstext normiert binär auf 0,1… (2/3 als 0,10101010 · 2^0, 0,67 als 0,10101011 · 2^0), die Lektion wie im Dezimalsystem und wie `float64` auf 1,… (1,0101010 · 2^−1 und 1,0101011 · 2^−1); Werte und Fehler sind gleich, der Exponent ist um 1 kleiner.
  - 4 Im Modell rechnen: 4.4.3, Seiten 87–90, und 4.4.4, Seiten 90–91. Die Rechnungen 0,67 − 2/3 und 0,67 + 2/3 stammen aus 4.4.3, die Rechnung 3 · 2/3 aus 4.4.4. Nur 100 + 0,2 ergänzt die Lektion.
  - 5 float32 und float64: 4.4.2, Seiten 86–87. Dass `r := 2.5` den Typ `float64` ergibt, steht erst in 5.1.
  - 6 Operatoren: 4.1, Seiten 45–47, Tabelle 4.1 und Typanpassung; 4.3.7.1, Seiten 69–71; 4.7, Seiten 109–111.
  - 7 Grenzen: 4.4.4, Seiten 90–91, und 4.4.5, Seiten 91–92. 0.1 + 0.2, die Prüfung des Betrags mit `&&`, `+Inf` und der Hinweis zu Konstanten ergänzt die Lektion.
  - 8 Ausgabe: 4.2.1, Seiten 54–57. Im Kurstext an `%7.2f` gezeigt. Dazu 4.1.2, Seite 52, für `const`. Die Konstante `pi` mit dem Wert 3.14159 ergänzt die Lektion.
  - 9 Quiz und 10 Selbst ausprobieren: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.4 Typen und Konversionen mit der Lektion „Typkonvertierung in Go“, 4.2 `fmt.Printf` mit der Lektion „Formatierte Ausgabe mit fmt.Printf“, 5.1 `float64` als Standardtyp.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.4.1
- 4.4.2
- 4.4.3
- 4.4.4
- 4.4.5
