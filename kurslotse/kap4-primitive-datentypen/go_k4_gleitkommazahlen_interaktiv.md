# Gleitkommazahlen in Go

Die Seite nimmt zusammen, was der Kurstext zu Gleitkommazahlen sagt, und ergänzt es um das Rechnen mit Gleitkommazahlen und ihre Ausgabe. Schritt 1 zeigt Gleitkomma-Literale wie `3.14` und `1e3` und ihren Typ `float64`. Schritt 2 zeigt Mantisse und Exponent im Dezimalsystem an Ziffernfolge und Zehnerpotenz. Schritt 3 zeigt mit vier Ziffern, warum Gleitkommazahlen Fehler erzeugen. Schritt 4 zeigt das gleiche Prinzip im Binärsystem an einem Modell mit 8 Bit Mantisse, Schritt 5 die Fehler, die dort entstehen. Schritt 6 erklärt, warum 0,1 + 0,2 nicht 0,3 ergibt und wie Fehler beim Rechnen wachsen. Schritt 7 vergleicht `float32` und `float64`. Schritt 8 zeigt die Operatoren, dass es `%` nur für ganze Zahlen gibt und dass Go `float64` und `int` nicht mischt. Schritt 9 zeigt, warum 0.1 + 0.2 nicht 0.3 ergibt, den Vergleich mit Toleranz, Überlauf und Unterlauf. Schritt 10 zeigt die Ausgabe mit `%v`, `%f`, `%.2f` und `%8.3f`, Schritt 11 ein Quiz mit sechs Fragen, Schritt 12 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 4.4 des Kurstexts mit 4.4.1 bis 4.4.5, dazu 4.1 für die Operatoren und 4.2.1 für die Ausgabe.

Die Seite hat fünfzehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 12 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Seit 2026-11-16 hat das Dezimalsystem mit Schritt 2 einen eigenen Reiter (Anker `dezimal`), das Binärsystem folgt als Schritt 4 (Anker `binaer`) und Schritt 5 (Anker `speichern`), Thomas' Wort: „im Prinzip parallel zum Dezimalsystem“. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Eine Gleitkommazahl ist eine Näherung einer reellen Zahl mit endlich vielen Stellen. Go hat dafür die Typen `float32` und `float64`. Der Kurstext empfiehlt `float64` für die Praxis.
- Im Speicher besteht eine Gleitkommazahl aus Vorzeichen, Mantisse und Exponent. Die Mantisse ist eine Binärzahl mit genau einer 1 vor dem Komma, also der Form 1,…, wie im Dezimalsystem eine Ziffer ungleich 0 vor dem Komma steht. Ihr Wert ist mindestens 1 und kleiner als 2. Thomas am 2026-11-16: „Wir sagen, die Mantisse ist immer mit führender 1, und dann zeigen wir 0,1. Warum?“ Seitdem normiert die ganze Lektion so. Der Kurstext normiert in 4.4.2 binär auf 0,1…; das sagt die Seite nur im Reiter „Bezug zum Kurstext“. Der Wert der Zahl ist Mantisse · 2^Exponent. Die Null ist eine Ausnahme.
- Das Modell der Seite hat 8 Bit Mantisse, 1 Bit vor dem Komma und 7 danach, Vorzeichen und Exponent speichert es wie `float32`: ein Vorzeichenbit vorn (0 für Plus, 1 für Minus) und 8 Exponent-Bits mit dem Exponenten plus 127, Exponenten von −126 bis 127 (Thomas am 2026-11-16, „Verschiebung um 127“). Einen solchen Typ gibt es in Go nicht, die Seite sagt das. Das Modell mit 8 Bit Mantisse und die Zahlen 2/3 und 0,67 stammen aus Abschnitt 4.4.3, Vorzeichenbit, Verschiebung um 127 und die Grenzen −126 bis 127 aus der Lektion. Das Modell schneidet überzählige Stellen ab wie die Beispiele im Kurstext, Go rundet zur nächsten darstellbaren Zahl.
- Die Unterweisung steht seit 2026-12-22 in kurzen Absätzen, je Sinneinheit einer, Schlüsselwörter sind fett, gleichartige Beispiele stehen als Liste. Anlass war Thomas' Wunsch nach einem flüssigeren Text an Schritt 1. Bis dahin stand jeder Satz in einer eigenen Zeile.
- Die Seite sagt „korrektes Ergebnis“, nie „wahres Ergebnis“, Thomas am 2026-11-16: „es gibt auch kein wahres Ergebnis, sondern korrekt“.
- Jeder Schritt 1 bis 10 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Ausnahme seit 2026-11-17: Schritt 1 hat kein „Ausprobieren“ und keine Demo, das Verschieben des Kommas steht in Schritt 2. Die Fragen in „Teste dich“ nehmen andere Werte als Unterweisung und Demo.
- Abschnitte des Kurstexts nennt die Seite nur im Reiter „Bezug zum Kurstext“.
- Nicht im Kurstext zu Kapitel 4 stehen: das Beispiel 0.1 + 0.2, die Rechnung 100 + 0,2 im Modell, der Wert `+Inf` bei einem Überlauf, dass `0.1 + 0.2 == 0.3` mit Literalen `true` ergibt, das Beispiel `var y float64 = 7 / 2` und die Programme der Seite. Der Kurstext schreibt den Vergleich als |a − b| < ε. Die Lektion verwendet das Paket `math` nicht, Thomas' Beschluss vom 2026-11-05: Den Betrag prüft sie mit `&&`, die Kreiszahl steht als `const pi = 3.14159` im Programm. Eine Konstante mit `const` zeigt der Kurstext in Abschnitt 4.1.2.
- Der Kurstext nennt für `fmt.Printf` die Verben `%d`, `%b`, `%o`, `%O`, `%x`, `%X`, `%f`, `%v` und `%q`. Die Seite verwendet für Gleitkommazahlen nur `%v` und `%f` mit Mindestbreite und Genauigkeit. `%e` und `%g` zeigt sie nicht.
- Auf der Seite läuft kein Go. Der Browser rechnet.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz sagt, dass die Lektion auf drei früheren aufbaut und der Student mit den Fragen prüft, ob er das Nötige daraus noch weiß.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - `fmt.Println(7 / 2)` gibt `3` aus, warum nicht 3,5? Die Division zweier ganzer Zahlen liefert eine ganze Zahl. Link auf die Lektion „Rechnen mit Ganzzahlen“.
  - Was geben `fmt.Println(7 > 3)` und `fmt.Println(7 == 3)` aus? `true` und `false`, vom Typ `bool`. `==` prüft, ob zwei Werte gleich sind. Link auf Schritt 2 der Lektion „Wahrheitswerte“.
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
- Unter „Wie die Lektion vorgeht“ steht der Aufbau: jedes Problem zuerst im Dezimalsystem, dann im Binärsystem. Fünf Punkte fassen die Schritte zusammen: Schreiben (1), Dezimalsystem (2 und 3), Binärsystem (4 bis 6), in Go anwenden (7 bis 10), Üben (11 und 12). Den Bezug zum Kurstext nennt der letzte Reiter, er zählt nicht als Schritt.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.3
- 3.3.3
- 4.4.2

## Schritt 1: Gleitkommazahlen schreiben

Reiter: literale

### Aufbau der Darstellung

- Unter „Ganze Zahl oder Gleitkommazahl?“ beginnt der Text mit einem Vergleich: Für Menschen macht es kaum einen Unterschied, ob sie `7` oder `7.0` schreiben, für den Computer schon. Beide haben denselben Zahlenwert, aber er speichert sie mit verschiedenen Bitmustern und rechnet mit verschiedenen Maschinenbefehlen. Viele imperative Programmiersprachen unterscheiden deshalb zwei Arten von Zahlen, zum Beispiel C, Java und Go. Eine Liste zeigt die Schreibweise in Go: `7` ist eine ganze Zahl, `7.0` wegen des Punkts eine Gleitkommazahl. Ein Wert, der direkt im Quelltext steht, heißt Literal. `7` ist ein Integer-Literal, `7.0` ein Gleitkomma-Literal. Im Deutschen trennt ein Komma die Nachkommastellen ab, in Go ein Punkt. Abgesetzt, größer und fett in einem grün umrandeten Kasten steht: „Aus 3,14 wird in Go `3.14`.“ (Kasten seit 2026-11-17, Reihenfolge wie im Satz davor seit 2026-12-22). Eine Null vor oder nach dem Punkt darf fehlen: `.25` bedeutet `0.25`, `867.` bedeutet `867.0`.
- Unter „Schreibweise mit Exponent“: Auch `1e3` ist ein Gleitkomma-Literal, obwohl es keinen Punkt enthält. Die `3` nach dem `e` heißt Exponent und gibt an, mit welcher Zehnerpotenz die Zahl davor multipliziert wird, `E` geht auch. Eine Liste zeigt `1e3` = 1000, `28.5e6` = 28 500 000 und `2.5e-2` = 0,025. Ein positiver Exponent verschiebt das Komma nach rechts, ein negativer nach links.
- Unter „Welchen Typ bekommt die Variable?“ steht ein Codeblock: `var a = 10E5           // ohne Typangabe`, `var b float64 = 2.5e-2`, `c := 3.14              // ohne Typangabe`, `fmt.Println(a, b, c)`. Darunter steht die Ausgabe von Go: `1e+06 0.025 3.14`. Der Text sagt: Ohne Typangabe bekommt die Variable den Standardtyp des Literals, für ein Gleitkomma-Literal `float64`, für ein Integer-Literal `int`. Alle drei Variablen haben den Typ `float64`: `a` und `c` aufgrund ihres Literals, `b` aufgrund der Typangabe. `10E5` bedeutet 10 · 10^5 = 1.000.000, ab einer Million gibt `fmt.Println` eine Gleitkommazahl mit Exponent aus, `1e+06` bedeutet 1 · 10^6.
- Danach ein Satz: Wie der Exponent das Komma verschiebt, lässt sich in Schritt 2 ausprobieren. Seit 2026-11-17 hat Schritt 1 kein eigenes „Ausprobieren“, Thomas' Wort: Das Verschieben gehört zu Mantisse und Exponent.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit drei Fragen: Welchen Wert hat `4.2e-3`? Welches von `100`, `100.` und `1e2` ist kein Gleitkomma-Literal? Welchen Typ haben `x` und `y` nach `x := 7` und `y := 7.0`? Die Auflösungen: 0,0042, `100` sowie `int` und `float64`.

### Handgriffe

- In diesem Schritt lässt sich nichts einstellen. Die Antworten in „Teste dich“ aufklappen.

### Abschnitte des Kurstexts

- 4.4.1

## Schritt 2: Mantisse und Exponent im Dezimalsystem

Reiter: dezimal

### Aufbau der Darstellung

- Am Anfang steht „Warum man Zahlen mit Exponent schreibt“ (Thomas am 2026-12-22): Ingenieure rechnen mit sehr großen und sehr kleinen Zahlen, dafür hat sich die Exponentenschreibweise bewährt. Beispiele: ein Widerstand mit 4 700 000 Ohm = 4,7 · 10^6 Ohm und ein Kondensator mit 0,000 000 047 Farad = 4,7 · 10^−8 Farad, gleiche Ziffernfolge, anderer Exponent. Der Computer speichert Gleitkommazahlen nach dem gleichen Prinzip im Binärsystem. Das Wort Mantisse fällt erst nach der ersten Demo, bis dahin heißt es Ziffernfolge.
- Danach folgen „Ausprobieren: das Komma gleiten lassen“, „Mantisse und Exponent“ und „Teste dich“.
- Unter „Ausprobieren: das Komma gleiten lassen“ stehen eine Auswahl „Ziffernfolge“ mit 1,234, 3,14, 2,5 und 1 und ein Regler „Exponent“ von −6 bis 6. Zu Beginn: 1,234, Exponent 3. Darunter steht die Gleichung, zum Beispiel „1,234 · 10^3 = 1234“, dann eine Zeile mit den Ziffern und dem blau markierten Komma, darunter, um wie viele Stellen das Komma gewandert ist, und die gleiche Zahl als Gleitkomma-Literal in Go, etwa `1.234e3`. Schwarze Ziffern stammen aus der Mantisse, graue Nullen füllen freie Stellen auf. Diese Demo kennt keine Grenze von vier Ziffern, sie verschiebt nur das Komma. Bis 2026-11-16 stand sie als „den Punkt verschieben“ in Schritt 1.
- „Mantisse und Exponent“: 123,4 = 1,234 · 10^2. Die Ziffernfolge 1,234 heißt Mantisse, die Hochzahl 2 Exponent. Man könnte auch 12,34 · 10^1 oder 0,1234 · 10^3 schreiben; damit jede Zahl nur eine Schreibweise hat, gilt eine Festlegung. Fett in einem gelben Kasten steht: „Vor dem Komma der Mantisse steht genau eine Ziffer, die nicht 0 ist.“ Thomas am 2026-11-16: Der Satz erläutert, warum Rundungsfehler entstehen. Der Exponent gibt an, um wie viele Stellen das Komma wandert, ein positiver nach rechts, ein negativer nach links. Mit dem Exponenten 3 wird aus derselben Mantisse 1234, mit −1 wird 0,1234. Das Komma gleitet mit dem Exponenten, daher der Name Gleitkommazahl. Die Null ist eine Ausnahme.
- Am Ende steht der blaue Kasten „Teste dich“ mit zwei Fragen: Wie lautet 0,025 mit Mantisse und Exponent? Welche Zahl ist 3,05 · 10^4? Die Auflösungen: 2,5 · 10^−2 und 30500.

### Handgriffe

- Im ersten „Ausprobieren“ eine der vier Ziffernfolgen und den Exponenten von −6 bis 6 wählen.

### Abschnitte des Kurstexts

- 4.4.2

## Schritt 3: Gleitkommazahlen erzeugen Fehler

Reiter: fehler

Seit 2026-12-22 ein eigener Reiter, Thomas' Wort: „Gleitkommazahlen erzeugen Fehler. Das warum kommt dann als erklärung“.

### Aufbau der Darstellung

- „Der Computer verrechnet sich“: Menschen rechnen 0,1 + 0,2 = 0,3. Ein festes Programm mit `a` = 0.1 und `b` = 0.2 vom Typ `float64` gibt für `a + b` den Wert 0.30000000000000004 aus. In Java und Python ergibt sich das Gleiche. Frage: Warum?
- „Ausprobieren: welche Ziffern verloren gehen“, neu seit 2026-12-22, Thomas' Einwand: Der Baukasten mit anklickbaren Ziffern, Vorzeichen und Exponent brachte an dieser Stelle nichts, und drei der fünf Zahlen passten genau. Text: Auf dem Papier kann man beliebig viele Ziffern schreiben, der Computer hat nur begrenzt viel Platz, in der Demo für vier Ziffern. Ein Eingabefeld „Zahl“ mit dem Knopf „speichern“ und vier Knöpfe 12345, 22122026, 3,14159 und 2/3. Der Student soll eine eigene Zahl eingeben, zum Beispiel das heutige Datum ohne Punkte. Zu Beginn: 12345.
- Darunter stehen drei Zeilen: „Deine Zahl“ mit den verlorenen Ziffern rot durchgestrichen, „Gespeichert“ und „Fehler“. Ein Satz sagt, ob Ziffern verloren gehen oder die Zahl genau passt. Bei 12345: 12340 und 5. Bei 22122026: 22120000 und 2026.
- „Warum der Fehler entsteht“: Die Mantisse hat in der Demo vier Stellen, überzählige Ziffern fallen weg. Das Modell schneidet ab, Go rundet, auch dabei gehen Ziffern verloren. Aus 12345 wird 1,234 · 10^4 = 12340, der Unterschied 5 heißt Darstellungsfehler. Zwischen 12340 und 12350 gibt es keine weitere Zahl mit vierstelliger Mantisse. Je größer die Zahl, desto größer kann der Fehler werden, beim Datum 22122026 beträgt er 2026. 123,4 passt genau.
- „Vom Darstellungsfehler zum Rechenfehler“: Der Computer rechnet mit der ungenauen Zahl weiter. Beispiel 3 · 2/3 mit vier Ziffern: aus 2/3 wird 0,6666, 3 · 0,6666 = 1,9998, mit vier Ziffern 1,999, korrekt ist 2. Wie die Fehler wachsen, zeigt Schritt 6.
- „Und 0,1 + 0,2?“: In der Demo passt 0,1 genau in vier Ziffern. Der Computer rechnet im Binärsystem, dort hat 0,1 unendlich viele Stellen. Das zeigt Schritt 5.
- „Teste dich“ mit zwei Fragen: Was wird mit vier Ziffern aus 98765, wie groß ist der Darstellungsfehler? Was ergibt 3 · 1/3 mit vier Ziffern? Die Auflösungen: 98760 mit dem Fehler 5 und 0,9999 statt 1.

### Handgriffe

- Eine Zahl eintragen, auch als Bruch wie 2/3, und „speichern“ wählen oder einen der vier Knöpfe.

### Abschnitte des Kurstexts

- 4.4.3

## Schritt 4: Mantisse und Exponent im Binärsystem

Reiter: binaer

Seit 2026-12-22 nur noch das Prinzip, die Fehler stehen in Schritt 5. Thomas' Wort: „mittendrin verlierst du mich“. Aufbau der Lektion: Prinzip und Fehler im Dezimalsystem (Schritt 2 und 3), das Gleiche im Binärsystem (Schritt 4 und 5), dann die Auflösung von 0,1 + 0,2 (Schritt 6).

### Aufbau der Darstellung

- „Das gleiche Prinzip“: Eine Tabelle stellt Dezimalsystem und Binärsystem gegenüber: Ziffern 0 bis 9 und 0 und 1, Exponent zur Basis 10 und 2, vor dem Komma eine Ziffer ungleich 0 und immer eine 1, Beispiele 1,234 · 10^3 = 1234 und 1,1 · 2^2 = 110, dezimal 6. Die Bits nach dem Komma haben die Wertigkeiten 1/2, 1/4, 1/8, die binäre Mantisse 1,1 hat den Wert 1,5.
- „Ausprobieren: eine Zahl aus Bits bauen“: das Modell mit 8 Bit Mantisse, einen solchen Typ gibt es in Go nicht. Zu Beginn steht die 6. Aufträge: den Exponenten um 1 erhöhen, der Wert verdoppelt sich; die Zahl 5 bauen, 1,01 · 2^2. Nebeneinander stehen Vorzeichen, die acht Bits der Mantisse mit ihren Wertigkeiten und der Exponent. Darunter die Rechnung und der Wert groß in einem Rahmen.
- „Teste dich“ mit zwei Fragen: Welchen Wert hat die binäre Mantisse 1,1 mit dem Exponenten 1? Wie lautet die Zahl 10 mit Mantisse und Exponent? Die Auflösungen: 3 und 1,01 · 2^3.
- Ein zugeklappter Kasten „Zum Vertiefen“ erklärt, wie `float32` Vorzeichen und Exponent speichert: eigene Bits, Vorzeichenbit 0 für Plus und 1 für Minus, Exponent plus 127, −4 wird 123 = 01111011, die 1 vor dem Komma wird nicht gespeichert, 00000000 und 11111111 stehen für Sonderfälle wie die Null und `+Inf` aus Schritt 9, der Exponent reicht von −126 bis 127. Dazu die drei Arten, negative Zahlen zu speichern: Zweierkomplement bei Ganzzahlen, Vorzeichenbit und Betrag bei der Mantisse, Verschiebung beim Exponenten, mit Links zur Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“.

### Handgriffe

- Ein Bit der Mantisse nach dem Komma, das Vorzeichen und den Exponenten von −10 bis 10 ändern. Die 1 vor dem Komma bleibt stehen. Eine Zahl eintippen kann man erst in Schritt 5.

### Abschnitte des Kurstexts

- 4.4.2

## Schritt 5: Fehler im Binärsystem

Reiter: speichern

### Aufbau der Darstellung

- „Ausprobieren: welche Bits verloren gehen“, gebaut wie die Demo in Schritt 3: Dort war Platz für vier Ziffern, im Modell ist Platz für acht Bits. Ein Eingabefeld „Zahl“ mit dem Knopf „speichern“ und vier Knöpfe 0,1, 0,2, 0,75 und 2/3. Zu Beginn: 0,1.
- Darunter vier Zeilen: Deine Zahl, Im Binärsystem mit den verlorenen Bits rot durchgestrichen, Gespeichert, Fehler. Bei 0,1: 1,1001100 bleibt, 11001100… geht verloren, mal 2^−4, gespeichert 0,099609375, Fehler 0,000390625. 0,75 passt genau.
- „Ausprobieren: warum 0,1 nie aufhört“: Die Demo rechnet 0,75 oder 0,1 ins Binärsystem um. Man verdoppelt die Zahl, die Ziffer vor dem Komma ist das nächste Bit, mit dem Rest nach dem Komma geht es weiter, bis er 0 ist. Beim Verdoppeln rückt das Komma im Binärsystem um eine Stelle nach rechts. Eine Tabelle zeigt je Klick eine Zeile mit Verdoppeln, Bit und Rest. Zu Beginn: 0,75 ohne Zeile. 0,75 ist nach zwei Bits fertig: 0,11. Bei 0,1 lauten die Reste 0,2, 0,4, 0,8, 0,6 und wieder 0,2, die Zeilen mit dem Rest 0,2 werden gelb. Die Bits 0011 wiederholen sich deshalb ohne Ende. Nach neun Bits endet die Demo.
- „Warum der Fehler entsteht“: 1/3 hat im Dezimalsystem unendlich viele Nachkommastellen, 0,1 im Binärsystem, die Bits wiederholen sich ohne Ende. Beide Demos zeigen dieselbe Zahl mit dem Komma an anderer Stelle: 0,000110011… und 1,10011… · 2^−4. Genau passen nur Zahlen, die sich aus Zweierpotenzen zusammensetzen lassen, etwa 0,75 = 1/2 + 1/4. Mehr Bits machen den Fehler kleiner, er verschwindet nicht, auch `float64` speichert 0,1 nur näherungsweise. Das Modell schneidet ab, Go rundet.
- „Teste dich“ mit zwei Fragen: Passt 0,375 genau? Wie weit liegen zwei benachbarte Zahlen mit dem Exponenten 2 auseinander? Die Auflösungen: ja, 1/4 + 1/8, und 1/128 · 2^2 = 1/32 = 0,03125.

### Handgriffe

- Eine Zahl eintragen, auch als Bruch wie 2/3, und „speichern“ wählen oder einen der vier Knöpfe. Die Bits lassen sich hier nicht anklicken.
- In der zweiten Demo 0,75 oder 0,1 wählen und „nächstes Bit“ anklicken. Ein erneuter Klick auf die Zahl beginnt von vorn.

### Abschnitte des Kurstexts

- 4.4.3

## Schritt 6: Warum 0,1 + 0,2 nicht 0,3 ergibt

Reiter: modellrechnen

### Aufbau der Darstellung

- „Eine Rechnung, zwei Systeme“, seit 2026-12-22 am Anfang: Eine Tabelle zeigt 0,1 + 0,2 im Dezimalsystem mit vier Ziffern (0,1, 0,2, Summe 0,3) und im Modell mit 8 Bit (0,099609375, 0,19921875, Summe 0,298828125). Im Dezimalsystem passen beide Zahlen genau, im Binärsystem sind sie schon beim Speichern ungenau, deshalb stimmt auch die Summe nicht. Eine zweite Tabelle zeigt die Werte in `float64`: 0,1 und 0,2 sind etwas zu groß gespeichert, die Summe wird gerundet und ergibt 0.30000000000000004441, 0,3 selbst ist als 0.29999999999999998890 etwas zu klein gespeichert. Die beiden Werte sind also verschieden. Im Modell mit 8 Bit ergeben Summe und 0,3 dagegen zufällig denselben Wert 0,298828125, das Modell zeigt nur das Prinzip. Das beantwortet die Frage aus Schritt 3.
- Danach „Ausprobieren: aus einem kleinen Fehler wird ein großer“. Ein einzelner Darstellungsfehler ist meist winzig, beim Rechnen kann er wachsen: Bei 0,67 − 2/3 sind beide Zahlen auf weniger als ein halbes Prozent genau gespeichert, das Ergebnis weicht um etwa 17 Prozent ab. Darunter stehen vier Knöpfe: 0,67 − 2/3, 0,67 + 2/3, 3 · 2/3 und 100 + 0,2. Zu Beginn ist 0,67 − 2/3 gewählt. Eine Tabelle hat die Spalten „Korrekt“, „Im Modell“ und „Fehler“ und die Zeilen „Erste Zahl“, „Zweite Zahl“ und „Ergebnis“. Links steht die Zahl im Dezimalsystem, bei einem Bruch wie 2/3 mit ihrem Dezimalwert, in der Zeile „Ergebnis“ das korrekte Ergebnis. In der Mitte stehen Mantisse und Exponent im Modell und der gespeicherte Wert, in der Zeile „Ergebnis“ das Ergebnis im Modell. Rechts steht der Fehler als Differenz und ungefähr in Prozent, etwa „0,67 − 0,66796875 = 0,00203125, ca. 0,3 %“. Die Zeile „Ergebnis“ ist gelb, bei einem Fehler von 1 Prozent und mehr rot hinterlegt. Die Seite rechnet Dezimalwerte und Fehler mit Brüchen. Ein Wert, der nicht abbricht, endet nach sieben gültigen Ziffern mit „…“.
- Die Werte der vier Rechnungen, mit Brüchen nachgerechnet: 0,67 − 2/3: gespeichert 0,66796875 = 1,0101011 · 2^−1 und 0,6640625 = 1,0101010 · 2^−1, Ergebnis im Modell 0,00390625 = 1,0000000 · 2^−8, korrekt 0,00333…, Fehler 0,000572916…, ca. 17 %. 0,67 + 2/3: Ergebnis im Modell 1,328125 = 1,0101010 · 2^0, korrekt 1,33666…, Fehler 0,008541666…, ca. 0,6 %. 3 · 2/3: 3 ist genau darstellbar, Ergebnis im Modell 1,9921875 = 1,1111111 · 2^0, korrekt 2, Fehler 0,0078125, ca. 0,4 %. 100 + 0,2: 0,2 ist als 0,19921875 gespeichert, Ergebnis im Modell 100, korrekt 100,2, Fehler 0,2, ca. 0,2 %. Ein Kasten darunter beurteilt die Rechnung.
- Nach der Demo unter „Fehler beim Rechnen“: Ein Programm rechnet mit den gespeicherten Werten, nicht mit den eingegebenen Zahlen. Deren Darstellungsfehler gehen in die Rechnung ein, beim Speichern des Ergebnisses kann ein weiterer hinzukommen. Das Modell ist dasselbe wie in Schritt 4.
- Eine Liste nennt drei Fälle: Subtrahiert man zwei fast gleich große Zahlen, heben sich die vorderen Stellen auf, übrig bleibt vor allem der Fehler. Ist eine kleine Zahl kleiner als die Lücke beim Exponenten der großen Zahl, kann sie beim Addieren ganz wegfallen, im Modell ergibt 100 + 0,2 wieder 100. Beim Vervielfachen wird der Darstellungsfehler mit vervielfacht, deshalb ergibt 3 · 2/3 im Modell nicht genau 2.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Was ergibt im Modell 3 · 1/3? Was ergibt im Modell 200 + 0,5? Die Auflösungen: 0,99609375, das korrekte Ergebnis 1 erreicht das Modell nicht (1/3 ist als 1,0101010 · 2^−2 = 0,33203125 gespeichert, 0,99609375 = 1,1111111 · 2^−1) und 200 (200 hat den Exponenten 7, dort liegen zwei darstellbare Zahlen 1/128 · 2^7 = 1 auseinander).

### Handgriffe

- Eine der vier Rechnungen wählen. Andere Rechnungen, eigene Zahlen und eine Division gibt es in diesem Schritt nicht. Eine eigene Zahl lässt sich in Schritt 4 speichern.

### Abschnitte des Kurstexts

- 4.4.3
- 4.4.4

## Schritt 7: float32 und float64

Reiter: typen

### Aufbau der Darstellung

- „Unendlich viele Stellen, endlich viel Speicher“, seit 2026-12-22 am Anfang, Thomas' Wort: In der Mathematik darf eine Zahl unendlich viele Stellen haben, der Computer speichert nur endlich viele. Ob es unendlich viele sind, hängt bei Brüchen auch vom Zahlensystem ab: 0,1 hat im Dezimalsystem eine Nachkommastelle, im Binärsystem unendlich viele. Wie viele Stellen Platz haben, legt der Typ fest: `float32` mit 4 Byte, `float64` mit 8 Byte. In C und Java heißen sie `float` und `double`.
- Danach „Ausprobieren: welcher Typ ist genauer?“. In den gespeicherten Werten sind alle Ziffern ab der ersten falschen rot. Darunter stehen drei Knöpfe mit Literalen: `3.14159265358979`, `123456.789` und `0.1`. Eine Tabelle zeigt für `var x float32 = …` und `var x float64 = …`, was `fmt.Println` ausgibt und welcher Wert gespeichert ist, auf 20 Nachkommastellen. Ein Kasten darunter erklärt den Unterschied.
- Nach der Demo unter „Wie sich die Typen unterscheiden“: Je mehr Bits die Mantisse hat, desto genauer lässt sich eine Zahl darstellen. Eine Tabelle zeigt `float32` mit 32 Bit, 1 Bit Vorzeichen, 8 Bit Exponent, 23 Bit Mantisse, etwa 7 Dezimalziffern, `float64` mit 64 Bit, 1, 11 und 52 Bit, etwa 16 Dezimalziffern. Darunter: Die Spalte „Mantisse“ zählt bei `float32` und `float64` nur die Bits nach dem Komma, die 1 vor dem Komma speichern beide Typen nicht.
- „Warum gibt es dann float32?“: drei Gründe. Geschichte: Speicher war knapp und teuer, schon C bot eine kleine und eine große Gleitkommazahl an, der Standard IEEE 754 legte beide Größen 1985 einheitlich fest. Speicherplatz: eine Million Zahlen belegen 4 oder 8 Megabyte. Geschwindigkeit: Bei großen Datenmengen lassen sich doppelt so viele `float32`-Werte auf einmal verarbeiten, bei einer einzelnen Rechnung bringt es kaum etwas. Einsatz heute: Große Sprachmodelle bestehen aus Milliarden von Zahlen und multiplizieren große Matrizen, dabei zählt Geschwindigkeit mehr als Genauigkeit, oft mit noch kleineren Typen mit 16 oder 8 Bit.
- „Welchen Typ nimmst du?“: im Kurs `float64`. Ohne Typangabe wählt Go `float64`, Beispiel `r := 2.5`.
- Ein zugeklappter Kasten „Zum Vertiefen“ sagt: `fmt.Println` gibt so viele Ziffern aus, wie nötig sind, um den gespeicherten Wert in seinem Typ eindeutig zu bestimmen.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Was gibt `fmt.Println(x)` für `x` vom Typ `float32` mit dem Wert `2.718281828` aus? Wie viel Speicher belegen 1000 Messwerte in beiden Typen? Die Auflösungen: `2.7182817` und 4000 und 8000 Byte.

### Handgriffe

- Eines der drei Literale wählen. Andere Werte lassen sich nicht einstellen.

### Abschnitte des Kurstexts

- 4.4.2

## Schritt 8: Operatoren

Reiter: rechnen

Bis 2026-11-16 hieß der Reiter „6 Rechnen“, Thomas' Wort am 2026-11-17: Der Schritt handelt von den Operatoren. Der Anker `rechnen` bleibt.

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: welche Rechnung übersetzt Go?“ mit einer kurzen Einleitung. Darunter stehen sechs Knöpfe für die Rechnung von `y`: `x / 2`, `x / 3`, `7.0 / 2`, `7 / 2`, `x % 2`, `x * n`. Darunter steht das Programm: `var x float64 = 7`, wenn nötig `var n int = 2`, `var y float64 = …` und `fmt.Println(y)`. Darunter ein Kasten mit der Ausgabe von Go oder, rot umrandet, der Meldung von Go, und einem erklärenden Satz.
- Nach der Demo unter „Die vier Operatoren“: Es gibt `+`, `-`, `*` und `/`, bei der Division bleiben die Nachkommastellen erhalten. Auch das Ergebnis hat nur eine begrenzte Mantisse: `7.0 / 2` ergibt genau 3.5, `7.0 / 3` ergibt 2.3333333333333335. Den Operator `%` gibt es nur für ganze Zahlen. Unter „Gleitkommazahlen und ganze Zahlen mischen“: Die Operanden müssen denselben Typ haben. Zwei Listenpunkte zeigen den Unterschied: `2 * r` mit einem Literal ist erlaubt, Go passt die `2` an `float64` an; `n * r` mit `n` vom Typ `int` ist nicht erlaubt. Wie man `n` umwandelt, zeigt die Lektion „Typkonvertierung in Go“, mit Link. Unter „Vorsicht bei zwei ganzen Zahlen“: `var y float64 = 7 / 2` ergibt 3, weil Go zuerst mit ganzen Zahlen rechnet, `7.0 / 2` ergibt 3.5.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit drei Fragen zu `m` vom Typ `float64` mit dem Wert 9 und `k` vom Typ `int` mit dem Wert 4: Was ergibt `m / 4`? Übersetzt Go `m / k`? Welchen Wert hat `z` nach `var z float64 = 9 / 4`? Die Auflösungen: 2.25, nein, 2.

### Handgriffe

- Eine der sechs Rechnungen wählen. Das Programm lässt sich hier nicht ändern.

### Abschnitte des Kurstexts

- 4.1
- 4.3.7.1
- 4.7

## Schritt 9: Grenzen

Reiter: grenzen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: wann == das Falsche liefert“. Ein Satz erinnert daran, dass `==` prüft, ob zwei Werte gleich sind, mit Link auf die Lektion „Wahrheitswerte“. Für Menschen ist 0,1 + 0,2 gleich 0,3, das Programm erhält mit `==` den Wert `false`. Bei 0,5 + 0,25 und 0,75 stimmt der Vergleich, denn diese Zahlen sind binär genau darstellbar. Zwei Knöpfe tragen die beiden Fälle ein. Darunter stehen drei Eingabefelder a, b und c, zu Beginn 0.1, 0.2 und 0.3, und der Knopf „vergleichen“. Eine Tabelle zeigt die gespeicherten Werte von a, b, a + b (gelb) und c auf 22 Ziffern. Darunter steht das Programm mit den Ausgaben von `fmt.Println(a + b)`, `fmt.Println(a+b == c)` und, nach der Zeile `var d float64 = a + b - c`, `fmt.Println(d < 1e-9 && d > -1e-9)` hinter `//`.
- Nach der Demo unter „Warum du berechnete Werte nicht mit == vergleichst“: Rechnet ein Programm mit Näherungen, können sich die Fehler summieren. `a + b` ergibt 0.30000000000000004, `==` vergleicht exakt, `a + b == 0.3` liefert deshalb `false`. Warum 0,1 nur näherungsweise gespeichert ist, steht in Schritt 5.
- Der Teil „Vergleich mit Toleranz“: Statt auf Gleichheit prüft man |a + b − 0,3| < ε. Ein Codeblock zeigt `var d float64 = a + b - 0.3` und `fmt.Println(d < 1e-9 && d > -1e-9) // true`: Der Betrag von d ist kleiner als ε, wenn d zwischen −ε und ε liegt. Der Operator `&&` stammt aus der Lektion „Wahrheitswerte“, mit Link.
- Ein gelber Kasten vor „Vergleich mit Toleranz“ sagt: `0.1 + 0.2 == 0.3` nur mit Literalen liefert `true`, weil Go Ausdrücke aus Konstanten beim Übersetzen genau ausrechnet.
- Der Teil „Zu groß und zu klein“: Überlauf ergibt `+Inf`, Unterlauf ergibt 0, mit einem festen Programm: `1e308 * 10` ergibt `+Inf`, `1e-300 / 1e100` ergibt `0`.
- Der Teil „Wann eine Rechnung aufhören soll“: Ein Unterlauf kommt auch in richtigen Programmen vor, wenn ein Programm einen Wert immer weiter verkleinert und erst bei einer zu kleinen Schranke oder bei 0 aufhört. Die Schranke soll zur Aufgabe passen und sicher darstellbar sein. Ein Satz nennt das Beispiel des Kurstexts mit der Steigung einer Funktion und einer sehr kleinen Zahl ε. Ein festes Programm zeigt: Mit `h` gleich `1e-20` ist `h > 0` wahr und `1+h == 1` ebenfalls wahr. Eine kleinere Schranke liefert deshalb nicht von selbst ein genaueres Ergebnis.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen zu `a` mit dem Wert 0.1: Was gibt `fmt.Println(a*3 == 0.3)` aus? Und was gibt `fmt.Println(d < 1e-9 && d > -1e-9)` aus, wenn `d` den Wert von `a*3 - 0.3` hat? Die Auflösungen: `false` und `true`.

### Handgriffe

- Drei Zahlen mit Punkt eintragen, Betrag bis 10^15, und „vergleichen“ wählen oder die Eingabetaste drücken. Die Seite prüft immer a + b gegen c.
- Im Programm schreibt die Seite Werte wie `fmt.Println` in Go: ab einem Betrag von 1000000 und unter 0.0001 in Exponentenschreibweise, zum Beispiel `1e+06` und `1e-05`.

### Abschnitte des Kurstexts

- 4.4.4
- 4.4.5

## Schritt 10: Ausgabe

Reiter: ausgabe

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: eine Zahl lesbar ausgeben“: Die Ausgabe 0.30000000000000004 aus Schritt 3 ist für Menschen schwer zu lesen, 0.30 genügt. Auftrag: `a + b` wählen und die Ausgabe so einstellen, dass 0.30 erscheint, also Verb `%f` mit der Genauigkeit .2. Unter der Demo steht, dass `pi` die Kreiszahl π ist, auf fünf Nachkommastellen gerundet, als Konstante `const pi = 3.14159`. Den Wert einer Konstante kann das Programm nicht ändern.
- Vor der Demo erklärt eine Liste kurz Verb, Mindestbreite und Genauigkeit. Die Genauigkeit legt bei `%f` die Anzahl der Nachkommastellen fest.
- Darunter stehen vier Zeilen mit Knöpfen: Wert von x (`pi`, im Programm `const pi = 3.14159` und `var x float64 = pi`; `1234.5678`, `2`, `a + b`; bei `a + b` stehen im Programm die Zeilen `var a float64 = 0.1`, `var b float64 = 0.2` und `var x float64 = a + b`, denn nur mit Variablen ergibt sich 0.30000000000000004), Verb (`%f`, `%v`), Mindestbreite (ohne, 8, 12) und Genauigkeit (ohne, .0, .2, .3). Bei `%v` sind die Knöpfe der Genauigkeit gesperrt. Zu Beginn: `pi` mit `%8.3f`.
- Darunter steht das Programm mit `fmt.Printf` und die Ausgabe von Go auf dunklem Grund, die Ausgabe grau hinterlegt, so dass Leerzeichen links zu sehen sind. Ein Kasten beschreibt das Format und zählt die Zeichen.
- Ein Link führt zur Lektion „Formatierte Ausgabe mit fmt.Printf“.
- Nach der Demo unter „Die Verben“: Eine Liste erklärt vier Formate: `%v` im Standardformat, 2.0 erscheint als `2`; `%f` mit sechs Nachkommastellen; `%.2f` mit der Genauigkeit 2, die letzte Stelle gerundet; `%8.3f` mit der Mindestbreite 8, links mit Leerzeichen aufgefüllt. Darunter steht: Bei gleicher Mindestbreite und Genauigkeit stehen Zahlen am Dezimalpunkt untereinander, solange keine länger als die Mindestbreite ist.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage: Was gibt `fmt.Printf("%.1f|%7.3f|\n", w, w)` mit `w` = 2.71828 aus? Die Auflösung: `2.7|  2.718|`.

### Handgriffe

- Wert, Verb, Mindestbreite und Genauigkeit wählen. Andere Formate lassen sich nicht einstellen.

### Abschnitte des Kurstexts

- 4.2.1

## Schritt 11: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Sechs Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: Welches der vier Literale ist kein Gleitkomma-Literal? A) `2.5e3`, B) `.5`, C) `25`, richtig, D) `7.`.
  - Frage 2: Welche dieser Zahlen speichert float64 genau? A) 0.1, B) 0.2, C) 0.3, D) 0.75, richtig.
  - Frage 3: `a` = 0.1, `b` = 0.2, `fmt.Println(a+b == 0.3)`. A) true, B) false, richtig, C) 0.3, D) Go übersetzt das Programm nicht.
  - Frage 4: `var q float64 = 10`, `fmt.Println(q / 4)`. A) 2, B) 2.5, richtig, C) 2.50, D) Go übersetzt das Programm nicht.
  - Frage 5: `fmt.Printf("%6.2f|\n", 3.14159)`. A) `3.14|`, B) zwei Leerzeichen und `3.14|`, richtig, C) `3.141590|`, D) drei Leerzeichen und `3.1|`.
  - Frage 6: Welche Zeile übersetzt Go nicht, davor `var x float64 = 9`? A) `x / 2`, B) `x % 2`, richtig, C) `x * 2.5`, D) `x - 1`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.4.1
- 4.4.2
- 4.2.1
- 4.3.7.1

## Schritt 12: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Vier Vorschläge zum Ausprobieren: im Programm „Zehntel addieren“ 0.5, 0.25 und 0.75 einsetzen, dann liefert `==` den Wert `true`; im Programm „Kreis“ den Radius auf 10 setzen, Ausgabe dann `Fläche:  314.159` und `Umfang:   62.832`; dort beide `%8.3f` durch `%.2f` ersetzen; im Programm „Zehntel addieren“ die Schranke `1e-9` durch `1e-20` ersetzen, dann gibt die letzte Zeile `false` aus.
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

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion Abschnitt 4.4 folgt und Stoff aus anderen Abschnitten aufnimmt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 2.3, Seiten 10–11, 3.3.3, Seiten 29–30, 4.4.2, Seiten 86–87. Unter „Warum Gleitkommazahlen?“ stammen aus dem Kurstext: sehr große und sehr kleine Beträge (4.4.2, Seite 86), wachsende Rundungsfehler (4.4.3, Seiten 87–88) und der Vergleich über den Abstand (4.4.4, Seiten 90–91). Die Beispiele Lichtgeschwindigkeit, Nanosekunde und 1000-mal 0.1 ergänzt die Lektion.
  - 1 Literale: 4.4.1, Seiten 85–86.
  - 2 Mantisse und Exponent im Dezimalsystem: 4.4.2, Seiten 86–87. Den Einstieg mit Widerstand und Kondensator, das Beispiel 123,4 und das gleitende Komma ergänzt die Lektion.
  - 3 Gleitkommazahlen erzeugen Fehler: 4.4.3, Seiten 87–90. Das Beispiel 0.1 + 0.2, die Demo mit vier Ziffern, die Zahlen 12345 und 22122026 und die Rechnungen mit vier Ziffern ergänzt die Lektion.
  - 4 Mantisse und Exponent im Binärsystem: 4.4.2, Seiten 86–87, und 4.4.3, Seite 88. Das Modell mit 8 Bit Mantisse stammt aus 4.4.3, der Kurstext normiert die Mantisse auf 0,1….
  - 5 Fehler im Binärsystem: 4.4.3, Seiten 87–90. Die Zahl 2/3 stammt aus dem Kurstext, 0,1, 0,2 und 0,75 ergänzt die Lektion.
  - 6 Warum 0,1 + 0,2 nicht 0,3 ergibt: 4.4.3, Seiten 87–90, und 4.4.4, Seiten 90–91. Die Rechnungen 0,67 − 2/3 und 0,67 + 2/3 stammen aus 4.4.3, die Rechnung 3 · 2/3 aus 4.4.4. Nur 100 + 0,2 ergänzt die Lektion.
  - 7 float32 und float64: 4.4.2, Seiten 86–87. Dass `r := 2.5` den Typ `float64` ergibt, steht erst in 5.1.
  - 8 Operatoren: 4.1, Seiten 45–47, Tabelle 4.1 und Typanpassung; 4.3.7.1, Seiten 69–71; 4.7, Seiten 109–111.
  - 9 Grenzen: 4.4.4, Seiten 90–91, und 4.4.5, Seiten 91–92. 0.1 + 0.2, die Prüfung des Betrags mit `&&`, `+Inf` und der Hinweis zu Konstanten ergänzt die Lektion.
  - 10 Ausgabe: 4.2.1, Seiten 54–57. Im Kurstext an `%7.2f` gezeigt. Dazu 4.1.2, Seite 52, für `const`. Die Konstante `pi` mit dem Wert 3.14159 ergänzt die Lektion.
  - 11 Quiz und 12 Selbst ausprobieren: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.4 Typen und Konversionen mit der Lektion „Typkonvertierung in Go“, 4.2 `fmt.Printf` mit der Lektion „Formatierte Ausgabe mit fmt.Printf“, 5.1 `float64` als Standardtyp.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.4.1
- 4.4.2
- 4.4.3
- 4.4.4
- 4.4.5
