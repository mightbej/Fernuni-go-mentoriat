# Bubblesort auf einem Verbund-Array

Die Seite ist die Lektion zu Bubblesort im Neuaufbau von Kapitel 8. Sie erklärt das Sortieren aus Abschnitt 8.4.2 des Kurstexts, Seiten 225–226, an einem eigenen Beispiel: Die Funktion `sortiereNachName` sortiert einen Kurs mit zehn Studenten aufsteigend nach dem Feld `name`. Listing 8.2 mit dem Typ `person` und der Funktion `bubblesort` nennt nur der Reiter „Bezug zum Kurstext“.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-26 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Der Typ: `type student struct { name string; matrikel int; punkte [6]int }`, wie in der Lektion „Verbund in Go“. Das Feld `punkte` behält bei allen zehn Studenten den Null-Wert. Die Bilder der Seite lassen es weg.
- Der Kurs vor dem Sortieren: Index 0 Meier 4711, 1 Schulz 1234, 2 Becker 5522, 3 Wagner 9081, 4 Arnold 3310, 5 Koch 7745, 6 Zimmer 2063, 7 Fischer 6398, 8 Lange 8127, 9 Huber 4456. Im Programm steht er als `kurs := [10]student{{name: "Meier", matrikel: 4711}, …}`.
- Der Kurs nach dem Sortieren: Arnold 3310, Becker 5522, Fischer 6398, Huber 4456, Koch 7745, Lange 8127, Meier 4711, Schulz 1234, Wagner 9081, Zimmer 2063. Das ist der Kurs der Lektion „Binäre Suche in einem Verbund-Array“.
- Die Funktion, mit den Zeilennummern der Seite:
  - 1: `func sortiereNachName(kurs *[10]student) {`
  - 2: `for n := len(kurs); n > 1; n-- {`
  - 3: `for i := 0; i < n-1; i++ {`
  - 4: `if kurs[i].name > kurs[i+1].name {`
  - 5: `kurs[i], kurs[i+1] = kurs[i+1], kurs[i]`
  - 6 bis 9: die schließenden Klammern
- Der Aufruf lautet `sortiereNachName(&kurs)`. Der Parameter `kurs` ist ein Zeiger auf das Array von `main`. Er heißt wie die Variable in `main`, ist aber eine eigene Variable mit dem Typ `*[10]student`. `kurs[i].name` ist die Kurzschreibweise für `(*kurs)[i].name`. `len(kurs)` liefert für den Zeiger die Länge des Arrays, 10.
- Die Tupel-Zuweisung in Zeile 5 vertauscht zwei ganze Verbünde. Name, Matrikelnummer und Punktzahlen bleiben zusammen.
- Gezählt: 45 Vergleiche und 24 Vertauschungen. Die Vertauschungen je Durchgang: 6, 6, 5, 4, 2, 1, 0, 0, 0. Nach dem sechsten Durchgang ist das Array sortiert, die letzten drei Durchgänge vertauschen nichts.
- Der erste Durchgang im Einzelnen: i = 0 Meier und Schulz, kein Tausch. i = 1 Schulz und Becker, Tausch. i = 2 Schulz und Wagner, kein Tausch. i = 3 Wagner und Arnold, Tausch. i = 4 Wagner und Koch, Tausch. i = 5 Wagner und Zimmer, kein Tausch. i = 6 Zimmer und Fischer, Tausch. i = 7 Zimmer und Lange, Tausch. i = 8 Zimmer und Huber, Tausch.
- An ihren Platz kommen der Reihe nach: Zimmer (Index 9), Wagner (8), Schulz (7), Meier (6), Lange (5), Koch (4), Huber (3), Fischer (2), Becker (1) und damit Arnold (0).
- Go vergleicht zwei Strings Byte für Byte. Großbuchstaben haben die Werte 65 bis 90, Kleinbuchstaben 97 bis 122, ein Umlaut belegt zwei Bytes, das erste hat den Wert 195. Die zehn Namen haben einen großen Anfangsbuchstaben und keine Umlaute, die Reihenfolge von Go ist deshalb die alphabetische.
- Zwei Verbünde lassen sich nicht mit `>` oder `<` vergleichen. Die Meldung von Go: `invalid operation: kurs[0] > kurs[1] (operator > not defined on struct)`.
- Die Demo in Schritt 3 zeichnet für jeden Aufruf einen Rahmen mit seinen Variablen, wie in Schritt 1 der Lektion „Funktionen in Go“. Adressen und Zellen des Hauptspeichers zeigt diese Lektion nicht.
- Die Schreibweise O(n²) steht nicht im Kurstext. Dort heißt die Laufzeit „quadratisch“.
- Die Schritte 1 bis 4 haben drei Teile: zuerst „Ausprobieren“ mit der Demo, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei oder drei Fragen und aufklappbarer Auflösung.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos lassen `package main`, `import "fmt"` und die Deklaration des Typs `student` weg und deuten das Literal des Arrays nur an.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Zu den Vorschlägen in „Selbst ausprobieren“ gibt es auf der Seite keine Lösung. Fragt der Student danach, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Programmierübung „Bubble Sort mit Zeigern“ und die Lektion „Verbund in Go“. Diese Lektion bringt beides zusammen.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Wie viele Paare vergleicht der erste Durchgang von Bubble Sort bei zehn Zahlen, und welche Zahl steht danach an ihrem Platz? Neun Paare, die größte Zahl steht am Index 9. Link auf die Programmierübung „Sortieren mit Bubble Sort“.
  - Warum ist das Array von `main` nach `swap(&a, 3)` verändert, obwohl `swap(pa *[10]int, i int)` keinen Rückgabewert hat? `pa` enthält die Adresse des Arrays, eine Kopie gibt es nicht. Link auf die Programmierübung „Bubble Sort mit Zeigern“.
  - Was vertauscht `kurs[0], kurs[1] = kurs[1], kurs[0]`? Zwei ganze Verbünde. Link auf Schritt 4 der Lektion „Verbund in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3
- 8.2.3

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einem festen Codeblock. Eine Demo gibt es hier nicht.
- Der Text nennt den Anlass: Die binäre Suche setzt ein sortiertes Array voraus. Neu gegenüber den Programmierübungen zu Kapitel 6 und 7 ist, dass ein Element ein Verbund ist und nur ein Feld verglichen wird.
- Der Codeblock zeigt den Typ `student` und den Kurs vor dem Sortieren.
- Ein Absatz sagt, dass das Feld `punkte` den Null-Wert behält und die Bilder es weglassen.
- Vor der Liste der Schritte ein Block „Warum Verbünde sortieren?“ mit drei Punkten: zusammen bleibt, was zusammengehört, ein Tausch bewegt den ganzen Verbund, mit getrennten Arrays müsste jedes Array einzeln geändert werden; einmal sortieren, oft suchen, der Aufwand aus Schritt 4 lohnt sich, wenn das Programm danach oft sucht; eine lesbare Liste, eine nach Namen geordnete Teilnehmerliste liest sich leichter.
- Eine Liste nennt die fünf Schritte der Lektion. Der Reiter „Bezug zum Kurstext“ zählt nicht als Schritt.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.4.1
- 8.4.2

## Schritt 1: Namen vergleichen

Reiter: vergleich

### Aufbau der Darstellung

- Oben steht „Ausprobieren: welcher Name ist der größere?“. Fünf Knöpfe untereinander zeigen je eine Zeile:
  - `fmt.Println("Meier" > "Becker")` gibt `true` aus. M hat den Wert 77, B den Wert 66.
  - `fmt.Println("Mai" > "Maier")` gibt `false` aus. Der kürzere String ist der kleinere.
  - `fmt.Println("meier" > "Zimmer")` gibt `true` aus. m hat den Wert 109, Z den Wert 90.
  - `fmt.Println("Müller" > "Muster")` gibt `true` aus. Das ü belegt zwei Bytes mit den Werten 195 und 188, u hat den Wert 117.
  - `fmt.Println(kurs[0] > kurs[1])` übersetzt Go nicht. Die Meldung: `invalid operation: kurs[0] > kurs[1] (operator > not defined on struct)`.
- Unter den Knöpfen stehen die Ausgabe oder Meldung und ein Kasten mit der Erklärung.
- Die Unterweisung: „Byte für Byte“ mit den Werten der Buchstaben. „Verbünde haben keine Reihenfolge“: Das Programm nennt das Feld, nach dem es ordnet, `kurs[0].name > kurs[1].name`.
- Ein gelber Kasten sagt, dass die Reihenfolge im Kurstext „alphabetisch“ heißt und das für gleich geschriebene Namen ohne Umlaute stimmt.
- „Teste dich“ hat drei Fragen: `"Koch" > "Kohl"` (`false`, c hat den Wert 99, h den Wert 104), `"Lang" > "Lange"` (`false`), wo Öztürk nach dem Sortieren steht (am Ende, hinter Zimmer).

### Handgriffe

- Eine der fünf festen Zeilen wählen.
- Eine eigene Zeile lässt sich hier nicht eingeben, das geht in Schritt 5.

### Abschnitte des Kurstexts

- 4.5.2
- 8.4.2

## Schritt 2: Die Funktion

Reiter: funktion

### Aufbau der Darstellung

- Oben steht „Ausprobieren: was tut jeder Teil der Funktion?“. Fünf Knöpfe wählen einen Teil: „Der Parameter“ (Zeile 1), „Die äußere Schleife“ (Zeilen 2 und 8), „Die innere Schleife“ (Zeilen 3 und 7), „Der Vergleich“ (Zeilen 4 und 6), „Die Vertauschung“ (Zeile 5).
- Darunter steht die Funktion mit Zeilennummern. Die Zeilen des gewählten Teils sind gelb.
- Ein Feld nennt zwei Angaben zum Teil, ein Text darunter erklärt ihn in einigen Sätzen.
- Die Unterweisung: „Ein Zeiger auf das Array“ mit dem Aufruf, der Kurzschreibweise und `len(kurs)`. „Zwei Schleifen“: Die innere Schleife ist ein Durchgang, die äußere zählt in `n`, wie viele Elemente noch zu sortieren sind. „Ein Feld vergleichen, den ganzen Verbund vertauschen“.
- Ein gelber Kasten sagt, was ohne Verbünde nötig wäre: mehrere Arrays, in denen das Programm bei jedem Tausch gleichzeitig vertauschen müsste. Der Hinweis steht auch im Kurstext, auf Seite 226.
- „Teste dich“ hat drei Fragen: welche Paare die innere Schleife bei `n` gleich 4 vergleicht (0 und 1, 1 und 2, 2 und 3), was mit dem Parameter `kurs [10]student` statt `*[10]student` nach dem Aufruf im Array von `main` stünde (das unsortierte Array, die Funktion sortierte nur eine Kopie), was geschieht, wenn in Zeile 4 `matrikel` statt `name` steht (die Funktion sortiert nach der Matrikelnummer).

### Handgriffe

- Einen der fünf Teile wählen.
- Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 8.4.2
- 7.4
- 8.2.3

## Schritt 3: Durchgang für Durchgang

Reiter: durchgang

### Aufbau der Darstellung

- Oben steht „Ausprobieren: wo steht Zimmer nach dem ersten Durchgang?“. Ein Streifen zeigt das Array `kurs` von `main`: je Student den Index, den Namen und die Matrikelnummer. Gelb sind die zwei Studenten des letzten Vergleichs, unter ihnen stehen „i“ und „i+1“. Grün sind die Studenten an ihrem endgültigen Platz.
- Die Demo zeigt links ein Programm mit 15 Zeilen: in Zeile 1 bis 9 `sortiereNachName`, in Zeile 11 bis 15 `main`. `main` legt in Zeile 12 den Kurs an, ruft in Zeile 13 `sortiereNachName(&kurs)` auf und gibt in Zeile 14 `kurs[0].name` und `kurs[9].name` aus. Die Ausgabe: `Arnold Zimmer`.
- Rechts stehen die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, darunter die Rahmen, ein Kasten mit einem Satz zur Zeile, ein Feld mit „Vergleiche bisher“ und „Vertauschungen bisher“ und die Ausgabe.
- Die Rahmen: `main` mit `kurs` („zehn Studenten“), `sortiereNachName` mit dem Zeiger `kurs` („Adresse des Arrays“), `n` und im ersten Durchgang `i`. Im Rahmen der Funktion steht kein Array. Nach dem Ende der Funktion ist ihr Rahmen gestrichelt.
- Gelb ist die Zeile, die das Programm gerade ausführt. Ein grüner Strich zeigt eine Zeile, die schon gelaufen ist. Ein blauer Strich zeigt Zeile 13, in der `main` auf das Ende des Aufrufs wartet. Hinter der Zeile steht ein Schild: „Aufruf“, „vertauscht“, „Bedingung: false“, „ganzer Durchgang“ oder „zurück zu Zeile 13“.
- Die Demo hat 25 Schritte: der Beginn von `main`, das Anlegen des Kurses, der Aufruf, `n` bekommt 10, die neun Vergleiche des ersten Durchgangs einzeln, das Ende des ersten Durchgangs, je ein Schritt für die Durchgänge mit `n` von 9 bis 2, das Ende der Funktion, die Ausgabe und das Ende von `main`.
- Die Unterweisung: „Das Array gibt es nur einmal“ mit dem Link auf Schritt 1 der Lektion „Funktionen in Go“. „Was ein Durchgang erreicht“: Jeder Durchgang bringt den größten der übrigen Namen an seinen Platz. Der Kurs ist schon nach dem sechsten Durchgang sortiert, die Funktion bemerkt das nicht.
- „Teste dich“ hat drei Fragen: wie oft der erste Durchgang bei Wolf, Adam, Berg vertauscht (zweimal, danach Adam, Berg, Wolf), warum der zweite Durchgang den letzten Index nicht mehr vergleicht, wie viele Arrays vom Typ `[10]student` es während `sortiereNachName(&kurs2)` gibt (zwei, `kurs` und `kurs2` im Rahmen von `main`).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Das Programm und der Kurs lassen sich hier nicht ändern, das geht in Schritt 5.

### Abschnitte des Kurstexts

- 8.4.2
- 7.4

## Schritt 4: Aufwand

Reiter: aufwand

### Aufbau der Darstellung

- Oben steht „Ausprobieren: wie wächst die Zahl der Vergleiche mit der Länge des Arrays?“. Die Tabelle nennt die Zahl der Vergleiche: 10 Elemente 45, 20 Elemente 190, 100 Elemente 4.950, 1.000 Elemente 499.500.
- „Die Formel“: Der erste Durchgang vergleicht n − 1 Paare, der zweite n − 2, der letzte eines, zusammen n · (n − 1) / 2. Das Beispiel: 10 · 9 / 2 = 45.
- „Quadratische Laufzeit“: Doppelt so viele Elemente brauchen rund viermal so viele Vergleiche. Die Zahl der Vertauschungen kann im ungünstigsten Fall genauso groß werden, der Kurs aus Schritt 3 braucht 24.
- „Sortieren und Suchen“: Die binäre Suche braucht für tausend sortierte Elemente höchstens zehn Blicke, das Sortieren davor fast eine halbe Million Vergleiche. Es lohnt sich, wenn ein Programm einmal sortiert und oft sucht. Ein Link führt zum Exkurs „Wie die Laufzeit mit der Datenmenge wächst“.
- „Teste dich“ hat zwei Fragen: Vergleiche bei fünf Elementen (zehn), Vergleiche und Vertauschungen bei einem schon sortierten Array mit zehn Elementen (45 und keine).
- Eine Demo zum Klicken gibt es hier nicht.

### Handgriffe

- Die Auflösungen aufklappen. Den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.4.2
- 8.4.1

## Schritt 5: Selbst ausprobieren

Unten steht nur „Zurück zu Schritt 4“, einen Knopf weiter zum Reiter „Bezug zum Kurstext“ gibt es nicht.

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Editor mit zwei Programmen, die der Student ändert und ausführt. Zum Ausführen braucht er den Editorlotsen oder kopiert das Programm in seine Go-Installation.
  - „Kurs sortieren“: der Typ `student`, `sortiereNachName` und `main` mit dem unsortierten Kurs. `main` gibt nach dem Sortieren in einer Schleife je Student Name und Matrikelnummer aus, zehn Zeilen von `Arnold 3310` bis `Zimmer 2063`.
  - „Vergleiche zählen“: `sortiereNachName` zählt in `vergleiche` und `vertauschungen` und gibt am Ende `45 Vergleiche, 24 Vertauschungen` aus. `main` gibt danach `Arnold Zimmer` aus.
- Fünf Vorschläge: den Abbruch einbauen, nach dem Feld `matrikel` sortieren, absteigend sortieren, die Funktion zweimal aufrufen, in Zeile 4 `kurs[i] > kurs[i+1]` schreiben und die Meldung lesen.
- Zum Abbruch: Im Kurstext ist das eine Übungsaufgabe. Kommt in einem Durchgang keine Vertauschung vor, kann die äußere Schleife enden. Bei diesem Kurs laufen dann sieben Durchgänge mit 42 Vergleichen, das spart 3 von 45. Der siebte Durchgang ist der erste ohne Vertauschung. Der Kurslotse gibt Hinweise auf den Weg, etwa eine Variable vom Typ `bool`, und schreibt das Programm nicht hin.
- Zum anderen Feld: Es ändert sich nur der Vergleich in Zeile 4. Zu absteigend: Aus `>` wird `<`.
- Zum zweiten Aufruf: Er gibt `45 Vergleiche, 0 Vertauschungen` aus.
- Unter „Nächste Schritte“ stehen Links auf die Lektion „Binäre Suche in einem Verbund-Array“, auf die Programmierübung „Ein Telefonbuch als Verbund-Array“, als Ausblick auf Kapitel 9 auf die Lektion „Verkettete Listen“ und auf die Reihe zu Bubble Sort in Kapitel 6 und 7.

### Handgriffe

- Ein Programm wählen, ändern, ausführen und zurücksetzen.
- Die Lektion speichert keine Eingaben.

### Abschnitte des Kurstexts

- 8.4.2
- 8.4.1
- 9.2

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 8.4.1 und 8.4.2, Seiten 221–226, dazu Kapitel 6, Seiten 151–162, und 7.3, Seiten 171–172. Unter „Warum Verbünde sortieren?“ stammt aus dem Kurstext, dass ein Tausch den ganzen Verbund bewegt und ohne Verbünde umständlicher wäre, Seiten 225–226. Den Nutzen für häufiges Suchen und die lesbare Liste ergänzt die Lektion.
  - 1 Namen vergleichen: 8.4.2, Seiten 225–226, und 4.5.2, Seiten 96–98. Die fünf Vergleiche sind eigene Beispiele.
  - 2 Die Funktion: 8.4.2, Seite 226, Listing 8.2. Die zwei Schleifen, der Vergleich des Felds `name` und die Tupel-Zuweisung stammen aus Listing 8.2. Dort heißt die Funktion `bubblesort`, ihr Parameter `a` und der Typ `person` mit den Feldern `name` und `telefonnummer`.
  - 3 Durchgang für Durchgang: 8.4.2, Seite 226. Der Einzelschritt mit Rahmen und Streifen ist ergänzt.
  - 4 Aufwand: 8.4.2, Seiten 225–226. Die Formel und die quadratische Laufzeit stehen im Kurstext, die Tabelle ist ergänzt.
  - 5 Selbst ausprobieren: Die Übungsaufgabe zum Abbruch steht im Kurstext, die Programme sind eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen: Kapitel 6 mit der Programmierübung „Sortieren mit Bubble Sort“, Abschnitt 7.3 mit der Programmierübung „Bubble Sort mit Zeigern“, Abschnitt 4.5.2 mit der Lektion „Wahrheitswerte in Go“, Abschnitt 8.4.1 mit der Lektion „Binäre Suche in einem Verbund-Array“ und der Exkurs „Wie die Laufzeit mit der Datenmenge wächst“.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.5.2
- 7.3
- 8.4.1
- 8.4.2
