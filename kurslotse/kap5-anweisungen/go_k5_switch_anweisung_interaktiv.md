# Die switch-Anweisung

Die Seite ist die neue Lektion 5 zu Kapitel 5. Sie zeigt die switch-Anweisung nach dem Aufbau je Anweisung: Schritt 1 die Form und die Namen der Teile, Schritt 2 den Ablauf im Einzelschritt, Schritt 3 die Varianten mit mehreren Werten, ohne switch-Ausdruck und mit Strings, Schritt 4 fünf Fallstricke, Schritt 5 Faustregeln aus der Praxis, Schritt 6 ein Quiz mit vier Fragen, Schritt 7 vier kleine Programme zur Note aus einer Punktzahl. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit vier Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 5.5.2 des Kurstexts.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Eine switch-Anweisung besteht aus `switch`, dem switch-Ausdruck und einem Block. Im Block stehen case-Abschnitte (`case`, ein oder mehrere case-Ausdrücke, Doppelpunkt) mit ihrem Anweisungsteil und höchstens ein default-case. Die case-Ausdrücke haben denselben Typ wie der switch-Ausdruck.
- Go wertet den switch-Ausdruck einmal aus und vergleicht den Wert von oben nach unten mit den case-Ausdrücken. Beim ersten Treffer führt Go den Anweisungsteil aus, danach ist die switch-Anweisung zu Ende. Passt kein case-Ausdruck, läuft der default-case. Fehlt er, tut die switch-Anweisung nichts. Go führt also höchstens einen Anweisungsteil aus.
- Go fällt nicht in den nächsten Abschnitt durch wie C, C++ und Java. Ein `break` ist nicht nötig. Das Schlüsselwort `fallthrough` nennt die Seite nur in einem Satz, der Kurs braucht es nicht.
- Ohne switch-Ausdruck setzt Go `true` ein. Die case-Ausdrücke sind dann Bedingungen vom Typ `bool`, und Go führt den ersten Abschnitt aus, dessen Bedingung `true` ergibt. Die Reihenfolge entscheidet.
- Die Seite verwendet eigene Beispiele: Ampel, Medaillen, Tage eines Monats, Temperatur, Antwort als String, Note aus einer Punktzahl.
- Die Programme verwenden nur, was bis hierhin eingeführt ist: Variablen, Ausgabe mit `fmt.Println`, if-Anweisung und switch-Anweisung, keine Schleifen und keine Eingabe.
- Jeder Schritt 1 bis 5 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Auf der Seite läuft kein Go. Der Browser rechnet. Die Demos zeigen Meldungen des Compilers ohne Zeilen- und Spaltennummer.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf der Lektion zur if-Anweisung und drei weiteren Lektionen aufbaut und der Student die vier Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit aufklappbarer Auflösung:
  - Was gibt eine Kette aus `if`, `else if` und `else` mit `punkte := 65` aus? Zweige `punkte >= 80` „gut“, `punkte >= 60` „solide“, sonst „knapp“. Antwort `solide`. Link auf die Lektion „Die if-Anweisung“.
  - Welchen Wert hat `tag == 6 || tag == 7` bei `tag` gleich 7? `true`. Link auf Schritt 3 der Lektion „Wahrheitswerte“.
  - Welchen Wert hat `"Ja" == "ja"`? `false`. Link auf Schritt 4 der Lektion „Strings“.
  - Was gibt `fmt.Println("[" + text + "]")` nach `var text string` aus? `[]`, der Null-Wert ist der leere String. Link auf Schritt 1 der Lektion „Variablen“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.5.1
- 4.5
- 4.5.2
- 5.1.1

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text erklärt die Mehrfachverzweigung am Beispiel der Medaillen für Platz 1 bis 3. Mit `if` und `else if` steht der Vergleich `platz ==` in jedem Zweig. Die switch-Anweisung nennt den Wert nur einmal. Ein Codeblock zeigt die switch-Anweisung mit `switch platz {`, drei case-Abschnitten und `default`.
- Ein Absatz sagt: Die switch-Anweisung ist wie die if-Anweisung eine Kontrollfluss-Anweisung. Am Ende berechnet der Student eine Note aus einer Punktzahl.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum eine switch-Anweisung?“ mit zwei Punkten: den Wert nur einmal ausrechnen, etwa `tag % 7`, statt in jeder Bedingung einer Kette mit `else if`; mehrere Werte in einem Zweig, `case 4, 6, 9, 11:` für die Monate mit 30 Tagen.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die acht Schritte der Lektion, Schritt 8 ist der Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.5.2

## Schritt 1: Form

Reiter: form

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: die Teile benennen“ mit einer kurzen Einleitung. Darin sechs Knöpfe: „switch-Ausdruck“, „case-Abschnitt“, „case-Ausdruck“, „Anweisungsteil“, „default-case“ und „Block“. Darunter eine feste switch-Anweisung zur Ampel mit zehn Zeilen: `switch farbe {`, `case "rot":` mit `aktion = "halten"`, `case "gelb", "rotgelb":` mit `aktion = "warten"`, `case "grün":` mit `aktion = "fahren"`, `default:` mit `aktion = "Ampel prüfen"`, `}`. Der gewählte Teil ist gelb hinterlegt, darunter steht ein Satz dazu.
- Nach der Demo unter „Die Teile“: Der Text sagt: Eine switch-Anweisung beginnt mit `switch`, danach folgen ein Ausdruck und ein Block. Eine Liste nennt die Teile: switch-Ausdruck (braucht keine runden Klammern), case-Abschnitt, case-Ausdruck (mehrere durch Komma, derselbe Typ wie der switch-Ausdruck), Anweisungsteil (bis zum nächsten `case`, bis `default` oder bis zur schließenden Klammer), default-case (darf fehlen, darf überall stehen, üblich am Ende).
- Ein Absatz sagt: `case` und `default` stehen so weit links wie `switch`, nur die Anweisungsteile sind eingerückt.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Wie viele case-Abschnitte und case-Ausdrücke hat eine switch-Anweisung über `monat` mit `case 12, 1, 2:`, `case 3, 4, 5:` und `default:`? Zwei Abschnitte, sechs case-Ausdrücke. Was ist in `switch punkte / 10 {` der switch-Ausdruck? `punkte / 10`.

### Handgriffe

- Einen der sechs Knöpfe wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.2
- 5.5.3.1

## Schritt 2: Ablauf

Reiter: ablauf

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile für Zeile“ mit einer kurzen Einleitung. Darin vier Knöpfe für den Wert von `platz`: 1, 2, 3 und 7. Das Programm hat 13 Zeilen: `platz := …`, `var medaille string`, `switch platz {`, `case 1:` mit `medaille = "Gold"`, `case 2:` mit `medaille = "Silber"`, `case 3:` mit `medaille = "Bronze"`, `default:` mit `medaille = "keine"`, `}`, `fmt.Println("Medaille:", medaille)`.
- Darunter die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, die Variablen als blaue Kästen, ein gestrichelter Kasten „switch-Ausdruck“ mit dem gemerkten Wert, ein Text zum Schritt und die Ausgabe. Hinter jedem geprüften case-Abschnitt steht ein Schild „passt“ (grün) oder „passt nicht“ (rot), hinter `default:` gegebenenfalls „kein case passt“.
- Ausgaben: `Medaille: Gold`, `Medaille: Silber`, `Medaille: Bronze`, bei 7 `Medaille: keine`.
- Nach der Demo unter „In vier Schritten“: Eine Liste nennt den Ablauf: Auswerten (einmal, Wert merken), Vergleichen (von oben nach unten), Ausführen (erster Treffer, danach Ende), default (wenn nichts passt; ohne default-case tut die switch-Anweisung nichts). Danach läuft das Programm hinter der schließenden Klammer weiter.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Bei `zahl` gleich 20 und den Abschnitten 10, 20, 30 und `default` prüft Go zwei Abschnitte und gibt `zwanzig` aus. Bei `x` gleich 1 und `default:` vor `case 1:` gibt das Programm `E` aus, der default-case läuft nur, wenn nichts passt.

### Handgriffe

- Einen Wert für `platz` wählen: Der Lauf beginnt bei Zeile 1.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.

### Abschnitte des Kurstexts

- 5.5.2

## Schritt 3: Varianten

Reiter: varianten

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: drei Varianten“ mit einer kurzen Einleitung. Darin Knöpfe für die Variante und den Wert:
  - „mehrere Werte“: `monat := …`, `tage := 31`, `switch monat {` mit `case 4, 6, 9, 11:` (`tage = 30`) und `case 2:` (`tage = 28`), ohne default-case, danach `fmt.Println("Tage:", tage)`. Werte 2, 4, 7 und 11. Bei 7 passt nichts, die Ausgabe ist `Tage: 31`.
  - „ohne switch-Ausdruck“: `t := …`, `switch {` mit `case t < 0:` („Frost“), `case t < 20:` („kühl“), `default:` („warm“). Werte -5, 12, 20 und 31.
  - „mit Strings“: `antwort := …`, `switch antwort {` mit `case "ja", "j":` („Zusage“), `case "nein", "n":` („Absage“), `default:` („unklar“). Werte "j", "nein", "Ja" und "vielleicht". Bei "Ja" gibt das Programm `unklar` aus, weil Go Groß- und Kleinbuchstaben unterscheidet.
- Hinter jedem case-Abschnitt steht ein Schild: grün „passt“ oder „true“, rot „passt nicht“ oder „false“, grau „nicht geprüft“. Gelb markiert ist der Anweisungsteil, den Go ausführt. Darunter stehen die Ausgabe und Sätze zu jedem Vergleich.
- „Mehrere Werte in einem case-Abschnitt“: `case 4, 6, 9, 11:` passt, sobald einer der Werte passt. Go prüft von links nach rechts und hört beim ersten Treffer auf.
- „Ohne switch-Ausdruck“: Go setzt `true` ein. Jeder case-Ausdruck ist eine Bedingung vom Typ `bool`. Go führt den ersten Abschnitt aus, dessen Bedingung `true` ergibt. Das entspricht einer Kette aus `if`, `else if` und `else`.
- „Andere Typen“: Der switch-Ausdruck darf jeden Typ haben, zum Beispiel `string`. Die case-Ausdrücke dürfen beliebige Ausdrücke sein.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `n` gleich 7, `switch {` mit `case n%2 == 0:` und `default:`, Ausgabe `ungerade`. `note` gleich 4 mit `case 1, 2:` („gut“), `case 3, 4:` („bestanden“) und `default:`, Ausgabe `bestanden`.

### Handgriffe

- Eine Variante wählen, dann einen der vier Werte. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.2

## Schritt 4: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was Go dazu sagt“ mit einer kurzen Einleitung. Darin fünf Knöpfe für fünf Programme im Rumpf von `main`. Darunter das Programm, die Ausgabe oder die Meldung des Compilers und eine Erklärung:
  - „Leerer case-Abschnitt“: `tag := 6`, `art := "Werktag"`, `case 6:` leer, `case 7:` mit `art = "Wochenende"`. Ausgabe `6 Werktag`. Richtig ist `case 6, 7:`.
  - „Doppelter Wert“: `case 1, 2:` und `case 2, 3:`. Meldung `duplicate case 2 (constant of type int) in expression switch`, dazu eine zweite Zeile mit `previous case`.
  - „Falscher Typ“: `switch stufe {` mit `stufe := 2` und `case "eins":`. Meldung `cannot convert "eins" (untyped string constant) to type int`.
  - „Bedingung hinter switch x“: `switch x {` mit `case x < 0:`. Meldung `cannot convert x < 0 (untyped bool value) to type int`. Richtig ist `switch {`.
  - „Weite Bedingung zuerst“: `t := -5`, `case t < 25:` vor `case t < 15:` und `case t < 0:`. Ausgabe `angenehm`. Go meldet nichts, richtig ist die engste Bedingung zuerst.
- „Kein Durchfallen wie in C und Java“: In C, C++ und Java läuft das Programm nach einem Anweisungsteil in den nächsten Abschnitt weiter (fallthrough), dagegen hilft dort `break`. Go fällt nicht durch. Wer es gewohnt ist, schreibt leicht einen leeren case-Abschnitt. Go kennt das Schlüsselwort `fallthrough`, der Kurs braucht es nicht.
- „Weitere Fallstricke“: doppelte Werte, falscher Typ, Bedingung hinter `switch x`, Reihenfolge der Bedingungen.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Übersetzt Go `case 5:` und `case 2 + 3:` in einer switch-Anweisung über `zahl`? Nein, Meldung `duplicate case 2 + 3 (constant 5 of type int) in expression switch`. Was gibt `switch {` mit `case t > 10:` („mild“) vor `case t > 25:` („heiß“) bei `t` gleich 30 aus? `mild`.

### Handgriffe

- Einen der fünf Knöpfe wählen. Ein Eingabefeld gibt es nicht.
- Fragt der Student nach einem Programm, bevor er sich selbst eine Antwort überlegt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 5.5.2
- 3.3.4

## Schritt 5: Aus der Praxis

Reiter: praxis

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: welche Schreibweise?“ mit einer kurzen Einleitung. Darin vier Knöpfe für Aufgaben und darunter Knöpfe für die Möglichkeiten. Darunter stehen der Code, „Übersetzt Go: ja“, die Einschätzung und eine Erklärung:
  - „Eine Farbe mit festen Werten vergleichen“: „mit else if“ (möglich, aber lang), „mit switch“ (empfohlen).
  - „Zwei Werte, gleiche Anweisung“: „zwei Abschnitte“ mit leerem `case 6:` (falsch), „ein Abschnitt“ mit `case 6, 7:` (empfohlen).
  - „Einen unerwarteten Wert bemerken“: „ohne default“ (riskant), „mit default“ mit `fmt.Println("unbekannter Tag:", tag)` (empfohlen).
  - „Einen Tarif nach dem Alter wählen“: „weite Bedingung zuerst“ mit `alter < 18` vor `alter < 6` (falsch), „engste Bedingung zuerst“ (empfohlen), „mit else if“ (auch gut).
- Go übersetzt alle Möglichkeiten. Die Einschätzung ist eine Faustregel der Seite, keine Meldung von Go.
- Nach der Demo unter „Faustregeln“: Eine Liste nennt fünf Faustregeln: switch statt einer langen Kette aus `else if`, wenn ein Wert mit festen Werten verglichen wird; gleiche Fälle in einen case-Abschnitt; an unerwartete Werte denken und sie im default-case melden; ohne switch-Ausdruck die engste Bedingung zuerst; Go wertet den switch-Ausdruck nur einmal aus, etwa `punkte / 10`, eine Kette aus `else if` rechnet in jedem Vergleich neu.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Wie schreibt man `if wert == 1 || wert == 2 { … } else if wert == 3 { … }` als switch-Anweisung? Mit `case 1, 2:` und `case 3:`. In welcher Reihenfolge gehören `x > 1`, `x > 100` und `x > 10` in eine switch-Anweisung ohne switch-Ausdruck? `x > 100`, `x > 10`, `x > 1`.

### Handgriffe

- Eine Aufgabe wählen, dann eine Möglichkeit.

### Abschnitte des Kurstexts

- 5.5.2

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `n := 4`, `switch n {` mit `case 1, 2:` („klein“), `case 3, 4, 5:` („mittel“), `default:` („groß“). A) klein, B) mittel, richtig, C) mittel und groß, D) groß.
  - Frage 2: `t := 8`, `switch {` mit `case t > 0:` („plus“), `case t > 5:` („über 5“), `default:` („sonst“). A) plus, richtig, B) über 5, C) plus und über 5, D) sonst.
  - Frage 3: Welche switch-Anweisung über `n` vom Typ `int` übersetzt Go nicht? A) `case 1, 2:` und `case 3:`, B) `case 1, 2:` und `case 2, 3:`, richtig, C) `default:` vor `case 1:`, D) ohne default-case.
  - Frage 4: `farbe := "blau"`, `text := "?"`, `switch farbe {` mit `case "rot":` und `case "grün":`, kein default-case, `fmt.Println(text)`. A) ?, richtig, B) eine leere Zeile, C) los, D) Go übersetzt das Programm nicht.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 5.5.2

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt die Programme „Note aus Punktzahl“ (switch-Anweisung ohne switch-Ausdruck, weil jede Note für einen Bereich steht) und „Note über Zehner“ (`switch punkte / 10`, aus 73 wird 7).
- Vier Vorschläge: die Grenzen 90, 89, 50 und 49 in beiden Programmen prüfen (beide geben die gleichen Noten); die Note „mit Auszeichnung“ ab 98 Punkten ergänzen, der neue case-Abschnitt gehört ganz nach oben; „Reihenfolge vertauscht“ reparieren; „Bedingung nach switch punkte“ reparieren, indem `punkte` hinter `switch` wegfällt.
- Ein Kasten mit vier Programmen zur Auswahl. Alle haben `package main`, `import "fmt"` und `func main` und kommen ohne Schleife und ohne Eingabe aus. Die Noten: ab 90 „sehr gut“, ab 80 „gut“, ab 70 „befriedigend“, ab 50 „ausreichend“, sonst „nicht bestanden“.
  - „Note aus Punktzahl“: `punkte := 73`, `var note string`, `switch {` mit `case punkte >= 90:` bis `case punkte >= 50:` und `default:`. Ausgabe `73 Punkte: befriedigend`.
  - „Note über Zehner“: `switch punkte / 10 {` mit `case 10, 9:`, `case 8:`, `case 7:`, `case 6, 5:` und `default:`. Ausgabe `73 Punkte: befriedigend`.
  - „Reihenfolge vertauscht“: `punkte := 95`, die Bedingungen in der Reihenfolge `>= 50`, `>= 70`, `>= 80`, `>= 90`. Ausgabe `95 Punkte: ausreichend`, ein logischer Fehler ohne Meldung.
  - „Bedingung nach switch punkte“: wie „Note aus Punktzahl“, aber `switch punkte {`. Go übersetzt das Programm nicht und meldet viermal `cannot convert punkte >= 90 (untyped bool value) to type int` und entsprechend für 80, 70 und 50, in den Zeilen 9, 11, 13 und 15.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Die for-Anweisung mit Bedingung“ und das Quiz „switch-Anweisung“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 5.5.2
- 4.3.7.1

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion dem Abschnitt zur switch-Anweisung folgt, ihn nach Form, Ablauf und Varianten ordnet, Fallstricke und Faustregeln ergänzt und eigene Beispiele statt des Programms aus dem Kurstext verwendet.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 5.5.1, Seiten 129–132; 4.5, Seite 93; 4.5.2, Seiten 96–98; 5.1.1, Seiten 114–116; 5.5.2, Seite 133. Unter „Warum eine switch-Anweisung?“ stammt aus dem Kurstext, dass Go den switch-Ausdruck nur einmal auswertet (Seite 136). Den Grund „Mehrere Werte, ein Zweig“ unter „Warum eine switch-Anweisung?“ ergänzt die Lektion.
  - 1 Form: 5.5.2, Seiten 133–134; 5.5.3.1, Seite 139, Sprachvergleich 5.13 zu den Klammern.
  - 2 Ablauf: 5.5.2, Seite 134.
  - 3 Varianten: 5.5.2, Seiten 134 und 135; Sprachvergleich 5.12, Seite 137.
  - 4 Fallstricke: Sprachvergleich 5.12, Seite 137; 5.5.2, Seite 134; 3.3.4, Seite 32 mit dem Schlüsselwort `fallthrough`.
  - 5 Aus der Praxis: 5.5.2, Seite 135; Expertenwissen 5.11, Seite 136.
  - 6 Quiz: 5.5.2, Seiten 133–137, eigene Fragen.
  - 7 Selbst ausprobieren: 5.5.2, Seiten 133–135; 4.3.7.1, Seiten 69–71.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.1, Seiten 5–8, die Verzweigung ohne Go; 3.3.4, Seiten 30–32, die Schlüsselwörter; 5.5.1, Seiten 129–132, `else if`; 5.5.3.3, Seiten 146–148, `break` in einer switch-Anweisung.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.1
- 3.3.4
- 4.3.7.1
- 4.5
- 4.5.2
- 5.1.1
- 5.5.1
- 5.5.2
- 5.5.3.1
- 5.5.3.3
