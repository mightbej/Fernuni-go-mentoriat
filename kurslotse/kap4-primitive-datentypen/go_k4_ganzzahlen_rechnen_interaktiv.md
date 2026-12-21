# Rechnen mit Ganzzahlen in Go

Die Seite nimmt zusammen, was der Kurstext zum Rechnen mit Ganzzahlen sagt, und folgt dabei nicht der Reihenfolge des Kurstexts. Schritt 1 zeigt die Rechenoperatoren `+`, `-`, `*`, `/`, `%` und das unäre `-` an zwei Variablen vom Typ `int`. Schritt 2 zeigt Aufbau und Auswertung von Ausdrücken mit einem Rechenweg Zeile für Zeile. Schritt 3 zeigt Ganzzahlquotient und Rest, auch bei negativen Zahlen. Schritt 4 zeigt fünf Fallstricke, darunter den Divisor 0, Schritt 5 die Ausgabe mit Mindestbreite, Schritt 6 ein Quiz mit vier Fragen, Schritt 7 fünf kleine Programme zum Ausführen, darunter die Umrechnung von Sekunden in Stunden, Minuten und Sekunden. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 4.1 bis 4.1.2 und 4.3.7 bis 4.3.7.1 des Kurstexts, dazu 4.2.1 und 4.3.2 für die Ausgabe.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Jeder Schritt mit Demo hat seit dem Umbau vom 2026-12-09 drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt den blauen Kasten „Teste dich“.
- Die beiden Operanden eines binären Operators müssen denselben Typ haben, das Ergebnis hat wieder diesen Typ. Ein Integer-Literal nimmt den Typ des anderen Operanden an. Das steht in den Abschnitten 4.1 und 4.3.7.
- Der Ganzzahlquotient entsteht in Go durch Abschneiden der Nachkommastellen, also in Richtung null, nicht durch Abrunden. Der Rest hat das Vorzeichen des Dividenden, und es gilt a = q * b + r mit |r| < |b|. Das steht in Abschnitt 4.3.7.1.
- Der Kurstext sagt in Abschnitt 4.3.7.1, dass der Divisor 0 zu einer Fehlermeldung führt, und zeigt in Abschnitt 4.1.2 auf Seite 52 die Meldung `division by zero` des Compilers bei einem konstanten Ausdruck. Go meldet bei der Konstante 0 `invalid operation: division by zero`. Dass das Programm bei einer Variable mit dem Wert 0 beim Lauf mit `panic: runtime error: integer divide by zero` abbricht, ergänzt die Lektion. Die Meldungen sind mit Go nachgeprüft.
- Der Kurstext nennt für `fmt.Printf` die Verben `%d`, `%b`, `%o`, `%O`, `%x`, `%X`, `%f`, `%v` und `%q`, die Mindestbreite in Abschnitt 4.2.1, das Flag 0 bei `%08b` in Abschnitt 4.3.7.2.1 und `%3v` in Abschnitt 4.3.7.2.2. Die Lektion verwendet nur `%d` und `%v` mit Mindestbreite und Flag 0.
- Die Schachteln in Schritt 3 sind ein Bild für die Division mit nichtnegativen Zahlen. Sie stehen nicht im Kurstext, und Go kennt sie nicht.
- Auf der Seite läuft kein Go. Der Browser rechnet.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf drei früheren aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Welchen Wert hat `10 - 2 * 3`? 4, Punkt vor Strich. Link auf die Lektion „Das erste eigene Programm“.
  - Welche Werte kann eine Variable vom Typ `int8` annehmen? −128 bis 127. Link auf die Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“.
  - `b` vom Typ `byte` hat den Wert 250, welchen Wert hat `b` nach `b = b + 10`? 4, denn 260 − 256 = 4. Link auf Schritt 3 der Lektion „Bytes und Zeichen“.

### Handgriffe

- Die Auflösungen aufklappen und dem Link folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.3.6
- 4.3.4
- 4.3.8

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text sagt: Die vorige Lektion zeigte die Typen für ganze Zahlen, diese zeigt, wie Go mit ihnen rechnet. Die Division zweier ganzer Zahlen liefert eine ganze Zahl, den Rest liefert ein eigener Operator. Am Ende rechnet der Student Sekunden in Stunden, Minuten und Sekunden um.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Division und Rest?“ mit drei Punkten: gerade oder ungerade, `n % 2 == 0`, ebenso `jahr % 4 == 0` als Teil der Regel für Schaltjahre; Ziffern einer Zahl, `n % 10` liefert die letzte Ziffer, `n / 10` streicht sie; richtig klammern, `a + b / 2` ist nicht der Mittelwert, sondern `(a + b) / 2`.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die acht Schritte der Lektion, Schritt 8 ist der Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.7

## Schritt 1: Operatoren

Reiter: operatoren

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: zwei Variablen, sechs Rechnungen“ mit einer kurzen Einleitung. Darin zwei Reihen mit Knöpfen: Wert von a (17, 8, -17, 0) und Wert von b (5, 3, 2, -5). Der gewählte Knopf ist gelb umrandet.
- Darunter ein Programm mit `var a int = …`, `var b int = …`, `fmt.Println(a + b, a - b, a * b)` und `fmt.Println(a / b, a % b, -a)`, darunter die Ausgabe in zwei Zeilen.
- Eine Tabelle mit den Spalten Ausdruck, Operator und Wert zeigt die sechs Rechnungen einzeln.
- Nach der Demo unter „Die Operatoren“: Der Text erklärt Operator und Operand, die fünf binären Operatoren `+`, `-`, `*`, `/` (Ganzzahlquotient) und `%` (Rest), das unäre `-` als `0 - a` und das unäre `+`. Die Operanden haben denselben Typ, das Ergebnis hat wieder diesen Typ, auch bei der Division.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Welche Werte haben `a / b` und `a % b` bei 23 und 4? Welchen Wert hat `-a` bei a = −12? Die Auflösungen: 5 und 3; 12.

### Handgriffe

- Einen Wert für a und einen für b wählen. Andere Werte lassen sich hier nicht eingeben. b ist nie 0.

### Abschnitte des Kurstexts

- 4.1
- 4.3.7
- 4.3.7.1

## Schritt 2: Ausdrücke auswerten

Reiter: auswertung

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: der Rechenweg“ mit einer kurzen Einleitung. Darin sechs Knöpfe mit festen Ausdrücken: `5 + 2 * 3`, `(5 + 2) * 3`, `8 / 4 * 5`, `-2 + 5`, `20 - 7 % 4 * 3` und `100 / (3 + 7) % 4`. Alle Werte haben den Typ `int`.
- Darunter ein dunkler Kasten mit dem Rechenweg: je Rechenschritt eine Zeile mit dem Ausdruck danach. Gelb hinterlegt ist der Teil, den Go als Nächstes ausrechnet, grün das Ergebnis des letzten Schritts. Rechts steht die Rechnung und warum dieser Teil an der Reihe war, zum Beispiel „* bindet stärker als +, Punkt vor Strich“ oder „/ und * binden gleich stark, links zuerst“. Ein negativer Zwischenwert steht in Klammern: Bei `-2 + 5` lautet die Zeile nach dem unären Minus `(-2) + 5`, rechts steht „0 - 2 = -2, die Klammern zeigen den fertigen Wert“.
- Darunter die Knöpfe „Nächster Rechenschritt“, „Einen Schritt zurück“ und „Von vorn“.
- Nach der Demo unter „Die Auswertung“: Der Text erklärt Ausdruck, elementaren Ausdruck (Literal, Name einer Variable), kombinierten Ausdruck und Teilausdruck, dann die Auswertung mit drei Regeln: Bindungsstärke (unäres `-` am stärksten, dann `*`, `/`, `%`, zuletzt `+` und `-`; `%` zählt zu den Punktrechnungen), Linksassoziativität und Klammern. Ein Satz sagt, dass Go einen Ausdruck mit einer Variable jedes Mal mit ihrem aktuellen Wert ausrechnet.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Welchen Wert hat `17 - 10 / 4 * 4`? Wo setzt man in `2 + 6 * 3 - 1` Klammern, damit der Wert 23 ist? Die Auflösungen: 9; `(2 + 6) * 3 - 1`.

### Handgriffe

- Einen der sechs Ausdrücke wählen, dann „Nächster Rechenschritt“, „Einen Schritt zurück“ oder „Von vorn“. Eigene Ausdrücke lassen sich hier nicht eingeben.

### Abschnitte des Kurstexts

- 4.1.1
- 4.1.2

## Schritt 3: Division und Rest

Reiter: division

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Quotient und Rest“ mit einer kurzen Einleitung. Darin zwei Eingabefelder: Dividend a von −20 bis 20 und Divisor b von −10 bis 10. Dazu fünf Knöpfe mit Beispielen: 17 und 5, −17 und 5, 17 und −5, −17 und −5, −2 und 5.
- Darunter ein Programm mit `var a int = …`, `var b int = …` und `fmt.Println(a / b, a % b)` und darunter die Ausgabe.
- Ein Kasten „Rechnung“ zeigt den gewöhnlichen Quotienten mit Komma, `a / b` und `a % b` in Go und die Probe q · b + r = a.
- Bei a ≥ 0 und b > 0 zeigt ein Bild Schachteln: blau umrandet die vollen Schachteln mit je b Punkten, orange umrandet das Feld „Übrig“ mit den übrigen Punkten. Sonst zeigt eine Zahlengerade den gewöhnlichen Quotienten als grünen Punkt, das Ergebnis von Go als blauen Ring und den abgerundeten Wert als rotes Quadrat, dazu einen blauen Pfeil in Richtung null.
- Trägt der Student b = 0 ein, zeigt die Ausgabe `panic: runtime error: integer divide by zero`, und der Kasten erklärt, dass Go das Programm übersetzt und es beim Lauf abbricht. Ein Knopf dafür fehlt, damit der fünfte Fallstrick in Schritt 4 nicht vorweggenommen wird.
- Nach der Demo unter „Die Division“: Der Text erklärt Dividend und Divisor, den Ganzzahlquotienten durch Abschneiden in Richtung null (17 / 5 = 3,4 wird 3, −17 / 5 = −3,4 wird −3, nicht −4), den Rest mit `a = q * b + r` als mathematische Gleichung, die Regel zum Betrag des Rests und das Vorzeichen des Rests, das aus dem Abschneiden in Richtung null folgt. Ein Satz sagt, dass der Divisor bei `/` und `%` nicht 0 sein darf. Was dann geschieht, erklärt erst der fünfte Fallstrick in Schritt 4.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Welche Werte haben `-23 / 4` und `-23 % 4`? Welchen Wert hat `23 % -4`? Die Auflösungen: −5 und −3; 3.

### Handgriffe

- In die Felder eine ganze Zahl im angegebenen Bereich eintragen oder ein Beispiel wählen. Ein Wert außerhalb des Bereichs wird nicht übernommen, die Demo zeigt dann weiter die letzten gültigen Werte.

### Abschnitte des Kurstexts

- 4.3.7.1

## Schritt 4: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Fünf Kästen mit je einem kurzen Programm. Die Zeilen stehen im Rumpf von `main`. Unter jedem Programm steht eine aufklappbare „Auflösung“.
- „Die Hälfte von 7“: `var kuchen int = 7`, `fmt.Println(kuchen / 2)`. Ausgabe `3`.
- „Kürzen geht nicht“: `fmt.Println(7 / 2 * 2)`. Ausgabe `6`, weil Go von links rechnet.
- „Ein negativer Rest“: `var a int = -7`, `fmt.Println(a / 3, a % 3)`. Ausgabe `-2 -1`.
- „Zwei Ganzzahltypen“: `var a int = 100`, `var b int8 = 20`, `fmt.Println(a + b)`. Go übersetzt das Programm nicht und meldet `invalid operation: a + b (mismatched types int and int8)`. Die Auflösung sagt auch, dass `b + 100` erlaubt ist und 120 ergibt.
- „Null als Divisor“: `var b int = 0`, `fmt.Println(10 % b)`. Go übersetzt, das Programm bricht beim Lauf mit `panic: runtime error: integer divide by zero` ab. Die Auflösung sagt auch: Mit der Konstante 0, etwa `10 % 0`, übersetzt Go das Programm nicht und meldet `invalid operation: division by zero`. Beides gilt für `/` und `%`.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 4.1.2
- 4.3.7
- 4.3.7.1

## Schritt 5: Ausgabe

Reiter: ausgabe

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: fünf Zahlen untereinander“ mit einer kurzen Einleitung. Darin zwei Reihen mit Knöpfen: Mindestbreite (ohne, 2, 4, 6, 8) und Auffüllen mit (Leerzeichen, Nullen). Ohne Mindestbreite ist „Nullen“ gesperrt. Der gewählte Knopf ist grün.
- Darunter ein Programm mit fünf Zeilen `fmt.Printf("%4d\n", 7)` und so weiter für die Zahlen 7, 42, -42, 3600 und 123456, darunter die Ausgabe. Grau hinterlegt ist der Platz, den ein Wert belegt.
- Ein Kasten darunter sagt, ob alle Zahlen in die Mindestbreite passen und die Einer untereinander stehen.
- Nach der Demo unter „Printf statt Println“: Der Text erklärt: `fmt.Println` gibt Ganzzahlen dezimal und linksbündig aus. `%d` und `%v` geben eine Ganzzahl dezimal aus. Die Mindestbreite direkt nach `%` legt fest, wie viele Zeichen die Ausgabe mindestens belegt; ein Minuszeichen zählt mit, links stehen Leerzeichen, eine längere Zahl wird nicht abgeschnitten. Das Flag 0 füllt mit Nullen, das Minuszeichen steht vor den Nullen.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit drei Fragen zu `%3d` mit 5, `%02d:%02d` mit 9 und 5 und `%2d` mit 2026. Die Auflösungen: zwei Leerzeichen und 5; `09:05`; `2026`.

### Handgriffe

- Eine Mindestbreite und die Art des Auffüllens wählen. Die Zahlen sind fest.

### Abschnitte des Kurstexts

- 4.2.1
- 4.3.2
- 4.3.7.2.1
- 4.3.7.2.2

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `fmt.Println(19 / 4, 19 % 4)`. A) 4 3, richtig, B) 4.75 3, C) 5 -1, D) 4 0.75.
  - Frage 2: Welchen Wert hat `2 + 10 % 4 * 3`? A) 12, B) 0, C) 8, richtig, D) 6.
  - Frage 3: `var a int = -20`, `fmt.Println(a % 6)`. A) 2, B) -2, richtig, C) 4, D) Go übersetzt das Programm nicht.
  - Frage 4: x vom Typ `int` mit 5, y vom Typ `int16` mit 3. Welchen Ausdruck übersetzt Go? A) `x + y`, B) `y * 2`, richtig, C) `x % y`, D) `y - x`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die übergreifenden Quizseiten stehen nicht hier, sondern unter „Nächste Schritte“ in Schritt 7.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.1.2
- 4.3.7.1

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt das Programm „Sekunden umrechnen“: `sekunden / 3600` zählt die vollen Stunden, `sekunden % 3600` sind die Sekunden danach, daraus holt `/ 60` die vollen Minuten.
- Vier Vorschläge: im Programm „Sekunden umrechnen“ den Anfangswert 86399 nehmen; den Anfangswert 100000 nehmen und eine Variable `tage` mit `sekunden / 86400` ergänzen, dann muss `stunden` zu `sekunden % 86400 / 3600` werden; im Programm „Quotient und Rest“ `b` auf `-5` setzen; im Programm „Typen mischen“ `b` als `int` deklarieren.
- Ein Kasten mit fünf Programmen zur Auswahl:
  - „Sekunden umrechnen“: `var sekunden int = 7384`, `var stunden int = sekunden / 3600`, `var minuten int = sekunden % 3600 / 60`, `var rest int = sekunden % 60`, `fmt.Println(stunden, minuten, rest)`, `fmt.Printf("%d:%02d:%02d\n", stunden, minuten, rest)`. Ausgabe `2 3 4` und `2:03:04`. Mit 86399 lautet die Ausgabe `23 59 59` und `23:59:59`.
  - „Quotient und Rest“: `var a int = -17`, `var b int = 5`, `fmt.Println(a / b, a % b)`, `fmt.Println(a / b * b + a % b)`. Ausgabe `-3 -2` und `-17`. Mit b = −5 lautet die Ausgabe `3 -2` und `-17`.
  - „Ausrichten“: `%6d` mit 7, 365 und -86400, dann `%06d` mit 365. Ausgabe `     7`, `   365`, `-86400` und `000365`.
  - „Typen mischen“: `var a int = 100`, `var b int8 = 20`, `fmt.Println(a + b)`. Go übersetzt das Programm nicht und meldet in Zeile 8: `invalid operation: a + b (mismatched types int and int8)`. Mit `var b int = 20` lautet die Ausgabe `120`.
  - „Null als Divisor“: `var b int = 0`, `fmt.Println(10 % b)`. Go übersetzt, das Programm bricht beim Lauf ab: `panic: runtime error: integer divide by zero`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Gleitkommazahlen“, unter „In Kapitel 5“ die Lektion „Die for-Anweisung mit Bedingung“, in der eine Schleife eine Zahl mit `/ 10` und `% 10` in ihre Ziffern zerlegt, und die Quiz „Ganzzahl-Division und Modulo“ und „Selbsttest: Operatoren und Ausdrücke“.
- In Kapitel 5 zerlegt eine Schleife in der Lektion „Die for-Anweisung mit Bedingung“ eine Zahl mit `/ 10` und `% 10` in ihre Ziffern, so wie das Programm zu den Sekunden mit `/` und `%` zerlegt, mit Link.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.3.7.1
- 4.2.1

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion nicht der Reihenfolge des Kurstexts folgt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 3.3.6, Seiten 35–36, 4.3.4, Seite 63, 4.3.8, Seiten 78–84. Die Gründe unter „Warum Division und Rest?“ ergänzt die Lektion.
  - 1 Operatoren: 4.1, Seiten 45–47, 4.3.7, Seite 69, 4.3.7.1, Seiten 69–71.
  - 2 Ausdrücke auswerten: 4.1.1, Seiten 47–49, 4.1.2, Seiten 50–52. Die Ausdrücke mit `%` und der Rechenweg ergänzt die Lektion.
  - 3 Division und Rest: 4.3.7.1, Seiten 69–71. Die Schachteln, die Zahlengerade und die Beispiele mit 17 und 5 ergänzt die Lektion.
  - 4 Fallstricke: 4.1.2, Seite 52, Division durch 0 im konstanten Ausdruck, 4.3.7, Seite 69, 4.3.7.1, Seiten 69–71, Hinweis 4.8. Die Meldung `division by zero` des Compilers stammt aus dem Kurstext. Die Meldung `mismatched types` und den Abbruch mit `panic` bei einer Variable mit dem Wert 0 ergänzt die Lektion.
  - 5 Ausgabe: 4.2.1, Seiten 54–57, 4.3.2, Seiten 62–63, 4.3.7.2.1, Seiten 72–74, 4.3.7.2.2, Seiten 75–78.
  - 6 Quiz: 4.1.2 und 4.3.7.1.
  - 7 Selbst ausprobieren: 4.3.7.1, Seiten 69–71. Die Programme sind eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.3 mit dem Exkurs „Speichern und Rechnen im Rechner“, 3.3.5 und 3.3.6 mit der Lektion „Das erste eigene Programm“, 4.3.8 mit der Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“, 4.7 mit der Lektion „Typkonvertierung in Go“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.1
- 4.1.1
- 4.1.2
- 4.2.1
- 4.3.2
- 4.3.7
- 4.3.7.1
