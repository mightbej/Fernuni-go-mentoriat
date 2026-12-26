# Ganzzahlen in Go: Typen, Vorzeichen, Überlauf

Die Seite erklärt, was geschieht, wenn ein Ergebnis nicht in einen Ganzzahl-Typ passt. Die zentrale Aussage: Ein Typ hat nur endlich viele Bits. Passt ein Ergebnis zur Laufzeit nicht hinein, entsteht ein Überlauf, das Programm rechnet mit einem anderen Wert weiter, und Go meldet nichts. Schritt 1 stellt ein Rätsel: Warum ergibt 127 + 1 bei `int8` −128? Schritt 2 zeigt am Zahlenkreis, einem Modell mit 4 Bit, was nach dem größten Wert kommt. Schritt 3 zeigt am selben Kreis negative Zahlen im Zweierkomplement. Schritt 4 geht auf 8 Bit über und löst das Rätsel. Schritt 5 zeigt die Typen von Go und welchen man nimmt, Schritt 6 drei Fallstricke, Schritt 7 die Ausgabe mit `fmt.Printf`, Schritt 8 ein Quiz mit fünf Fragen, Schritt 9 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 4.3.4 bis 4.3.6 und 4.3.8 des Kurstexts und folgt nicht der Reihenfolge des Kurstexts.

Die Seite hat zwölf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 9 und Bezug zum Kurstext, der nicht als Schritt zählt. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Ein Typ mit n Bit hat 2^n Bitmuster. Ohne Vorzeichen reicht er von 0 bis 2^n − 1, mit Vorzeichen von −2^(n−1) bis 2^(n−1) − 1. `int8` reicht von −128 bis 127, `uint8` von 0 bis 255.
- `int` und `uint` haben je nach Compiler und Rechner 32 oder 64 Bit, beide gleich viele. `int` ist der Normalfall. `int` und `int64` sind verschiedene Typen, auch wenn beide 64 Bit haben. `byte` ist ein Alias für `uint8`, `rune` für `int32`.
- Im Zweierkomplement hat das linke Bit eines Typs mit Vorzeichen eine negative Wertigkeit, bei `int8` −128. Die übrigen Bits behalten ihre Wertigkeit 64, 32, 16, 8, 4, 2, 1. Der Wert ist die Summe der Wertigkeiten aller Bits, die auf 1 stehen.
- Bis Schritt 4 kennt der Student die Lösung des Rätsels noch nicht. Fragt er in Schritt 1 oder 2 danach, bekommt er einen Hinweis auf den Zahlenkreis und nicht gleich die ganze Erklärung.
- Die Schritte 2, 3 und 4 zeigen denselben Zahlenkreis, jeder mit eigenem Stand: Schritt 2 mit 4 Bit ohne Vorzeichen, Start bei 0; Schritt 3 mit 4 Bit und einem Umschalter für das Vorzeichen, Start bei 0; Schritt 4 mit 8 Bit als `int8` oder `uint8`, Start bei 127. Einen Typ mit 4 Bit gibt es in Go nicht.
- Die Naht ist die Stelle des Kreises, an der der größte Wert neben dem kleinsten liegt. Bei 4 Bit liegt sie ohne Vorzeichen zwischen 15 und 0, mit Vorzeichen zwischen 7 und −8, bei `int8` zwischen 127 und −128, bei `uint8` zwischen 255 und 0. Läuft der Zeiger über die Naht, ist der Wert bei 4 Bit um 16, bei 8 Bit um 256 kleiner, rückwärts um so viel größer als das richtige Ergebnis.
- Auf dem Kreis sind negative Werte blau, 0 und positive Werte grün. Der Zeiger zeigt auf den aktuellen Wert, die Naht ist eine rote gestrichelte Linie.
- Die Bits stehen als große Knöpfe da, über jedem Knopf die Wertigkeit. Ein Bit auf 1 ist grün hinterlegt, ein Bit auf 0 ist weiß mit grauer Ziffer. Eine negative Wertigkeit, −8 oder −128, ist blau und fett.
- Der Zahlenkreis ist ein Modell. Einen solchen Kreis gibt es im Rechner nicht, er zeigt nur die Reihenfolge der Bitmuster. Die Seite sagt das beim ersten Auftreten.
- Dass `%b` eine negative Zahl als Betrag mit Minus ausgibt, steht im Kurstext in Abschnitt 4.3.7.2.2, Expertenwissen 4.12, Seite 77: −13 erscheint als `-1101`. Dass `%x` es ebenso tut, ergänzt die Seite.
- Die Negation mit zwei Handgriffen, alle Bits umkehren und 1 addieren, steht nicht im Kurstext. Dort steht nur, dass die Negation technisch sehr einfach ist. Den Operator `^`, der alle Bits umkehrt, nennt der Kurstext in Abschnitt 4.3.7.2.1, die Seite verwendet ihn nicht.
- Die Rechnung mit Division und Rest, die Operatoren und das Mischen von `int` und `int8` in einem Ausdruck behandelt die nächste Lektion „Rechnen mit Ganzzahlen“, nicht diese Seite.
- Auf der Seite läuft kein Go. Der Browser rechnet.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf der Lektion „Bytes und Zeichen“ aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung und Link auf einen Schritt der Lektion „Bytes und Zeichen“:
  - Welchen Wert hat das Byte 1000 0001? 129, also 128 + 1.
  - Welche Werte kann eine Variable vom Typ `byte` annehmen? 0 bis 255.
  - `b` hat den Typ `byte` und den Wert 255, welchen Wert hat `b` nach `b = b + 1`? 0, ohne Meldung.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.8

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text sagt: In der Mathematik gibt es unendlich viele ganze Zahlen, ein Computer hat nur begrenzten Speicherplatz. Der Datentyp legt fest, wie viele Bits eine ganze Zahl belegt, und damit den Wertebereich. Liegt ein Ergebnis außerhalb, spricht man von einem Überlauf. Wie ein Programm darauf reagiert, hängt von der Programmiersprache ab, Go meldet ihn bei Ganzzahlen zur Laufzeit nicht automatisch.
- „Warum mehrere Ganzzahl-Typen?“ nennt die Typen mit 8, 16, 32 und 64 Bit, mit und ohne Vorzeichen, und drei Gründe. Anwendung: Eine Temperatur braucht ein Vorzeichen, rund 8 Milliarden Menschen brauchen 64 Bit. Speicherplatz: Eine Million Messwerte belegen mit 64 Bit 8 Megabyte, mit 8 Bit 1 Megabyte. Geschwindigkeit: Bei großen Datenmengen muss der Prozessor mit kleineren Typen weniger Bytes laden. Einen einzelnen Wert lädt ein Rechner mit 64 Bit in der Regel gleich schnell, ob 32 oder 64 Bit. Darunter „Für Fortgeschrittene“ mit einem Link auf den Exkurs „Das Kopier-Problem“, Schritt 3 „Wie lange eine Kopie dauert“: Dort stehen die Zugriffszeiten von Register, Cache und Hauptspeicher, umgerechnet in Menschen-Einheiten, ein Registerzugriff dauert dort eine Sekunde.
- Unter „Wie die Lektion vorgeht“ stehen vier Punkte: ein Programm mit einem überraschenden Ergebnis in Schritt 1, der Zahlenkreis in Schritt 2 bis 4, in Go anwenden in Schritt 5 bis 7, üben in Schritt 8 und 9. Der letzte Reiter, „Bezug zum Kurstext“, nennt die Seiten im Kurstext und zählt nicht als Schritt.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.4

## Schritt 1: Ein überraschendes Ergebnis

Reiter: raetsel

### Aufbau der Darstellung

- Ein festes Programm: `var a int8 = 127`, `a = a + 1`, `fmt.Println(a)`. Es gibt `-128` aus. Go übersetzt es und meldet auch beim Ausführen keinen Fehler.
- „Was ist int8?“: ein Typ für ganze Zahlen mit acht Bits wie `byte`, aber auch für negative Zahlen.
- „Die Frage“: Warum kommt ausgerechnet −128 heraus? Die Antwort braucht zwei Dinge: was nach dem größten Wert kommt, Schritt 2, und wie der Computer negative Zahlen speichert, Schritt 3. Schritt 4 löst das Rätsel.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.
- Fragt der Student nach der Lösung, bekommt er einen Hinweis auf Schritt 2 und nicht die Auflösung.

### Abschnitte des Kurstexts

- 4.3.8

## Schritt 2: Der Zahlenkreis

Reiter: zahlenkreis

### Aufbau der Darstellung

- „Wenn der Platz nicht reicht“: Ein alter Kilometerzähler mit drei Stellen zeigt nach 999 wieder 000. Ein Ganzzahl-Typ hat ebenso eine feste Anzahl von Bits. Die Demo rechnet mit nur 4 Bit, einen solchen Typ gibt es in Go nicht.
- Die Demo: links der Kreis mit den Werten 0 bis 15, außen die Bitmuster 0000 bis 1111, oben die Naht zwischen 15 und 0. Rechts die vier Bits mit den Wertigkeiten 8, 4, 2, 1 und der Summe, darunter die Knöpfe „− 1“, „+ 1“ und „größter Wert“ und ein Kasten zur letzten Rechnung. Er ist rot, wenn der Zeiger über die Naht gelaufen ist.
- Der Auftrag: auf den größten Wert stellen, vorhersagen, + 1 rechnen.
- „Die Naht“: Mit 4 Bit gibt es 16 Bitmuster. 15 + 1 ergibt 16, binär 1 0000, das fünfte Bit hat keinen Platz und fällt weg, es bleibt 0000.
- Der blaue Kasten „Teste dich“: 14 + 3 bei 4 Bit ohne Vorzeichen? 1. Wie viele Bitmuster hat ein Typ mit 5 Bit? 32.

### Handgriffe

- „größter Wert“ stellt den Zeiger auf 15, „+ 1“ und „− 1“ rechnen und bewegen den Zeiger.
- Einen Wert auf dem Kreis oder ein Bit anklicken: Der Zeiger springt dorthin.

### Abschnitte des Kurstexts

- 4.3.8

## Schritt 3: Negative Zahlen

Reiter: vorzeichen

### Aufbau der Darstellung

- „Ein Minuszeichen gibt es nicht“: Im Speicher stehen nur Nullen und Einsen. 1111 steht auf dem Kreis direkt vor 0000, also soll es −1 bedeuten, denn −1 + 1 ergibt 0.
- Die Demo ist der Kreis mit 4 Bit, dazu zwei Knöpfe „ohne Vorzeichen“ und „mit Vorzeichen“. Zu Beginn steht sie auf „ohne Vorzeichen“ und 0. Mit Vorzeichen hat das linke Bit die Wertigkeit −8, und die Naht liegt unten zwischen 7 und −8.
- Der Auftrag: umschalten, von 0 aus mehrmals − 1 rechnen bis −8, auf das linke Bit achten.
- „Warum das linke Bit −8 zählt“: Eine Tabelle zeigt 1111, 1110, 1101 und 1000 ohne Vorzeichen als 15, 14, 13, 8 und mit Vorzeichen als −1, −2, −3, −8. Links steht immer eine 1, und der Wert ist um 16 kleiner. Das linke Bit zählt also 8 − 16 = −8. Beispiel 1011: ohne Vorzeichen 11, mit Vorzeichen −8 + 2 + 1 = −5. Das Verfahren heißt Zweierkomplement.
- „Die Naht wandert“: 1000 bis 1111 stehen für −8 bis −1, 0000 bis 0111 für 0 bis 7. −1 + 1 ergibt richtig 0, dort ist keine Naht mehr.
- Der blaue Kasten „Teste dich“: Wert von 1100 mit Vorzeichen? −4. Bitmuster von −6? 1010.
- Zugeklappt „Zum Vertiefen: aus einer Zahl ihr Negatives bilden“: alle Bits umkehren, 1 addieren. 5 ist 0101, daraus wird 1010, dann 1011, also −5. Mit 8 Bit wird aus 9 das Bitmuster 1111 0111, also −9.

### Handgriffe

- „mit Vorzeichen“ oder „ohne Vorzeichen“ wählen: Das Bitmuster bleibt, der Wert ändert sich, die Naht wandert.
- „− 1“, „+ 1“ und „größter Wert“ wie in Schritt 2. Einen Wert auf dem Kreis oder ein Bit anklicken.

### Abschnitte des Kurstexts

- 4.3.5

## Schritt 4: Der Überlauf

Reiter: ueberlauf

### Aufbau der Darstellung

- „Von 4 auf 8 Bit“: Eine Tabelle vergleicht 4 Bit mit `int8`: 16 und 256 Bitmuster, linkes Bit −8 und −128, Werte −8 bis 7 und −128 bis 127, Naht zwischen 7 und −8 und zwischen 127 und −128. Das linke Bit zählt ohne Vorzeichen 128, mit Vorzeichen 128 − 256 = −128. `uint8` hat 8 Bit ohne Vorzeichen, ein anderer Name dafür ist `byte`.
- Die Demo ist der Kreis mit 8 Bit: 256 Striche, an jeder 16. Stelle der Wert. Der Zeiger steht zu Beginn auf 127, der Typ ist `int8`. Dazu die Knöpfe „uint8, ohne Vorzeichen“ und „int8, mit Vorzeichen“, „− 1“, „+ 1“, „größter Wert“, „kleinster Wert“ und ein Feld „Zahl addieren“ für −100 bis 100. Nach einer Rechnung erscheint darunter das passende Go-Programm mit seiner Ausgabe.
- Der Auftrag: vorhersagen, wohin 127 + 1 führt, dann rechnen; auf `uint8` umschalten, das Bitmuster bleibt 1000 0000, der Wert ist 128 statt −128; bei `int8` eine Rechnung finden, die über die Naht läuft und trotzdem ein positives Ergebnis hat, zum Beispiel −128 − 1 = 127.
- „Die Lösung des Rätsels“: 127 ist 0111 1111, eins mehr ist 1000 0000, bei `int8` zählt das linke Bit −128, deshalb −128.
- „Der arithmetische Überlauf“: So heißt es, wenn das Ergebnis nicht in den Typ passt. Go behält nur die Bits des Typs und meldet nichts. Ein unerwartetes Minus ist ein Zeichen für einen Überlauf, ein positives Ergebnis ist kein Beweis, dass alles stimmt.
- Der blaue Kasten „Teste dich“: `int8` 120, `a = a + 10`? −126. `int8` −100, `a = a - 50`? 106.
- Zugeklappt „Zum Vertiefen: das Negative von −128“: `var m int8 = -128`, `m = -m`, `fmt.Println(m)` gibt `-128` aus, denn 128 passt nicht in `int8`.

### Handgriffe

- Typ wählen: Das Bitmuster bleibt, der Wert und die Lage der Naht ändern sich.
- „größter Wert“ und „kleinster Wert“ stellen den Zeiger auf den Rand des Typs.
- „+ 1“, „− 1“ oder eine Zahl von −100 bis 100 eingeben und „addieren“ wählen. Bei einer anderen Eingabe erscheint ein Hinweis.
- Einen Strich auf dem Kreis oder ein Bit anklicken.

### Abschnitte des Kurstexts

- 4.3.5
- 4.3.8

## Schritt 5: Der passende Typ

Reiter: typen

### Aufbau der Darstellung

- „Mehr Bits, mehr Platz“: Mit mehr Bits verschieben sich nur die Grenzen des Wertebereichs, ein Überlauf bleibt möglich. Der Zielkonflikt: Mehr Bits ermöglichen einen größeren Wertebereich, brauchen aber mehr Speicherplatz und können zu längeren Rechenzeiten führen. Bei der Wahl des Datentyps wägt man beides ab.
- „Ausprobieren: Passt der Wert in den Typ?“ mit dem Auftrag, zuerst selbst zu überlegen, welcher Typ reicht. Darin stehen fünf Knöpfe mit Beispielen: 42 (ein Alter), −40 (eine Temperatur), 200 (ein Byte), rund 83.000.000 (Einwohner Deutschlands) und rund 8.200.000.000 (Einwohner der Erde). Darunter ein Eingabefeld „Eigener Wert“. Es nimmt eine ganze Zahl an, Punkte nur zwischen Dreiergruppen wie in 83.000.000, Unterstriche wie in Go. Bei einer anderen Eingabe, etwa 1.5, steht eine Meldung unter dem Feld.
- Eine Tabelle zeigt für den Wert jeden der acht Typen mit fester Bitzahl mit Bits, Wertebereich und „passt?“. Zeilen, in die der Wert passt, sind grün hinterlegt, die übrigen grau. Darunter die Zeilen `int` und `uint`: „ja“ (grün), wenn der Wert in 32 Bit passt, „nur mit 64 Bit“ (gelb), wenn er erst in 64 Bit passt, sonst „nein“ (grau).
- Unter der Tabelle steht eine Empfehlung der Seite. Sie folgt einer festen Regel nach Abschnitt 4.3.6: passt der Wert in `int32`, „int“; passt er erst in `int64`, „int64“, weil `int` auf manchen Rechnern nur 32 Bit hat. Die Empfehlung ist ein Urteil der Seite, keine Meldung von Go. Ob ein Wert ein Bitmuster ist, weiß die Seite nicht; dafür steht `byte` im Text.
- „Die Ganzzahl-Typen in Go“: Die Zahl im Namen nennt die Bits, `u` steht für „unsigned“, ohne Vorzeichen. Eine feste Tabelle mit den Spalten „mit Vorzeichen“, „ohne Vorzeichen“, „Bits“ und den beiden Wertebereichen: `int8`/`uint8`, `int16`/`uint16`, `int32`/`uint32`, `int64`/`uint64`, `int`/`uint` mit 32 oder 64 Bit.
- Darunter die Aliase `byte` für `uint8` und `rune` für `int32`.
- „Welchen Typ nimmst du?“ mit drei Punkten: im Normalfall `int`; eine feste Bitzahl nur mit Grund, zum Beispiel `int64` für Werte über 2 Milliarden; ohne Vorzeichen nur für Bitmuster, zum Beispiel `byte`. Dass ein Wert nie negativ sein soll, ist kein Grund für `uint`. Das ist die Empfehlung des Kurstexts, sie gilt in diesem Kurs.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit drei Fragen und aufklappbarer Auflösung: Passt 300 in `int8`, `uint8`, `int16`? Nur in `int16`. Welcher Typ für rund 200 Milliarden Sterne? `int64`. Nimmt man `uint` für die Seitenzahl eines Buchs? Nein, `int`.
- Zugeklappt „Zum Vertiefen: den Wertebereich berechnen“: n Bit ergeben 2^n Bitmuster, ohne Vorzeichen 0 bis 2^n − 1, mit Vorzeichen −2^(n−1) bis 2^(n−1) − 1.

### Handgriffe

- Einen der fünf Knöpfe wählen oder im Feld eine ganze Zahl eingeben, auch mit Minus und mit Punkten zwischen den Tausendern. Die Tabelle rechnet sofort mit.
- Eine Eingabe, die keine ganze Zahl ist, meldet die Seite in einem roten Kasten. Die Tabelle zeigt dann den letzten gültigen Wert.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.6

## Schritt 6: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Drei Kästen mit kurzen Programmen. Die Zeilen stehen im Rumpf von `main`. In jedem Kasten steht eine aufklappbare „Auflösung“.
- „100 + 100, einmal mit und einmal ohne Variable“: Programm 1, `var b int8 = 100 + 100`, `fmt.Println(b)`, übersetzt Go nicht: `cannot use 100 + 100 (untyped int constant 200) as int8 value in variable declaration (overflows)`. Der Ausdruck besteht nur aus Literalen, der Compiler rechnet ihn selbst aus. Programm 2, `var a int8 = 100`, `fmt.Println(a + 100)`, gibt ohne Meldung `-56` aus, denn hier steht eine Variable in der Rechnung, der Compiler prüft das Ergebnis nicht.
- „Ein Wert, der nie negativ sein soll“: `var laenge uint = 3`, `laenge = laenge - 4`, `fmt.Println(laenge)`. Ausgabe auf einem Rechner mit 64 Bit `18446744073709551615`, also 2^64 − 1. Im Kurstext ist das Hinweis 4.7, dort mit `uint8`.
- „Gleich groß, aber nicht derselbe Typ“: `var a int = 5`, `var b int64 = a`. Go übersetzt nicht: `cannot use a (variable of type int) as int64 value in variable declaration`. Zwischen verschiedenen Ganzzahl-Typen wandelt Go einen Wert nicht von selbst um. Link auf die Lektion „Typkonvertierung in Go“.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 4.3.6
- 4.3.8

## Schritt 7: Ausgabe

Reiter: ausgabe

### Aufbau der Darstellung

- „Zwei Darstellungen von −9“: Im Speicher steht −9 bei `int8` als 1111 0111. Die Frage: Gibt `%b` dieses Bitmuster aus?
- „Ausprobieren: Zeigt %b das Bitmuster?“: zwei Knöpfe für den Typ von `a`, `int8` und `uint8`, darunter die acht Bits mit ihren Wertigkeiten und „var a … = …“. Zu Beginn ist `a` −9 als `int8`. Eine Tabelle zeigt die Ausgabe für `%d`, `%b` und `%x`: bei −9 `-9`, `-1001`, `-9`. Als `uint8` ist das gleiche Bitmuster 247, dann zeigt `%b` 11110111.
- „Minus und Betrag“: Bei einer negativen Zahl geben die drei Verben ein Minus und den Betrag aus. Im Quelltext schreibt man −9 ebenso als `-0b1001`. `0b11110111` ist 247 und passt nicht in `int8`. Wie man das Bitmuster einer negativen Zahl ausgibt, zeigt diese Seite nicht.
- Ein Link führt zur Lektion „Formatierte Ausgabe mit fmt.Printf“.
- Am Ende der blaue Kasten „Teste dich“: `int8` −6 mit `%b`? `-110`. `int8` −20 mit `%x`? `-14`.

### Handgriffe

- Typ wählen oder ein Bit anklicken: Die Tabelle rechnet sofort mit.

### Abschnitte des Kurstexts

- 4.3.2
- 4.3.5
- 4.3.7.2.2
- 4.2

## Schritt 8: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Fünf Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: Wertebereich von `int16`? A) −32.768 bis 32.767, richtig, B) 0 bis 65.535, C) −32.767 bis 32.767, D) −65.536 bis 65.535.
  - Frage 2: Wert von 1000 0010 als `int8`? A) 130, B) −2, C) −126, richtig, D) −130.
  - Frage 3: Wert von 1111 1111? A) als `uint8` und als `int8` 255, B) als `uint8` 255, als `int8` −1, richtig, C) als `uint8` 255, als `int8` −127, D) als `uint8` −1, als `int8` 255.
  - Frage 4: `var t int8 = -100`, `t = t - 30`, `fmt.Println(t)`. A) -130, B) 126, richtig, C) -128, D) Go übersetzt nicht. −130 + 256 = 126.
  - Frage 5: Welche Zeile übersetzt Go nicht, danach folgt `fmt.Println(a)`? A) `var a int8 = -128`, B) `var a int8 = 0x7f`, C) `var a uint8 = -1`, richtig, D) `var a int16 = 200`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die übergreifenden Quizseiten stehen nicht hier, sondern unter „Nächste Schritte“ in Schritt 9.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.5
- 4.3.8

## Schritt 9: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Drei Vorschläge zum Ausprobieren: im Programm „Welcher Typ passt?“ `int64` durch `int32` ersetzen, Go meldet dann `cannot use 8_200_000_000 (untyped int constant 8200000000) as int32 value in variable declaration (overflows)`; im Programm „127 + 1 mit int8“ `int8` durch `int16` ersetzen, Ausgabe dann `128` und `128 10000000 80`; im Programm „Plätze ohne Vorzeichen“ `uint8` durch `int` ersetzen, Ausgabe dann `-2`.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Welcher Typ passt?“: `var alter int = 42`, `var einwohner int64 = 8_200_000_000`, `var b byte = 200`, `fmt.Println(alter, einwohner, b)`. Ausgabe `42 8200000000 200`.
  - „127 + 1 mit int8“: `var a int8 = 127`, `a = a + 1`, `fmt.Println(a)`, `fmt.Printf("%d %b %x\n", a, a, a)`. Ausgabe `-128` und `-128 -10000000 -80`.
  - „Zu großer Wert“: `var a int8 = 127 + 1`, `fmt.Println(a)`. Go übersetzt nicht und meldet in Zeile 6: `cannot use 127 + 1 (untyped int constant 128) as int8 value in variable declaration (overflows)`.
  - „Plätze ohne Vorzeichen“: `var plaetze uint8 = 5`, `plaetze = plaetze - 7`, `fmt.Println(plaetze)`. Ausgabe `254`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Rechnen mit Ganzzahlen“ mit Link; unter „In Kapitel 5“ die Lektion „Die break-Anweisung“, in der eine Schleife die Fakultät rechnet, bis der Typ überläuft; die Quiz „Ganzzahl-Typen und Wertebereiche“ und „Selbsttest: Zweierkomplement“.
- In Kapitel 5 rechnet eine Schleife in der Lektion „Die break-Anweisung“ die Fakultät aus, bis der Typ überläuft, und `break` hält sie dann an, mit Link.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.6
- 4.3.8

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion nicht der Reihenfolge des Kurstexts folgt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 4.3.4, Seite 63, 4.3.6, Seiten 66–68, und 4.3.8, Seite 78. Dass ein kleiner Typ Speicherplatz spart, steht in 4.3.6. Die Beispiele und den Grund „Geschwindigkeit“ ergänzt die Lektion.
  - 1 Ein überraschendes Ergebnis: 4.3.8, Seiten 78–81. Programm und Frage ergänzt die Lektion.
  - 2 Der Zahlenkreis: 4.3.8, Seiten 78–81. Kilometerzähler, Modell mit 4 Bit, Zahlenkreis und Naht ergänzt die Lektion.
  - 3 Negative Zahlen: 4.3.5, Seiten 64–66. Die Herleitung durch Rückwärtszählen und das Negieren mit zwei Handgriffen ergänzt die Lektion.
  - 4 Der Überlauf: 4.3.5, Seiten 64–66, und 4.3.8, Seiten 78–81. Den Vergleich von 4 und 8 Bit und das Negative von −128 ergänzt die Lektion.
  - 5 Der passende Typ: 4.3.4, Seite 63, 4.3.5, Seiten 64–66, und 4.3.6, Seiten 66–68 mit Hinweis 4.7. Die Demo und die Empfehlung ergänzt die Lektion.
  - 6 Fallstricke: 4.3.8, Seiten 78–79, und 4.3.6, Seiten 66–68. Die Programme sind eigene Beispiele.
  - 7 Ausgabe: 4.3.2, Seiten 62–63, 4.3.5, Seite 66, 4.3.7.2.2, Seite 77 mit Expertenwissen 4.12, 4.2, Seiten 53–58. Dass `%x` eine negative Zahl als Betrag mit Minus ausgibt, ergänzt die Lektion.
  - 8 Quiz und 9 Selbst ausprobieren: 4.3.4 bis 4.3.8, eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2 Speicherelemente mit der Lektion „Speichermodell“, 3.3.3 mit dem ersten Auftreten von `int`, 4.3.7.2 Bit-Operatoren mit der Lektion „Bits verknüpfen und schieben“, Schritt 1.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.5
- 4.3.6
- 4.3.8
