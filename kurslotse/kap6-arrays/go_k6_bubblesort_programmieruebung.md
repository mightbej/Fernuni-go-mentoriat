# Programmierübung: Sortieren mit Bubble Sort

Die Seite ist eine Programmierübung. Zehn ganze Zahlen sollen aufsteigend sortiert werden. Die Übung führt in vier Schritten zum Programm: zehn einzelne Variablen, ein Array mit einem Durchgang, drei ausgeschriebene Durchgänge, zwei verschachtelte Schleifen. Danach folgen „Selbst ausprobieren“ und der Bezug zum Kurstext. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 6 des Kurstexts. Das Verfahren Bubblesort selbst wird im Kurstext erst in Abschnitt 8.4.2 behandelt.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext als Schritt 6. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Das Array ist immer `a := [10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`. Sortiert lautet es `[3 7 9 14 19 25 42 60 71 88]`.
- Bubble Sort kennt einen einzigen Handgriff: zwei Nachbarn `a[i]` und `a[i+1]` vergleichen und tauschen, wenn der linke größer ist als der rechte.
- Der Tausch ist eine Tupel-Zuweisung: `a[i], a[i+1] = a[i+1], a[i]`.
- Ein Durchgang geht einmal von links nach rechts durch das Array. Danach steht der größte Wert des durchlaufenen Teils an dessen Ende.
- Auf der Seite heißt es „Durchgang“. Im Englischen heißt das „pass“. Auch der Kurstext schreibt in Abschnitt 8.4.2 „Durchgang“.
- Das Programm kommt ohne Funktionen aus. Es steht ganz in `main`.
- Auf der Seite läuft kein Go. Die Demos stellen den Lauf im Browser nach. Ausführen und ändern lässt sich das Programm nur in Schritt 5, „Selbst ausprobieren“, wenn der Editorlotse die Lektion ausliefert.
- Schritt 1 bis 4 enden mit einem blauen Kasten „Teste dich“ mit zwei oder drei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt. In Schritt 2 und 4 steht der Kasten hinter der Demo.
- Die Lektionen, auf die die Seite verweist: „Arrays in Go“ zu Kapitel 6, „Die for-Anweisung mit for-Klausel“, „Die if-Anweisung“ und „Zuweisungen in Go“ zu Kapitel 5.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung drei Dinge aus den Lektionen zu Kapitel 5 und 6 braucht. Die Zeilen der Fragen stehen jeweils im Rumpf von `main`.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Ein Array vom Typ `[10]int`: Das letzte Element hat den Index 9, allgemein `len(a)-1`. Link auf Schritt 2 der Lektion „Arrays in Go“.
  - `w := [4]int{3, 8, 2, 5}`, eine for-Klausel `i := 0; i < len(w); i++` addiert `w[i]` zu `summe`: Ausgabe `18`. Der Rumpf läuft viermal. Link auf Schritt 3 der Lektion „Arrays in Go“.
  - `x, y := 4, 9`, `x, y = y, x`, `fmt.Println(x, y)`: Ausgabe `9 4`. Die Tupel-Zuweisung wertet erst beide Ausdrücke rechts aus und weist dann zu. Mit `x = y` und `y = x` hätten beide den Wert 9. Link auf Schritt 4 der Lektion „Zuweisungen in Go“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 6.1
- 6.2
- 5.3.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Ein Codeblock zeigt das Array unsortiert und sortiert.
- Der Teil „Die Idee von Bubble Sort“ nennt den einen Handgriff und das Bild der Luftblase: Ein großer Wert steigt Tausch für Tausch nach hinten auf.
- Der Teil „Womit das Programm auskommt“ nennt vier Lektionen mit Links: „Arrays in Go“, „Die for-Anweisung mit for-Klausel“, „Die if-Anweisung“ und „Zuweisungen in Go“ mit Schritt 4 zur Tupel-Zuweisung. Funktionen braucht das Programm nicht, sie kommen in Kapitel 7.
- Ein Satz sagt, dass in Schritt 2 und 4 zuerst mit der Demo ausprobiert wird, danach erklärt der Text das Programm, und „Teste dich“ fragt es ab. Eine Liste sagt, was die Schritte 1 bis 6 zeigen; Schritt 6 ist der Bezug zum Kurstext.
- Am Ende der Karte ein Block „Warum sortieren?“ mit drei Punkten: schneller suchen, wie im Telefonbuch und mit der binären Suche in Abschnitt 8.4.1; die größten Werte zuerst, nach drei Durchgängen stehen die drei größten hinten; übersichtliche Ausgaben.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- Den Links zu den vier Lektionen folgen.
- In diesem Schritt lässt sich nichts ausprobieren. Die erste Demo steht in Schritt 2.

### Abschnitte des Kurstexts

- 6
- 8.4.2

## Schritt 1: Zehn Variablen

Reiter: variablen

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und zwei Codeblöcken. Eine Demo gibt es hier nicht.
- Der erste Satz verweist auf die Lektion „Arrays in Go“: Dort begründen sechs einzelne Variablen für sechs Punktzahlen das Array. Beim Sortieren von zehn Zahlen gilt das erst recht.
- Das Programm legt zehn Variablen `a0` bis `a9` an, gibt sie aus, tauscht `a0` und `a1` mit `if a0 > a1 { a0, a1 = a1, a0 }` und gibt sie noch einmal aus.
- Die Ausgabe: `Unsortiert: 42 7 19 88 3 25 71 14 60 9` und `Nach einem Tausch: 7 42 19 88 3 25 71 14 60 9`.
- Der Teil „Der Handgriff“: Die Bedingung fragt, ob zwei Nachbarn falsch herum stehen, die Tupel-Zuweisung tauscht sie.
- Der Teil „Wo der Ansatz endet“: Jedes Paar braucht eine eigene if-Anweisung, für zehn Zahlen wären es 45. Eine Schleife kann nicht von `a0` zu `a1` weiterzählen. Mit einem Array wird aus `a1` der Index-Ausdruck `a[1]`, und in den eckigen Klammern darf eine Variable stehen.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: `x, y := 5, 3` mit `if x > y { x, y = y, x }` gibt `3 5` aus. Bei `i` gleich 3 vergleicht `a[i] > a[i+1]` die Elemente `a[3]` und `a[4]`, also 88 und 3, die Bedingung ist erfüllt.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 6
- 5.3.2

## Schritt 2: Ein Durchgang

Reiter: durchgang

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: der erste Durchgang“ mit einer kurzen Einleitung: Die Demo zeigt den ersten Durchgang. Die Demo zeigt das Programm als nummerierte Liste mit acht Zeilen auf dunklem Grund. Die Zeile, die zuletzt lief, ist hell unterlegt: Zeile 4 mit `if`, wenn nicht getauscht wurde, Zeile 5 mit dem Tausch, wenn getauscht wurde.
- Darunter stehen vier Knöpfe: „nächster Vergleich“, „ein Vergleich zurück“, „Durchgang zu Ende“ und „von vorn“.
- Das Array steht als Reihe von zehn Kästen da, über jedem Kasten sein Index.
- Farben: Gelb sind zwei Nachbarn, die verglichen und nicht getauscht wurden. Rot sind zwei Nachbarn, die getauscht wurden. Grün ist ein Wert, der an seinem Platz steht.
- Ein Kasten darunter nennt den letzten Vergleich in Worten und die Zahl der Vergleiche und Tausche bisher.
- Der Durchgang hat neun Vergleiche. Nach dem Durchgang lautet das Array `[7 19 42 3 25 71 14 60 9 88]`. Die 88 steht am Ende. Sortiert ist das Array noch nicht.
- Die neun Vergleiche: 42 und 7 werden getauscht. 42 und 19 werden getauscht. 42 und 88 bleiben. 88 und 3, 88 und 25, 88 und 71, 88 und 14, 88 und 60, 88 und 9 werden getauscht. Das sind acht Tausche.
- Nach der Demo unter „Das Programm“: Ein Codeblock zeigt den Durchgang: `for i := 0; i < len(a)-1; i++` mit `if a[i] > a[i+1]` und dem Tausch im Rumpf. Die Seite nennt das einen Durchgang.
- Der Teil „Warum die Schleife bei len(a)-1 endet“: Der Rumpf greift auf `a[i+1]` zu. Das letzte Element hat keinen rechten Nachbarn. Der größte Index, mit dem der Rumpf läuft, ist 8. Mit `i < len(a)` würde das Programm bei `i` gleich 9 auf `a[10]` zugreifen und mit `index out of range` abbrechen.
- Hinter der Demo der blaue Kasten „Teste dich“ mit drei Fragen: Die 88 steht nach dem ersten Durchgang beim Index 9. Nach einem Durchgang ist ein Array im Allgemeinen nicht sortiert, sicher am Platz steht nur der größte Wert. Ein Durchgang über `[5]int{6, 2, 9, 1, 4}` ergibt `[2 6 1 4 9]`, mit vier Vergleichen und drei Tauschen.

### Handgriffe

- „nächster Vergleich“ wählen: Das Programm vergleicht das nächste Paar.
- „ein Vergleich zurück“ wählen.
- „Durchgang zu Ende“ wählen: Alle übrigen Vergleiche des Durchgangs laufen auf einmal.
- „von vorn“ wählen.
- Die Auflösungen der drei Fragen aufklappen.
- Die Werte des Arrays und das Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 6.1
- 5.5.3.2

## Schritt 3: Drei Durchgänge

Reiter: ausgeschrieben

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und zwei Codeblöcken. Eine Demo gibt es hier nicht.
- Das Programm schreibt drei Durchgänge einzeln aus, drei Schleifen hintereinander, und gibt das Array nach jedem aus.
- Die Ausgabe: `Start: [42 7 19 88 3 25 71 14 60 9]`, `Nach Durchgang 1: [7 19 42 3 25 71 14 60 9 88]`, `Nach Durchgang 2: [7 19 3 25 42 14 60 9 71 88]`, `Nach Durchgang 3: [7 3 19 25 14 42 9 60 71 88]`.
- Hinten wächst der sortierte Teil: erst 88, dann 71 und 88, dann 60, 71 und 88.
- Die 3 steht am Anfang beim Index 4 und rückt in jedem Durchgang nur einen Platz nach vorn.
- Die drei Schleifen unterscheiden sich nur in der Bedingung: `len(a)-1`, `len(a)-2`, `len(a)-3`. Jeder Durchgang darf einen Vergleich früher aufhören, weil die Werte am Ende schon richtig stehen.
- Dreimal fast der gleiche Code ist der Grund für die äußere Schleife in Schritt 4.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: In Durchgang 5 lautet die Bedingung `i < len(a)-5`, das sind fünf Vergleiche. Die 3 steht nach Durchgang 4 beim Index 0.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 6.1
- 8.4.2

## Schritt 4: Zwei Schleifen

Reiter: schleifen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: das ganze Sortieren“ mit einer kurzen Einleitung: Die Demo sortiert das ganze Array mit zwei verschachtelten Schleifen. Die Demo ist gebaut wie in Schritt 2, mit dem Programm aus zehn Zeilen und allen neun Durchgängen. Dazu kommt ein dunkles Feld mit der Ausgabe des Programms.
- Die hell unterlegte Zeile ist Zeile 5 mit `if`, wenn nicht getauscht wurde, und Zeile 6 mit dem Tausch, wenn getauscht wurde.
- Die Demo hat 45 Vergleiche und 23 Tausche. Je Durchgang sind es 8, 5, 3, 3, 2, 1, 1, 0 und 0 Tausche.
- Die Ausgabe am Ende: Nach Durchgang 1 `[7 19 42 3 25 71 14 60 9 88]`. Nach Durchgang 2 `[7 19 3 25 42 14 60 9 71 88]`. Nach Durchgang 3 `[7 3 19 25 14 42 9 60 71 88]`. Nach Durchgang 4 `[3 7 19 14 25 9 42 60 71 88]`. Nach Durchgang 5 `[3 7 14 19 9 25 42 60 71 88]`. Nach Durchgang 6 `[3 7 14 9 19 25 42 60 71 88]`. Nach Durchgang 7 `[3 7 9 14 19 25 42 60 71 88]`. Durchgang 8 und 9 ändern nichts mehr.
- Nach der Demo unter „Das Programm mit zwei Schleifen“: Ein Codeblock zeigt die zwei Schleifen: außen `for durchgang := 0; durchgang < len(a)-1; durchgang++`, innen `for i := 0; i < len(a)-1-durchgang; i++`, nach der inneren Schleife `fmt.Printf("Nach Durchgang %d: %v\n", durchgang+1, a)`.
- Die äußere Schleife läuft bei zehn Elementen neunmal. Die innere Schleife ist der Durchgang aus Schritt 2. `durchgang` zählt ab 0, die Ausgabe zählt mit `durchgang+1` ab 1.
- Der Teil „Wie viel Arbeit das ist“ steht hinter dem Programm: 9 + 8 + … + 1 = 45 Vergleiche. Für n Elemente sind es n · (n − 1) / 2. Bei doppelt so vielen Elementen sind es etwa viermal so viele Vergleiche. Ein Link führt zum Exkurs zur Laufzeit.
- Hinter der Demo der blaue Kasten „Teste dich“ mit drei Fragen: Ein Array mit 25 Elementen braucht höchstens 24 Durchgänge. Mit `durchgang` gleich 2 läuft die innere Schleife siebenmal. Ein Array mit fünf Elementen braucht 4 + 3 + 2 + 1 = 10 Vergleiche.

### Handgriffe

- „nächster Vergleich“ wählen.
- „ein Vergleich zurück“ wählen.
- „Durchgang zu Ende“ wählen: Der laufende Durchgang läuft zu Ende. Steht der Lauf am Ende eines Durchgangs, läuft der nächste Durchgang ganz.
- „von vorn“ wählen.
- Die Auflösungen der drei Fragen aufklappen.
- Die Werte des Arrays und das Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 8.4.2
- 5.5.3.2

## Schritt 5: Selbst ausprobieren

Reiter: ausprobieren

Früher hatte die Seite zusätzlich den Reiter „Das ganze Programm“ mit dem Anker `programm`. Er ist in diesem Reiter aufgegangen. Die Adresse mit `#programm` öffnet diesen Reiter.

### Aufbau der Darstellung

- Ein Text nennt die zwei ganzen Programme mit `package main` und `func main()`: „Feste Werte“ sortiert das Array aus den Schritten 2 bis 4, „Zufallswerte“ sortiert zehn Zahlen, die bei jedem Start anders sind.
- Der Teil „Was beim Programm mit Zufallswerten anders ist“: `var a [10]int` legt zehn Elemente mit dem Wert 0 an. `for i := range a { a[i] = rand.Intn(100) + 1 }` füllt das Array. `rand.Intn(100)` liefert eine Zufallszahl von 0 bis 99, mit `+ 1` wird daraus 1 bis 100. Die Zahl der Vergleiche bleibt 45, die Zahl der Tausche hängt von den Werten ab. Für die festen Werte sind es 23.
- Der Teil „Zum Weiterdenken“ stellt drei Aufgaben ohne Lösung: früher aufhören, wenn nichts mehr getauscht wird. Absteigend sortieren. Die Länge auf 20 ändern.
- Fragt der Student nach einer dieser drei Aufgaben, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm. Hinweise: Für das frühe Aufhören merkt sich das Programm in einer Variable vom Typ `bool`, ob ein Durchgang getauscht hat. Für absteigend dreht sich der Vergleich um. Für die Länge 20 ändert sich nur die Zahl im Typ, weil überall sonst `len(a)` steht.
- Darunter der Kasten zum Ausprobieren. Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort sieht der Student das gewählte Programm und seine Ausgabe, einen Satz, wie er die Lektion im Editorlotsen öffnet, und den Knopf „Dieses Programm kopieren“.
- Zwei Programme zur Wahl: „Feste Werte“ mit 18 Zeilen und „Zufallswerte“ mit 24 Zeilen.
- Die Ausgabe von „Feste Werte“: `Unsortiert:`, die neun Zeilen `Nach Durchgang …` wie in Schritt 4 und `Sortiert: [3 7 9 14 19 25 42 60 71 88]`.
- Der Stand der Demo sagt, welches Programm gewählt ist, ob der Student es geändert hat und was der letzte Lauf ausgegeben oder gemeldet hat. Die Programmzeilen sind das Programm im Editor.
- Am Ende unter „Nächste Schritte“ stehen Links zur Programmierübung zu Selection Sort, zur HTML-Seite „Bubble Sort mit Funktionen“ in Kapitel 7 und zum Exkurs zur Laufzeit.

### Handgriffe

- Ein Programm wählen.
- Im Editor schreiben, „Ausführen“, „Stopp“ oder „Programm zurücksetzen“ wählen, wenn der Editorlotse die Lektion ausliefert.
- Ohne Editorlotsen „Dieses Programm kopieren“ wählen und das Programm auf dem eigenen Rechner mit `go run` ausführen.

### Abschnitte des Kurstexts

- 6.2

## Schritt 6: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit einer Tabelle und Text. Eine Demo gibt es hier nicht.
- Die Tabelle nennt sechs Abschnitte des Kurstexts mit den gedruckten Seiten und was das Programm daraus verwendet: 5.3.2 Tupel-Zuweisung, 5.5.1 if-Anweisung, 5.5.3.2 for-Klausel, 6 Arrays, 6.1 Index-Position, 6.2 Durchlaufen eines Arrays.
- Ein Satz sagt, dass die Fragen in „Wo wir stehen“ und „Teste dich“ eigene Beispiele sind.
- Der Teil „Bubble Sort im Kurstext“: Im Kurstext wird Bubblesort in Abschnitt 8.4.2 behandelt, Seiten 225–226. Dort sortiert die Funktion `bubblesort` ein Array von Verbunden nach dem Namen und bekommt einen Zeiger auf das Array. Die Übung nimmt das Verfahren vorweg, mit ganzen Zahlen und ohne Funktion. Abschnitt 8.4.2 nennt die Zahl der Vergleiche. Den ersten Grund unter „Warum sortieren?“, das schnellere Suchen in einer sortierten Liste, nennt der Kurstext in Abschnitt 8.4.1 auf Seite 221.
- Schritt 1 knüpft an die Lektion „Arrays in Go“ an. Im Kurstext steht die Begründung des Arrays in Kapitel 6 auf Seite 151, mit den Variablen z1 bis z6 der Lottoziehung.
- Der Teil „Was über den Kurstext hinausgeht“: die Ausgabe mit `%d` und `%v`, das Paket `math/rand`, und alle Programme der Übung sind eigene Beispiele. Die übrigen Gründe unter „Warum sortieren?“ in „Worum es geht“ ergänzt die Übung.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.4.2
- 6
- 5.3.2
