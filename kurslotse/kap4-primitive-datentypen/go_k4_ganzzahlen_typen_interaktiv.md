# Ganzzahlen in Go: Typen, Vorzeichen, Überlauf

Die Seite nimmt zusammen, was der Kurstext zu den Ganzzahl-Typen, zum Zweierkomplement und zum arithmetischen Überlauf sagt, und folgt dabei nicht der Reihenfolge des Kurstexts. Schritt 1 zeigt die Typen mit ihren Wertebereichen und welchen Typ man wofür nimmt. Schritt 2 zeigt, wie eine negative Zahl als Bitmuster im Zweierkomplement steht. Schritt 3 zeigt den Überlauf am Zahlenkreis, einem Modell. Schritt 4 zeigt vier Fallstricke, Schritt 5 die Ausgabe mit `fmt.Printf`, Schritt 6 ein Quiz mit vier Fragen, Schritt 7 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 4.3.4 bis 4.3.6 und 4.3.8 des Kurstexts.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Jeder Schritt mit Demo hat seit dem Umbau vom 2026-12-09 drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt den blauen Kasten „Teste dich“.
- Ein Typ mit n Bit hat 2^n Bitmuster. Ohne Vorzeichen reicht er von 0 bis 2^n − 1, mit Vorzeichen von −2^(n−1) bis 2^(n−1) − 1. `int8` reicht von −128 bis 127, `uint8` von 0 bis 255.
- `int` und `uint` haben je nach Compiler und Rechner 32 oder 64 Bit, beide gleich viele. `int` ist der Normalfall. `int` und `int64` sind verschiedene Typen, auch wenn beide 64 Bit haben. `byte` ist ein Alias für `uint8`, `rune` für `int32`.
- Im Zweierkomplement hat das linke Bit eines Typs mit Vorzeichen eine negative Wertigkeit, bei `int8` −128. Die übrigen Bits behalten ihre Wertigkeit 64, 32, 16, 8, 4, 2, 1. Der Wert ist die Summe der Wertigkeiten aller Bits, die auf 1 stehen.
- Die Schritte 2, 3 und 5 zeigen dieselbe Variable `a` mit acht Bits. Was der Student in einem Schritt einstellt, steht im nächsten wieder da. Zu Beginn hat `a` das Bitmuster 0111 1111. In Schritt 3 und 5 wählt der Student den Typ von `a`, `int8` oder `uint8`, zu Beginn `int8`. Schritt 2 zeigt immer beide Lesarten.
- Ein Byte steht als acht große Knöpfe da, über jedem Knopf die Wertigkeit. Ein Bit auf 1 ist grün hinterlegt, ein Bit auf 0 ist weiß mit grauer Ziffer. Die Wertigkeit −128 ist blau und fett.
- Der Zahlenkreis in Schritt 3 ist ein Modell. Einen solchen Kreis gibt es im Rechner nicht, er zeigt nur die Reihenfolge der Bitmuster. Die Seite sagt das beim ersten Auftreten.
- Der Kurstext nennt für `fmt.Printf` die Verben `%d`, `%b`, `%o`, `%O`, `%x`, `%X`, `%f`, `%v` und `%q`, das Flag `#` und in Abschnitt 4.3.7.2.1 `%08b`. Dass `%b` eine negative Zahl als Betrag mit Minus ausgibt, steht im Kurstext in Abschnitt 4.3.7.2.2, Expertenwissen 4.12, Seite 77: −13 erscheint als `-1101`. Dass die übrigen Verben der Tabelle es ebenso tun, ergänzt die Seite. Für `%c` und `%U` gilt es nicht, die Seite verwendet sie hier nicht.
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
- Der Text sagt: `byte` ist nur einer von mehreren Ganzzahl-Typen. Go kennt Typen mit 8, 16, 32 und 64 Bit, mit und ohne Vorzeichen. Für jede Variable entscheidet man, welcher Typ passt.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum mehrere Ganzzahl-Typen?“ mit drei Punkten: negative Werte, Temperatur oder Kontostand brauchen einen Typ mit Vorzeichen, ein Byte aus einer Datei einen ohne; große Werte, rund 8 Milliarden Menschen passen nicht in `int32`, dafür `int64`; stille Fehler vermeiden, beim Überlauf meldet Go zur Laufzeit keinen Fehler, 127 + 1 ergibt bei `int8` −128, solche Fehler sind schwer zu finden.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die acht Schritte der Lektion, Schritt 8 ist der Bezug zum Kurstext. Ein Satz sagt, dass Schritt 2, 3 und 5 dieselbe Variable `a` zeigen.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.4

## Schritt 1: Typen und Wertebereiche

Reiter: typen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: passt der Wert in den Typ?“ mit einer kurzen Einleitung. Darin stehen fünf Knöpfe mit Beispielen: 42 (ein Alter), −40 (eine Temperatur), 200 (ein Byte), rund 83.000.000 (Einwohner Deutschlands) und rund 8.200.000.000 (Einwohner der Erde). Darunter ein Eingabefeld „Eigener Wert“. Es nimmt eine ganze Zahl an, Punkte nur zwischen Dreiergruppen wie in 83.000.000, Unterstriche wie in Go. Bei einer anderen Eingabe, etwa 1.5, steht eine Meldung unter dem Feld.
- Eine Tabelle zeigt für den Wert jeden der acht Typen mit fester Bitzahl mit Bits, Wertebereich und „passt?“. Zeilen, in die der Wert passt, sind grün hinterlegt, die übrigen grau. Darunter die Zeilen `int` und `uint`: „ja“ (grün), wenn der Wert in 32 Bit passt, „nur mit 64 Bit“ (gelb), wenn er erst in 64 Bit passt, sonst „nein“ (grau).
- Unter der Tabelle steht eine Empfehlung der Seite. Sie folgt einer festen Regel nach Abschnitt 4.3.6: passt der Wert in `int32`, „int“; passt er erst in `int64`, „int64“, weil `int` auf manchen Rechnern nur 32 Bit hat. Die Empfehlung ist ein Urteil der Seite, keine Meldung von Go. Ob ein Wert ein Bitmuster ist, weiß die Seite nicht; dafür steht `byte` im Text.
- Nach der Demo unter „Bits und Werte“: Der Text erklärt: n Bit ergeben 2^n Bitmuster, ein Typ ohne Vorzeichen beginnt bei 0, ein Typ mit Vorzeichen teilt seine Bitmuster in negative und nicht negative Werte.
- Eine feste Tabelle mit den Spalten „mit Vorzeichen“, „ohne Vorzeichen“, „Bits“ und den beiden Wertebereichen: `int8`/`uint8`, `int16`/`uint16`, `int32`/`uint32`, `int64`/`uint64`, `int`/`uint` mit 32 oder 64 Bit.
- Darunter die allgemeinen Formeln und die Aliase `byte` für `uint8` und `rune` für `int32`.
- Der Teil „Welchen Typ du wofür nimmst“ mit drei Punkten: im Normalfall `int`; eine feste Bitzahl nur mit Grund, zum Beispiel `int64` für Werte über 2 Milliarden; ohne Vorzeichen nur für Bitmuster, nicht für Werte, die nur positiv sein können. Ein Satz sagt, dass `int` und `int64` verschiedene Typen sind, mit Verweis auf Schritt 4.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit drei Fragen und aufklappbarer Auflösung: Passt 300 in `int8`, `uint8`, `int16`? Nur in `int16`. Welcher Typ für rund 200 Milliarden Sterne? `int64`. Nimmt man `uint` für die Seitenzahl eines Buchs? Nein, `int`.

### Handgriffe

- Einen der fünf Knöpfe wählen oder im Feld eine ganze Zahl eingeben, auch mit Minus und mit Punkten zwischen den Tausendern. Die Tabelle rechnet sofort mit.
- Eine Eingabe, die keine ganze Zahl ist, meldet die Seite in einem roten Kasten. Die Tabelle zeigt dann den letzten gültigen Wert.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.6

## Schritt 2: Vorzeichen

Reiter: vorzeichen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Bitmuster, zwei Werte“ mit einer kurzen Einleitung. Darin fünf Knöpfe mit Bitmustern: 0000 1001, 1000 1001, 0111 1111, 1000 0000, 1111 1111.
- Darunter das Byte. Über den Bits stehen die Wertigkeiten bei `int8`: −128, 64, 32, 16, 8, 4, 2, 1.
- Ein Kasten zeigt das Bitmuster und zwei Rechnungen: „als uint8 gelesen“, zum Beispiel 128 + 1 = 129, und „als int8 gelesen“, zum Beispiel −128 + 1 = −127.
- Ein Knopf „negieren: alle Bits umkehren, 1 addieren“. Ein Kasten darunter beschreibt das letzte Negieren Schritt für Schritt.
- Nach der Demo unter „Das Zweierkomplement“: Der Text erklärt das Zweierkomplement: Bei einem Typ mit Vorzeichen hat das linke Bit eine negative Wertigkeit, bei `int8` −128. Drei Punkte: Das linke Bit verrät das Vorzeichen; es ist kein Minuszeichen, 1000 1001 ist −119 und nicht −9; dasselbe Bitmuster bedeutet als `uint8` und `int8` verschiedene Werte.
- Der Teil „Eine Zahl negieren“ erklärt: alle Bits umkehren, dann 1 addieren. Beispiel 9 → 1111 0110 → 1111 0111 = −9. Zu −128 gibt es kein Gegenstück.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: Wert von 1111 1100 als `int8`? −4. Bitmuster von −3? 1111 1101.

### Handgriffe

- Ein Bit anklicken: Es wechselt zwischen 0 und 1, beide Rechnungen ändern sich sofort.
- Ein Beispiel wählen.
- „negieren“ wählen: Das Bitmuster wird zu dem der negierten Zahl. Bei −128 bleibt es 1000 0000, bei 0 bleibt es 0000 0000.

### Abschnitte des Kurstexts

- 4.3.5

## Schritt 3: Überlauf

Reiter: ueberlauf

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: über die Naht“ mit einer kurzen Einleitung. Darin zwei Knöpfe für den Typ von `a`, `int8` und `uint8`, der gewählte ist grün; zwei Knöpfe „größter Wert“ und „kleinster Wert“; vier Knöpfe `a = a + 1`, `a = a - 1`, `a = a + 10`, `a = a - 10`.
- Darunter links der Kreis: ein grauer Ring mit Strichen, beschriftet an jeder 32. Stelle mit dem Wert im gewählten Typ, an der Naht eine rote Linie mit den beiden Nachbarwerten. Ein grüner Zeiger zeigt auf den Wert von `a`, in der Mitte steht „a = …“. Bei `int8` liegt die Naht unten, bei `uint8` oben. Rechts das Byte mit den Wertigkeiten des gewählten Typs und darunter „a = …“.
- Ein Kasten darunter beschreibt die letzte Rechnung: grün umrandet, wenn das Ergebnis passt, rot bei einem Überlauf. Dann nennt er das richtige Ergebnis, den Wertebereich, die acht rechten Bits und den Wert, den der Typ daraus liest.
- Nach der Demo unter „Arithmetischer Überlauf“: Der Text erklärt den arithmetischen Überlauf: Go behält nur die Bits des Typs und meldet nichts. Bei `int8` wird aus 127 + 1 das Bitmuster 1000 0000, also −128, aus −128 − 1 wird 127. Für `byte` mit 255 + 1 verweist die Seite auf die Lektion „Bytes und Zeichen“.
- Der Teil „Der Zahlenkreis, ein Modell“ erklärt: Im Modell stehen die 256 Bitmuster auf einem Kreis; den Kreis gibt es im Rechner nicht. Addieren geht im Uhrzeigersinn, Subtrahieren dagegen. Die Naht liegt bei `int8` zwischen 127 und −128, bei `uint8` zwischen 255 und 0.
- Ein Satz sagt: Ein unerwartetes Minus zeigt einen Überlauf an, ein fehlendes Minus beweist nicht, dass keiner stattfand.
- Am Ende der blaue Kasten „Teste dich“: `int8` 120, `a = a + 10`? −126. `int8` −100, `a = a - 50`? 106.

### Handgriffe

- Typ wählen: `int8` oder `uint8`. Das Bitmuster bleibt, der Wert, die Beschriftung des Kreises und die Lage der Naht ändern sich.
- „größter Wert“ oder „kleinster Wert“ stellt `a` auf den Rand des gewählten Typs.
- Eine der vier Rechnungen wählen. Nur diese vier Rechnungen sind möglich.
- Ein Bit anklicken: Der Kasten fängt von vorn an.

### Abschnitte des Kurstexts

- 4.3.8

## Schritt 4: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Vier Kästen mit je einem kurzen Programm. Die Zeilen stehen im Rumpf von `main`. Unter jedem Programm steht eine aufklappbare „Auflösung“.
- „Eine Konstante läuft nicht über“: `var b int8 = 100 + 100`, `fmt.Println(b)`. Go übersetzt nicht: `cannot use 100 + 100 (untyped int constant 200) as int8 value in variable declaration (overflows)`. Ein Ausdruck nur aus Literalen ist konstant, der Compiler rechnet ihn aus. „overflows“ heißt hier nur, dass die Konstante nicht passt. Mit einer Variable, `var a int8 = 100` und `fmt.Println(a + 100)`, gibt das Programm ohne Meldung `-56` aus.
- „Ein Wert, der nur positiv sein kann“: `var laenge uint = 3`, `laenge = laenge - 4`, `fmt.Println(laenge)`. Ausgabe auf einem Rechner mit 64 Bit `18446744073709551615`, also 2^64 − 1. Im Kurstext ist das Hinweis 4.7, dort mit `uint8`.
- „Gleich groß, aber nicht derselbe Typ“: `var a int = 5`, `var b int64 = a`. Go übersetzt nicht: `cannot use a (variable of type int) as int64 value in variable declaration`. Den Wert einer Variable weist Go nur einer Variable desselben Typs zu. Link auf die Lektion „Typkonvertierung in Go“.
- „Das Negative von −128“: `var m int8 = -128`, `m = -m`, `fmt.Println(m)`. Ausgabe `-128`.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 4.3.6
- 4.3.8

## Schritt 5: Ausgabe

Reiter: ausgabe

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: eine Variable, acht Verben“ mit einer kurzen Einleitung. Darin zwei Knöpfe für den Typ, `int8` und `uint8`, dann das Byte und „var a … = …“.
- Eine Tabelle mit den Spalten Verb, was es ausgibt, „Ausgabe für a“: `%d`, `%b`, `%08b`, `%o`, `%O`, `%x`, `%X`, `%v`. Für −9 sind die Ausgaben `-9`, `-1001`, `-0001001`, `-11`, `-0o11`, `-9`, `-9`, `-9`.
- Ein Link führt zur Lektion „Formatierte Ausgabe mit fmt.Printf“.
- Nach der Demo unter „Println und Printf“: Der Text erklärt: `fmt.Println` gibt eine ganze Zahl dezimal aus, eine negative mit Minus. Bei einer negativen Zahl geben die Verben der Tabelle den Betrag mit einem Minus davor aus, `%b` zeigt für −9 also `-1001` und nicht das Bitmuster 1111 0111. Bei `%08b` zählt das Minus zu den acht Stellen.
- Der Teil „Literal und Bitmuster“: Im Quelltext schreibt man −9 binär als `-0b1001`. `0b11110111` ist 247 und passt nicht in `int8`. Das Zweierkomplement kommt im Quelltext nicht vor. Wie man das Bitmuster ausgibt, zeigt diese Seite nicht.
- Am Ende der blaue Kasten „Teste dich“: `int8` −6 mit `%b`? `-110`. `int8` −20 mit `%x`? `-14`.

### Handgriffe

- Typ wählen oder ein Bit anklicken: Die Tabelle rechnet sofort mit.

### Abschnitte des Kurstexts

- 4.3.2
- 4.3.5
- 4.3.7.2.1
- 4.3.7.2.2
- 4.2

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: Wertebereich von `int16`? A) −32.768 bis 32.767, richtig, B) 0 bis 65.535, C) −32.767 bis 32.767, D) −65.536 bis 65.535.
  - Frage 2: Wert von 1000 0010 als `int8`? A) 130, B) −2, C) −126, richtig, D) −130.
  - Frage 3: `var t int8 = -100`, `t = t - 30`, `fmt.Println(t)`. A) -130, B) 126, richtig, C) -128, D) Go übersetzt nicht. −130 + 256 = 126.
  - Frage 4: Welche Zeile übersetzt Go nicht, danach folgt `fmt.Println(a)`? A) `var a int8 = -128`, B) `var a int8 = 0x7f`, C) `var a uint8 = -1`, richtig, D) `var a int16 = 200`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die übergreifenden Quizseiten stehen nicht hier, sondern unter „Nächste Schritte“ in Schritt 7.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.5
- 4.3.8

## Schritt 7: Selbst ausprobieren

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

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion nicht der Reihenfolge des Kurstexts folgt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 4.3.4, Seite 63. Unter „Warum mehrere Ganzzahl-Typen?“ stammt der stille Fehler beim Überlauf aus dem Kurstext (4.3.8, Seite 78). Die Gründe „Negative Werte“ und „Große Werte“ ergänzt die Lektion.
  - 1 Typen und Wertebereiche: 4.3.4, Seite 63, und 4.3.6, Seiten 66–68 mit Hinweis 4.7. Die Demo und die Empfehlung ergänzt die Lektion.
  - 2 Vorzeichen: 4.3.5, Seiten 64–66. Das Negieren mit zwei Handgriffen, −119 und das fehlende Gegenstück zu −128 ergänzt die Lektion.
  - 3 Überlauf: 4.3.8, Seiten 78–81. Zahlenkreis, Naht und Knöpfe ergänzt die Lektion.
  - 4 Fallstricke: 4.3.8, Seiten 78–79, und 4.3.6, Seiten 66–68. Das Negative von −128 steht nicht im Kurstext.
  - 5 Ausgabe: 4.3.2, Seiten 62–63, 4.3.5, Seite 66, 4.3.7.2.1, Seiten 72–74, 4.3.7.2.2, Seite 77 mit Expertenwissen 4.12, 4.2, Seiten 53–58. Dass `%b` eine negative Zahl als Betrag mit Minus ausgibt, steht im Expertenwissen 4.12. Dass die übrigen Verben der Tabelle es ebenso tun, ergänzt die Lektion.
  - 6 Quiz und 7 Selbst ausprobieren: 4.3.4 bis 4.3.8, eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2 Speicherelemente mit der Lektion „Speichermodell“, 3.3.3 mit dem ersten Auftreten von `int`, 4.3.7.2 Bit-Operatoren mit der Lektion „Bits verknüpfen und schieben“, Schritt 1.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.5
- 4.3.6
- 4.3.8
