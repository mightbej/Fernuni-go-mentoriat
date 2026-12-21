# Wie ein Programm entsteht und läuft

Die Seite ist die erste Lektion zu Kapitel 2 im Neuaufbau. Sie fasst zusammen, was der Kurstext über Anweisungen, Maschinensprache, Compiler und Interpreter, Token und Syntax und Fehler sagt, und folgt dabei nicht der Reihenfolge des Kurstexts. Schritt 1 zeigt Programme mit Sprung und mit Block, Schritt 2 ein Programm in einer erfundenen Maschinensprache, Schritt 3 die zwei Wege mit Compiler und Interpreter und die Zwischensprache, Schritt 4 die Zerlegung einer Anweisung in Token und Aufbau, Schritt 5 drei Arten von Fehlern, Schritt 6 ein Quiz mit vier Fragen, Schritt 7 fünf Go-Programme, deren Fehler der Student der Compile-Zeit oder der Laufzeit zuordnet. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 2.1 und 2.7 des Kurstexts.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Die Programme in Schritt 1 bis 5 gehören zu keiner bestimmten Programmiersprache und sind kein Go, wie in Kapitel 2 des Kurstexts. Der Pfeil `←` bedeutet: Die Variable links bekommt den Wert, der rechts steht. `gib aus` schreibt einen Wert auf den Bildschirm.
- Erst Schritt 7 zeigt Go-Programme.
- Das Beispiel in Schritt 2, 3 und 5 ist das Programm aus Abschnitt 2.5 des Kurstexts. Es berechnet den größten gemeinsamen Teiler von n und m und hat fünf Zeilen: `Eingabe n, m`, `WHILE n ≠ m`, `IF n > m THEN n ← n − m`, `ELSE m ← m − n`, `Ausgabe n`.
- Die Maschinensprache in Schritt 2 und 3 ist ein Modell. Einen Prozessor mit genau diesen sieben Befehlen gibt es nicht. Namen echter Prozessoren, Assembler und Register kommen auf der Seite nicht vor.
- Der Compiler in der Demo von Schritt 5 ist ebenfalls ein Modell: Er prüft nur die Syntax. Der Compiler von Go prüft mehr, zum Beispiel ob ein konstanter Wert zum Typ passt. Das zeigt Schritt 7.
- Die Abläufe in Schritt 1 bis 5 sind nachgestellt. Die Seite übersetzt kein echtes Programm, und der Student kann die Programme nicht ändern.
- Das Wort „Schritt“ kommt zweimal vor. Die Reiter heißen Schritt 1 bis Schritt 8. Der Zähler neben den Knöpfen, zum Beispiel „Schritt 3 von 18“, zählt die Schritte eines Ablaufs.
- Jeder Schritt 1 bis 5 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt einen blauen Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als die Demo.
- Abschnitte des Kurstexts nennt die Seite nur im Reiter „Bezug zum Kurstext“.
- Das Halteproblem lässt die Seite aus. Im Kurstext steht es am Ende von Abschnitt 2.7.
- Auf der Seite läuft kein Go. Der Browser rechnet.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf die Willkommenslektion folgt und wenig voraussetzt. Der Student soll die drei Fragen vor dem Weitergehen beantworten.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Ein Rezept lautet: Nudeln abgießen, Wasser kochen, Nudeln ins Wasser geben. Was ist falsch? Die Reihenfolge. In einem Programm kommt es auf die Anweisungen und ihre Reihenfolge an.
  - Was tut `go run hallo.go`? Es übersetzt das Programm und startet es gleich danach. Link auf die Lektion „Willkommen im Mentoriat“, Schritt „Go auf dem Rechner“.
  - Wie viele Bits hat ein Byte, welche Werte hat ein Bit? 8 Bits, 0 oder 1. Link auf die spätere Lektion „Bytes und Zeichen“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text erklärt: Der Prozessor führt nur Befehle seiner Maschinensprache aus, jeder Prozessortyp hat eine eigene. Ein Programm in einer höheren Sprache wie Go übersetzt meist der Compiler in Maschinensprache, den zweiten Weg ohne Übersetzung zeigt Schritt 3. Fehler fallen beim Übersetzen oder erst beim Lauf auf.
- Ein Bild zeigt vier Stationen nebeneinander, mit Pfeilen von links nach rechts: Programm in höherer Sprache, Compiler, Programm in Maschinensprache, Prozessor. Der Compiler ist gelb hervorgehoben.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Compiler und Interpreter kennen?“ mit drei Punkten: Meldungen des Compilers lesen, er prüft die Syntax vor dem Lauf und zerlegt dazu jede Anweisung in Token; Programme weitergeben, ein übersetztes Programm enthält die Maschinensprache eines Prozessortyps und wird für einen anderen neu übersetzt; Fehler außerhalb des eigenen Programms, ein Programm mit Interpreter hängt auch von dessen Fehlern ab, wie beim Ausfall von Moodle im Oktober 2026, den der Exkurs zur Lücke in PHP erklärt.
- Ein Satz sagt, dass in Schritt 1 bis 5 zuerst mit der Demo ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Eine Liste nennt die acht Schritte der Lektion, darunter Schritt 6 „Quiz“, Schritt 7 „Compiler oder Laufzeit?“ und Schritt 8, den Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.7
- 3.2

## Schritt 1: Anweisungen nacheinander

Reiter: anweisungen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Sprung und Block“ mit einer kurzen Einleitung: Ein Programm besteht aus Anweisungen, die der Rechner nacheinander ausführt. Manche soll er auslassen oder wiederholen, die Demo zeigt zwei Schreibweisen dafür. Was sie bedeuten, erklärt der Text unter der Demo. Danach sagt ein Satz, was der Pfeil `←` und `gib aus` bedeuten. Darunter stehen drei Knöpfe für den Baustein: „Verzweigung“, „Schleife“, „Zwei Schleifen im Vergleich“. Darunter ein Satz zum gewählten Baustein und Knöpfe für den Startwert.
- Darunter stehen zwei dunkle Kästen nebeneinander, links ein Programm, rechts ein zweites. Beide laufen im gleichen Takt. Hell markiert ist die Zeile, die gerade ausgeführt wird. Unter jedem Kasten stehen der Wert der Variable und die Ausgabe bisher.
- Verzweigung: links mit Sprung, nummeriert: 1 `IF a ≤ 3 THEN GOTO 4`, 2 `gib aus: groß`, 3 `a ← a − 3`, 4 `gib aus: a`. Rechts mit Block: `IF a > 3 THEN {`, `gib aus: groß`, `a ← a − 3`, `}`, `gib aus: a`. Bei a = 2 gibt das Programm 2 aus, bei a = 5 „groß“ und 2.
- Schleife: links mit Sprung: 1 `IF n ≤ 0 THEN GOTO 5`, 2 `gib aus: n`, 3 `n ← n − 1`, 4 `GOTO 1`, 5 `gib aus: fertig`. Rechts eine `WHILE`-Schleife, die die Bedingung `n > 0` vor jedem Durchlauf prüft.
- Zwei Schleifen im Vergleich: links `REPEAT { … } UNTIL n ≤ 0`, die Bedingung steht nach dem Durchlauf. Rechts `WHILE n > 0 { … }`. Bei n = 0 gibt REPEAT-UNTIL einmal 0 aus, danach hat n den Wert −1. WHILE gibt bei n = 0 nur „fertig“ aus. Negative Werte zeigt die Seite mit dem Minuszeichen −.
- Darunter steht in einem grünen Feld je Programm ein Satz zum letzten Schritt.
- Nach der Demo unter „Imperative Programme“: Der Text erklärt das Wort imperativ (lateinisch imperare, befehlen), Befehl und Anweisung, die zwei Teile eines imperativen Programms (die Anweisungen und ihre Reihenfolge) und zwei Schreibweisen: mit Sprung durch `GOTO` und mit Block in geschweiften Klammern. Die strukturierte Programmierung hat sich in den 1970er Jahren durchgesetzt, Go ist eine strukturierte Programmiersprache.
- Ein Absatz nennt die Programmierparadigmen: objektorientiert (baut auf der imperativen auf, folgt in späteren Modulen), funktional und logisch. Das Modul behandelt die strukturierte Programmierung.
- Am Ende des Schritts steht der Kasten „Teste dich“: Was gibt die Verzweigung mit Sprung bei a = 4 aus? Wie oft führt die Schleife mit Sprung bei n = 4 `GOTO 1` aus?

### Handgriffe

- Einen Baustein wählen. Der Ablauf beginnt dann von vorn.
- Einen Startwert wählen: bei der Verzweigung a = 2 oder a = 5, bei der Schleife n = 0, 2 oder 3, beim Vergleich n = 0 oder 2. Andere Startwerte gibt es nicht.
- „nächster Schritt“, „einen Schritt zurück“, „von vorn“.

### Abschnitte des Kurstexts

- 2.1

## Schritt 2: Maschinensprache

Reiter: maschine

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: das Programm im Speicher“ mit einer kurzen Einleitung: Ein Programm in Maschinensprache ist eine Reihe von Bitmustern im Speicher. Die Demo zeigt das Programm zum größten gemeinsamen Teiler in der Maschinensprache eines Modells. Welche Befehle das Modell kennt, erklärt der Text unter der Demo. Darunter steht der Speicher als Raster von 25 Kästchen, über jedem Bitmuster „Adresse 0“ bis „Adresse 24“.
- Gelb ist der Befehlscode des Befehls, der zuletzt zerlegt ist. Blau sind seine Argumente. Grau sind die Bytes der Befehle davor. Weiß sind die Bytes, die noch nicht zerlegt sind.
- Darunter steht in einem grünen Feld, wie der Prozessor diesen Befehl zerlegt. Darunter zwei dunkle Kästen: links das Programm in höherer Sprache mit der Zeile, zu der der Befehl gehört, rechts die zerlegten Befehle in lesbarer Schreibweise mit Adresse.
- Das Programm hat zehn Befehle an den Adressen 0, 2, 4, 8, 12, 15, 17, 20, 22 und 24. Die Bytes an den Adressen 0, 1 und 2 haben alle das Bitmuster `00000001`: an 0 und 2 der Befehlscode LIES, an 1 die Nummer der Variable n.
- Die Schleife besteht aus drei Sprungbefehlen an den Adressen 4, 15 und 20.
- Nach der Demo unter „Befehle und Argumente“: Der Text erklärt, ein Befehl in Maschinensprache beginnt mit dem Befehlscode, direkt dahinter stehen die Argumente. Die Befehle sind verschieden lang, deshalb muss der Prozessor bei jedem Befehl neu berechnen, wo der nächste beginnt.
- Ein dunkler Kasten zeigt das Programm zum größten gemeinsamen Teiler.
- Unter „Das Modell: eine Maschinensprache mit sieben Befehlen“ sagt der Text, dass es einen Prozessor mit genau diesen Befehlen nicht gibt. Eine Tabelle nennt Befehlscode, lesbare Schreibweise, Wirkung und Länge: `00000000` HALT, 1 Byte. `00000001` LIES x, 2 Bytes. `00000010` GIB AUS x, 2 Bytes. `00000011` SUB x, y, 3 Bytes, x bekommt den Wert x − y. `00000100` SPRINGE ZU a, 2 Bytes. `00000101` SPRINGE WENN x = y ZU a, 4 Bytes. `00000110` SPRINGE WENN x > y ZU a, 4 Bytes.
- Die Variable n hat die Nummer `00000001`, die Variable m die Nummer `00000010`.
- Ein Absatz am Ende der Unterweisung sagt: Das Programm ist imperativ, nicht strukturiert, schlecht lesbar und hängt vom Prozessor ab.
- Am Ende steht der Kasten „Teste dich“: Wo beginnt der Befehl nach einem bedingten Sprung an Adresse 30? Welche Bitmuster stehen für `GIB AUS m`? (`00000010` und `00000010`: Die Bitmuster sind gleich, ob Befehlscode oder Argument, ergibt sich nur aus der Stelle.)

### Handgriffe

- „nächsten Befehl zerlegen“: Die Zerlegung geht einen Befehl weiter, bis zum zehnten Befehl.
- „einen Befehl zurück“ und „von vorn“.
- Die Bytes lassen sich nicht anklicken und nicht ändern. Ausführen lässt sich das Programm in diesem Schritt nicht, das geht in Schritt 3 auf dem Weg mit Compiler.

### Abschnitte des Kurstexts

- 2.7
- 2.5

## Schritt 3: Compiler und Interpreter

Reiter: uebersetzen

### Aufbau der Darstellung

- Der Schritt hat zwei Demos. Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: zwei Wege“ mit einer kurzen Einleitung: Ein Programm in einer höheren Sprache lässt sich mit einem Compiler oder mit einem Interpreter ausführen, die Demo zeigt beide Wege nebeneinander. Worin sie sich unterscheiden, erklärt der Text unter der Demo. Darunter links das Programm in höherer Sprache, rechts das Programm in Maschinensprache in lesbarer Schreibweise.
- Das Programm läuft immer mit den Eingaben 6 und 4. Die Werte sind nacheinander (6, 4), (2, 4), (2, 2). Die Ausgabe ist 2.
- Weg mit Compiler, 18 Schritte: In den Schritten 1 bis 5 übersetzt der Compiler je eine Zeile, rechts erscheinen ihre Befehle. In dieser Zeit haben n und m keinen Wert. In den Schritten 6 bis 18 führt der Prozessor das übersetzte Programm aus.
- Weg mit Interpreter, 8 Schritte: Der Interpreter liest eine Zeile und bildet ihre Wirkung sofort nach. Rechts steht nur der Satz, dass kein Programm in Maschinensprache entsteht.
- Rechts neben jeder Zeile des linken Kastens steht in Gelb, wie oft sie übersetzt oder gelesen ist. Der Compiler übersetzt jede Zeile einmal. Der Interpreter liest Zeile 2 dreimal und Zeile 3 zweimal.
- Darunter stehen die Variablen n und m als Kästen, die Ausgabe und ein grünes Feld mit einem Satz zum letzten Schritt.
- Nach der ersten Demo unter „Die zwei Wege“: Der Text erklärt die zwei Wege: Der Compiler übersetzt das ganze Programm, danach läuft es. Der Interpreter liest eine Anweisung, bildet ihre Wirkung nach und liest die nächste, ein Programm in Maschinensprache entsteht nicht. Go wird übersetzt, `go run` übersetzt und startet ein Programm.
- Ein gelber Kasten „Wozu das heute gebraucht wird“: Am 21. und 22. Oktober 2026 war das Moodle der FernUniversität von außen nicht erreichbar, weil ein Fehler im Interpreter von PHP steckte. Link auf den Exkurs. PHP, Moodle und diese Lücke stehen nicht im Kurstext.
- Danach die zweite Demo, „Ausprobieren: mit und ohne Zwischensprache“, mit einer kurzen Einleitung: Ein Compiler übersetzt aus einer höheren Sprache in eine Maschinensprache. Mit zwei Reglern stellt der Student ein, wie viele es von beiden gibt, und die Demo zählt die Compiler ohne und mit Zwischensprache. Darunter zwei Bilder nebeneinander. Links führt von jeder Sprache ein Strich zu jeder Maschine, rechts führen alle Striche über das gelbe Kästchen „Zwischensprache“. Jeder Strich ist ein Compiler. Bei n = 1, bei m = 1 und bei n = m = 2 spart die Zwischensprache nichts.
- Nach der zweiten Demo unter „Viele Sprachen, viele Prozessoren“ erklärt der Text: n höhere Sprachen und m Maschinensprachen brauchen n · m Compiler, mit einer Zwischensprache n + m.
- Am Ende steht der Kasten „Teste dich“: Wie oft liest der Interpreter Zeile 2 bei den Eingaben 9 und 3? Wie viele Compiler braucht man für 10 Sprachen und 8 Maschinensprachen?

### Handgriffe

- „mit Compiler“ oder „mit Interpreter“ wählen. Der Ablauf beginnt dann von vorn.
- „nächster Schritt“, „einen Schritt zurück“, „von vorn“.
- Die Eingaben 6 und 4 lassen sich nicht ändern.
- Zwei Regler: höhere Sprachen n von 1 bis 6, Maschinensprachen m von 1 bis 6. Voreingestellt sind n = 4 und m = 3.

### Abschnitte des Kurstexts

- 2.7
- 3.2

## Schritt 4: Token und Syntax

Reiter: token

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: eine Anweisung zerlegen“ mit einer kurzen Einleitung: Ein Compiler zerlegt jede Anweisung, bevor er sie übersetzt. Die Demo zerlegt eine eingetippte Anweisung in zwei Schritten. Wie die zwei Schritte heißen und was sie tun, erklärt der Text unter der Demo. Darunter steht ein Eingabefeld, daneben der Knopf „zerlegen“, darunter sechs Beispiele als Knöpfe.
- Unter „1. Lexikalische Analyse: die Token“ steht je Token eine Marke mit dem Text und darunter seiner Art. Schlüsselwort, gelb: `IF`, `THEN`, `ELSE`, `WHILE`, nur in Großbuchstaben. Name, blau: ein Buchstabe, danach Buchstaben und Ziffern. Zahl, grün: Ziffern. Zeichen, weiß: `←`, `+`, `−`, `·`, `>`, `<`, `=`, `≠`, `(`, `)`.
- Leerzeichen trennen Token und sind selbst kein Token. `2x` ergibt die zwei Token Zahl 2 und Name x.
- Unter „2. Syntaktische Analyse: der Aufbau der Anweisung“ steht der Aufbau als Kästen, die ineinander stecken, zum Beispiel „Zuweisung“ mit „Ziel“ und „neuer Wert“.
- Die Demo versteht die Zuweisung (Name, Pfeil, Ausdruck) und die Verzweigung (`IF`, Bedingung, `THEN`, Zuweisung, wahlweise `ELSE` und eine zweite Zuweisung). Ein Ausdruck besteht aus Namen, Zahlen, Klammern und `+`, `−`, `·`. Eine Division gibt es nicht.
- Bei einem Fehler steht statt des Aufbaus eine rote Meldung. Ein Zeichen wie `€` fällt schon in der lexikalischen Analyse auf. Eine falsche Reihenfolge der Token fällt erst in der syntaktischen Analyse auf und heißt Syntaxfehler.
- Nach der Demo unter „Syntax und Semantik“: der Vergleich mit einer Übersetzung von Deutsch nach Englisch, Syntax und Semantik, lexikalische und syntaktische Analyse.
- Ein Absatz am Ende der Unterweisung erklärt: `a + b` ist kein guter Name, `IF` darf kein Name sein, in `x ← a + 2 · b` steckt die Multiplikation innen.
- Am Ende steht der Kasten „Teste dich“: Wie viele Token hat `summe ← summe + 12`? In welcher Analyse fällt `2x ← 5` auf?

### Handgriffe

- Eine Anweisung mit bis zu 60 Zeichen eintippen und „zerlegen“ wählen oder die Eingabetaste drücken.
- Auf der Tastatur gilt `<-` als Pfeil, `-` als Minus, `*` als Malpunkt und `!=` als `≠`.
- Eines der sechs Beispiele wählen: `a ← a + b`, `x ← a + 2 · b`, die Verzweigung mit `IF`, `a + b ← 5`, `IF ← 3`, `preis ← 3 € + 2`.
- Eine Schleife mit `WHILE`, mehrere Anweisungen hintereinander und Go-Code nimmt die Demo nicht an.

### Abschnitte des Kurstexts

- 2.7

## Schritt 5: Fehler

Reiter: fehler

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: drei fehlerhafte Programme“ mit einer kurzen Einleitung: Die Demo führt das Programm zum größten gemeinsamen Teiler aus, einmal richtig und dreimal mit einem Fehler. Der Student soll darauf achten, wer den Fehler bemerkt: der Compiler oder ein Mensch, der die Ausgabe liest. Welche Arten von Fehlern es gibt, erklärt der Text unter der Demo. Darunter stehen vier Programme zur Wahl und zwei Eingaben.
- Programm A hat in Zeile 3 `IF n > THEN n ← n − m`, ein Syntaxfehler. Der Ablauf hat nur einen Schritt, das Programm läuft nicht.
- Programm B hat in Zeile 4 `ELSE m ← n`, ein semantischer Fehler. Mit 6 und 4 gibt es zufällig richtig 2 aus, mit 4 und 6 falsch 4.
- Programm C hat in Zeile 2 `WHILE n ≠ 0`. Die Werte erreichen (2, 2), dann (2, 0), danach ändert sich nichts. Das Programm endet nie, die Demo bricht nach sieben Durchläufen ab.
- Die Demo markiert die geänderte Zeile nicht und nennt die Art des Fehlers erst am Ende des Ablaufs. Fragt der Student, welches Programm welchen Fehler hat, bekommt er einen Hinweis und führt das Programm selbst aus.
- Darunter: das Programm mit den Zeilen 1 bis 5, die Meldung des Compilers, die Variablen n und m, die Reihe „Werte (n, m) bisher“, die Ausgabe und ein grünes Feld.
- Nach der Demo unter „Drei Arten von Fehlern“ steht die Spezifikation des Programms: gültig sind zwei positive ganze Zahlen, richtig ist ihr größter gemeinsamer Teiler. Für 6 und 4 ist das 2, für 4 und 6 auch.
- Zwei Sätze sagen: Die Zeit, in der der Compiler ein Programm übersetzt, heißt Compile-Zeit. Die Zeit, in der das Programm läuft, heißt Laufzeit.
- Eine Tabelle zeigt drei Arten von Fehlern: Syntaxfehler, semantischer Fehler mit falscher Ausgabe, semantischer Fehler ohne Ausgabe (Nichtterminierung), je mit dem, der den Fehler bemerkt.
- Ein Satz sagt: Im Modell dieser Demo prüft der Compiler nur die Syntax, der Compiler von Go prüft mehr.
- Am Ende steht der Kasten „Teste dich“: ein Programm, das das Doppelte ausgeben soll und bei 3 die Zahl 9 ausgibt; das Programm zum größten gemeinsamen Teiler mit den Eingaben 0 und 5.

### Handgriffe

- Ein Programm wählen: „richtiges Programm“, „Programm A“, „Programm B“ oder „Programm C“. Der Ablauf beginnt dann von vorn.
- Eine Eingabe wählen: „6 und 4“ oder „4 und 6“. Andere Zahlen gibt es nicht.
- „nächster Schritt“, „einen Schritt zurück“, „von vorn“.
- Die Programme lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 2.7

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick steht darunter, ob die Antwort stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: Was unterscheidet die strukturierte von der frühen imperativen Programmierung? B) Sie ersetzt Sprünge mit GOTO durch Blöcke und Schleifen, richtig.
  - Frage 2: Warum muss der Prozessor bei jedem Befehl neu berechnen, wo der nächste beginnt? A) Weil die Befehle verschieden lang sind, richtig.
  - Frage 3: Eine Schleife läuft 1000-mal. Wie oft übersetzt der Compiler die Zeile mit der Bedingung? C) einmal, richtig.
  - Frage 4: Welchen Fehler bemerkt der Compiler? B) einen Syntaxfehler, richtig.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 2.1
- 2.7

## Schritt 7: Compiler oder Laufzeit?

Reiter: laufzeit

### Aufbau der Darstellung

- Der Text sagt: fünf kurze Go-Programme mit je einem Fehler. Der Student überlegt, ob der Compiler den Fehler zur Compile-Zeit meldet oder ob er erst zur Laufzeit auffällt.
- Eine Liste erklärt die Go-Zeilen für Studenten, die noch kein Go kennen: `var x int8 = 127` legt eine Variable x mit dem Wert 127 an, `int8` fasst −128 bis 127, `int` viel größere Zahlen. `x = x + 1` entspricht dem Pfeil `←`. `fmt.Println(…)` gibt aus, `/` teilt ganze Zahlen.
- Ein Satz sagt: Vor jeder Meldung des Compilers nennt Go Datei, Zeile und Stelle, Zeile 6 ist die erste Zeile im Rumpf von `main`.
- Fünf Kästen, je mit „Programm 1“ bis „Programm 5“, einem Satz, was das Programm tun soll, den Zeilen im Rumpf von `main` und zwei Knöpfen: „Der Compiler meldet den Fehler zur Compile-Zeit.“ und „Der Fehler fällt erst zur Laufzeit auf.“
  - Programm 1, soll Hallo ausgeben: `fmt.Println("Hallo"`. Compiler: `syntax error: unexpected newline in argument list; possibly missing comma or )`.
  - Programm 2, soll 127 + 1 ausgeben: `var x int8 = 127 + 1`. Compiler: `cannot use 127 + 1 (untyped int constant 128) as int8 value in variable declaration (overflows)`. Den konstanten Ausdruck rechnet der Compiler selbst aus.
  - Programm 3, soll 127 + 1 ausgeben: `var x int8 = 127`, `x = x + 1`. Laufzeit: Ausgabe `-128`, ohne Meldung. Überlauf.
  - Programm 4, soll a geteilt durch b ausgeben, b ist 0: Laufzeit, Abbruch mit `panic: runtime error: integer divide by zero`. Mit `10 / 0` meldete schon der Compiler `invalid operation: division by zero`.
  - Programm 5, soll den Mittelwert von 4 und 6 ausgeben: `fmt.Println(a + b / 2)`. Laufzeit: Ausgabe `7` statt 5, Punkt vor Strich.
- Nach dem Klick wird die richtige Wahl grün, eine falsche rot. Darunter steht, was Go meldet oder ausgibt, und warum.
- Sind alle fünf zugeordnet, erscheint ein blauer Kasten „Was die fünf Programme zeigen“: Der Compiler meldet, was er beim Übersetzen sicher erkennt; was von Werten in Variablen abhängt, sieht er nicht; ob ein Ergebnis zur Spezifikation passt, prüft er nie.
- Darunter steht „Nächste Schritte“: die nächste Lektion „Das erste eigene Programm“ mit Link, die Lektion „Größter gemeinsamer Teiler“ als Vertiefung, der Exkurs zu Moodle und PHP und die Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“ zu Werten, die nicht in `int8` passen. Die Liste verrät das Ergebnis von Programm 3 nicht.
- Dass eine Division durch 0 zur Laufzeit zu einer Fehlermeldung führt, steht im Kurstext in Abschnitt 4.5.1. Den Wortlaut `panic: runtime error: integer divide by zero` nennt der Kurstext nicht, `panic` zeigt er erst bei Arrays. Dass ein konstanter Ausdruck zur Compile-Zeit ausgewertet wird und eine Division durch 0 oder ein zu großer Wert dabei gemeldet wird, steht im Kurstext.

### Handgriffe

- Zu jedem Programm einen der zwei Knöpfe anklicken.
- Die Programme lassen sich auf der Seite nicht ändern und nicht ausführen.
- Fragt der Student nach einem Programm, das er noch nicht zugeordnet hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Lösung.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 2.7
- 3.3.2
- 4.1.2
- 4.3.4
- 4.3.8
- 4.5.1

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion nicht der Reihenfolge des Kurstexts folgt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 2.7, Seiten 17–18, und 3.2, Seiten 22–24. Die Gründe unter „Warum Compiler und Interpreter kennen?“ ergänzt die Lektion.
  - 1 Anweisungen nacheinander: 2.1, Seiten 5–8.
  - 2 Maschinensprache: 2.7, Seiten 17–18, und 2.5, Seite 13. Die sieben Befehle des Modells sind erfunden.
  - 3 Compiler und Interpreter: 2.7, Seite 18, und 3.2, Seiten 22–24. Der Hinweis auf PHP und Moodle steht nicht im Kurstext.
  - 4 Token und Syntax: 2.7, Seiten 18–19.
  - 5 Fehler: 2.7, Seite 19. Das Halteproblem lässt die Lektion aus.
  - 6 Quiz: 2.1 und 2.7.
  - 7 Compiler oder Laufzeit?: 2.7, Seite 19; 3.3.2, Seiten 27–29; 4.1.2, Seiten 50–52; 4.3.4, Seite 63; 4.3.8, Seiten 78–84; 4.5.1, Seite 95. Die fünf Programme sind eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.5 mit der Lektion „Größter gemeinsamer Teiler“, 3.3.2 mit „Fehlersuche: drei kurze Go-Programme“, 3.3.4 mit „Bezeichner und Schlüsselwörter“, 5.5.1 mit „Die if-Anweisung in Go“, 5.5.3 und 5.5.3.1 mit „Die for-Anweisung mit Bedingung“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.1
- 2.5
- 2.7
- 3.2
- 3.3.2
- 4.1.2
- 4.3.4
- 4.3.8
- 4.5.1
