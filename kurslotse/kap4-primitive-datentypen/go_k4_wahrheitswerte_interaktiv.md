# Wahrheitswerte in Go

Die Seite nimmt zusammen, was der Kurstext zum Typ `bool` sagt, und folgt dabei nicht der Reihenfolge des Kurstexts. Schritt 1 zeigt den Typ `bool` mit seinen zwei Werten in einer Variable. Schritt 2 zeigt die sechs Vergleichsoperatoren an ganzen Zahlen und den Vergleich von Strings. Schritt 3 zeigt die logischen Operatoren `!`, `&&` und `||` mit der Wahrheitstabelle und die Bindungsstärken der Operatoren. Schritt 4 zeigt die Kurzschluss-Auswertung, auch mit einem Funktionsaufruf als Operand, Schritt 5 vier Fallstricke, Schritt 6 die Ausgabe mit `fmt.Println` und `fmt.Printf`, Schritt 7 ein Quiz mit vier Fragen, Schritt 8 vier kleine Programme zum Ausführen, darunter das Schaltjahr. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 4.5, 4.5.1 und 4.5.2 des Kurstexts, dazu 4.1 und 4.1.2 für die Bindungsstärken.

Die Seite hat elf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 8 und Bezug zum Kurstext als Schritt 9. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Der Typ `bool` hat die zwei Werte `true` und `false`, vordefinierte Konstanten. Ein Vergleich liefert immer einen Wert vom Typ `bool`.
- Die Lektion kennt nur ganze Zahlen vom Typ `int` und Variablen mit `var` und `:=` aus der Lektion „Das erste eigene Programm“. Strings vergleicht die Lektion in Schritt 2 mit Texten in Anführungszeichen, wie aus `fmt.Println("Hallo")` bekannt. Den Typ `string` erklärt die Lektion „Strings in Go“. Gleitkommazahlen kommen in einer späteren Lektion.
- Bindungsstärke von stark nach schwach, wie im Kurstext in Abschnitt 4.1.2: einstellige Operatoren wie `!` und das Minus vor einer Zahl; `*`, `/` und `%`; `+` und `-`; die sechs Vergleichsoperatoren; `&&`; `||`. Operatoren mit gleicher Bindungsstärke wertet Go von links nach rechts aus.
- Funktionen kommen erst in Kapitel 7. Für das Programm mit der Funktion `pruefe` erklärt Schritt 4 in einem Satz, was der Aufruf `pruefe()` tut: Er führt die Zeilen zwischen den geschweiften Klammern von `pruefe` aus und liefert den Wert hinter `return`.
- Grün hinterlegt heißt auf der Seite `true`, rot hinterlegt `false`.
- Jeder Schritt 1 bis 6 außer Schritt 5 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt den blauen Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Schritt 5 besteht aus vier Programmen mit Auflösung.
- Der Kurstext nennt für `fmt.Printf` das Verb `%v` für das Standardformat. Das Verb `%t` für Wahrheitswerte zeigt die Lektion nicht, es steht nicht im Kurstext.
- Auf der Seite läuft kein Go. Der Browser rechnet.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf der Lektion „Das erste eigene Programm“ aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - `x := 7`, `x = x + 3`, `fmt.Println(x)`: Was gibt das Programm aus? `10`.
  - Welchen Wert hat `2 + 3*4`? 14, Punkt vor Strich.
  - Worin unterscheiden sich `x := 7` und `x = 7`? `:=` deklariert eine neue Variable, `=` weist einer vorhandenen Variable einen Wert zu.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.3.5
- 3.3.6

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text nennt Fragen, die ein Programm mit wahr oder falsch beantwortet: volljährig, Öffnungszeit, Schaltjahr. Für diese Werte hat Go den Typ `bool`, ein Wert dieses Typs heißt Wahrheitswert.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Wahrheitswerte?“ mit drei Punkten: Entscheiden, in Kapitel 5 steuert ein Wahrheitswert die if-Anweisung und die Schleife; Bedingungen zusammensetzen, ein Alter zwischen 18 und 67 mit `&&` in einer Bedingung; Fehler vermeiden, die Kurzschluss-Auswertung in `x != 0 && 100/x > 10` schützt vor einer Division durch 0.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die neun Schritte der Lektion; Schritt 8 nennt vier kleine Programme, darunter das Schaltjahr, Schritt 9 ist der Bezug zum Kurstext.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.3.3
- 4.5

## Schritt 1: Der Typ bool

Reiter: bool

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: eine Variable vom Typ bool“ mit einer kurzen Einleitung. Darin stehen vier Knöpfe für den Wert in der ersten Zeile: `true`, `false`, `0` und `"true"`. Darunter steht das Programm `var licht bool = …` und `fmt.Println(licht)`, darunter ein Kasten mit der Ausgabe oder der Meldung des Compilers. Bei `0` und `"true"` übersetzt Go das Programm nicht, der Kasten ist dann rot umrandet.
- Nach der Demo unter „Der Typ bool“: Der Text erklärt die zwei Werte `true` und `false`, klein und ohne Anführungszeichen. Ein festes Programm zeigt `var regen bool = true`, `sonne := false` und `fmt.Println(regen, sonne)` mit der Ausgabe `true false`.
- Ein Satz sagt: Einer Variable vom Typ `bool` lässt sich nur `true` oder `false` zuweisen, keine Zahl und kein Text.
- Am Ende steht der blaue Kasten „Teste dich“ mit zwei Fragen: was `var a bool = true`, `a = false`, `fmt.Println(a)` ausgibt, und welchen Typ `fertig` nach `fertig := false` hat.

### Handgriffe

- Einen der vier Werte wählen. Eigene Werte lassen sich nicht eingeben.

### Abschnitte des Kurstexts

- 3.3.3
- 4.5

## Schritt 2: Vergleichen

Reiter: vergleichen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: zwei Zahlen, sechs Vergleiche“ mit einer kurzen Einleitung. Darin stehen Knöpfe `a - 1`, `a + 1`, `b - 1`, `b + 1` und drei Beispiele. Darunter stehen die Werte von a und b und eine Tabelle mit den sechs Vergleichen, eingesetzt und mit ihrem Wert, grün für `true`, rot für `false`.
- Nach der Demo unter „Die Vergleichsoperatoren“: Eine Tabelle nennt die sechs Vergleichsoperatoren `==`, `!=`, `<`, `<=`, `>` und `>=` und wann der Vergleich `true` ist.
- Ein festes Programm zeigt `alter := 17`, `volljaehrig := alter >= 18`, `fmt.Println(volljaehrig)` mit der Ausgabe `false`.
- Ein Satz sagt: Die Vergleichsoperatoren binden schwächer als die Rechenoperatoren, `10*5 == 70-20` ist `true`.
- Unter „Strings vergleichen“: Einen String kennen die Studenten aus `fmt.Println("Hallo")`, mit Link auf die Lektion „Strings in Go“. `<`, `<=`, `>` und `>=` gibt es auch für Strings. Go vergleicht Zeichen für Zeichen von links, das erste Paar verschiedener Zeichen entscheidet, ist ein String vorher zu Ende, ist der längere der größere. Das heißt lexikographische Ordnung. Jedes Zeichen hat eine Nummer: Ziffern 48 bis 57, Großbuchstaben 65 bis 90, Kleinbuchstaben 97 bis 122. Ein festes Programm zeigt die fünf Vergleiche aus dem Kurstext, alle `true`: `"Maus" > "Katze"`, `"Katzen" > "Katze"`, `"affe" > "Ziege"`, `"sieben" > "8"`, `"56" > "199"`. Ein Satz sagt, dass Go Zeichen und keine Zahlen vergleicht, deshalb ist `"10" < "9"` wahr.
- Am Ende steht der blaue Kasten „Teste dich“ mit drei Fragen: der Wert von `x*2 >= 15` bei x gleich 7, mit welchem Operator man „höchstens 100“ prüft, und der Wert von `"Zebra" < "apfel"`, nämlich `true`, weil `Z` die Nummer 90 hat und `a` die Nummer 97.

### Handgriffe

- a oder b um 1 erhöhen oder vermindern, jeweils von −20 bis 20, oder ein Beispiel wählen: 3 und 7, 5 und 5, 8 und −2.

### Abschnitte des Kurstexts

- 4.1
- 4.1.2
- 4.5.2

## Schritt 3: Verknüpfen

Reiter: verknuepfen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Liegt x im Bereich?“ mit einer kurzen Einleitung. Darin stehen fünf Knöpfe für x und vier Knöpfe für den Ausdruck: `x >= 0 && x <= 9`, `x < 0 || x > 9`, `!(x >= 0 && x <= 9)` und `0 <= x <= 9`. Darunter steht das Programm, darunter in Kästen der linke und der rechte Vergleich mit ihren Werten und bei `!` die Umkehrung. Ein Kasten darunter sagt den Wert in Worten. Bei `0 <= x <= 9` steht dort die Meldung des Compilers, der Kasten ist rot umrandet.
- Die Demo zeigt die Werte beider Vergleiche. Ein Satz unter der Demo sagt, dass Go den rechten Vergleich nicht immer auswertet: Steht das Ergebnis nach dem linken schon fest, lässt Go den rechten weg. Das zeigt Schritt 4.
- Nach der Demo unter „Die logischen Operatoren“: Eine Liste erklärt `!` als Negation, `&&` als Konjunktion oder AND-Verknüpfung, `||` als Disjunktion oder OR-Verknüpfung.
- Eine Wahrheitstabelle zeigt für alle vier Belegungen von a und b die Werte von `!a`, `a && b` und `a || b`.
- Ein Satz zeigt die Bereichsprüfung `x >= 0 && x <= 9` und ihr Gegenteil `x < 0 || x > 9`.
- Der Teil „Was zuerst ausgewertet wird“ nennt die Bindungsstärken in einer nummerierten Liste und erklärt, warum `!(x >= 0 && x <= 9)` die Klammer braucht.
- Am Ende steht der blaue Kasten „Teste dich“ mit zwei Fragen zu x gleich 15 und zu einem Tag außerhalb von 1 bis 31.

### Handgriffe

- x wählen: −3, 0, 5, 9 oder 12. Einen der vier Ausdrücke wählen. Eigene Werte und Ausdrücke lassen sich nicht eingeben.

### Abschnitte des Kurstexts

- 4.1.2
- 4.5

## Schritt 4: Kurzschluss-Auswertung

Reiter: kurzschluss

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: x wählen und die Reihenfolge tauschen“ mit einer kurzen Einleitung. Darin stehen vier Knöpfe für x und zwei Knöpfe für die Reihenfolge: `x != 0 && 100/x > 10` wie im Kurstext, oder `100/x > 10 && x != 0`.
- Darunter steht der Ausdruck mit farbigen Teilen und darunter die Auswertung in zwei Zeilen „Zuerst“ und „Danach“ und das Ergebnis. Grün heißt wahr, rot falsch, grau und durchgestrichen heißt, Go wertet den Teil nicht aus, schwarz heißt, bei diesem Teil bricht das Programm ab.
- Darunter steht das Programm mit der Ausgabe als Kommentar. Steht die Division links und ist x gleich 0, bricht das Programm mit `panic: runtime error: integer divide by zero` ab.
- Nach der Demo unter „Der linke Operand zuerst“: Der Text erklärt: Bei `&&` und `||` wertet Go zuerst den linken Operanden aus und den rechten nur, wenn das Ergebnis noch nicht feststeht. Bei `&&` mit linkem `false` und bei `||` mit linkem `true` lässt Go den rechten aus. Am Wert ändert das nichts, es spart Rechenzeit, und der linke Teil kann den rechten schützen.
- Unter „Ein Funktionsaufruf als Operand“: Ein Operand kann ein Funktionsaufruf sein, und wertet Go ihn nicht aus, ruft es die Funktion nicht auf. Ein Satz sagt, dass das Programm an Listing 4.2 im Kurstext anknüpft und das Listing aus Urheberrechtsgründen nicht abgedruckt ist. Ein Satz sagt, dass Funktionen erst in Kapitel 7 kommen, und was der Aufruf `pruefe()` tut. Darunter steht ein eigenes Programm: `pruefe` gibt `pruefe läuft` aus und liefert `true`, `main` gibt `false && pruefe()` und `false || pruefe()` aus. Darunter steht die Ausgabe `false`, `pruefe läuft`, `true`: Bei `&&` fehlt die Zeile von `pruefe`, bei `||` erscheint sie vor dem Ergebnis. Der Text erklärt das und nennt die Ausgabe von `pruefe` einen Seiteneffekt, der vom Wert des linken Operanden abhängt.
- Am Ende steht der blaue Kasten „Teste dich“ mit drei Fragen: x gleich 4 mit `x != 0 && 100/x > 10`, x gleich 0 mit `x == 0 || 100/x > 10`, und was `fmt.Println(true || pruefe())` ausgibt, nämlich nur `true`, ohne Aufruf von `pruefe`.

### Handgriffe

- x wählen: 0, 5, 10 oder 20. Die Reihenfolge wählen. Die Zahl 100 und der Vergleich mit 10 stehen fest.

### Abschnitte des Kurstexts

- 4.5.1

## Schritt 5: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Vier Kästen mit je einem kurzen Programm. Die Zeilen stehen im Rumpf von `main`. Unter jedem Programm steht eine aufklappbare „Auflösung“.
- „= statt ==“: `x := 5`, `fmt.Println(x = 5)`. Go meldet einen Syntaxfehler, eine Zuweisung hat keinen Wert.
- „Der Vorrang von !“: `x := 3`, `fmt.Println(!x > 5)`. Go meldet, dass `!` für `int` nicht definiert ist. Richtig ist `!(x > 5)`.
- „Ein Wahrheitswert ist keine Zahl“: `fertig := true`, `fmt.Println(fertig == 1)`. Go meldet unterschiedliche Typen. Die Auflösung nennt C++ zum Vergleich und dass `false < true` in Go nicht geht.
- „&& vor ||“: Ein Kind unter 6 oder ein Gast ab 65 soll nur mit Ausweis frei hereinkommen. `alter := 4`, `ausweis := false`, `fmt.Println(alter < 6 || alter >= 65 && ausweis)` gibt `true` aus, weil `&&` stärker bindet. Mit Klammern um den linken Teil ergibt sich `false`.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 4.1
- 4.1.2
- 4.5.2

## Schritt 6: Ausgabe

Reiter: ausgabe

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Wahrheitswert, fünf Ausgaben“ mit einer kurzen Einleitung. Darin stehen zwei Knöpfe für b, `true` und `false`. Eine Tabelle zeigt fünf Anweisungen und ihre Ausgabe: `fmt.Println(b)`, `fmt.Println("b ist", b)`, `fmt.Printf("%v\n", b)`, `fmt.Printf("b = %v\n", b)` und `fmt.Printf("%d\n", b)`. Die letzte gibt `%!d(bool=true)` oder `%!d(bool=false)` aus.
- Ein Link führt zur Lektion „Formatierte Ausgabe mit fmt.Printf“.
- Nach der Demo unter „Println und Printf“: Der Text erklärt: `fmt.Println` gibt einen Wahrheitswert als Wort `true` oder `false` aus, `fmt.Printf` mit `%v` genauso. Ein Verb für Zahlen wie `%d` passt nicht, Go übersetzt das Programm trotzdem, und die Ausgabe zeigt einen Hinweis, der mit `%!` beginnt.
- Am Ende steht der blaue Kasten „Teste dich“ mit einer Frage zu `fmt.Printf("%v und %v\n", 2 > 3, !false)`.

### Handgriffe

- b auf `true` oder `false` setzen.

### Abschnitte des Kurstexts

- 4.2

## Schritt 7: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D: zu `x > 10 && x < 12` mit x gleich 12; welche Zeile Go nicht übersetzt; was bei `10/x > 1 || x == 0` mit x gleich 0 geschieht; was `a || b && !a` mit a gleich true und b gleich false ausgibt.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die übergreifenden Quizseiten stehen nicht hier, sondern unter „Nächste Schritte“ in Schritt 8.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.1.2
- 4.5
- 4.5.1

## Schritt 8: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Der Teil „Ist ein Jahr ein Schaltjahr?“ erklärt die Regel: durch 4 teilbar, aber nicht durch 100, außer durch 400. 2024 und 2000 sind Schaltjahre, 2023 und 1900 nicht. Er erklärt den Operator `%` für den Rest einer ganzzahligen Division und dass `%` so stark bindet wie `*`. Ein Link führt zur Lektion „Rechnen mit Ganzzahlen“.
- Drei Vorschläge: im Programm „Schaltjahr“ andere Jahre einsetzen; dort Klammern setzen und prüfen, ob sich die Ausgabe ändert; im Programm „Division schützen“ die zwei Teile um `&&` vertauschen.
- Ein Kasten mit vier Programmen zur Auswahl. Dort steht ein Editor mit „Ausführen“, wenn die Lektion im Editorlotsen läuft:
  - „Schaltjahr“: `jahr := 2024`, `schaltjahr := jahr%4 == 0 && jahr%100 != 0 || jahr%400 == 0`, `fmt.Println(jahr, schaltjahr)`. Ausgabe `2024 true`. Mit 1900 `1900 false`, mit 2000 `2000 true`, mit 2023 `2023 false`.
  - „Öffnungszeit“: `stunde := 14`, `offen := stunde >= 9 && stunde < 18`, Ausgabe `Stunde 14 offen: true` und `geschlossen: false`.
  - „Division schützen“: `x := 0`, `fmt.Println(x != 0 && 100/x > 10)`. Ausgabe `false`. Vertauscht bricht das Programm mit `panic: runtime error: integer divide by zero` ab.
  - „Wahrheitswert und Zahl“: `fertig := true`, `fmt.Println(fertig == 1)`. Go übersetzt das Programm nicht und meldet in Zeile 7: `invalid operation: fertig == 1 (mismatched types bool and untyped int)`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus. Das Schaltjahr gibt `true` oder `false` aus, ohne `if`.
- Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Bytes und Zeichen“, unter „In Kapitel 5“ die Lektion „Die if-Anweisung“ mit dem Programm zum Schaltjahr, die Quiz „bool-Typ und Vergleichsoperatoren“ und „Logische Operatoren“.
- In Kapitel 5 gibt das Programm zum Schaltjahr in der Lektion „Die if-Anweisung“ die Antwort in Worten aus, mit Link.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.5
- 4.5.1
- 4.3.7.1

## Schritt 9: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion nicht der Reihenfolge des Kurstexts folgt und die Bindungsstärken aus Abschnitt 4.1 dazunimmt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
- Aus dem Kurstext stammen: der Typ `bool` mit `true` und `false` (4.5, Seite 93, und schon 3.3.3), die sechs Vergleichsoperatoren (4.1 und 4.5.2), der Vergleich von Strings nach der lexikographischen Ordnung mit den fünf Beispielen (4.5.2), dass Go eine Funktion im rechten Operanden nicht aufruft, wenn das Ergebnis schon feststeht, mit Listing 4.2 (4.5.1, Seiten 95–96; die Lektion zeigt dazu ein eigenes Programm mit `pruefe`, das Listing ist aus Urheberrechtsgründen nicht abgedruckt), die Wahrheitstabelle und die Begriffe Negation, Konjunktion, Disjunktion (4.5), die Bindungsstärken (4.1.2, Seiten 50–52), die Kurzschluss-Auswertung mit `x != 0 && (100 / x) > 10` (4.5.1, Seiten 93–96), dass Go nicht zwischen `bool` und Zahlen umwandelt und `false < true` in C++ und Pascal gilt (Sprachvergleich 4.17 in 4.5.2), das Verb `%v` (4.2) und der Operator `%` (4.3.7.1).
- Zu „Worum es geht“: Unter „Warum Wahrheitswerte?“ stammt der Schutz vor der Division durch 0 aus Abschnitt 4.5.1, Seiten 94–95, die übrigen Gründe ergänzt die Lektion.
- Nicht im Kurstext stehen: die Fallstricke `=` statt `==`, `!x > 5` und `&&` vor `||` als Programme, die Ausgabe von `%d` mit einem Wahrheitswert, die Nummern der Zeichen, `"10" < "9"`, die kurze Erklärung zu Funktionen, das Schaltjahr und alle übrigen Programme.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.3 mit dem ersten Beispiel zur Kurzschluss-Auswertung ohne Go, 5.5.1 Bedingung mit der Lektion „Die if-Anweisung in Go“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.1
- 4.1.2
- 4.2
- 4.5
- 4.5.1
- 4.5.2
