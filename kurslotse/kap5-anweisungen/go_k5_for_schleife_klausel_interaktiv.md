# Die for-Anweisung mit for-Klausel

Die Seite ist die neue Lektion 7 zu Kapitel 5. Sie zeigt die for-Anweisung mit for-Klausel: `for`, eine for-Klausel aus Init-Anweisung, Schleifenbedingung und Post-Anweisung, und den Schleifenrumpf. Schritt 1 zeigt die Form, Schritt 2 den Ablauf im Einzelschritt, Schritt 3 Varianten, Schritt 4 Fallstricke, Schritt 5 Faustregeln aus der Praxis, Schritt 6 ein Quiz mit vier Fragen, Schritt 7 vier kleine Programme zum Ausführen, darunter eine Tabelle mit Fläche und Umfang für die Radien 1 bis 10. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit vier Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 5.5.3.2 des Kurstexts.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Die for-Klausel steht zwischen `for` und `{`. Zwei Semikolons teilen sie in drei Teile: Init-Anweisung, Schleifenbedingung, Post-Anweisung. In `for i := 1; i <= 5; i++ {` ist `i := 1` die Init-Anweisung, `i <= 5` die Schleifenbedingung und `i++` die Post-Anweisung.
- Die Init-Anweisung läuft genau einmal am Anfang. Die Schleifenbedingung wird vor jedem Schleifendurchlauf geprüft, auch vor dem ersten. Die Post-Anweisung läuft nach jedem Schleifendurchlauf, also nach dem Schleifenrumpf. Die Schleifenbedingung wird deshalb einmal öfter geprüft, als der Schleifenrumpf läuft.
- Init- und Post-Anweisung sind einfache Anweisungen. `var` ist in der Init-Anweisung nicht erlaubt, eine kurze Variablendeklaration nicht in der Post-Anweisung. Um die for-Klausel stehen keine runden Klammern.
- Die Laufvariable entsteht in der Init-Anweisung und gilt nur in der for-Anweisung, also in der for-Klausel und im Schleifenrumpf. Hinter der Schleife gibt es sie nicht mehr.
- Die Lektion verwendet eigene Beispiele statt Listing 5.6. Das Listing mit den Quadratzahlen nennt nur der Reiter „Bezug zum Kurstext“.
- Jeder Schritt 1 bis 5 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Die Programme verwenden nur, was bis zu dieser Lektion eingeführt ist: Variablen, Konstanten, Zuweisungen, `if`, `switch` und beide Formen von `for`. `break` kommt erst in der nächsten Lektion. Die Schleife ohne Schleifenbedingung zeigt die Seite deshalb nur als Text, nicht als Programm.
- Auf der Seite läuft kein Go. Der Browser rechnet. Die Demos zeigen Meldungen des Compilers ohne Zeilen- und Spaltennummer.
- `for … range` kommt in dieser Lektion nicht vor. Der Kurstext behandelt diese dritte Art der for-Anweisung erst in Abschnitt 6.2.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf drei früheren Lektionen aufbaut und der Student die vier Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit aufklappbarer Auflösung:
  - Was gibt `n := 3`, `for n > 0 { fmt.Println(n); n-- }` aus? 3, 2 und 1. Link auf die Lektion „Die for-Anweisung mit Bedingung“.
  - `k` ist 5. Welchen Wert hat `k` nach `k++` und `k -= 2`? 4. Link auf die Schritte 2 und 3 der Lektion „Zuweisungen in Go“.
  - Was gibt `fmt.Printf("|%7.2f|\n", w)` mit `w` gleich 7.25 aus? `|   7.25|`, drei Leerzeichen links. Link auf Schritt 10 der Lektion „Gleitkommazahlen“.
  - Das Programm „Kreis“ aus der Lektion „Gleitkommazahlen“: `const pi = 3.14159`, `var r float64 = 2.5`, Fläche `pi * r * r`, Umfang `2 * pi * r`, Ausgabe mit `fmt.Println` und zweimal `fmt.Printf` mit `%8.3f`. Frage: Was müsste man für die Radien 1 bis 10 ohne Schleife tun, und was verbessert eine Schleife? Ohne Schleife zehnmal abschreiben, mit Schleife stehen die Zeilen einmal da, und der Radius zählt von 1 bis 10. Link auf den Reiter „Selbst ausprobieren“ der Lektion „Gleitkommazahlen“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.5.3.1
- 5.3.1
- 4.2.1

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und zwei Codeblöcken. Eine Demo gibt es hier nicht.
- Der Text sagt: Viele Schleifen zählen, sie haben einen Startwert, einen festen Schritt und einen Zielwert. In der for-Anweisung mit Bedingung stehen diese drei Teile an drei Stellen.
- Der erste Codeblock zeigt `i := 1`, `for i <= 5 {`, `fmt.Println(i * 10)`, `i++`, `}`. Der zweite zeigt die gleiche Schleife mit for-Klausel: `for i := 1; i <= 5; i++ {`. Beide geben 10, 20, 30, 40 und 50 aus.
- Am Ende der Lektion gibt das eigene Programm Fläche und Umfang für die Radien 1 bis 10 als Tabelle aus.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum eine for-Klausel?“ mit drei Punkten: den Zählschritt nicht vergessen, er steht im Kopf der Schleife; die Laufvariable gilt nur in der Schleife, zwei Schleifen nacheinander können beide `i` verwenden; Arrays durchlaufen in Kapitel 6.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die acht Schritte der Lektion, Schritt 8 ist der Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.5.3.1
- 5.5.3.2

## Schritt 1: Form

Reiter: form

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: die Teile finden“ mit einer kurzen Einleitung. Darin vier Knöpfe: Init-Anweisung, Schleifenbedingung, Schleifenrumpf, Post-Anweisung. Links steht das Programm mit Bedingung, rechts das mit for-Klausel, beide mit Zeilennummern. Der gewählte Teil ist in beiden gelb markiert. Ein Kasten darunter erklärt den Teil und sagt, wo er links und rechts steht.
- Nach der Demo unter „Drei Teile“: Ein Codeblock zeigt das Schema `for Init-Anweisung; Schleifenbedingung; Post-Anweisung {` mit dem Schleifenrumpf.
- Eine Liste erklärt die drei Teile am Beispiel `i := 1`, `i <= 5` und `i++`. „Init“ ist die Kurzform von „initial“, „Post“ bedeutet „danach“. Die Variable aus der Init-Anweisung heißt Laufvariable, manchmal Kontrollvariable.
- Unter „Was Go an der for-Klausel verlangt“ drei Regeln mit Meldungen des Compilers: `var` in der Init-Anweisung (`syntax error: var declaration not allowed in for initializer`), kurze Variablendeklaration in der Post-Anweisung (`syntax error: cannot declare in post statement of for loop`), runde Klammern wie in Java und C (`syntax error: unexpected :=, expected )`). Ein Link führt zu Schritt 5 der Lektion „Zuweisungen in Go“, den einfachen Anweisungen.
- Am Ende der blaue Kasten „Teste dich“: Welche Teile hat `for k := 10; k > 0; k -= 3 {`? `k := 10`, `k > 0`, `k -= 3`, Ausgabe 10, 7, 4, 1. Übersetzt Go `for n := 0; n < 4; n += 2 {`? Ja, `n += 2` ist eine einfache Anweisung; der Rumpf läuft zweimal, für 0 und 2.

### Handgriffe

- Einen der vier Knöpfe wählen. Die Demo führt die Programme nicht aus.

### Abschnitte des Kurstexts

- 5.5.3.2
- 5.4

## Schritt 2: Ablauf

Reiter: ablauf

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile für Zeile“ mit einer kurzen Einleitung. Darin drei Programme: „aufwärts bis 4“ mit `for i := 1; i <= 4; i++ {`, „abwärts ab 3“ mit `for i := 3; i >= 1; i-- {` und „Bedingung sofort falsch“ mit `for i := 5; i <= 4; i++ {`. Alle haben die Zeilen `summe := 0`, die for-Zeile, `summe += i`, `fmt.Println(i, summe)`, `}` und `fmt.Println("Summe:", summe)`. Ausgaben: `1 1`, `2 3`, `3 6`, `4 10`, `Summe: 10`; `3 3`, `2 5`, `1 6`, `Summe: 6`; nur `Summe: 0`.
- Darunter das Programm mit Zeilennummern, die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, die Variablen `summe` und `i` als blaue Kästen, zwei gestrichelte Kästen „Prüfungen“ und „Durchläufe“, ein Kasten mit dem Text zum Schritt und die Ausgabe.
- Hinter Zeile 2 steht ein Schild mit dem Teil der for-Klausel, der gerade läuft: grau für Init- und Post-Anweisung, grün oder rot für das Ergebnis der Schleifenbedingung. Der Kasten `i` erscheint mit der Init-Anweisung und verschwindet hinter der Schleife.
- Nach der Demo unter „Wann welcher Teil läuft“: Eine Liste sagt, wann die drei Teile laufen: Init-Anweisung einmal am Anfang, Schleifenbedingung vor jedem Durchlauf, Post-Anweisung nach jedem Durchlauf.
- Zwei Folgerungen: Die Schleifenbedingung wird einmal öfter geprüft, als der Schleifenrumpf läuft. Die Post-Anweisung läuft auch nach dem letzten Durchlauf, bei `for i := 1; i <= 5; i++` hat `i` am Ende den Wert 6.
- Am Ende der blaue Kasten „Teste dich“: Bei `for i := 0; i < 6; i++` wird die Bedingung siebenmal geprüft, der Rumpf läuft sechsmal. `s := 1`, dreimal `s *= 2` in der Schleife, Ausgabe 8.

### Handgriffe

- Ein Programm wählen: Der Lauf beginnt bei Zeile 1.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.

### Abschnitte des Kurstexts

- 5.5.3.2

## Schritt 3: Varianten

Reiter: varianten

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Schleifen im Vergleich“ mit einer kurzen Einleitung. Darin acht Knöpfe: „von 1 bis 5“, „von 0 bis 4“, „rückwärts“, „Schrittweite 2“ (0 bis 10), „mal 3“ (1, 3, 9, 27, 81), „zwei Laufvariablen“ (`0 10`, `1 7`, `2 4`), „ohne Init-Anweisung“ (1 bis 5, danach `danach: 6`), „ohne Init- und Post-Anweisung“ (1 bis 5). Darunter das Programm, die Zahl der Schleifendurchläufe, die Ausgabe und eine Erklärung.
- Nach der Demo unter „Zählen“: Eine Liste zeigt: ab 0 mit `for i := 0; i < 5; i++`, rückwärts mit `for i := 5; i >= 1; i--`, andere Schrittweiten mit `i += 2` oder `i *= 3`.
- Unter „Zwei Laufvariablen“: `for i, j := 0, 10; i < j; i, j = i+1, j-3 {`. Kurze Variablendeklaration und Tupel-Zuweisung sind je eine einfache Anweisung.
- Unter „Teile weglassen“: ohne Init-Anweisung `for ; i <= 5; i++ {`, ohne Init- und Post-Anweisung `for ; i <= 5; {`, ohne die Semikolons entsteht die for-Anweisung mit Bedingung. Ohne Schleifenbedingung `for i := 1; ; i++ {`, ohne alle drei Teile `for {`, Go setzt `true` ein, die Schleife läuft endlos, beenden kann sie `break` aus der nächsten Lektion. Go hat im Grunde nur eine Schleife.
- Am Ende der blaue Kasten „Teste dich“: `for i := 10; i > 0; i -= 4` gibt 10, 6, 2 aus. Die Zahlen 3, 6, 9, 12 gibt `for i := 3; i <= 12; i += 3 {` aus.

### Handgriffe

- Eine der acht Schleifen wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.3.2

## Schritt 4: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was Go dazu sagt“ mit einer kurzen Einleitung. Darin fünf Knöpfe:
  - „i nach der Schleife“: `fmt.Println(i, summe)` hinter der Schleife. Meldung `undefined: i`.
  - „um eins daneben“: `for i := 1; i < 10; i++` für zehn gewünschte Zeilen. Ausgabe nur 1 bis 9.
  - „Gleitkommazahl als Zähler“: `for x := 0.0; x < 1.0; x += 0.1`. Elf Zeilen statt zehn, darunter `0.30000000000000004` und zuletzt `0.9999999999999999`. Mit `x != 1.0` würde die Schleife nie enden.
  - „Zehntel richtig zählen“: ganzzahlige Laufvariable `i` von 0 bis 9 und `var x float64 = float64(i) / 10`. Ausgabe 0, 0.1 bis 0.9.
  - „Komma statt Semikolon“: `for i := 1, i <= 3, i++ {`. Meldung `syntax error: unexpected ++, expected {`.
- Darunter das Programm mit der gelb markierten Zeile, die Ausgabe oder Meldung und eine Erklärung.
- Nach der Demo unter „Vier Fehler“: Eine Liste nennt vier Fehler: die Laufvariable nach der Schleife (Link auf Schritt 3 der Lektion „Variablen“), um eins daneben (off-by-one error), eine Gleitkommazahl als Laufvariable (Link auf Schritt 9 der Lektion „Gleitkommazahlen“), Komma statt Semikolon.
- Am Ende der blaue Kasten „Teste dich“: `for i := 0; i <= 7; i++` läuft achtmal, für sieben Durchläufe `i < 7` oder Start bei 1. `for x := 0.0; x <= 0.3; x += 0.1` gibt nur 0, 0.1 und 0.2 aus.

### Handgriffe

- Eines der fünf Programme wählen. Ein Eingabefeld gibt es nicht.
- Fragt der Student nach einem Programm, bekommt er erst einen Hinweis auf den Weg, wenn er die Erklärung noch nicht gelesen hat.

### Abschnitte des Kurstexts

- 5.5.3.2
- 4.4.4

## Schritt 5: Aus der Praxis

Reiter: praxis

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: welche Schleife?“ mit einer kurzen Einleitung. Darin vier Aufgaben und darunter Knöpfe für die Möglichkeiten:
  - „Zehnmal etwas ausgeben“: `for i := 0; i < 10; i++ {` (empfohlen), `for i := 1; i <= 10; i++ {` (auch gut), `for i := 1; i < 10; i++ {` (falsch, nur neun Durchläufe), `for i := 0; i <= 10; i++ {` (falsch, elf Durchläufe).
  - „Von 10 bis 1 herunterzählen“: `for i := 10; i >= 1; i-- {` (empfohlen), `for i := 10; i <= 1; i-- {` (falsch, kein Durchlauf).
  - „Die Zahlen 1, 3 und 5 ausgeben“: `for i := 1; i <= 5; i += 2 {` (empfohlen), Einerschritte mit zusätzlichem `i++` im Rumpf (unübersichtlich).
  - „Halbieren, bis die Zahl höchstens 1 ist“: `for n > 1 {` mit `n /= 2` (empfohlen), `for i := 0; n > 1; i++ {` (unpassend, `i` wird nicht gebraucht).
- Darunter „Übersetzt Go: ja“, die Einschätzung und eine Erklärung. Go übersetzt alle Möglichkeiten. Die Einschätzung ist eine Faustregel der Seite, keine Meldung von Go.
- Nach der Demo unter „Faustregeln“: Eine Liste nennt fünf Faustregeln: zählen mit der for-Klausel, wenn die Zahl der Durchläufe feststeht, sonst die for-Anweisung mit Bedingung; Startwert und Vergleich gehören zusammen, ab 0 mit `<` oder ab 1 mit `<=`, in Go meist ab 0; die Laufvariable ändert nur die Post-Anweisung; wer rückwärts zählt, ändert alle drei Teile; kurze Namen wie `i`, `j`, `k`, für einen Radius auch `r`.
- Am Ende der blaue Kasten „Teste dich“: Die Schleife mit `i += 3` im Rumpf schreibt man als `for i := 0; i <= 8; i += 4`, beide geben 0, 4, 8 aus. Ein Kontostand mit 3 Prozent Zinsen bis über 1000 Euro: for-Anweisung mit Bedingung, weil die Zahl der Jahre nicht feststeht.

### Handgriffe

- Eine Aufgabe wählen, dann eine Möglichkeit.

### Abschnitte des Kurstexts

- 5.5.3.2

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `for i := 2; i <= 8; i += 3 { fmt.Println(i) }`. A) 2, 5 und 8, richtig, B) 2 und 5, C) 2, 5, 8 und 11, D) 3, 6 und 9.
  - Frage 2: Wie oft wird bei `for i := 0; i < 4; i++` die Bedingung geprüft? A) dreimal, B) viermal, C) fünfmal, richtig, D) sechsmal.
  - Frage 3: Welche Zeile übersetzt Go? A) mit Kommas, B) mit runden Klammern, C) `for i := 0; i < 3; i++ {`, richtig, D) mit `var`.
  - Frage 4: `summe` über die Schleife von 1 bis 3, danach `fmt.Println(summe, i)`. A) 6 3, B) 6 4, C) 6 0, D) Go übersetzt das Programm nicht, richtig, Meldung `undefined: i`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 5.5.3.2

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz sagt: Das erste Programm greift das Programm „Kreis“ aus der Lektion „Gleitkommazahlen“ auf und gibt Fläche und Umfang für die Radien 1 bis 10 als Tabelle aus.
- Ein Absatz erklärt: Die Laufvariable `r` zählt als ganze Zahl, `float64(r)` macht daraus eine Gleitkommazahl (Link auf die Lektion „Typkonvertierung in Go“). Die Mindestbreiten in `%6d` und `%8.3f` richten die Spalten aus. Die Überschrift ist mit Leerzeichen angepasst.
- Vier Vorschläge: `r` bis 100 zählen lassen und beobachten, ab welchem Radius die Spalte der Fläche verrutscht (ab 57 hat die Fläche mehr als acht Zeichen); die Tabelle rückwärts von 10 bis 1 ausgeben (`for r := 10; r >= 1; r--`); im Programm „Radien in Zehnteln“ die for-Klausel durch `radius := 0.1; radius <= 1.0; radius += 0.1` ersetzen, die Zeile `var radius float64 = float64(r) / 10` löschen und `radius` mit `%v` statt `%6.1f` ausgeben (bleibt die Zeile stehen, meldet Go `undefined: r`; sonst zehn Zeilen mit den Radien 0.1, 0.2, `0.30000000000000004`, 0.4 bis 0.7, `0.7999999999999999`, `0.8999999999999999` und `0.9999999999999999`); „Radius als int“ reparieren, etwa mit `var radius float64 = float64(r)`.
- Ein Kasten mit fünf Programmen zur Auswahl. Die ersten vier haben `const pi = 3.14159` und die Überschrift `Radius   Fläche   Umfang`:
  - „Kreistabelle“: `for r := 1; r <= 10; r++`, `float64(r)`, `fmt.Printf("%6d %8.3f %8.3f\n", r, flaeche, umfang)`. Erste Zeile `     1    3.142    6.283`, letzte `    10  314.159   62.832`.
  - „Gerade Radien bis 20“: `for r := 2; r <= 20; r += 2`. Letzte Zeile `    20 1256.636  125.664`.
  - „Radien in Zehnteln“: `for r := 1; r <= 10; r++` und `float64(r) / 10`, Ausgabe mit `%6.1f`. Von `   0.1    0.031    0.628` bis `   1.0    3.142    6.283`.
  - „Radius als int“: `pi * r * r` mit `r` vom Typ `int`. Go übersetzt das Programm nicht und meldet in Zeile 9 `pi (untyped float constant 3.14159) truncated to int` und in Zeile 10 `2 * pi (untyped float constant 6.28318) truncated to int`.
  - „Summe und Produkt“: das Gerüst für die Übung zu Summen- und Produktzeichen, `sum := 0`, `// Schleife für die Summe`, `prod := 1`, `// Schleife für das Produkt`, `fmt.Println(sum, prod)`. Ausgabe `0 1`.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Seit 2026-12-25 folgt unter „Summen- und Produktzeichen als Schleife“ eine Übung (Thomas' Auftrag vom 2026-12-25). Zwei Absätze erklären Summenzeichen Σ und Produktzeichen Π: Unter dem Zeichen steht der Startwert der Laufvariable, über dem Zeichen der Endwert, rechts daneben, was für jeden Wert hinzukommt. Darunter die Formeln Σ von n = 0 bis 4 über 3n und Π von n = 1 bis 4 über 2n, ausgeschrieben 3·0 + 3·1 + 3·2 + 3·3 + 3·4 und 2·1 · 2·2 · 2·3 · 2·4.
- Der Auftrag: für jede Formel eine for-Anweisung mit for-Klausel schreiben, die Summe in `sum`, das Produkt in `prod`, im Programm „Summe und Produkt“; vorher von Hand rechnen.
- „Teste dich“ mit zwei Fragen: Wie sehen die Schleifen aus? Auflösung `for n := 0; n <= 4; n++ { sum += 3 * n }` und `for n := 1; n <= 4; n++ { prod *= 2 * n }`, Ausgabe `30 384`; Startwert in der Init-Anweisung, Endwert in der Schleifenbedingung, Ausdruck im Schleifenrumpf. Warum beginnt `sum` mit 0, `prod` aber mit 1? Auflösung: Der Anfangswert darf das Ergebnis nicht verändern, 0 ändert eine Summe nicht, 1 ein Produkt nicht; mit `prod := 0` wäre jedes Produkt 0.
- Darunter die „Knobelfrage: Was gibt das Programm aus?“ mit beiden Schleifen als Einzeiler mit leerem Rumpf: `for n := 0; n <= 4; n, sum = n+1, sum+3*n { }` und `for n := 1; n <= 4; n, prod = n+1, prod*2*n { }`, davor `sum := 0` und `prod := 1`. Die Auflösung: wieder `30 384`. Hinter dem zweiten Semikolon ist nur eine Anweisung erlaubt, deshalb die Tupel-Zuweisung (Link auf die Lektion „Zuweisungen“, wie die zwei Laufvariablen in Schritt 3). Go wertet die ganze rechte Seite zuerst aus, `prod*2*n` rechnet mit dem alten `n`. Mit zwei Zuweisungen nacheinander, erst `n = n + 1`, dann `prod = prod * 2 * n`, käme 4 · 6 · 8 · 10 = 1920 heraus. Die Schleife mit Rumpf ist leichter zu lesen. Alle drei Ergebnisse mit Go 1.26.10 geprüft.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Die break-Anweisung“, das Quiz „for-Anweisung mit for-Klausel“ und unter „In Kapitel 6“ der Vorverweis auf die Lektion „Arrays in Go“, Schritt 3: Dort läuft der Index der for-Klausel durch die Elemente eines Arrays.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 5.5.3.2
- 4.2.1
- 4.7

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion Abschnitt 5.5.3.2 folgt, eigene Beispiele statt Listing 5.6 verwendet und Fallstricke und Faustregeln ergänzt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 5.5.3.1, Seiten 138–142; 5.3.1, Seiten 127–128; 4.2.1, Seiten 54–57; 5.5.3.2, Seiten 142–143. Unter „Warum eine for-Klausel?“ stammt aus dem Kurstext, dass die Laufvariable nur in der Schleife gilt (Seite 144). Den vergessenen Zählschritt und das Durchlaufen eines Arrays unter „Warum eine for-Klausel?“ ergänzt die Lektion.
  - 1 Form: 5.5.3.2, Seiten 143–144; 5.4, Seite 129. Die Meldungen des Compilers und der Vergleich mit Java und C ergänzt die Lektion.
  - 2 Ablauf: 5.5.3.2, Seiten 143–144. Der Kurstext zeigt den Ablauf an den Quadratzahlen bis `11 <= 10`.
  - 3 Varianten: 5.5.3.2, Seite 144; Expertenwissen 5.15, Seite 145; Expertenwissen 5.16, Seiten 145–146. Rückwärts, Zweierschritte und `i *= 3` ergänzt die Lektion.
  - 4 Fallstricke: 5.5.3.2, Seite 144; 4.4.4, Seiten 90–91. Um eins daneben und Komma statt Semikolon ergänzt die Lektion.
  - 5 Aus der Praxis: 5.5.3.1, Seite 139, die erste Faustregel dem Sinn nach (for mit Bedingung, wenn die Zahl der Durchläufe vorher nicht feststeht); 5.5.3.2, Seiten 144–145, Namen der Laufvariable. Die übrigen Faustregeln ergänzt die Lektion.
  - 6 Quiz: 5.5.3.2, Seiten 142–146.
  - 7 Selbst ausprobieren: 5.5.3.2; 4.2.1, Seiten 54–57; 4.7, Seiten 109–111.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.1, Seiten 5–8, Schleifen ohne Go; 5.5.3, Seiten 137–138, Begriffe zur Schleife und die drei Arten der for-Anweisung, die dritte mit `range` in Kapitel 6.2; 5.5.3.3, ab Seite 146, `break`; 6.2, Seiten 156–160, Arrays durchlaufen.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.1
- 4.2.1
- 4.4.4
- 4.7
- 5.3.1
- 5.4
- 5.5.3
- 5.5.3.1
- 5.5.3.2
- 5.5.3.3
- 6.2
