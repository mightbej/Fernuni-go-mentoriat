# Programmierübung: Bubble Sort rekursiv

Die Seite ist eine Programmierübung. Sie ersetzt die äußere Schleife von Bubble Sort durch einen rekursiven Aufruf: Die Funktion `bubbleSort` macht einen Durchgang und ruft sich dann für ein Element weniger selbst auf. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 7 des Kurstexts, Abschnitt 7.5, Seiten 185–193.

Die Seite hat sieben Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 4 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das Array ist `a := [10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`. Sortiert lautet es `[3 7 9 14 19 25 42 60 71 88]`.
- `bubbleSort(pa *[10]int, n int)` sortiert die ersten `n` Elemente des Arrays, auf das `pa` zeigt. Der Aufruf in `main` lautet `bubbleSort(&a, len(a))`.
- Die Funktion hat drei Teile: Für `n <= 1` kehrt sie sofort zurück, das ist der Zweig ohne rekursiven Aufruf. Sonst macht sie einen Durchgang mit der Schleife `for i := 0; i < n-1; i++`. Danach ruft sie `bubbleSort(pa, n-1)` auf.
- Im rekursiven Aufruf steht `pa` und nicht `&pa`. `pa` ist schon die Adresse des Arrays. `&pa` wäre die Adresse des Zeigers und hätte den Typ `**[10]int`. Go meldet dann `cannot use &pa (value of type **[10]int) as *[10]int value in argument to bubbleSort`.
- Die Funktionen `isGreater(pa *[10]int, i int) bool` und `swap(pa *[10]int, i int)` stammen aus der Programmierübung „Bubble Sort mit Zeigern“. Die innere Schleife bleibt eine Schleife.
- Das Verfahren ändert sich nicht: 45 Vergleiche, 23 Tausche. Die Funktion `bubbleSort` läuft zehnmal, mit `n` von 10 bis 1.
- Ein Aufruf von `bubbleSort` enthält höchstens einen rekursiven Aufruf, das heißt lineare Rekursion. Der rekursive Aufruf ist die letzte Operation der Funktion, im Kurstext heißt das Endrekursion. Die Funktion ruft sich selbst auf, im Kurstext heißt das direkte Rekursion.
- Die Lektion „Rekursion in Go“ zeigt `countdown(n int)` und `summeBis(n int) int` mit `return n + summeBis(n-1)`. `summeBis` rechnet auf dem Rückweg, `bubbleSort` nicht. Die Endrekursion nennt die Lektion nur im Reiter „Bezug zum Kurstext“.
- Unter den Rahmen der Demo steht der „Hauptspeicher“ als Modell: je Variable ein Block mit ihren Zellen, ihrem Typ und ihrem Inhalt. Ein Block mit violettem Rand ist ein Zeiger, in ihm steht die Zahl 100, die Adresse des Arrays. Die Adressen sind erfunden, ein echtes Programm bekommt bei jedem Start andere. Ein `int` und ein Zeiger belegen im Modell je 8 Zellen. Endet eine Funktion, verschwinden die Blöcke ihrer Variablen.
- Die Blöcke in Schritt 2: `a` in den Zellen 100 bis 179. Jeder Aufruf von `bubbleSort` belegt 16 Zellen, 8 für `pa` und 8 für `n`: der Aufruf mit n gleich 10 die Zellen 180 bis 195, der mit n gleich 9 die Zellen 196 bis 211, und so weiter bis zum Aufruf mit n gleich 1 in den Zellen 324 bis 339. In jedem `pa` steht 100. Warten neun Aufrufe und läuft der zehnte, sind dafür 160 Zellen belegt.
- Im Kurstext steht: Bei Endrekursion muss kein Variablenwert gespeichert werden. Der Go-Compiler nutzt das zurzeit nicht aus, jeder Aufruf belegt Speicher. Die Demo zeigt deshalb für jeden Aufruf einen Rahmen.
- Ein rekursives Bubblesort kommt im Kurstext nicht vor. Bubblesort steht dort in Abschnitt 8.4.2, mit zwei Schleifen und einem Array von Verbunden.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Auf der Seite läuft kein Go. Die Demo stellt im Browser nach, was das Programm tut. Ausführen und ändern lässt sich das Programm nur in Schritt 4, „Selbst ausprobieren“, wenn der Editorlotse die Lektion ausliefert.
- Schritt 1 bis 3 enden mit einem blauen Kasten „Teste dich“ mit zwei oder drei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt. In Schritt 2 steht der Kasten hinter der Demo.
- Zu den Aufgaben unter „Zum Weiterdenken“ gibt es auf der Seite keine Lösung. Fragt der Student danach, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung die Lektion „Rekursion in Go“ und die Programmierübung „Bubble Sort mit Zeigern“ voraussetzt.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Ein Codeblock zeigt `summeBis(n int) int` mit `if n == 0 { return 0 }` und `return n + summeBis(n-1)`. `summeBis(4)` liefert `10`, die Funktion läuft fünfmal, mit den Argumenten 4, 3, 2, 1 und 0. Auf dem Rückweg entstehen 1, 3, 6, 10. Link auf Schritt 2 der Lektion „Rekursion in Go“.
  - Die zwei Teile jeder rekursiven Funktion: der Zweig ohne rekursiven Aufruf, hier `if n == 0 { return 0 }`, und der Aufruf mit einem kleineren Argument, hier `summeBis(n-1)`. Link auf Schritt 1 der Lektion „Rekursion in Go“.
  - Der Parameter `pa` von `swap` hat den Typ `*[10]int`, der Aufruf `swap(&a, i)` kopiert kein Element. Link auf Schritt 1 der Programmierübung „Bubble Sort mit Zeigern“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Der Codeblock ist fest.

### Abschnitte des Kurstexts

- 7.5
- 7.3

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und den zwei Schleifen aus der Programmierübung „Bubble Sort mit Zeigern“. Eine Demo gibt es hier nicht.
- Der Text sagt: Die äußere Schleife wiederholt den gleichen Durchgang für einen immer kürzeren Anfang des Arrays. Das lässt sich rekursiv schreiben.
- Unter „Womit das Programm auskommt“ stehen Links auf die Lektion „Rekursion in Go“, Schritt 1 und 2 und Schritt 3 „Wenn die Rekursion nicht endet“, auf die Programmierübung „Bubble Sort mit Zeigern“ und auf die Programmierübung „Sortieren mit Bubble Sort“ in Kapitel 6.
- Vor „Die vier Schritte“ ein Block „Warum Bubble Sort rekursiv?“ mit drei Punkten: ein bekanntes Verfahren, so bleibt nur zu beachten, wie aus der äußeren Schleife ein rekursiver Aufruf wird; Schleife und Rekursion ineinander übersetzen, wer beide Formen kennt, wählt die klarere; Vorbereitung auf Quicksort, dort ruft sich eine Funktion für zwei Teile des Arrays auf.
- Unter „Die vier Schritte“ steht, dass in Schritt 2 zuerst mit der Demo ausprobiert wird. Eine Liste sagt, was die Schritte 1 bis 4 zeigen. Ein letzter Punkt sagt, dass der Reiter „Bezug zum Kurstext“ nicht als Schritt zählt.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- Den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren. Die Demo steht in Schritt 2.

### Abschnitte des Kurstexts

- 7.5
- 7.3

## Schritt 1: Die Idee

Reiter: idee

### Aufbau der Darstellung

- Eine Liste mit vier Punkten: die Aufgabe „sortiere die ersten n Elemente“, ein Durchgang, die kleinere Aufgabe „sortiere die ersten n − 1 Elemente“, das Ende bei n gleich 1 oder 0.
- Der Teil „Die Parameter“: Die Funktion braucht einen Zeiger auf das Array und die Zahl n. Die Länge 10 steht im Typ, n sagt, wie viele Elemente noch zu sortieren sind.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: Nach einem Durchgang über zehn Elemente bleibt die Aufgabe, die ersten neun zu sortieren. Der Durchgang über die ersten n Elemente macht n − 1 Vergleiche, für n gleich 4 also drei.
- Eine Demo gibt es hier nicht.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.5
- 7.5.5

## Schritt 2: Die Funktion

Reiter: funktion

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was kommt mit jedem rekursiven Aufruf von bubbleSort dazu?“ mit einer kurzen Einleitung: Die Demo führt `bubbleSort(&a, len(a))` aus. Ein zweiter Absatz stellt den Hauptspeicher als Modell vor und sagt, dass die Adressen erfunden sind.
- Die Demo zeigt 17 Zeilen: `bubbleSort` in den Zeilen 1 bis 11 und `main` in den Zeilen 13 bis 17. `isGreater` und `swap` zeigt die Demo nicht.
- Darunter stehen drei Knöpfe „nächste Anweisung“, „eine Anweisung zurück“ und „von vorn“, Rahmen mit Variablen, der Hauptspeicher mit Blöcken, die Ausgabe und ein Kasten mit einem Satz.
- Jeder Aufruf von `bubbleSort` hat einen eigenen Rahmen mit `pa` und `n`, zum Beispiel „Funktion bubbleSort, Aufruf mit n = 8“. Die Rahmen stehen in der Reihenfolge der Aufrufe nebeneinander. Der Wert von `pa` steht in Worten da: „Adresse von a“.
- Das Array steht nur im Rahmen von `main`. Grün markiert sind die Elemente, die schon an ihrem Platz stehen.
- Ein Schritt der Demo ist ein ganzer Durchgang, ein rekursiver Aufruf oder eine Rückkehr. Die Demo hat 23 Schritte.
- Der Ablauf: Aufruf mit n gleich 10. Dann wechseln sich neunmal ein Durchgang und ein rekursiver Aufruf ab, für n von 10 bis 2. Der Aufruf mit n gleich 1 kehrt sofort zurück. Danach enden alle neun wartenden Aufrufe nacheinander, keiner hat auf dem Rückweg etwas zu tun. `main` gibt `[3 7 9 14 19 25 42 60 71 88]` aus.
- Die Tausche je Durchgang: n = 10: 8. n = 9: 5. n = 8: 3. n = 7: 3. n = 6: 2. n = 5: 1. n = 4: 1. n = 3 und n = 2: 0. Zusammen 23 Tausche und 45 Vergleiche.
- Das Array nach den Durchgängen: nach n = 10 `[7 19 42 3 25 71 14 60 9 88]`, nach n = 9 `[7 19 3 25 42 14 60 9 71 88]`, nach n = 8 `[7 3 19 25 14 42 9 60 71 88]`, nach n = 7 `[3 7 19 14 25 9 42 60 71 88]`, nach n = 6 `[3 7 14 19 9 25 42 60 71 88]`, nach n = 5 `[3 7 14 9 19 25 42 60 71 88]`, nach n = 4 `[3 7 9 14 19 25 42 60 71 88]`.
- Nach der Demo: „Die drei Teile der Funktion“ mit ihren Zeilen, das Ende in den Zeilen 2 bis 4, der Durchgang in den Zeilen 5 bis 9, der rekursive Aufruf in Zeile 10. Dann „pa und nicht &pa“ und „Was im Hauptspeicher steht“.
- Hinter der Demo der blaue Kasten „Teste dich“ mit drei Fragen: `bubbleSort` läuft zehnmal. Während der Aufruf mit n gleich 1 läuft, warten neun Aufrufe, die zehn Aufrufe belegen im Modell zusammen 160 Zellen. `bubbleSort(&pa, n-1)` übersetzt Go nicht, mit der Meldung oben.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Array und das Programm der Demo lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.5.1
- 7.5.5

## Schritt 3: Schleife oder Rekursion

Reiter: vergleich

### Aufbau der Darstellung

- Eine Tabelle stellt das Programm mit zwei Schleifen und das rekursive Programm in fünf Zeilen gegenüber: Was die Durchgänge zählt, wie weit ein Durchgang läuft, wann Schluss ist, wie viele Vergleiche und Tausche es sind, was gespeichert bleibt.
- Die Variable `durchgang` zählt von 0 bis 8, der Parameter `n` sinkt von 10 bis 1. Es gilt n = 10 − durchgang.
- Unter „Was für eine Rekursion das ist“ stehen drei Punkte: höchstens ein rekursiver Aufruf je Aufruf, das heißt lineare Rekursion. Die Rekursion endet, weil jeder Aufruf `n-1` bekommt und dem Zweig ohne Aufruf näher kommt. Der rekursive Aufruf ist die letzte Operation, auf dem Rückweg ist nichts zu tun, im Kurstext heißt das Endrekursion.
- Ein gelber Kasten sagt: Das rekursive Programm ist hier nicht besser als die Schleife. Es zeigt, wie eine Schleife und ein rekursiver Aufruf einander entsprechen. Ein Link führt zu den Türmen von Hanoi in der Lektion „Rekursion in Go“.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: Anders als `summeBis` hat ein Aufruf von `bubbleSort` nach seinem rekursiven Aufruf nichts mehr zu tun. Hat `durchgang` den Wert 3, hat `n` beim gleichen Durchgang den Wert 7, beide Programme vergleichen dann sechs Paare.
- Eine Demo gibt es hier nicht.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.5.2
- 7.5.3
- 7.5.5

## Schritt 4: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Der Reiter hieß früher „Das ganze Programm“ und „Selbst ausprobieren“. Die alte Adresse `#programm` führt hierher.
- Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort sieht der Student das Programm und seine Ausgabe und einen Satz, wie er die Lektion im Editorlotsen öffnet.
- Ein Programm: „Bubble Sort rekursiv“ mit `isGreater`, `swap`, `bubbleSort` und `main`.
- Unter „Was gegenüber der Demo anders ist“: `bubbleSort` hat eine Zeile mehr, `fmt.Printf("n = %2d: %v\n", n, *pa)` gibt nach jedem Durchgang `n` und das Array aus. `*pa` ist das Array, auf das `pa` zeigt.
- Die Ausgabe: `Start: [42 7 19 88 3 25 71 14 60 9]`, neun Zeilen von `n = 10:` bis `n =  2:` und `Sortiert: [3 7 9 14 19 25 42 60 71 88]`. Die neun Zeilen zeigen das Array wie „Nach Durchgang 1“ bis „Nach Durchgang 9“ im Programm mit zwei Schleifen.
- Unter „Zum Weiterdenken“ stehen drei Aufgaben ohne Lösung: die drei Zeilen mit `if n <= 1` weglassen, den rekursiven Aufruf vor die Schleife stellen, auch den Durchgang rekursiv schreiben.
- Zur ersten Aufgabe: Ohne das Ende ruft die Funktion sich mit 0, −1, −2 und so weiter auf. Die Schleife läuft dann nicht mehr, die Aufrufe hören aber nicht auf. Go bricht ab mit `fatal error: stack overflow`.
- Zur zweiten Aufgabe: Das Programm sortiert dann nicht mehr richtig. Die Durchgänge laufen in umgekehrter Reihenfolge, erst über 2 Elemente, zuletzt über 10. Ein Durchgang bringt nur das größte Element ans Ende. Ein kleines Element, das spät dazukommt, wandert nur einen Platz nach vorn. Für das Array der Seite kommt `[3 7 19 25 14 42 60 71 9 88]` heraus. Nach dem rekursiven Aufruf läuft dann noch die Schleife, der Aufruf ist nicht mehr die letzte Operation.
- Der Stand der Demo sagt, ob der Student das Programm geändert hat und was der letzte Lauf ausgegeben oder gemeldet hat. Die Programmzeilen sind das Programm im Editor.
- Am Ende des Schritts steht „Nächste Schritte“:
  - Die Stufen davor: „Sortieren mit Bubble Sort“, „Bubble Sort mit Funktionen“ und „Bubble Sort mit Zeigern“.
  - Rekursion, die sich lohnt: die Programmierübung „Quicksort Schritt für Schritt“ mit zwei rekursiven Aufrufen.
  - Quiz: „Funktionen, Zeiger und Rekursion“.

### Handgriffe

- Das Programm ansehen.
- Im Editor schreiben, „Ausführen“, „Stopp“ oder „Programm zurücksetzen“ wählen, wenn der Editorlotse die Lektion ausliefert.
- Dem Link zur Lektion „Rekursion in Go“ folgen.

### Abschnitte des Kurstexts

- 7.5
- 7.5.5

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Tabelle mit sieben Zeilen: Abschnitt 7.3, 7.4, 7.5, 7.5.2, 7.5.3, 7.5.5 und 8.4.2, jeweils mit den gedruckten Seiten und einem Satz, was das Programm daraus verwendet.
- Unter der Tabelle steht: Die Fragen in „Wo wir stehen“ und „Teste dich“ sind eigene Beispiele. Auch die Gründe unter „Warum Bubble Sort rekursiv?“ ergänzt die Übung.
- Unter „Was im Kurstext anders ist“ steht: Ein rekursives Bubblesort kommt im Kurstext nicht vor. Dort stehen als Beispiele die Fakultät, die Fibonacci-Zahlen und die Türme von Hanoi.
- Unter „Was über den Kurstext hinausgeht“ steht: Der Hauptspeicher mit Blöcken ist ein Modell dieser Übung, die Adressen und die 16 Zellen je Aufruf sind erfunden.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.5
- 8.4.2
