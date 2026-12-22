# Konstanten in Go

Die Seite ist die Lektion 2 zu Kapitel 5 im Neuaufbau. Sie nimmt zusammen, was der Kurstext zu Konstanten sagt: die Deklaration mit `const`, nicht-typisierte Konstanten und konstante Ausdrücke. Schritt 1 zeigt die Deklaration mit und ohne Typ und in einer Klammer. Schritt 2 zeigt, welchen Typ eine Konstante ohne Typangabe hat. Schritt 3 zeigt, was der Compiler beim Übersetzen ausrechnet. Schritt 4 zeigt vier Fallstricke, Schritt 5 die Gründe für eine Konstante und Faustregeln, Schritt 6 ein Quiz mit vier Fragen, Schritt 7 vier kleine Programme zum Ausführen, darunter den Bruttopreis mit einer Konstante für die Mehrwertsteuer. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit vier Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 5.2 des Kurstexts, dazu 4.1.2 für konstante Ausdrücke.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Eine Konstante verbindet einen Namen mit einem festen Wert. Sie wird mit `const` deklariert, der Typ darf fehlen, der Wert ist Pflicht. Eine Zuweisung an eine Konstante übersetzt Go nicht.
- In Go heißt jeder Ausdruck mit festem Wert Konstante, auch ein Literal. Ein Literal und eine benannte Konstante ohne Typangabe sind nicht typisiert, englisch untyped constant: untyped integer für ganze Zahlen, untyped float für Zahlen mit Punkt. Sie nehmen den Typ an, den die Stelle verlangt. Sonst bekommen sie den Standardtyp, `int` oder `float64`. Eine Konstante mit Typangabe behält ihren Typ und wird mit keinem anderen Typ gemischt.
- Ein konstanter Ausdruck besteht nur aus Literalen und Konstanten. Der Compiler rechnet ihn beim Übersetzen aus, mit nicht-typisierten Konstanten auf mindestens 256 Bit genau. Fehler wie eine Division durch 0 oder ein Wert, der nicht in den Typ passt, meldet er beim Übersetzen.
- Jeder Schritt 1 bis 5 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. In Schritt 4 sind die vier Programme mit Auflösung die Demo. Die Fragen in „Teste dich“ nehmen andere Werte als Unterweisung und Demo.
- Abschnitte des Kurstexts nennt die Seite nur im Reiter „Bezug zum Kurstext“. Die Beispiele sind eigene, keine Listings.
- Die Seite verwendet das Paket `math` nicht. `iota` behandelt sie nicht, Abschnitt 5.2 nennt es nicht.
- Die Programme kommen ohne `if` und ohne Schleife aus.
- Auf der Seite läuft kein Go.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf vier früheren aufbaut und der Student die vier Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit aufklappbarer Auflösung:
  - Welchen Wert hat `n` nach `var n int`? 0, der Null-Wert. Link auf die Lektion „Variablen“.
  - In der Lektion „Gleitkommazahlen“ legt ein Programm die Kreiszahl mit `const pi = 3.14159` fest. Was gibt `fmt.Printf("%.3f\n", pi)` aus? `3.142`, die Genauigkeit `.3` verlangt drei Nachkommastellen, die letzte wird gerundet. Link auf Schritt 10 der Lektion „Gleitkommazahlen“. Die Frage fragt nicht, was eine Konstante ist, denn das ist der Stoff dieser Lektion.
  - Warum übersetzt Go `var b int8 = 100 + 100` nicht? Der Compiler rechnet 200 beim Übersetzen aus, das passt nicht in `int8`. Link auf Schritt 6 der Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“.
  - Warum übersetzt Go `f * 2` mit `f` vom Typ `float64`? Go passt den Typ des Literals an. Link auf Schritt 1 der Lektion „Typkonvertierung in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.1.2
- 4.2.1
- 4.7
- 5.1

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text nennt Werte, die sich nie ändern: 24 Stunden am Tag, ein Steuersatz von 19 Prozent, die Kreiszahl π. Eine Konstante verbindet einen Namen mit einem festen Wert und lässt sich nicht ändern. Den Wert kennt der Compiler schon beim Übersetzen.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Konstanten?“ mit drei Punkten: verständlicher Code, `math.Pi` statt einer Zahl mit vielen Stellen; eine Stelle zum Ändern, etwa beim Steuersatz; die Bedeutung eines Werts, eine 12 für Monate oder für Stunden, mit `monateImJahr`.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die acht Schritte der Lektion, Schritt 8 ist der Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2
- 3.3.3
- 5.2

## Schritt 1: Die Deklaration

Reiter: deklaration

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: vier Deklarationen“ mit einer kurzen Einleitung. Darin stehen vier Knöpfe: „mit Typ“, „ohne Typ“, „in einer Klammer“, „ohne Wert“. Der gewählte Knopf ist grün umrandet.
- Darunter stehen die Zeilen im Rumpf von `main` auf dunklem Grund und ein Kasten mit dem Ergebnis. Er ist grün umrandet, wenn Go eine Ausgabe liefert, und rot bei einer Meldung des Compilers. Darunter steht eine Erklärung.
  - mit Typ: `const stundenProTag int = 24`, Ausgabe 24.
  - ohne Typ: `const stundenProTag = 24`, Ausgabe 24.
  - in einer Klammer: `minutenProStunde` und `sekundenProMinute`, je 60, ausgegeben wird ihr Produkt 3600.
  - ohne Wert: `const stundenProTag int`, Meldung `missing init expr for stundenProTag`.
- Nach der Demo unter „Das Schlüsselwort const“: Der Text erklärt `const stundenProTag int = 24`: Schlüsselwort, Name, Typ, Wert. Eine Liste nennt: ohne Typ erlaubt, der Wert ist Pflicht, mehrere Konstanten in einer Klammer.
- Eine Tabelle „Konstante und Variable“ vergleicht Schlüsselwort, Wert in der Deklaration, Typ in der Deklaration und Zuweisung nach der Deklaration.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Welche der Zeilen `const tage = 7`, `const tage int = 7`, `const tage int`, `var tage int` übersetzt Go nicht? Die Auflösung: `const tage int`. Und: Was gibt `fmt.Println(tageProJahr)` aus nach einer Klammer mit `tageProWoche = 7` und `tageProJahr = 52 * tageProWoche`? Die Auflösung: 364.

### Handgriffe

- Einen der vier Knöpfe wählen: Programm, Ergebnis und Erklärung wechseln sofort.
- Die Programme lassen sich hier nicht ändern. Ändern und ausführen lässt sich ein Programm in Schritt 7.

### Abschnitte des Kurstexts

- 5.2
- 3.3.4

## Schritt 2: Mit und ohne Typ

Reiter: typ

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: eine Konstante, drei Verwendungen“ mit einer kurzen Einleitung. Darin stehen zwei Reihen Knöpfe. Erste Reihe „Konstante“: `const faktor = 3` und `const faktor int = 3`. Zweite Reihe „Verwendung“: „mit int8“ (`var a int8 = 5`, `x := a * faktor`), „mit float64“ (`var b float64 = 2.5`, `x := b * faktor`), „allein“ (`x := faktor`). Am Ende steht immer `fmt.Printf("%v %T\n", x, x)`.
- Darunter Programm und Ergebniskasten wie in Schritt 1. Ohne Typangabe: `15 int8`, `7.5 float64`, `3 int`. Mit Typangabe `int`: zweimal die Meldung `mismatched types int8 and int` bzw. `float64 and int`, und allein `3 int`.
- Nach der Demo unter „Literale als Konstanten“: Der Text erklärt: Jeder Ausdruck mit festem Wert heißt Konstante. Ein Literal ist nicht typisiert, untyped integer oder untyped float. Es nimmt den Typ an, den die Stelle verlangt, sonst den Standardtyp `int` oder `float64`. Eine benannte Konstante ohne Typangabe verhält sich wie ihr Literal, eine mit Typangabe behält den Typ. Das Verb `%T` gibt den Typ aus, mit Link auf die Lektion „Typkonvertierung in Go“.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen zu `const anzahl = 4`, `var preis float64 = 2.5`, `x := preis * anzahl`: Wert und Typ von `x`? Die Auflösung: 10 und `float64`. Und mit `const anzahl uint8 = 4`? Die Auflösung: Go übersetzt das Programm nicht, `mismatched types float64 and uint8`.

### Handgriffe

- In jeder Reihe einen Knopf wählen, sechs Möglichkeiten zusammen. Programm und Ergebnis wechseln sofort.

### Abschnitte des Kurstexts

- 5.2
- 5.1
- 4.7

## Schritt 3: Konstante Ausdrücke

Reiter: ausdruecke

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was der Compiler ausrechnet“ mit einer kurzen Einleitung. Darin stehen sechs Knöpfe: „aus Konstanten“ (86400), `1 / 2` (0), `1.0 / 2` (0.5), „sehr groß, geteilt“ (`riesig` hat den Wert 10^24, geteilt durch dreimal 1000000 ergibt 1000000), „sehr groß, ausgegeben“ (Meldung `cannot use riesig (untyped int constant 1000000000000000000000000) as int value in argument to fmt.Println (overflows)`), „durch 0“ (Meldung `invalid operation: division by zero`).
- Darunter Programm und Ergebniskasten wie in Schritt 1.
- Nach der Demo unter „Rechnen beim Übersetzen“: Der Text erklärt den konstanten Ausdruck aus Literalen und Konstanten, Beispiel `24 * 60 * 60` mit dem Wert 86400. Eine Liste: rechts in einer Konstantendeklaration steht ein konstanter Ausdruck ohne Variable; Fehler findet der Compiler beim Übersetzen; mit nicht-typisierten Konstanten rechnet er auf mindestens 256 Bit genau; `1 / 2` ergibt 0.
- Ein gelber Kasten erinnert an `var b int8 = 100 + 100` und an `0.1 + 0.2 == 0.3` mit Literalen, mit Links auf die Lektionen „Ganzzahlen: Typen, Vorzeichen, Überlauf“ und „Gleitkommazahlen“.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Wert von `const minutenProWoche = 7 * 24 * 60`? Die Auflösung: 10080. Ausgabe von `const drittel = 2 / 3` und von `2.0 / 3`? Die Auflösung: `0` und `0.6666666666666666`.

### Handgriffe

- Einen der sechs Knöpfe wählen: Programm, Ergebnis und Erklärung wechseln sofort.

### Abschnitte des Kurstexts

- 4.1.2
- 5.2

## Schritt 4: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Vier Kästen mit je einem kurzen Programm, das Go nicht übersetzt. Die Zeilen stehen im Rumpf von `main`. Unter jedem Programm steht eine aufklappbare „Auflösung“ mit der Meldung und dem Grund.
- „Ein neuer Wert für die Konstante“: `const grenze = 100`, `grenze = 120`. Meldung `cannot assign to grenze (neither addressable nor a map index expression)`.
- „Ein Wert, der erst beim Lauf feststeht“: `var preis float64 = 20`, `const doppelt = 2 * preis`. Meldung `2 * preis (value of type float64) is not constant`. Mit `var doppelt float64 = 2 * preis` gibt das Programm 40 aus.
- „Eine Konstante mit Typ läuft über“: `const hoechstens int8 = 127`, `fmt.Println(hoechstens + 1)`. Meldung `hoechstens + 1 (constant 128 of type int8) overflows int8`. Ohne Typangabe Ausgabe 128, mit einer Variable vom Typ `int8` ohne Meldung -128.
- „Ein Bruchteil für eine ganze Zahl“: `const rabatt = 0.5`, `var stueck int = 10`, `fmt.Println(stueck * rabatt)`. Meldung `rabatt (untyped float constant 0.5) truncated to int`.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `var b byte = groesste + 1` nach `const groesste = 255`? Die Auflösung: nein, 256 passt nicht in `byte`. `const b = x * 3` mit einer Variable `x`? Die Auflösung: nein, `x * 3 (value of type int) is not constant`.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Meldung.

### Abschnitte des Kurstexts

- 5.2
- 4.3.8

## Schritt 5: Aus der Praxis

Reiter: praxis

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: die Zahl 12 suchen“ mit einer kurzen Einleitung. Darin steht die Aufgabe: Ein Jahr hätte 13 Monate, welche Stellen ändern sich? Das Programm rechnet Jahresgehalt (3000.0 mal 12), Monatsbeitrag (1560.0 durch 12) und die Stunde auf der Uhr (15 % 12 ergibt 3).
- Zwei Knöpfe wählen das Programm: „mit Literal 12“ (vier Zahlen 12, drei für die Monate in den Zeilen 7, 8 und 11, eine für die Uhr in Zeile 9) oder „mit Konstante monateImJahr“ (die 12 steht nur in der Deklaration in Zeile 6 und bei der Uhr in Zeile 10).
- Vier Knöpfe zur Suche: „nach 12 suchen“, „nach monateImJahr suchen“, „Suche aufheben“, „von vorn“. Treffer sind gelb markiert.
- Das Programm steht mit Zeilennummern auf dunklem Grund. Jede Zahl 12 ist ein Knopf, ein Klick macht 13 daraus, ein zweiter wieder 12. Eine geänderte Zahl hat einen roten Rand.
- Darunter ein Kasten mit „Treffer der Suche“ und der Ausgabe des Programms, darunter ein Kasten mit Sätzen zum Stand der Aufgabe.
- Nach der Demo unter „Wozu Konstanten“: Eine Liste nennt vier Gründe für eine Konstante: verständlicher Name, eine Stelle zum Ändern, die Bedeutung erkennbar machen, einmal rechnen. Die Gründe stammen aus Abschnitt 5.2, die HTML-Seite nennt den Abschnitt hier nicht.
- Unter „Faustregeln“ sagt ein gelber Kasten, dass die Faustregeln nicht aus dem Kurstext stammen. Die vier Faustregeln: Der Name nennt die Bedeutung; zusammengehörige Konstanten stehen in einer Klammer; der Typ fehlt, solange ihn keine Stelle verlangt; was sich ändert, ist eine Variable.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Wie viele Stellen ändern sich mit den Konstanten `minutenProStunde` und `sekundenProMinute`, wenn eine Minute 100 Sekunden hätte? Die Auflösung: eine. Welcher Name passt zu 1.60934: `zahl`, `einsKommaSechs` oder `kmProMeile`? Die Auflösung: `kmProMeile`.

### Handgriffe

- Programm wählen, suchen, Zahlen anklicken. Die Ausgabe rechnet sofort mit.

### Abschnitte des Kurstexts

- 5.2

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: Welche Deklaration übersetzt Go nicht, danach folgt jeweils `fmt.Println(tage)`? A) `const tage = 365`, B) `const tage int = 365`, C) `const tage int`, richtig, D) `var tage int`.
  - Frage 2: `const anteil = 3 / 4`, `fmt.Println(anteil)`. A) 0.75, B) 0, richtig, C) 1, D) Go übersetzt das Programm nicht.
  - Frage 3: `const grenze int = 10`, `var x float64 = 2.5`, `fmt.Println(x * grenze)`. A) 25, B) 25.0, C) Go übersetzt das Programm nicht, richtig, D) 20.
  - Frage 4: `const k int8 = 100`, `fmt.Println(k * 2)`. A) 200, B) -56, C) Go übersetzt das Programm nicht, richtig, D) 127.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 5.2
- 4.1.2

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Drei Vorschläge zum Ausprobieren: im Programm „Bruttopreis“ den Nettopreis auf 100 setzen (Ausgabe 100.00, 19.00 und 119.00); dort den Steuersatz auf 0.07 setzen, dafür genügt eine Änderung (Ausgabe 49.90, 3.49 und 53.39); im Programm „Preis in Cent“ die dritte Zeile im Rumpf durch `var steuerCent float64 = float64(nettoCent) * mwstSatz` ersetzen (Ausgabe `4990 948.1`).
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Bruttopreis“: `const mwstSatz = 0.19`, `var netto float64 = 49.90`, Steuer und Brutto als Variablen, Ausgabe mit `%7.2f`: `Netto:    49.90 Euro`, `Steuer:    9.48 Euro`, `Brutto:   59.38 Euro`.
  - „Zwei Steuersätze“: eine Klammer mit `regelsatz = 0.19` und `ermaessigt = 0.07`, ein Kabel für 15.00 und ein Buch für 20.00 netto. Ausgabe `Kabel:  17.85 Euro` und `Buch:   21.40 Euro`.
  - „Satz ändern“: `mwstSatz = 0.16` nach der Deklaration. Go übersetzt das Programm nicht und meldet in Zeile 7: `cannot assign to mwstSatz (neither addressable nor a map index expression)`.
  - „Preis in Cent“: `var nettoCent int = 4990`, `var steuerCent int = nettoCent * mwstSatz`. Go übersetzt das Programm nicht und meldet in Zeile 8: `mwstSatz (untyped float constant 0.19) truncated to int`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus.
- Im Editorlotsen steht dort ein Editor mit „Ausführen“, das Programm lässt sich ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Zuweisungen in Go“ und das Quiz „Konstanten in Go“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 5.2
- 4.2.1

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion Abschnitt 5.2 folgt und Stoff aus früheren Abschnitten aufgreift.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 2.2, Seite 9, und 3.3.3, Seite 30, mit `const nullpunkt float64 = -273.15`. Die Gründe unter „Warum Konstanten?“ stammen aus dem Kurstext: verständlicher Code (Seite 124), eine Stelle zum Ändern und die Bedeutung eines Werts (Seite 125). Das Beispiel mit dem Steuersatz unter „Warum Konstanten?“ ergänzt die Lektion.
  - 1 Die Deklaration: 5.2, Seite 124, und 3.3.4, Seite 32, Schlüsselwort `const`.
  - 2 Mit und ohne Typ: 5.2, Seiten 125–126, Expertenwissen 5.6; 5.1, Seite 114, Standardtyp; 4.7, Seiten 109–111.
  - 3 Konstante Ausdrücke: 4.1.2, Seite 52, und 5.2, Seiten 124–126.
  - 4 Fallstricke: 5.2, Seite 124, und 4.3.8, Seiten 78–79.
  - 5 Aus der Praxis: 5.2, Seiten 124–125, die Gründe für eine Konstante. Die Faustregeln ergänzt die Lektion.
  - 6 Quiz: 5.2 und 4.1.2.
  - 7 Selbst ausprobieren: 5.2 und 4.2.1, Seiten 54–57.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 3.3.4 mit `iota` unter den vorgegebenen Bezeichnern, ohne Erklärung im Kurstext; 4.7 mit der Lektion „Typkonvertierung in Go“; 5.3 mit der Lektion „Zuweisungen in Go“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.2
- 4.1.2
- 3.3.3
- 3.3.4
