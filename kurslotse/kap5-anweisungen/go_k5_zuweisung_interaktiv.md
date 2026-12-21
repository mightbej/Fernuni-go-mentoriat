# Zuweisungen in Go

Die Seite ist die neue Lektion 3 zu Kapitel 5. Sie zeigt die Zuweisung mit `=`, die kombinierten Operatoren wie `+=`, die Anweisungen `++` und `--`, die Tupel-Zuweisung mit dem Tausch zweier Werte und die einfachen Anweisungen. Schritt 1 wiederholt die Zuweisung mit `=` aus der Lektion „Das erste eigene Programm“ nur knapp und zeigt im Einzelschritt, dass Go erst die rechte Seite auswertet und dann zuweist. Auf dieser Reihenfolge bauen die kombinierten Operatoren und die Tupel-Zuweisung auf. Schritt 2 zeigt die kombinierten Operatoren, Schritt 3 `++` und `--`, Schritt 4 die Tupel-Zuweisung, Schritt 5 die einfachen Anweisungen, Schritt 6 fünf Fallstricke, Schritt 7 Faustregeln aus der Praxis, Schritt 8 ein Quiz mit vier Fragen, Schritt 9 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit vier Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 5.3 und 5.4 des Kurstexts.

Die Seite hat zwölf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 9 und Bezug zum Kurstext als Schritt 10. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Eine Zuweisung hat links eine Variable, in der Mitte den Zuweisungsoperator `=` und rechts einen Ausdruck. Der Typ des Ausdrucks muss zum Typ der Variable passen. Go wertet erst die rechte Seite mit den aktuellen Werten aus und legt dann den Wert in der Variable ab. Der alte Wert ist danach verloren.
- `=` weist einer vorhandenen Variable einen Wert zu, `:=` deklariert eine neue. Das kennt der Student aus der Lektion „Das erste eigene Programm“ und aus der Lektion „Variablen“. Die Seite fragt danach nicht mehr in „Wo wir stehen“ und erklärt es nicht noch einmal.
- `x++` und `x--` sind in Go Anweisungen und keine Ausdrücke. Sie haben keinen Wert und dürfen nicht rechts von `=` oder in einem Funktionsaufruf stehen. `++x` gibt es in Go nicht.
- Eine Tupel-Zuweisung wertet erst alle Ausdrücke rechts aus und weist dann zu. Deshalb vertauscht `a, b = b, a` zwei Werte.
- Die Seite nennt die Operatoren wie `+=` „kombinierte Operatoren“, wie der Kurstext.
- Jeder Schritt 1 bis 5 und 7 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo. Schritt 6 Fallstricke besteht aus fünf Programmen mit Auflösung und hat keinen eigenen Kasten.
- Die Programme der Lektion kommen ohne `if` und ohne Schleife aus. Nur Schritt 5 zeigt als Vorgriff eine for-Anweisung und eine if-Anweisung, um den Begriff der einfachen Anweisung zu erklären.
- Auf der Seite läuft kein Go. Der Browser rechnet. Die Demos zeigen Meldungen des Compilers ohne Zeilen- und Spaltennummer.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf vier früheren Lektionen aufbaut und der Student die vier Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit aufklappbarer Auflösung:
  - Was gibt das Programm mit `a, b := 7, 2` und `fmt.Println(b, a)` aus? `2 7`, die kurze Deklaration erzeugt beide Variablen, der erste Wert gehört zur ersten Variable. Link auf die Lektion „Variablen“, Reiter kurz. Die Frage bereitet die Tupel-Zuweisung in Schritt 4 vor.
  - Welchen Wert hat `x` nach `x := 3` und `x = x*x - 1`? 8. Link auf Schritt 4 der Lektion „Das erste eigene Programm“.
  - Übersetzt Go `const mwst = 19` und `mwst = 7`? Nein, Meldung `cannot assign to mwst (neither addressable nor a map index expression)`. Link auf die Lektion „Konstanten in Go“.
  - Welche Werte haben `17 / 5` und `17 % 5`? 3 und 2. Link auf Schritt 3 der Lektion „Rechnen mit Ganzzahlen“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.3.5
- 5.1.2
- 5.2
- 4.3.7.1

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text sagt: Eine Variable behält ihren Wert, bis eine Zuweisung ihr einen neuen gibt. Ein imperatives Programm ändert so Schritt für Schritt die Werte seiner Variablen. Oft hängt der neue Wert vom bisherigen ab, zum Beispiel bei einem Kontostand oder einem Zähler. Dafür hat Go kürzere Schreibweisen. Am Ende vertauscht der Student zwei Werte und schreibt einen Kontostand fort.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum mehrere Formen der Zuweisung?“ mit drei Punkten: deutlicher Code mit `konto += einzahlung`; Zählen mit `i++` in den Schleifen; Tauschen ohne Hilfsvariable mit `a, b = b, a`, wie in den Übungen zum Sortieren in Kapitel 6.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die zehn Schritte der Lektion, Schritt 10 ist der Bezug zum Kurstext, darunter Schritt 8 „Quiz“.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.3.5
- 5.3

## Schritt 1: Zuweisung mit =

Reiter: zuweisung

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile für Zeile“ mit einer kurzen Einleitung. Darin drei Knöpfe für drei Programme: „x = x + 5“ (Ausgabe `15 3`), „x = y, dann y = 7“ (Ausgabe `3 7`) und „x = y * x, dann y = x - y“ (Ausgabe `30 27`). Alle beginnen mit `x := 10` und `y := 3` und enden mit `fmt.Println(x, y)`.
- Darunter das Programm mit Zeilennummern, die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, die Variablen als blaue Kästen, ein Kasten mit dem Text zum Schritt und die Ausgabe des Programms.
- Jede Zuweisung braucht zwei Schritte: Im ersten erscheint ein gestrichelter Kasten „rechte Seite“ mit dem Wert der rechten Seite, im zweiten bekommt die Variable diesen Wert. Ein gelb hinterlegter Kasten hat sich im letzten Schritt geändert. Die laufende Zeile ist gelb markiert, gelaufene Zeilen haben links einen grünen Strich.
- Nach der Demo unter „Erst rechts, dann links“: Der Text erinnert in einem Satz an die Lektion „Das erste eigene Programm“: links eine Variable, rechts ein Ausdruck mit passendem Typ. Dann nennt er die zwei Schritte bei `x = x + 5`: „Erst auswerten“ mit dem aktuellen Wert von `x`, „Dann zuweisen“, der alte Wert ist überschrieben und verloren.
- Ein Satz sagt: Auf dieser Reihenfolge bauen die kombinierten Operatoren in Schritt 2 und die Tupel-Zuweisung in Schritt 4 auf.
- Ein Absatz sagt: Bei `x = y` kopiert Go den Wert. `x` und `y` bleiben zwei getrennte Variablen.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `a := 4`, `b := 9`, `a = b - a`, Ausgabe? `5 9`. `n := 6`, `m := n`, `n = n * 2`, Ausgabe? `12 6`.

### Handgriffe

- Ein Programm wählen: Der Lauf beginnt bei Zeile 1.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.

### Abschnitte des Kurstexts

- 3.3.5
- 5.3
- 4.6.2.2

## Schritt 2: Kombinierte Operatoren

Reiter: kombiniert

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: kurz und lang“ mit einer kurzen Einleitung. Darin drei Reihen Knöpfe: Wert von x vorher 20, 7 oder -9; Operator `+=`, `-=`, `*=`, `/=`, `%=`; rechte Seite 3, 4 oder 2 + 3. Darunter stehen kurze und lange Schreibweise, die Rechnung und der Wert von x danach, dazu ein Kasten mit Sätzen zur Rechnung. Bei 2 + 3 sagt er, welcher Wert sich ohne Klammern ergäbe.
- Nach der Demo unter „Die kurze Schreibweise“: Ein Codeblock zeigt `konto += 50`, `punkte *= 3` und `rest -= 4 + 1` mit der langen Schreibweise als Kommentar.
- Der Text erklärt, dass `+=` den Zuweisungsoperator mit dem Additionsoperator verbindet. Eine Tabelle zeigt `+=`, `-=`, `*=`, `/=` und `%=` mit langer Schreibweise und Wirkung.
- Ein Absatz erklärt, dass `rest -= 4 + 1` dem Ausdruck `rest = rest - (4 + 1)` mit Klammern entspricht.
- Ein Absatz nennt kombinierte Operatoren für die Bit-Operatoren, etwa `<<=`, und `+=` für Strings: `wetter += "schauer"` macht aus `"Regen"` den Wert `"Regenschauer"`.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `x` ist 17, Wert nach `x %= 5`? 2. `k` ist 10, Wert nach `k *= 2 + 1`? 30, ohne Klammern gerechnet wären es 21.

### Handgriffe

- Wert, Operator und rechte Seite wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.3
- 4.1.2

## Schritt 3: ++ und --

Reiter: inkrement

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was Go annimmt“ mit einer kurzen Einleitung. Darin fünf Knöpfe für Zeile 3: `x++`, `x--`, `y = x++`, `y = 5 + x++` und `++x`. Zeile 1 `x := 10`, Zeile 2 `y := 0` und Zeile 4 `fmt.Println(x, y)` stehen fest.
- Darunter das Programm, die Ausgabe oder die Meldung des Compilers und ein Kasten mit der Erklärung. Ausgaben: `11 0` und `9 0`. Meldungen: zweimal `syntax error: unexpected ++ at end of statement`, bei `++x` `syntax error: unexpected ++, expected }`.
- Nach der Demo unter „Um 1 ändern“: Der Text erklärt die Inkrementierungs-Anweisung `x++` und die Dekrementierungs-Anweisung `x--`, gleichwertig mit `x += 1` und `x -= 1`.
- Der Teil „Eine Anweisung, kein Ausdruck“ erklärt: `+` und `-` sind Operatoren, `x++` ist eine Anweisung ohne Wert. In Java ist `x++` zugleich ein Ausdruck, und es gibt `++x`. In Go schreibt man `y = x` und danach `x++`.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `n` ist 7, nach `n++`, `n++`, `n--`? 8. Übersetzt Go `fmt.Println(n++)`? Nein, Meldung `syntax error: unexpected ++ in argument list; possibly missing comma or )`.

### Handgriffe

- Einen der fünf Knöpfe für Zeile 3 wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.3.1

## Schritt 4: Tupel-Zuweisung

Reiter: tupel

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: zwei Werte vertauschen“ mit einer kurzen Einleitung. Darin drei Programme, alle mit `a, b := 3, 8` am Anfang und `fmt.Println(a, b)` am Ende: „mit Tupel-Zuweisung“ (Ausgabe `8 3`), „mit Hilfsvariable tmp“ (Ausgabe `8 3`) und „ohne Hilfsvariable“ mit `a = b` und `b = a` (Ausgabe `8 8`, vertauscht nicht).
- Darunter wie in Schritt 1 das Programm mit Zeilennummern, die drei Knöpfe für den Ablauf, die Kästen der Variablen, ein Text zum Schritt und die Ausgabe. Bei der Tupel-Zuweisung zeigt ein gestrichelter Kasten „gemerkt“ die Werte 8, 3.
- Nach der Demo unter „Mehrere Variablen auf einmal“: Ein Codeblock zeigt `x, y := 0, 0` als Deklaration und `x, y = 4, 7` als Tupel-Zuweisung.
- Der Text sagt: Links und rechts stehen gleich viele Einträge. Zu `x, y = 22, 33, 44` meldet der Compiler `assignment mismatch: 2 variables but 3 values`.
- Der Teil „Erst alle auswerten, dann alle zuweisen“ erklärt die zwei Schritte und den Tausch mit `a, b = b, a`. Ohne Tupel-Zuweisung braucht der Tausch drei Anweisungen und eine Hilfsvariable.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `p` ist 5, `q` ist 2, nach `p, q = q, p+q`? 2 und 7. Nach `x, y, z := 1, 2, 3` und `x, y, z = z, x, y`? 3, 1 und 2.

### Handgriffe

- Ein Programm wählen, dann „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.

### Abschnitte des Kurstexts

- 5.3.2

## Schritt 5: Einfache Anweisungen

Reiter: einfach

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: einfach oder nicht“ mit einer kurzen Einleitung. Darin acht Knöpfe: `zahl := 20`, `x = 3 * y`, `x += 5`, `a, b = b, a`, `i++`, `fmt.Println(x)`, `var zahl int = 20`, `if x > 0 { x-- }`. Darunter steht „Einfache Anweisung: ja/nein“, die Art der Anweisung und eine Erklärung. Zu `var` nennt die Erklärung die Meldung `syntax error: var declaration not allowed in for initializer`. Das ist eine Einordnung der Seite, die Demo führt nichts aus.
- Nach der Demo unter „Fünf Arten“: Eine Liste nennt die fünf Arten einfacher Anweisungen: kurze Variablendeklaration, Zuweisung (auch mit kombiniertem Operator und als Tupel-Zuweisung), Inkrementierungs- und Dekrementierungs-Anweisung, Funktionsaufruf wie `fmt.Println(x)`, leere Anweisung.
- Ein Absatz sagt: Nicht dazu gehören die Deklaration mit `var`, die Deklaration einer Konstante mit `const` und die Kontrollfluss-Anweisungen wie `if` und `for`.
- Der Teil „Wozu man den Begriff braucht“ zeigt als Vorgriff `for i := 1; i <= 3; i++ {` mit `fmt.Println(i)`. An den Stellen von `i := 1` und `i++` muss eine einfache Anweisung stehen. Mit `var i int = 1` übersetzt Go die Schleife nicht.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Ist `preis, menge := 4, 3` eine einfache Anweisung? Ja. Darf `zaehler++` vor dem ersten Semikolon einer for-Klausel stehen? Ja, es ist eine einfache Anweisung.

### Handgriffe

- Einen der acht Knöpfe wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.4
- 5.5.3.2

## Schritt 6: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Fünf Kästen mit je einem kurzen Programm. Die Zeilen stehen im Rumpf von `main`. Unter jedem Programm steht eine aufklappbare „Auflösung“.
- „Eine Gewohnheit aus Java“: `x := 5`, `x = x++`. Meldung `syntax error: unexpected ++ at end of statement`.
- „Zuweisung ohne Deklaration“: `summe = 10`. Meldung `undefined: summe` für beide Zeilen. Richtig ist `summe := 10`. Link auf die Lektion „Variablen“, Reiter fallstricke, für den umgekehrten Fehler.
- „Der Typ passt nicht“: `var preis int = 10`, `preis = preis * 1.5`. Meldung `1.5 (untyped float constant) truncated to int`. Auch `preis = 9.99` und `preis *= 1.5` übersetzt Go nicht. Link auf die Lektion „Typkonvertierung in Go“.
- „Eine Kette von Zuweisungen“: `x, y := 1, 2`, `x = y = 5`. Meldung `syntax error: unexpected = at end of statement`. In Go schreibt man `x, y = 5, 5`.
- „Zu früh überschrieben“: 135 Minuten mit `minuten = minuten % 60` vor `stunden := minuten / 60`. Ausgabe `0 15` statt `2 15`. Go meldet nichts, der Fehler liegt in der Reihenfolge.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 5.3.1
- 3.3.5
- 5.1.2

## Schritt 7: Aus der Praxis

Reiter: praxis

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: welche Schreibweise?“ mit einer kurzen Einleitung. Darin fünf Knöpfe für Aufgaben und darunter Knöpfe für die Möglichkeiten:
  - „Einen Zähler um 1 erhöhen“: `anzahl = anzahl + 1` (möglich, aber lang), `anzahl += 1` (möglich), `anzahl++` (empfohlen).
  - „Eine Einzahlung buchen“: `konto = konto + einzahlung` (möglich, aber lang), `konto += einzahlung` (empfohlen), `konto = einzahlung` (falsch, der alte Kontostand ist überschrieben).
  - „Einen Punkt setzen“: `x, y = 4, 7` (empfohlen), zwei Zeilen `x = 4` und `y = 7` (auch gut).
  - „Name, Alter und Kontostand setzen“: `name, alter, konto = "Ada", 36, 120` (unpassend), drei Zeilen (empfohlen).
  - „Den alten Kontostand behalten“: `konto += 50` (falsch, wenn der alte Wert noch gebraucht wird), `vorher := konto` und `konto += 50` (empfohlen).
- Darunter stehen „Übersetzt Go: ja“, die Einschätzung und eine Erklärung. Go übersetzt alle Möglichkeiten. Die Einschätzung ist eine Faustregel der Seite, keine Meldung von Go.
- Nach der Demo unter „Faustregeln“: Eine Liste nennt fünf Faustregeln: kurz schreiben, wenn eine Variable von ihrem eigenen Wert abhängt; um 1 zählen mit `++` und `--`; Tupel-Zuweisung nur für Zusammengehöriges mit einfachen Ausdrücken, sonst eine Zuweisung je Zeile; zum Tauschen die Tupel-Zuweisung; den alten Wert vorher in eine eigene Variable kopieren.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Wie schreibt man `punkte = punkte - 1`? `punkte--`. Welche Zeile passt zur Tupel-Zuweisung, `breite, hoehe = 30, 20` oder `preis, name = 4, "Tee"`? Die erste.

### Handgriffe

- Eine Aufgabe wählen, dann eine Möglichkeit.

### Abschnitte des Kurstexts

- 5.3
- 5.3.2

## Schritt 8: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `a := 6`, `a += a * 2`, `fmt.Println(a)`. A) 24, B) 18, richtig, C) 12, D) Go übersetzt das Programm nicht.
  - Frage 2: `i` ist 3, `j` ist 0, danach folgt `fmt.Println(i, j)`. Welche Zeile übersetzt Go? A) `j = i++`, B) `j = ++i`, C) `i++`, richtig, D) `j = i += 1`.
  - Frage 3: `a, b := 1, 2`, zweimal `a, b = b, a+b`, `fmt.Println(a, b)`. A) 2 3, B) 4 8, C) 3 5, richtig, D) 5 8.
  - Frage 4: Welche Zeile ist keine einfache Anweisung? A) `zahl++`, B) `zahl := 5`, C) `var zahl int = 5`, richtig, D) `zahl *= 5`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 5.3
- 5.3.1
- 5.3.2
- 5.4

## Schritt 9: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt die Programme „Werte tauschen“ und „Kontostand fortschreiben“. Der Kontostand steht in ganzen Euro, `konto * 2 / 100` rechnet Go von links nach rechts, die Nachkommastellen fallen weg.
- Vier Vorschläge: in „Werte tauschen“ eine dritte Variable `dritter := 80` ergänzen und die Werte mit einer Tupel-Zuweisung weiterrücken lassen; in „Kontostand fortschreiben“ 400 statt 75 Euro abheben (Ausgabe dann `nach Abhebung: -30` und `nach Zinsen: -30`, denn -60 / 100 ergibt 0); „Tausch nacheinander“ mit einer Hilfsvariable reparieren; in „Zinsen mit Komma“ die zweite Zeile so ändern, dass Go sie übersetzt, etwa `konto += konto * 2 / 100`.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Werte tauschen“: `erster := 12`, `zweiter := 47`, Ausgabe, `erster, zweiter = zweiter, erster`, Ausgabe. Ausgabe `12 47` und `47 12`.
  - „Kontostand fortschreiben“: `konto := 250`, `konto += 120`, `konto -= 75`, `konto += konto * 2 / 100`, nach jeder Zeile eine Ausgabe. Ausgabe `Start: 250`, `nach Einzahlung: 370`, `nach Abhebung: 295`, `nach Zinsen: 300`.
  - „Tausch nacheinander“: `erster = zweiter` und `zweiter = erster`. Ausgabe `47 47`.
  - „Zinsen mit Komma“: `konto := 300`, `konto += konto * 0.02`. Go übersetzt das Programm nicht und meldet in Zeile 7: `0.02 (untyped float constant) truncated to int`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Die if-Anweisung“ und das Quiz „Zuweisungen in Go“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 5.3
- 5.3.2

## Schritt 10: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion im Wesentlichen der Reihenfolge des Kurstexts folgt, die Zuweisung mit `=` aus Kapitel 3 heranzieht und Fallstricke und Faustregeln ergänzt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 3.3.5, Seiten 33–35; 5.1.2, Seiten 116–118; 5.2, Seiten 124–126; 4.3.7.1, Seiten 69–71. Unter „Warum mehrere Formen der Zuweisung?“ stammt der Tausch zweier Werte ohne Hilfsvariable aus dem Kurstext (Seite 128). Den deutlichen Code und das Zählen unter „Warum mehrere Formen der Zuweisung?“ ergänzt die Lektion.
  - 1 Zuweisung mit =: 3.3.5, Seiten 33–35, Hinweis 3.6; 5.3, Seite 126; 4.6.2.2, Seite 108.
  - 2 Kombinierte Operatoren: 5.3, Seiten 126–127; 4.1.2, Seite 50, Bindungsstärken 5 und 4. `+=` für Strings ergänzt die Lektion.
  - 3 ++ und --: 5.3.1, Seiten 127–128; Sprachvergleich 5.7, Seite 128. Die Meldungen des Compilers ergänzt die Lektion.
  - 4 Tupel-Zuweisung: 5.3.2, Seiten 128–129. Das Programm ohne Hilfsvariable und die Meldung `assignment mismatch` ergänzt die Lektion.
  - 5 Einfache Anweisungen: 5.4, Seite 129; 5.5.3.2, Seiten 142–146.
  - 6 Fallstricke: 5.3.1, Seite 128; 3.3.5, Seiten 33–35; 5.1.2, Seiten 116–118. Die Programme sind eigene Beispiele.
  - 7 Aus der Praxis: 5.3, Seite 127; 5.3.2, Seite 128. Die Faustregeln zu `++` und zum Sichern des alten Werts ergänzt die Lektion.
  - 8 Quiz und 9 Selbst ausprobieren: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.3, Seiten 10–11, die Zuweisung ohne Go; 2.6, Seite 15, Vertauschen mit einer dritten Variable; 4.6.2.2, Seite 108, `a = a + "zeit"`; 5.5.3.2, Seiten 142–146, die for-Klausel.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.3
- 2.6
- 3.3.5
- 4.1.2
- 4.6.2.2
- 5.3
- 5.3.1
- 5.3.2
- 5.4
- 5.5.3.2
