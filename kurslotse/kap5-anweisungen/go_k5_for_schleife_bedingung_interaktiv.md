# Die for-Anweisung mit Bedingung

Die Seite ist die neue Lektion 6 zu Kapitel 5. Sie zeigt die for-Anweisung mit Bedingung, die einfachste Schleife in Go. Schritt 1 zeigt die Form und die Begriffe Schleifenbedingung, Schleifenrumpf, Schleifendurchlauf, Abbruchbedingung und Endlosschleife. Schritt 2 zeigt im Einzelschritt, wie Go die Schleife ausführt. Schritt 3 zeigt Varianten: null Durchläufe, mindestens ein Durchlauf mit einer Flag-Variable, die for-Anweisung ohne Bedingung und die while-Schleife anderer Sprachen. Schritt 4 zeigt drei Fallstricke, Schritt 5 Faustregeln aus der Praxis, Schritt 6 ein Quiz mit vier Fragen, Schritt 7 drei kleine Programme zum Ausführen, darunter die Ziffernsumme. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit vier Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 5.5.3 und 5.5.3.1 des Kurstexts.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Die for-Anweisung mit Bedingung besteht aus `for`, einer Schleifenbedingung vom Typ `bool` und einem Block, dem Schleifenrumpf. Go prüft die Bedingung vor jedem Schleifendurchlauf, auch vor dem ersten. Ergibt sie `true`, läuft der Rumpf einmal, danach prüft Go erneut. Ergibt sie `false`, macht das Programm hinter der schließenden Klammer weiter.
- Endet eine Schleife, prüft Go die Bedingung einmal öfter, als der Rumpf läuft.
- Die Abbruchbedingung ist die Negation der Schleifenbedingung. Wird sie nie erfüllt, ist es eine Endlosschleife.
- Die Bedingung steht ohne runde Klammern, die geschweiften Klammern sind Pflicht, die öffnende steht in derselben Zeile wie `for`. Ein Schlüsselwort `while` gibt es in Go nicht.
- Der Student kennt `if` und `switch` aus den Lektionen 4 und 5, `/`, `%` und Vergleiche aus Kapitel 4, `+=`, `/=`, `++` und `--` aus der Lektion „Zuweisungen in Go“. Die for-Klausel kommt erst in der nächsten Lektion, `break` in Lektion 8. Die Programme der Lektion verwenden außer der for-Anweisung mit Bedingung nur Bekanntes, `float64(i)` aus der Lektion „Typkonvertierung in Go“ eingeschlossen, und lesen keine Eingabe.
- Jeder Schritt 1 bis 5 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Die Listings des Kurstexts (5.4 wiederholte Eingabe, 5.5 größter gemeinsamer Teiler) nennt nur der letzte Reiter. Die Lektion arbeitet mit eigenen Beispielen.
- Auf der Seite läuft kein Go. Der Browser rechnet. Die Demos zeigen Meldungen des Compilers ohne Zeilen- und Spaltennummer.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf früheren Lektionen aufbaut und der Student die vier Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit aufklappbarer Auflösung:
  - Das Programm aus der Lektion „Rechnen mit Ganzzahlen“, das 7384 Sekunden mit `/` und `%` in Stunden, Minuten und Sekunden zerlegt und `2 3 4` und `2:03:04` ausgibt. Frage: Was müsste ein Programm können, das eine Zahl in ihre Ziffern zerlegt, wenn nicht feststeht, wie viele Ziffern sie hat? Antwort: die gleichen Anweisungen wiederholen, solange von der Zahl etwas übrig ist; `7384 % 10` ergibt 4, `7384 / 10` ergibt 738. Link auf den Reiter „Selbst ausprobieren“ jener Lektion.
  - `n` ist 0, Wert und Typ von `n > 0`? `false`, Typ `bool`. Link auf Schritt 2 der Lektion „Wahrheitswerte“.
  - `k := 5`, `k -= 2`, `k--`, Wert von `k`? 2. Link auf die Lektion „Zuweisungen in Go“.
  - Wie oft führt eine if-Anweisung ihren Block höchstens aus, wie oft eine switch-Anweisung einen case-Abschnitt? Beide höchstens einmal, wiederholen kann keine. Links auf die Lektionen „Die if-Anweisung“ und „Die switch-Anweisung“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.7.1
- 4.5.2
- 5.3
- 5.5.1
- 5.5.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text sagt: Bisher läuft jede Zeile höchstens einmal, `if` und `switch` wiederholen nichts. Die Wiederholungsanweisung, kurz Schleife, führt einen Block aus, solange eine Bedingung erfüllt ist. In Go beginnt jede Schleife mit `for`, es gibt drei Arten. Diese Lektion zeigt die for-Anweisung mit Bedingung, die nächste die for-Klausel, die dritte Art kommt bei den Arrays. Am Ende berechnet der Student die Ziffernsumme einer Zahl.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Schleifen?“ mit zwei Punkten: Code nur einmal schreiben, statt zehn Kopien für zehn Ziffern; Eingaben wiederholen, wie die Tipps im Zahlenraten am Ende von Kapitel 5.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die acht Schritte der Lektion, Schritt 8 ist der Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.5.3

## Schritt 1: Form

Reiter: form

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was Go annimmt“ mit einer kurzen Einleitung. Darin fünf Knöpfe für die Zeile mit `for`: `for n > 0 {`, `for (n > 0) {`, `while n > 0 {`, `for n {` und „{ in der nächsten Zeile“. Das Programm hat sonst die Zeilen `n := 3`, `fmt.Println(n)`, `n--` und `}` und soll 3, 2 und 1 ausgeben.
- Darunter das Programm, die Ausgabe oder die Meldung des Compilers und ein Kasten mit der Erklärung. Ausgaben: zweimal `3`, `2`, `1`. Meldungen: bei `while` `syntax error: unexpected name n at end of statement` und als Folge `syntax error: non-declaration statement outside function body`, bei `for n {` `non-boolean condition in for statement`, bei der Klammer in der nächsten Zeile `syntax error: unexpected {, expected for loop condition`.
- Nach der Demo unter „Bedingung und Rumpf“: Ein Codeblock zeigt das Schema `for Bedingung {`, `Anweisungen`, `}`.
- Zwei Listen erklären Schleifenbedingung und Schleifenrumpf sowie Schleifendurchlauf, Abbruchbedingung (zu `n > 0` gehört `n <= 0`) und Endlosschleife.
- Der Teil „Was Go bei der Schreibweise verlangt“ nennt vier Regeln wie bei der if-Anweisung: keine runden Klammern (erlaubt, `gofmt` entfernt sie), Typ `bool`, geschweifte Klammern Pflicht und die öffnende in derselben Zeile, kein `while`.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Abbruchbedingung zu `zahl >= 10`? `zahl < 10`. Übersetzt Go `fertig := false`, `for !fertig { fertig = true }`, `fmt.Println(fertig)`? Ja, Ausgabe `true`.

### Handgriffe

- Einen der fünf Knöpfe wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.3
- 5.5.3.1

## Schritt 2: Ablauf

Reiter: ablauf

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile für Zeile“ mit einer kurzen Einleitung. Darin drei Knöpfe für drei Programme: „Herunterzählen“ (`n := 3`, `for n > 0`, Ausgabe `3`, `2`, `1`, `Ende`), „Verdoppeln“ (`x := 5`, `for x < 100`, `x *= 2`, Ausgabe `160` nach fünf Durchläufen) und „Stellen zählen“ (`zahl := 2026`, `zahl /= 10`, `stellen++`, Ausgabe `4`).
- Darunter das Programm mit Zeilennummern, hinter der Zeile mit `for` eine grüne oder rote Marke mit dem Ergebnis der letzten Prüfung, die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, die Variablen als Kästen, die Zähler „Prüfungen der Bedingung bisher“ und „Schleifendurchläufe bisher“, ein Kasten mit dem Text zum Schritt und die Ausgabe.
- Nach der Demo unter „Prüfen und wiederholen“: Eine Liste beschreibt den Ablauf: erst prüfen, bei `true` den Rumpf einmal ausführen und zurück zur Bedingung, bei `false` hinter der schließenden Klammer weiter.
- Ein Absatz sagt: Endet die Schleife, prüft Go einmal öfter, als der Rumpf läuft, bei drei Durchläufen viermal. Wie oft der Rumpf läuft, ergibt sich erst beim Ausführen. Der Rumpf muss eine Variable der Bedingung ändern.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `k := 4`, `for k > 1 { k -= 2 }`, `fmt.Println(k)`: drei Prüfungen, zwei Durchläufe, Ausgabe `0`. `x := 1`, `for x < 20 { x *= 3 }`: Ausgabe `27`.

### Handgriffe

- Ein Programm wählen: Der Lauf beginnt bei Zeile 1.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.

### Abschnitte des Kurstexts

- 5.5.3
- 5.5.3.1

## Schritt 3: Varianten

Reiter: varianten

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: null Durchläufe oder einer“ mit einer kurzen Einleitung. Darin drei Programme, die Stellen zählen: „zahl := 0, ohne Flag“ (Ausgabe `0`, falsch), „zahl := 0, mit Flag“ (Ausgabe `1`), „zahl := 507, mit Flag“ (Ausgabe `3`). Aufbau der Demo wie in Schritt 2.
- „Kein einziger Durchlauf“: Ergibt die Bedingung schon bei der ersten Prüfung `false`, läuft der Rumpf nie. „Stellen zählen“ meldet für 0 null Stellen. Ein Programm, das bis zur Eingabe 0 liest, braucht deshalb einen Anfangswert ungleich 0.
- „Mindestens ein Durchlauf“: do-while-Schleife in Java und C++, repeat-until-Schleife in Pascal, beide gibt es in Go mit Absicht nicht. Ein Codeblock zeigt die Flag-Variable `ersterLauf := true` mit `for ersterLauf || zahl > 0` und `ersterLauf = false` im Rumpf. Der Text erklärt, dass Go den rechten Teil bei `true` links nicht auswertet. Eine solche boolesche Variable heißt auf Englisch flag.
- „Ohne Bedingung“: `for { … }` gilt als `true`, eine Endlosschleife mit Absicht, verlassen mit `break` aus der Lektion „Die break-Anweisung“.
- „Die gleiche Schleife in anderen Sprachen“: In Java, C++ und Python heißt sie while-Schleife. Ein Codeblock zeigt die Schleife aus Schritt 1 in Java.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `summe := 0`, `i := 10`, `for i < 5 { … }`: Ausgabe `0`, kein Durchlauf. Was ändert die Flag-Variable bei `zahl := 45`? Nichts, zwei Durchläufe, Ausgabe `2`.

### Handgriffe

- Ein Programm wählen, dann „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.

### Abschnitte des Kurstexts

- 5.5.3.1
- 5.5.3.2
- 5.5.3.3

## Schritt 4: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: drei fehlerhafte Schleifen“ mit einer kurzen Einleitung. Darin drei Programme, die 3, 2, 1 und „Ende“ ausgeben sollen: „n-- fehlt“ (Endlosschleife, gibt immer 3 aus), „n >= 0“ (gibt 3, 2, 1, 0 und Ende aus) und „n := n - 1 im Rumpf“ (Endlosschleife, gibt immer 2 aus; ein Kasten „n (Rumpf)“ zeigt die neue Variable). Bei einer Endlosschleife hält die Demo nach drei Durchläufen an und nennt die Abhilfe.
- Nach der Demo unter „Fehler beim Ausführen“: Drei Teile: „Die Variable ändert sich nicht“ (Endlosschleife, im Terminal mit Strg und C beenden), „Die Bedingung liegt um eins daneben“ (`n >= 0` statt `n > 0` ein Durchlauf zu viel, `<` statt `<=` einer zu wenig) und „Die Variable im Rumpf neu deklariert“ (`n := n - 1` deklariert eine neue Variable, die nur im Rumpf gilt; bleibt sie ungenutzt, meldet Go `declared and not used`). Link auf Schritt 3 der Lektion „Variablen“.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `i := 1`, `for i < 5` soll 1 bis 5 ausgeben, gibt aber 1 bis 4 aus, richtig ist `i <= 5`. `zahl := zahl / 10` im Rumpf: Go meldet `declared and not used: zahl`; mit `zahl /= 10` gibt das Programm 13 aus.

### Handgriffe

- Ein Programm wählen, dann „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.

### Abschnitte des Kurstexts

- 5.5.3
- 5.1.3
- 5.1.5

## Schritt 5: Aus der Praxis

Reiter: praxis

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Endet die Schleife?“ mit einer kurzen Einleitung. Darin fünf Knöpfe: „n -= 2 mit n != 0“ (endet nie, 3, 1, -1, -3 …), „n -= 2 mit n > 0“ (drei Durchläufe, 3, 1, -1), „x += 0.1 mit x != 1.0“ (endet nie, nach zehn Durchläufen 0.9999999999999999), „x += 0.1 mit x < 1.0“ (elf Durchläufe, zuletzt 1.0999999999999999) und „mit ganzer Zahl zählen“ (zehn Durchläufe, `float64(i) / 10` gibt 0.1 bis 1 aus).
- Darunter stehen „Endet die Schleife?“, die Zahl der Durchläufe, die Ausgabe (bei einer Endlosschleife die ersten zwölf Zeilen) und eine Erklärung. Die Ausgaben stammen aus Läufen mit Go.
- Nach der Demo unter „Faustregeln“: Eine Liste nennt fünf Faustregeln: die Prüffrage stellen (welche Anweisung im Rumpf macht die Bedingung irgendwann `false`?); mit `>` oder `<` vergleichen, nicht mit `!=`, wenn die Variable in Schritten über die Grenze springen kann; eine errechnete Kommazahl nie mit `!=` prüfen (Link auf die Lektion „Gleitkommazahlen“); den Grenzfall durchspielen, etwa 0 oder eine negative Zahl; wer zählt, nimmt die for-Klausel der nächsten Lektion.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `k := 10`, `for k != 0 { k -= 3 }` endet nie (7, 4, 1, -2 …). `for summe < 50` mit `zaehler++` im Rumpf endet nie, weil nichts `summe` ändert.

### Handgriffe

- Eine der fünf Schleifen wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.3.1
- 4.4.4
- 5.5.3.2

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `n := 10`, `schritte := 0`, `for n > 1 { n /= 2; schritte++ }`, `fmt.Println(n, schritte)`. A) 1 3, richtig, B) 0 4, C) 1 4, D) 2 3.
  - Frage 2: Der Rumpf ist viermal gelaufen, wie oft hat Go geprüft? A) 3-mal, B) 4-mal, C) 5-mal, richtig, D) Das hängt von der Bedingung ab.
  - Frage 3: Vor jeder Zeile steht `x := 5`. Welche Zeile übersetzt Go nicht? A) `for x > 0 {`, B) `for (x > 0) {`, C) `while x > 0 {`, richtig, D) `for x > 0 && x < 9 {`.
  - Frage 4: `zahl := -45`, Stellen zählen mit `for zahl > 0`. A) 2, B) 0, richtig, C) Nichts, die Schleife endet nie, D) Go übersetzt das Programm nicht.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 5.5.3
- 5.5.3.1

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt das Programm „Ziffernsumme“: `zahl % 10` ergibt die letzte Ziffer, `zahl /= 10` streicht sie, bei 7384 läuft die Schleife viermal.
- Ein Absatz erklärt das Programm „Sekunden zerlegen“: Es greift das Programm aus der Lektion „Rechnen mit Ganzzahlen“ auf und zerlegt mit 60 statt 10. Bei 7384 Sekunden gibt es 4, 3 und 2 aus, also Sekunden, Minuten und Stunden. Das stimmt unter 60 Stunden.
- Fünf Vorschläge: Anfangswert 99999 (Ziffernsumme 45); Anfangswert 0 (die Schleife läuft nie, `Ziffernsumme: 0` stimmt trotzdem, denn die Ziffernsumme von 0 ist 0); eine Variable `stellen` ergänzen; „Sekunden zerlegen“ mit 86399 (Ausgabe 59, 59, 23); „Neu deklariert“ reparieren, etwa mit `summe += zahl % 10`, dann Ausgabe 22.
- Ein Kasten mit drei Programmen zur Auswahl:
  - „Ziffernsumme“: `zahl := 7384`, `summe := 0`, im Rumpf `ziffer := zahl % 10`, `summe += ziffer`, eine Ausgabe und `zahl /= 10`. Ausgabe `Ziffer: 4 Summe bisher: 4`, `Ziffer: 8 Summe bisher: 12`, `Ziffer: 3 Summe bisher: 15`, `Ziffer: 7 Summe bisher: 22`, `Ziffernsumme: 22`.
  - „Sekunden zerlegen“: `rest := 7384`, im Rumpf `fmt.Println(rest % 60)` und `rest /= 60`. Ausgabe `4`, `3`, `2`.
  - „Neu deklariert“: wie die Ziffernsumme, aber mit `summe := summe + zahl % 10` im Rumpf. Go übersetzt das Programm nicht und meldet in Zeile 9: `declared and not used: summe`.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Die for-Anweisung mit for-Klausel“, als Vertiefung die Lektion „Größter gemeinsamer Teiler“ und das Quiz „for-Anweisung mit Bedingung“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.3.7.1
- 5.5.3.1

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion dem Aufbau aller Lektionen zu den Anweisungen folgt: Form, Ablauf, Varianten, Fallstricke und Praxis.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 4.3.7.1, Seiten 69–71; 4.5.2, Seiten 96–98; 5.3, Seiten 126–128; 5.5.1, Seiten 129–132; 5.5.2, Seiten 133–137; 5.5.3, Seiten 137–138. Die Gründe unter „Warum Schleifen?“ ergänzt die Lektion.
  - 1 Form: 5.5.3, Seiten 137–138; 5.5.3.1, Seite 138; Sprachvergleich 5.13, Seite 139.
  - 2 Ablauf: 5.5.3, Seite 137; 5.5.3.1, Seiten 139–140.
  - 3 Varianten: 5.5.3.1, Seiten 138–139; Sprachvergleich 5.13, Seite 139; Sprachvergleich 5.14, Seite 141; 5.5.3.1, Seiten 141–142, das Flag `ersterLauf`; Expertenwissen 5.16, Seiten 145–146.
  - 4 Fallstricke: 5.5.3, Seiten 137–138; 5.1.3, Seiten 119–120; 5.1.5, Seiten 122–123.
  - 5 Aus der Praxis: 5.5.3.1, Seite 139; 4.4.4, Seiten 90–91; 5.5.3.2, Seite 142.
  - 6 Quiz und 7 Selbst ausprobieren: eigene Beispiele zu 5.5.3.1 und 4.3.7.1.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.1, Seiten 5–8, die Schleife ohne Go; 2.5, Seiten 13–14, die WHILE-Schleife des größten gemeinsamen Teilers; Listing 5.4, Seiten 138–139, die wiederholte Eingabe; Listing 5.5, Seite 140, der größte gemeinsame Teiler; 5.5.3.2, Seiten 142–146, die for-Klausel; 6.2, Seiten 156–159, die dritte Art der for-Anweisung.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.1
- 2.5
- 4.3.7.1
- 4.4.4
- 4.5.2
- 5.1.3
- 5.1.5
- 5.3
- 5.5.1
- 5.5.2
- 5.5.3
- 5.5.3.1
- 5.5.3.2
- 5.5.3.3
- 6.2
