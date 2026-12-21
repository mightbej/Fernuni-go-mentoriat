# Die break-Anweisung in Go

Die Seite ist die neue Lektion 8 zu Kapitel 5. Sie zeigt die break-Anweisung, die eine Schleife mitten im Schleifenrumpf verlässt. Schritt 1 zeigt die Form und wo `break` stehen darf, Schritt 2 den Ablauf Zeile für Zeile, Schritt 3 die Varianten (for ohne Bedingung, innere Schleife, switch in einer Schleife), Schritt 4 drei Fallstricke, Schritt 5 Faustregeln aus der Praxis, Schritt 6 ein Quiz mit vier Fragen, Schritt 7 vier kleine Programme zum Ausführen, darunter die Fakultät, bis der Typ überläuft. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit vier Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 5.5.3.3 des Kurstexts.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- `break` besteht nur aus dem Schlüsselwort. Es darf nur in einer Schleife oder einer switch-Anweisung stehen, sonst meldet Go `break is not in a loop, switch, or select`. Die select-Anweisung gehört nicht zum Stoff des Kurses.
- Trifft Go in einer for-Anweisung auf `break`, endet der Schleifenrumpf sofort und die for-Anweisung ebenso. Die Post-Anweisung läuft nicht mehr, und Go prüft die Schleifenbedingung nicht noch einmal. Go setzt hinter der for-Anweisung fort. Eine Laufvariable aus der Init-Anweisung gibt es dort nicht mehr.
- `break` verlässt immer nur die innerste Schleife oder switch-Anweisung, in der es steht. In einer switch-Anweisung in einer Schleife verlässt es nur die switch-Anweisung.
- `continue` und Sprungmarken (Labels) behandelt die Seite nicht, sie kommen im Abschnitt 5.5.3.3 des Kurstexts nicht vor.
- Die Seite rät wie der Kurstext, Schleifen möglichst ohne `break` zu schreiben. `break` ist in Ordnung, wenn nach dem Grund für den Abbruch noch Anweisungen im Rumpf folgen. Dann gehört ein Kommentar an den Anfang der Schleife.
- Jeder Schritt 1 bis 5 hat drei Teile. Seit dem Umbau vom 2026-12-09 steht in Schritt 1 bis 3 und 5 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung. Schritt 4 hat statt einer Demo drei feste Programme mit Auflösung. Zuletzt steht der blaue Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Die Programme verwenden nur, was bis zu dieser Lektion eingeführt ist: Variablen, if, switch, beide Formen von for und break. Sie lesen keine Eingaben.
- Auf der Seite läuft kein Go. Der Browser rechnet. Die Demos zeigen Meldungen des Compilers ohne Zeilen- und Spaltennummer.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf den beiden Lektionen zur for-Anweisung, der Lektion zur switch-Anweisung und der Lektion zu den Ganzzahlen aufbaut.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit Code und aufklappbarer Auflösung:
  - `n := 2`, `for n < 50 { n *= 3 }`, `fmt.Println(n)`: 54. Link auf die Lektion „for mit Bedingung“.
  - `for i := 10; i > 0; i -= 4 { fmt.Println(i) }`: 10, 6 und 2, danach hat `i` den Wert −2. Link auf die Lektion „for mit for-Klausel“.
  - `switch note` mit `note := 2` und drei case-Abschnitten: `gut`. Go läuft nicht in den nächsten case-Abschnitt weiter und braucht dafür kein `break`. Link auf die Lektion „Die switch-Anweisung“.
  - Rückverweis: das Programm `var a int8 = 127`, `a = a + 1`, `fmt.Println(a)`, `fmt.Printf("%d %b %x\n", a, a, a)` aus der Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“. Es gibt `-128` aus, ohne zu warnen. Frage: Was könnte eine Schleife mit `break` daran verbessern? Antwort: Schritt für Schritt rechnen, jedes Ergebnis prüfen und mit `break` anhalten, wenn ein Wert nicht mehr in den Typ passt. Link auf den Reiter „Selbst ausprobieren“ jener Lektion.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.5.3.1
- 5.5.3.2
- 5.5.2
- 4.3.8

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text sagt: Eine Schleife endet, wenn ihre Bedingung `false` ergibt, und Go prüft die Bedingung nur vor jedem Schleifendurchlauf. Stellt ein Programm erst mitten im Rumpf fest, dass Weitermachen keinen Sinn hat, verlässt `break` die Schleife sofort. Am Ende berechnet der Student Fakultäten, bis das Ergebnis nicht mehr in den Typ passt.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum eine break-Anweisung?“ mit zwei Punkten: eine Schleife ohne Bedingung beenden, `for {` bis zum `break`, wie bei den Runden im Zahlenraten; Übersicht in einem langen Rumpf, der Rest des Rumpfs braucht keine weitere Bedingung.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die acht Schritte der Lektion, Schritt 8 ist der Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben oder den Knöpfen unten zu einem anderen Reiter wechseln.

### Abschnitte des Kurstexts

- 5.5.3.3

## Schritt 1: Form

Reiter: form

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was in Zeile 3 stehen darf“ mit einer kurzen Einleitung. Darunter vier Knöpfe für Zeile 3: `break`, `i = 5`, `break 3`, `Break`. Das Programm hat sieben Zeilen und endet mit `fmt.Println("Ende")`.
- Ergebnisse: `break` gibt 1, 2, Ende aus. `i = 5` gibt 1, 2, 5, Ende aus, weil die Zuweisung den Rest des Rumpfs nicht überspringt. `break 3` ergibt `syntax error: unexpected literal 3 at end of statement`. `Break` ergibt `undefined: Break`.
- Nach der Demo unter „Nur ein Wort“: Ein Codeblock zeigt eine for-Schleife von 1 bis 5 mit `if i == 3 { break }` und `fmt.Println(i)`.
- Drei Regeln: Hinter `break` steht nichts weiter, keine Zahl und keine Klammer; `break` wird klein geschrieben; es darf nur in einer Schleife oder einer switch-Anweisung stehen, eine if-Anweisung allein lässt sich nicht verlassen.
- Teste dich: for von 1 bis 10 mit `break` bei 4 und `fmt.Println(i * i)` gibt 1, 4, 9 aus. `x := 7`, `if x > 5 { break }` übersetzt Go nicht.

### Handgriffe

- Einen der vier Knöpfe wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.3.3

## Schritt 2: Ablauf

Reiter: ablauf

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile für Zeile“ mit einer kurzen Einleitung. Darunter zwei Programme: „break bei k == 3“ (for von 1 bis 5, `break` bei 3, Ausgabe 1, 2, Ende, zehn Schritte) und „Summe bis über 5“ (`summe += i`, `break` bei `summe > 5`, Ausgabe 6, zwölf Schritte).
- Darunter das Programm mit Zeilennummern, die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, die Variablen als Kästen, ein Text zum Schritt und die Ausgabe. Nach der Schleife zeigt die Demo die Laufvariable nicht mehr; gibt es keine Variable, steht dort „keine Variable“. In der Zeile mit `for` fasst die Demo Post-Anweisung und Prüfung zu einem Schritt zusammen.
- Nach der Demo unter „Die Schleife verlassen“: Der Text beschreibt den Ablauf einer for-Anweisung mit for-Klausel und die zwei Wirkungen von `break`: Der Schleifenrumpf endet sofort, die for-Anweisung endet sofort, ohne Post-Anweisung und ohne neue Prüfung der Bedingung. Die Laufvariable gibt es danach nicht mehr.
- Teste dich: Summe bis über 20 ergibt 21, die Post-Anweisung lief fünfmal. `k := 0`, `for k = 1; k <= 5; k++` mit `break` bei 3 und `fmt.Println(k)` nach der Schleife gibt 3 aus, ohne `break` wäre es 6.

### Handgriffe

- Ein Programm wählen, dann „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.

### Abschnitte des Kurstexts

- 5.5.3.3

## Schritt 3: Varianten

Reiter: varianten

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was break verlässt“ mit einer kurzen Einleitung. Darunter drei Knöpfe: „for ohne Bedingung“ (`n *= 3` bis über 100, Ausgabe 243), „break in der inneren Schleife“ (Ausgabe `i, j: 1 1`, `i, j: 2 1`, `i, j: 3 1`), „break in switch in einer Schleife“ (Ausgabe 1 bis 5). Gelb markiert ist die Zeile mit `break`. Darunter stehen, was `break` verlässt, die Ausgabe und eine Erklärung. Einen Lauf Zeile für Zeile gibt es hier nicht.
- Nach der Demo unter „Die innerste Schleife“: Der Text nennt drei Varianten: `for {` ohne Bedingung endet nur mit `break`; `break` in einer inneren Schleife verlässt nur diese; `break` in einer switch-Anweisung in einer Schleife verlässt nur die switch-Anweisung und bewirkt am Ende eines case-Abschnitts nichts.
- Teste dich: `x := 100`, `for { x = x / 2; if x < 10 { break } }` gibt 6 aus. Zwei geschachtelte Schleifen mit `break` bei `j == 3` geben vier Zeilen aus.

### Handgriffe

- Einen der drei Knöpfe wählen.

### Abschnitte des Kurstexts

- 5.5.3.2
- 5.5.3.3

## Schritt 4: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Drei Kästen mit je einem Programm, die Zeilen stehen im Rumpf von `main`. Go übersetzt alle drei. Unter jedem steht eine aufklappbare „Auflösung“.
- „break in einer switch-Anweisung“: Die Schleife soll bei 3 enden, `break` steht aber in `case i == 3:` einer switch-Anweisung. Ausgabe 1, 2, Abbruch, 3, 4, 5. Mit einer if-Anweisung statt switch gibt das Programm 1, 2, Abbruch aus.
- „Ein break, das nie an die Reihe kommt“: `n := 1`, `for {` mit `if n == 10 { break }` und `n += 2`. `n` ist immer ungerade, die Schleife endet nicht von selbst und gibt nichts aus. Mit `n >= 10` endet sie bei 11.
- „Code nach break“: Eine Ausgabe steht hinter `break` im Block. Sie kommt nie an die Reihe, das Programm gibt nur 1 aus. Go übersetzt das ohne Meldung.
- Teste dich: `n += 4` mit `n == 10` endet nie. In zwei geschachtelten Schleifen verlässt `break` bei `j == 2` nur die innere, Ausgabe `1 1` und `2 1`.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 5.5.3.3
- 5.5.2

## Schritt 5: Aus der Praxis

Reiter: praxis

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: mit oder ohne break?“ mit einer kurzen Einleitung. Darunter drei Aufgaben mit Möglichkeiten:
  - „Summe bis über 10“: „mit break“ (möglich), „Bedingung im Kopf“ mit `i <= 10 && summe <= 10` (empfohlen), „mit Flag“ `fertig` (möglich, aber umständlich). Alle geben 15 aus.
  - „Erste durch 7 teilbare Zahl ab 50“: „for ohne Bedingung“ mit `break` (möglich), „for mit Bedingung“ `for n%7 != 0` (empfohlen). Beide geben 56 aus.
  - „Raten abbuchen, solange das Konto reicht“: „mit break und Kommentar“ (gut), „mit Flag“ `leer` und else-Zweig (auch gut). Beide geben Monat 1 Rest 70, Monat 2 Rest 40, Monat 3 Rest 10, Monat 4 keine Rate mehr aus.
- Darunter das Programm, die Ausgabe, die Einschätzung und eine Erklärung. Die Einschätzung ist eine Faustregel der Seite, keine Meldung von Go.
- Nach der Demo unter „Faustregeln“: Der Text sagt, warum `break` oft als schlechter Stil gilt: Ohne `break` entscheidet allein die Schleifenbedingung über das Ende. Vier Faustregeln: möglichst ohne `break`; ein Flag in der Bedingung, wenn sich der Grund erst im Rumpf ergibt; `break`, wenn nach dem Grund noch Anweisungen folgen; ein Kommentar am Anfang der Schleife.
- Teste dich: `for { if n*n >= 40 { break }; n++ }` ohne `break` als `for n*n < 40 { n++ }`, beide geben 7 aus. Steht `break` als letzte Anweisung im Rumpf, gehört die umgekehrte Bedingung in den Kopf.

### Handgriffe

- Eine Aufgabe wählen, dann eine Möglichkeit.

### Abschnitte des Kurstexts

- 5.5.3.3
- 5.5.3.1

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: Summe der i, solange `i*i <= 30`. A) 21, B) 15, richtig, C) 10, D) Go übersetzt das Programm nicht.
  - Frage 2: Zwei geschachtelte Schleifen mit `break` bei `j > i`. Wie viele Zeilen? A) 3, B) 6, richtig, C) 9, D) 1.
  - Frage 3: `break` in `case 2:` einer switch-Anweisung, danach `n++` in der Schleife von 1 bis 4. A) 1, B) 2, C) 4, richtig, D) Go übersetzt das Programm nicht.
  - Frage 4: Was geschieht bei `break` in einer for-Anweisung mit for-Klausel? C) Go setzt hinter der for-Anweisung fort, ohne Post-Anweisung und ohne neue Prüfung der Bedingung, ist richtig.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 5.5.3.3

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Der Text erklärt das Programm „Fakultät mit int8“: `fak` hat den Typ `int8` und fasst höchstens 127. Die Schleife `for {` hat keine Bedingung. `neu := fak * n` rechnet, `neu/n != fak` erkennt einen Überlauf, dann gibt das Programm eine Warnung aus und verlässt die Schleife mit `break`.
- Vier Vorschläge: jedes `int8`, auch das im Text der Warnung, durch `int16` und danach durch `int64` ersetzen (richtig bis 7! = 5040 und bis 20! = 2432902008176640000, danach `Überlauf: 5040 * 8 ergibt in int16 -25216` und `Überlauf: 2432902008176640000 * 21 ergibt in int64 -4249290049419214848`); in „Fakultät mit int32“ die falsche Fakultät finden und `neu < fak` durch `neu/n != fak` ersetzen (dann meldet das Programm den Überlauf schon bei 13); in „Zählen bis zum Überlauf“ bei −126 beginnen und mit `a--` nach unten zählen, die Prüfung lautet dann `a-1 > a` (Ausgabe −126, −127, −128, `Überlauf: -128 - 1 ergibt 127`); „break ohne Schleife“ reparieren, indem Rechnung und Prüfung in eine for-Anweisung kommen.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Fakultät mit int8“: Ausgabe `Fakultät von 1 ist 1` bis `Fakultät von 5 ist 120`, dann `Überlauf: 120 * 6 ergibt in int8 -48`.
  - „Fakultät mit int32“, Prüfung `neu < fak`: Ausgabe bis `Fakultät von 12 ist 479001600`, dann die falsche Zeile `Fakultät von 13 ist 1932053504`, dann `Überlauf: 1932053504 * 14 ergibt in int32 1278945280`. Die Prüfung „wird das Produkt kleiner?“ übersieht den Überlauf bei 13, weil das falsche Ergebnis zufällig größer ist.
  - „Zählen bis zum Überlauf“: `var a int8 = 125`, Ausgabe 125, 126, 127, `Überlauf: 127 + 1 ergibt -128`. Es greift das Programm aus der Lektion zu den Ganzzahlen wieder auf.
  - „break ohne Schleife“: Go meldet `.\main.go:11:3: break is not in a loop, switch, or select`.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die Programmierübung Zahlenraten als Übung zu Kapitel 5 und das Quiz „Die break-Anweisung“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 5.5.3.3
- 4.3.8

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 5.5.3.1, Seiten 138–142; 5.5.3.2, Seiten 142–146; 5.5.2, Seiten 133–137; 4.3.8, Seiten 78–84. Unter „Warum eine break-Anweisung?“ stammt die Übersicht in einem langen Rumpf aus dem Kurstext (Seite 149). Die Schleife ohne Bedingung unter „Warum eine break-Anweisung?“ ergänzt die Lektion.
  - 1 Form und 2 Ablauf: 5.5.3.3, Seite 148.
  - 3 Varianten: 5.5.3.2, Seite 146, for ohne Bedingung; 5.5.3.3, Seite 148, break in switch. Dass `break` bei geschachtelten Schleifen nur die innere verlässt, steht nicht im Kurstext.
  - 4 Fallstricke: 5.5.3.3, Seite 148; 5.5.2, Seite 137, Sprachvergleich 5.12. Die drei Programme ergänzt die Lektion.
  - 5 Aus der Praxis: 5.5.3.3, Seiten 148–149; 5.5.3.1, Seiten 141–142, Flag in der Schleifenbedingung.
  - 6 Quiz: 5.5.3.3, Seiten 146–149.
  - 7 Selbst ausprobieren: 5.5.3.3, Seiten 146–148, Listing 5.7; 4.3.8, Seiten 78–84. Listing 5.7 liest die Zahl ein, rechnet mit `int` und prüft vor jeder Multiplikation mit `math.MaxInt/fak >= i`. Die Lektion rechnet mit `int8` und `int32` und prüft danach durch Division.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.1, Seite 8, BREAK-Befehl in der strukturierten Programmierung; 5.5.3.2, Seite 146, `for {` ohne Bedingung; 5.5.2, Seite 137, Sprachvergleich 5.12; 4.3.8, Seiten 78–84, Überlauf.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.1
- 4.3.8
- 5.5.2
- 5.5.3.1
- 5.5.3.2
- 5.5.3.3
