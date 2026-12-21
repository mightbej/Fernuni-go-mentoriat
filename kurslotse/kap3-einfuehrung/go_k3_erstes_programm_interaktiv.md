# Das erste eigene Programm in Go

Die Seite führt in das erste eigene Go-Programm ein und folgt dabei nicht der Reihenfolge des Kurstexts. Schritt 1 zeigt das Gerüst aus Paketklausel, Importdeklaration und Funktion `main`. Schritt 2 zeigt Anweisungen, Kommentare und Leerraum, Schritt 3 die Deklaration von Variablen mit `var x int = 5` und `x := 5`, Schritt 4 Zuweisung, Auswertung mit Punkt vor Strich und die Ausgabe mit `fmt.Println`. Schritt 5 zeigt die Regeln für Bezeichner und die Schlüsselwörter, Schritt 6 das Lesen einer Meldung des Compilers. Schritt 7 ist ein Quiz mit vier Fragen, Schritt 8 hat vier kleine Programme zum Ausführen, darunter Fläche und Umfang eines Rechtecks. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 3.1 bis 3.3 des Kurstexts, dazu 5.1.1, 5.1.2 und 5.1.5 für die Deklaration mit Typ und Anfangswert, `:=` und die ungenutzte Variable.

Die Seite hat elf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 8 und Bezug zum Kurstext als Schritt 9. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Jedes Programm der Seite hat `package main` in Zeile 1, `import "fmt"` in Zeile 3 und `func main() {` in Zeile 5. Der Rumpf beginnt in Zeile 6 und ist mit einem Tabulator eingerückt. Die Spalte in einer Meldung des Compilers zählt Bytes vom Zeilenanfang, nicht Zeichen: Der Tabulator zählt eins, ein Umlaut wie ä und das ß zählen je zwei.
- Die Programme stehen mit Zeilennummern da. Gelb hervorgehoben ist die Zeile, um die es gerade geht.
- Jeder Schritt 1 bis 6 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt den blauen Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Die Fragen in „Teste dich“ nehmen andere Werte als die Demo.
- In den Demos der Schritte 1, 2, 3 und 5 wählt der Student ein festes Programm. Was Go damit macht, ist verdeckt, bis er „Was macht Go?“ wählt. Er soll es erst vorhersagen.
- Kein Programm verwendet `if`, Schleifen oder eigene Funktionen außer `main`. Eigene Funktionen aus Abschnitt 3.4 kommen im Mentoriat erst mit Kapitel 7.
- Die Lektion ist der Einstieg in Variablen, Thomas' Beschluss vom 2026-11-15. Sie zeigt nur `var x int = 5` mit Typ und Anfangswert, `x := 5` und die Zuweisung mit `=`. Den Null-Wert, `var` ohne Typ oder ohne Wert, `var ( … )`, die Deklaration mehrerer Variablen in einer Zeile, die doppelte Deklaration mit `:=` und alle übrigen Regeln lehrt erst die Lektion „Variablen“ in Kapitel 5. Fragt der Student danach, nennt die Leiste kurz die Antwort und verweist auf diese Lektion. Was im Hauptspeicher geschieht, zeigt die nächste Lektion „Speichermodell“.
- Die Deklaration mit Typ und Anfangswert steht in Abschnitt 5.1.1, die kurze Deklaration mit `:=` in Abschnitt 5.1.2, nicht in Kapitel 3 des Kurstexts. Kapitel 3 nennt `:=` nur in einer Fußnote zu Hinweis 3.6. Die Meldung `declared and not used` steht in Abschnitt 5.1.5. Die Konstantendeklaration aus Abschnitt 3.3.3 nimmt die Seite nicht auf.
- Die Seite verwendet eigene Beispiele, nicht die Listings 3.1 und 3.2 des Kurstexts.
- Auf der Seite läuft kein Go.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf der Lektion „Wie ein Programm entsteht und läuft“ aufbaut, mit einem Link auf diese Lektion.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Was tut der Compiler mit deinem Programm, bevor es läuft? Er übersetzt es in Maschinensprache.
  - In welcher Reihenfolge führt der Rechner die Anweisungen aus? Nacheinander, in der Reihenfolge, in der sie stehen.
  - Laufen bei einem Fehler in Zeile 8, den der Compiler findet, die Zeilen davor? Nein, ohne übersetztes Programm läuft keine Zeile.

### Handgriffe

- Die Auflösungen aufklappen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.1
- 2.7

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Ein Text sagt, dass der Student sein erstes eigenes Programm schreibt.
- Darunter steht ein festes Programm zum Einkauf: `hefte := 3`, `preis := 2`, `versand := 4`, `gesamt := 0`, `gesamt = hefte*preis + versand`, `fmt.Println("Gesamtpreis:", gesamt)`. Darunter seine Ausgabe `Gesamtpreis: 10`. Es ist ein eigenes Beispiel der Lektion. Schritt 4 wertet seinen Ausdruck aus.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Variablen?“ mit zwei Punkten: Werte benennen, `hefte`, `preis` und `versand` sagen, wofür eine Zahl steht, der Ausdruck `3*2 + 4` sagt das nicht; Werte austauschen, kostet ein Heft 3 Euro, ändert der Student nur die Zeile `preis := 2`, den neuen Gesamtpreis rechnet das Programm selbst aus.
- Ein Satz sagt, dass in Schritt 1 bis 6 zuerst mit der Demo ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Eine Liste nennt die neun Schritte der Lektion, Schritt 9 ist der Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.2
- 3.3

## Schritt 1: Das Gerüst

Reiter: geruest

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Teil fehlt“ mit einer kurzen Einleitung. Darin vier Knöpfe: „vollständig“, „ohne import“, „ohne Aufruf“, „start statt main“. Darunter das gewählte Programm mit Zeilennummern, der Knopf „Was macht Go?“, danach die Ausgabe oder Meldung in einem dunklen Kasten und ein Satz der Seite dazu. Ein Kasten mit Meldung ist rot umrandet.
  - vollständig: Ausgabe `Guten Morgen!`.
  - ohne import: `.\main.go:4:2: undefined: fmt`.
  - ohne Aufruf: `.\main.go:3:8: "fmt" imported and not used`.
  - start statt main: `runtime.main_main·f: function main is undeclared in the main package`, ohne Zeilennummer.
- Nach der Demo unter „Die drei Teile“: Zuerst steht das kürzeste Programm mit `fmt.Println("Guten Morgen!")` im Rumpf. Es ersetzt das Hello-World-Programm aus Listing 3.1.
- Eine Liste erklärt die drei Teile: Paketklausel `package main`, Importdeklaration `import "fmt"` mit Paket und Standardbibliothek und der Pflicht des Programms, jedes importierte Paket zu verwenden, und die Funktionsdeklaration `func main() { … }` mit Funktionsrumpf. `main` ist der Einstiegspunkt, das Programm endet mit ihrem Rumpf.
- Ein Absatz erklärt den Aufruf `fmt.Println`, das Argument und das String-Literal. Ein zweiter Absatz nennt `go run main.go`.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: Was geben `fmt.Println("Eins")` und `fmt.Println("Zwei")` aus? Übersetzt Go ein Programm mit `import "math"`, das `math` nicht verwendet? Die Auflösungen: zwei Zeilen; nein, `"math" imported and not used`.

### Handgriffe

- Eines der vier Programme wählen. Die Ausgabe oder Meldung ist dann wieder verdeckt.
- „Was macht Go?“ wählen: Ausgabe oder Meldung erscheinen.
- Die Programme lassen sich hier nicht ändern.

### Abschnitte des Kurstexts

- 3.1
- 3.2

## Schritt 2: Anweisungen, Kommentare, Leerraum

Reiter: anweisungen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: fünf Programme, zwei Zeilen Ausgabe“ mit einer kurzen Einleitung. Darin fünf Knöpfe, aufgebaut wie in Schritt 1:
  - mit Kommentaren: Zeilenkommentar in Zeile 6 und am Ende von Zeile 8, Blockkommentar in Zeile 9 und 10, der einen dritten Aufruf auskommentiert. Ausgabe `Erste Zeile` und `Zweite Zeile`.
  - ohne Kommentare: gleiche Ausgabe.
  - viel Leerraum: `package` und `main` in zwei Zeilen, zusätzliche Leerzeichen, im String-Literal `"Erste   Zeile"` drei Leerzeichen. Ausgabe `Erste   Zeile` und `Zweite Zeile`.
  - zwei Anweisungen in einer Zeile ohne Semikolon: `.\main.go:6:29: syntax error: unexpected name fmt at end of statement`.
  - mit Semikolon: läuft, Ausgabe zwei Zeilen. `gofmt` schriebe die Anweisungen in zwei Zeilen.
- Nach der Demo unter „Anweisungen“: Der Text erklärt Anweisung und Ausführung nacheinander, das Semikolon, das Go am Zeilenende selbst setzt, und dass zwei Anweisungen in einer Zeile ein Semikolon dazwischen brauchen.
- Der Teil „Kommentare“ erklärt Zeilenkommentar mit `//` und Blockkommentar mit `/* … */` und das Auskommentieren.
- Der Teil „Leerraum“ erklärt Leerzeichen, Tabulatoren und Zeilenumbrüche: Leerraum trennt die Teile des Programms, wie viel davon dazwischen steht, spielt keine Rolle. Nur am Zeilenende kann Go ein Semikolon setzen. Dazu die Ausnahme im String-Literal und das Einrücken mit Tabulator.
- Am Ende „Teste dich“ mit zwei Fragen: Was gibt `fmt.Println("a  b") // c d` aus? Was gibt `/* fmt.Println("A") */ fmt.Println("B")` aus? Die Auflösungen: `a  b` mit zwei Leerzeichen; nur `B`.

### Handgriffe

- Eines der fünf Programme wählen und „Was macht Go?“ wählen.
- Die Programme lassen sich hier nicht ändern.

### Abschnitte des Kurstexts

- 3.2
- 3.3.1
- 3.3.2

## Schritt 3: Variablen

Reiter: variablen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: sechs Deklarationen“ mit einer kurzen Einleitung. Darin sechs Knöpfe. Jedes Programm deklariert in Zeile 6 eine Variable und gibt sie danach aus:
  - `var anzahl int = 3`: 3. `anzahl := 3`: 3, Typ `int`. `preis := 2.5`: 2.5, Typ `float64`. `gruss := "Hallo"`: `Hallo`, Typ `string`.
  - `var anzahl int = 2.5`: `.\main.go:6:19: cannot use 2.5 (untyped float constant) as int value in variable declaration (truncated)`. Der Anfangswert passt nicht zum Typ.
  - `anzahl := 3`, dann `anzahl = 4`: Ausgabe 4.
- Nach der Demo unter „Variable und Typ“: Der Text erklärt Variable, Typ, Wertebereich und statische Typisierung. Eine Tabelle nennt `int`, `float64`, `string` und `bool` mit Beispielen.
- Der Teil „Die Deklaration mit var“ erklärt die vier Teile von `var anzahl int = 3`: Schlüsselwort, Name, Typ, Anfangswert. Der Anfangswert muss zum Typ passen.
- Der Teil „Die kurze Deklaration mit :=“ erklärt `anzahl := 3`, den Deklarationsoperator und dass Go den Typ aus dem Wert bestimmt: ganze Zahl `int`, Zahl mit Punkt `float64`, Text in Anführungszeichen `string`. `:=` erzeugt immer eine neue Variable, einer bestehenden weist man mit `=` einen neuen Wert zu.
- Ein Satz sagt, dass Go weitere Formen der Deklaration kennt, zum Beispiel ohne Anfangswert, und verlinkt die Lektion „Variablen“ in Kapitel 5.
- Am Ende „Teste dich“ mit drei Fragen: Typen von `t := 36.6` und `n := 36`; übersetzt Go `var name string = 5`?; wie lautet `var name string = "Ada"` als kurze Deklaration? Die Auflösungen: `float64` und `int`; nein, `cannot use 5 (untyped int constant) as string value in variable declaration`; `name := "Ada"`.

### Handgriffe

- Eine der sechs Deklarationen wählen und „Was macht Go?“ wählen.
- Die Programme lassen sich hier nicht ändern.

### Abschnitte des Kurstexts

- 3.3.3
- 5.1.1
- 5.1.2

## Schritt 4: Rechnen und ausgeben

Reiter: rechnen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: einen Ausdruck auswerten“ mit einer kurzen Einleitung. Darin steht das Programm zum Einkauf aus „Worum es geht“ mit `hefte = 3`, `preis = 2`, `versand = 4`. Vier Knöpfe wählen den Ausdruck in Zeile 10: `hefte*preis + versand` (10), `versand + hefte*preis` (10), `(hefte + versand) * preis` (14), `hefte*preis + versand - 1` (9). Zeile 10 ist gelb.
- Darunter die Schritte der Auswertung untereinander, die neueste gelb, mit einer grauen Erklärung dahinter. Darunter ein Satz der Seite und die Ausgabe des Programms, zum Beispiel `Gesamtpreis: 10`. Die Ausgabe erscheint erst nach dem letzten Schritt.
- Nach der Demo unter „Die Zuweisung“: Der Text erklärt die Zuweisung: links die Variable, rechts ein Ausdruck, der alte Wert ist danach verloren, der Wert muss zum Typ passen.
- Ein gelber Kasten sagt: `=` ist kein Gleichheitszeichen, Gleichheit prüft man mit `==`.
- Der Teil „Ausdrücke“ erklärt Operanden, Operatoren und die Auswertung: Punkt vor Strich, gleiche Bindungsstärke von links nach rechts, Klammern zuerst.
- Der Teil „Ausgabe“ erklärt `fmt.Println` mit mehreren Argumenten, mit Leerzeichen dazwischen, ohne Argument eine leere Zeile, und die Verkettung zweier Strings mit `+`.
- Am Ende „Teste dich“ mit drei Fragen: `a := 5`, `a = a*2 + 1`; `fmt.Println("Summe:", 2+3*4)`; `fmt.Println("x"+"y", "z")`. Die Auflösungen: 11; `Summe: 14`; `xy z`.

### Handgriffe

- Einen der vier Ausdrücke wählen: Die Auswertung beginnt von vorn.
- „nächster Schritt“ und „von vorn“.
- Die Werte der Variablen lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 3.3.5
- 3.3.6
- 3.3.7

## Schritt 5: Bezeichner

Reiter: bezeichner

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: sieben Namen“ mit einer kurzen Einleitung. Darin sieben Knöpfe. Jedes Programm hat in Zeile 6 `var <Name> int = 5` und in Zeile 7 `fmt.Println(<Name>)`:
  - `alter2`, `mein_name`, `größe`: zulässig, Ausgabe 5.
  - `2alter`: `.\main.go:6:6: syntax error: unexpected literal 2, expected name` und eine Folgemeldung zu Zeile 7.
  - `mein-name`: `.\main.go:6:10: syntax error: unexpected -, expected type`.
  - `func`: `.\main.go:6:6: syntax error: unexpected keyword func, expected name` und die Folgemeldung `.\main.go:7:18: syntax error: unexpected ), expected (`. Hinter `func` erwartet der Compiler die öffnende Klammer einer Funktion und findet `)`.
  - `preis`, ausgegeben als `Preis`: `declared and not used: preis` und `undefined: Preis`.
- Nach der Demo unter „Die Regeln für Bezeichner“: Der Text erklärt Programmelement, Bezeichner und Deklaration und die zwei Regeln: erstes Zeichen Buchstabe oder Unterstrich, danach Buchstaben, Ziffern und Unterstrich. Buchstaben aus Unicode wie ä, ö, ü und ß sind erlaubt. Go unterscheidet Groß- und Kleinbuchstaben. In den Programmen des Kurses beginnen Bezeichner klein. Was ein großer Anfangsbuchstabe bewirkt, erklärt die Seite nicht.
- Der Teil „Schlüsselwörter“ nennt die 25 Schlüsselwörter als Liste. Vier davon kennt der Student aus der Lektion: `package`, `import`, `func`, `var`.
- Am Ende „Teste dich“ mit einer Frage: Welche von `zahl_1`, `1zahl`, `var`, `über`, `preisInEuro`, `a b` sind zulässig? Die Auflösung: `zahl_1`, `über`, `preisInEuro`.

### Handgriffe

- Einen der sieben Namen wählen und „Was macht Go?“ wählen.
- Eigene Namen lassen sich hier nicht eingeben, wohl aber in Schritt 8 im Editor.

### Abschnitte des Kurstexts

- 3.3.4

## Schritt 6: Fehler finden

Reiter: fehler

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: drei Programme mit je einem Fehler“ mit einer kurzen Einleitung. Darin drei Knöpfe für drei Programme, jedes in drei Stufen: lesen, übersetzen, korrigieren. Bei „übersetzen“ ist die gemeldete Zeile gelb, die Meldung steht im roten Kasten.
  - A: Monate. `fmt.Println("Monate:" monate)` ohne Komma. Meldung `.\main.go:8:24: syntax error: unexpected name monate in argument list; possibly missing comma or )`. Korrigiert: `Monate: 228`.
  - B: Text und Zahl. `fmt.Println("Monate: " + monate)`. Meldung `.\main.go:8:14: invalid operation: "Monate: " + monate (mismatched types untyped string and int)`. Korrigiert mit zwei Argumenten: `Monate: 228`.
  - C: Klammer. `func main()` in Zeile 5, `{` allein in Zeile 6. Meldung `.\main.go:6:1: syntax error: unexpected semicolon or newline before {`. Korrigiert: `Jahre: 19`.
- Nach der Demo unter „Die Meldung des Compilers“: Ein Satz sagt, dass der Compiler bei Fehlern das Programm nicht übersetzt und oft mehrere Meldungen untereinander ausgibt. Eine spätere Meldung ist manchmal nur eine Folge einer früheren, wie in Schritt 5 bei `2alter`. Man beginnt mit der ersten Meldung.
- Darunter steht eine Meldung als Beispiel. Eine Liste erklärt ihre Teile: Datei, Zeile, Spalte und den Text. Die Spalte zählt Bytes vom Zeilenanfang, nicht Zeichen: Ein Tabulator, eine Ziffer und ein Buchstabe ohne Umlaut zählen je eins, ein Umlaut wie ä und das ß je zwei. Der Fehler steht an der genannten Stelle oder kurz davor.
- Der Teil „Ein Zeilenumbruch mit Bedeutung“ sagt, dass eine öffnende Klammer nie am Anfang einer neuen Zeile steht, weil Go am Zeilenende selbst ein Semikolon setzt.
- Der Teil „Fehler ohne Meldung“ sagt, dass der Compiler falsche Rechnungen nicht findet.
- Am Ende „Teste dich“ mit zwei Fragen: die Meldung `declared and not used: summe`, und ein Programm für 2 Tickets zu 8 Euro mit 3 Euro Gebühr je Ticket, das mit `anzahl*preis + gebuehr` und `fmt.Println("Kosten:", kosten)` ohne Meldung `Kosten: 19` statt 22 ausgibt.

### Handgriffe

- Eines der drei Programme wählen: Es beginnt bei Stufe 1.
- „weiter“, „zurück“ und „von vorn“.
- Fragt der Student nach einem Programm, dessen Meldung er noch nicht aufgedeckt hat, bekommt er einen Hinweis auf den Weg und nicht gleich den Fehler.

### Abschnitte des Kurstexts

- 3.3.2
- 5.1.5

## Schritt 7: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `x := 4`, `x = x + x*2`, `fmt.Println(x)`. A) 16, B) 12, richtig, C) 8, D) Go übersetzt das Programm nicht.
  - Frage 2: Welchen Typ bekommt `n` bei `n := 7.0`? A) `int`, B) `float64`, richtig, C) `string`, D) Go übersetzt die Zeile nicht. Der Punkt macht den Typ `float64`, auch wenn hinter dem Punkt nur eine Null steht.
  - Frage 3: `fmt.Println("Tage:", 3*7, "Wochen:", 3)`. A) `Tage: 21 Wochen: 3`, richtig, B) ohne Leerzeichen, C) mit `3*7`, D) mit Komma.
  - Frage 4: `var a int = 2`, `fmt.Println("fertig")`. A) gibt fertig aus, B) gibt 2 aus, C) `declared and not used: a`, richtig, D) `"fmt" imported and not used`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die übergreifenden Quizseiten stehen nicht hier, sondern unter „Nächste Schritte“ in Schritt 8.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 3.3.3
- 3.3.5
- 3.3.7

## Schritt 8: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Vier Vorschläge zum Ausprobieren: im Programm „Rechteck“ Länge 12 und Breite 5 (Fläche 60, Umfang 34); `2*länge + breite` statt `2 * (länge + breite)` (Umfang 18, Go meldet nichts); Fläche und Umfang mit einem Aufruf von `fmt.Println` ausgeben (`Fläche: 28 Umfang: 22`); im Programm „Gemischte Typen“ eine Zeile so ändern, dass Go übersetzt, zum Beispiel `breite := 4.0`.
- Ein Kasten mit vier Programmen zur Auswahl. Dort steht ein Editor mit „Ausführen“, wenn die Lektion im Editorlotsen läuft:
  - „Rechteck“: `länge := 7`, `breite := 4`, `fläche := länge * breite`, `umfang := 2 * (länge + breite)`, zwei Ausgaben. Ausgabe `Fläche: 28` und `Umfang: 22`.
  - „Rechteck mit Kommazahlen“: `länge := 2.5`, `breite := 4.0`. Ausgabe `Fläche: 10` und `Umfang: 13`. `fmt.Println` gibt eine Gleitkommazahl ohne Nachkommastellen aus, wenn sie keine hat.
  - „Einkauf“: das Programm aus „Worum es geht“. Ausgabe `Gesamtpreis: 10`.
  - „Gemischte Typen“: `länge := 2.5`, `breite := 4`. Go übersetzt nicht: `.\main.go:8:13: invalid operation: länge * breite (mismatched types float64 and int)` und die gleiche Meldung zu Zeile 9. Die Spalte 13 in Zeile 8 zählt Bytes: Das ä in `fläche` belegt zwei, nach Zeichen wäre es Spalte 12. Wie man Typen umwandelt, zeigt später die Lektion „Typkonvertierung in Go“; der Satz mit dem Link steht unter den Vorschlägen bei „Zwei Typen“.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die Lektion „Speichermodell: Name, Typ und Adresse“ als nächste Lektion, die Lektionen „Variablen in Go“ und „Bezeichner und Schlüsselwörter in Go“ als Vertiefung und vier Quiz zu Kapitel 3.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 3.3
- 3.3.3
- 3.3.5

## Schritt 9: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion die Abschnitte 3.1 bis 3.3 mit eigenen Beispielen statt der Listings zusammennimmt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 2.1, Seiten 5–8, und 2.7, Seiten 17–19. Die Gründe unter „Warum Variablen?“ ergänzt die Lektion.
  - 1 Das Gerüst: 3.1, Seite 21, und 3.2, Seiten 22–24. Das Programm mit „Guten Morgen!“ ersetzt Listing 3.1.
  - 2 Anweisungen, Kommentare, Leerraum: 3.2, 3.3.1, Seiten 26–27, und 3.3.2, Seiten 27–29. Dazu 2.8, Seite 19, Idiomatic Go: Zeilenumbrüche und Einrückungen erhöhen die Lesbarkeit.
  - 3 Variablen: 3.3.3, Seiten 29–30, 5.1.1, Seiten 114–116, und 5.1.2, Seiten 116–118. Aus 5.1.1 stammt die Deklaration mit Typ und Anfangswert, aus 5.1.2 die kurze Deklaration. Den Null-Wert und die übrigen Formen der Deklaration aus 3.3.3 und 5.1 zeigt erst die Lektion „Variablen“. Die Konstantendeklaration aus 3.3.3 nimmt die Lektion nicht auf.
  - 4 Rechnen und ausgeben: 2.3, Seiten 10–11, Ausdrücke und Zuweisungen, 3.3.5, Seiten 33–35, 3.3.6, Seiten 35–36, und 3.3.7, Seite 36.
  - 5 Bezeichner: 3.3.4, Seiten 30–32.
  - 6 Fehler finden: 3.3.2 für die öffnende Klammer und ihre Meldung, 5.1.5, Seiten 122–123, für die ungenutzte Variable. Der Kurstext druckt dort den älteren Wortlaut `b declared but not used`, Go meldet `declared and not used: b`. Wie man eine Meldung liest und dass die Spalte Bytes zählt, ergänzt die Lektion.
  - 7 Quiz: 3.2 bis 3.3.7.
  - 8 Selbst ausprobieren: 3.3 bis 3.3.7. Ein Rechteck berechnet auch Listing 3.3 in Abschnitt 3.4, dort mit eigenen Funktionen.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2 mit der Lektion „Speichermodell“, 2.6, Seiten 15–17, Unterprogramme und Funktionen, und 3.4 Funktionen, beide kommen im Mentoriat mit Kapitel 7, 4.1 mit der Lektion „Rechnen mit Ganzzahlen“, 4.2 mit der Lektion „Formatierte Ausgabe mit fmt.Printf“, 5.1 und 5.2 mit den Lektionen „Variablen in Go“ und „Konstanten in Go“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.1
- 3.2
- 3.3
- 3.3.1
- 3.3.2
- 3.3.3
- 3.3.4
- 3.3.5
- 3.3.6
- 3.3.7
