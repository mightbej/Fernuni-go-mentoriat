# Programmierübung: Selection Sort mit Zeigern

Die Seite ist eine Programmierübung. Sie stellt die Funktionen `findMin` und `swap` aus der Übung „Selection Sort mit Funktionen“ auf Zeiger um. Die Funktionen bekommen die Adresse des Arrays, das Programm kopiert kein Element mehr. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite baut auf der Lektion „Zeiger in Go“ auf und gehört zu Kapitel 7 des Kurstexts, Abschnitt 7.3 und 7.4, Seiten 171–180.

Die Seite hat sieben Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 4 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das Array ist `a := [10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`. Sortiert lautet es `[3 7 9 14 19 25 42 60 71 88]`.
- Das Verfahren ändert sich nicht: neun Runden, 45 Vergleiche, 7 Tausche.
- `swap(pa *[10]int, i int, j int)` tauscht in dem Array, auf das `pa` zeigt, die Elemente an den Indizes `i` und `j`. Die Funktion hat keine Rückgabe. Der Aufruf lautet `swap(&a, pos, minIndex)`.
- `findMin(pa *[10]int, pos int) int` liefert den Index des kleinsten Elements ab dem Index `pos`. Der Aufruf lautet `findMin(&a, pos)`.
- `pa *[10]int` ist ein Zeiger auf ein Array vom Typ `[10]int`. Der Adressoperator `&` liefert mit `&a` die Adresse von `a`.
- `pa[i]` ist die Kurzschreibweise für `(*pa)[i]`. Das steht in Hinweis 7.4 des Kurstexts. Die Klammern sind nötig, weil der Index stärker bindet als der Stern.
- In `findMin` steht `len(*pa)`: Der Stern führt vom Zeiger zum Array, `len` liefert dessen Länge 10. Go erlaubt auch `len(pa)` mit dem Zeiger selbst. So steht es in Listing 8.2 des Kurstexts, dort `len(a)` mit `a *[10]person`. Die Seite verwendet die Schreibweise mit dem Stern.
- Auch ein Zeiger wird als Kopie übergeben. Kopiert wird eine Adresse und kein Element.
- Unter den Rahmen der Demo steht der „Hauptspeicher“ des Modells: je Variable ein Block mit ihren Zellen, ihrem Typ und ihrem Inhalt. Ein Block mit violettem Rand ist ein Zeiger, in ihm steht die Zahl 100, die Adresse des Arrays. Ein Block mit gelbem Schein ist neu oder gerade geändert. Die Adressen sind erfunden: Wo Go eine Variable wirklich ablegt, legt das Programm nicht fest. Ein `int` und ein Zeiger belegen im Modell je 8 Zellen. Endet eine Funktion, verschwinden die Blöcke ihrer Variablen.
- Die Blöcke in Schritt 3: `a` in den Zellen 100 bis 179, `pos` und `minIndex` von `main` ab 180 und 188. `pa` von `findMin` oder `swap` in den Zellen 196 bis 203 mit dem Inhalt 100, die übrigen Parameter und Variablen der Funktion ab 204 und 212.
- Selection Sort kommt im Kurstext nicht vor. Das Muster für die Zeiger ist `negToZeroPointer` in Listing 7.2.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Schritt 1 bis 3 enden mit einem blauen Kasten „Teste dich“ mit zwei oder drei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt. In Schritt 3 steht der Kasten hinter der Demo.
- Auf der Seite läuft kein Go. Die Demo stellt im Browser nach, was das Programm tut. Ausführen und ändern lässt sich das Programm nur in Schritt 4, „Selbst ausprobieren“, wenn der Editorlotse die Lektion ausliefert.
- Zu den Aufgaben unter „Zum Weiterdenken“ gibt es auf der Seite keine Lösung. Fragt der Student danach, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung das Programm mit Funktionen und zwei Grundlagen aus der Lektion „Zeiger in Go“ voraussetzt.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Selection Sort mit `findMin(a, pos)` und `a = swap(a, pos, minIndex)` kopiert für die zehn Zahlen 230 Elemente: neun Aufrufe von `findMin` je 10, sieben Aufrufe von `swap` je 20. Link auf Schritt 3 der Programmierübung „Selection Sort mit Funktionen“.
  - `x := 42`, `p := &x`, `*p = 7`, `fmt.Println(x)`: Ausgabe `7`. `*p = 7` schreibt über den Zeiger in die Variable `x`. Link auf Schritt 2 der Lektion „Zeiger in Go“.
  - `func erstesNull(pw *[5]int) { pw[0] = 0 }`, in `main` `w := [5]int{6, 2, 9, 1, 4}`, `erstesNull(&w)`, `fmt.Println(w)`: Ausgabe `[0 2 9 1 4]`. `pw[0]` ist die Kurzschreibweise für `(*pw)[0]`, die Zuweisung ändert das Array in `main`. Link auf Schritt 4 der Lektion „Zeiger in Go“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 7.2
- 7.4
- 7.4.1

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und den vier Zeilen einer Runde aus dem Programm mit Kopien. Eine Demo gibt es hier nicht.
- Der Text sagt: Das Programm mit Kopien kopiert für die zehn Zahlen 230 Elemente, und `swap` muss ihre Kopie zurückgeben. Diese Übung übergibt die Adresse des Arrays, das Verfahren bleibt gleich.
- Unter „Womit das Programm auskommt“ stehen Links auf die Lektion „Zeiger in Go“ mit Schritt 1 und 2, Schritt 3 und Schritt 4, auf die Programmierübung „Bubble Sort mit Zeigern“ und auf den Exkurs „Das Kopier-Problem“.
- Vor „Die vier Schritte“ ein Block „Warum Zeiger im Sortierprogramm?“ mit drei Punkten: keine vergessene Zuweisung, `a = swap(a, pos, minIndex)` entfällt; Verfahren gerecht vergleichen, mit Zeigern kopieren beide Verfahren kein Element, es bleiben Vergleiche und Tausche; auch eine Funktion, die nur liest, `findMin` bekommt einen Zeiger, wie in Kapitel 8 viele Funktionen einen Zeiger auf einen Verbund.
- Unter „Die vier Schritte“ steht, was die Schritte 1 bis 4 zeigen. Ein letzter Punkt sagt, dass der Reiter „Bezug zum Kurstext“ nicht als Schritt zählt. In Schritt 3 wird zuerst mit der Demo ausprobiert.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3
- 7.2

## Schritt 1: swap mit einem Zeiger

Reiter: tausch

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und zwei Codeblöcken. Eine Demo gibt es hier nicht.
- Der erste Codeblock zeigt `swap` mit dem Parameter `pa *[10]int`. Eine Liste nennt Parameter, Rumpf und die entfallene Rückgabe. Die Funktion ändert das Array ihres Aufrufers, das ist ein Seiteneffekt.
- Unter „Der Aufruf“ stehen die zwei Aufrufe untereinander: `a = swap(a, pos, minIndex)` mit Kopie und `swap(&a, pos, minIndex)` mit Zeiger.
- Am Ende „Teste dich“ mit zwei Fragen: Verschwunden ist `a =`, dazugekommen ist `&`. Ohne Kurzschreibweise lautet die Zeile `(*pa)[i], (*pa)[j] = (*pa)[j], (*pa)[i]`.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3
- 7.4.1

## Schritt 2: findMin mit einem Zeiger

Reiter: suche

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einem Codeblock. Eine Demo gibt es hier nicht.
- Der Codeblock zeigt `findMin` mit dem Parameter `pa *[10]int`, mit `len(*pa)` in der Schleife und mit `pa[i] < pa[minIndex]`.
- Eine Liste nennt die drei Stellen, die anders sind als im Programm mit der Kopie: Parameter, Länge, Elemente.
- Unter „Die Rückgabe bleibt“: Die Rückgabe bleibt ein `int`. Ein Zeiger als Parameter und eine Rückgabe schließen sich nicht aus, wie bei `incr` in Abschnitt 7.4.1.
- Am Ende „Teste dich“ mit zwei Fragen: Der Zeiger spart die Kopie von zehn Elementen je Runde, zusammen 90. Mit dem Zeiger könnte `findMin` das Array in `main` ändern, zum Beispiel mit `pa[0] = 0`. Sie tut es nicht, aber die Signatur allein verrät das nicht mehr.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3
- 7.4

## Schritt 3: Runde für Runde

Reiter: runden

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wie viele Arrays gibt es beim Sortieren mit Zeigern?“. Die Demo zeigt 24 Zeilen auf dunklem Grund: `findMin` in den Zeilen 1 bis 9, `swap` in den Zeilen 11 bis 13 und `main` in den Zeilen 15 bis 24. Die Zeile, die zuletzt lief, ist hell unterlegt.
- Darunter stehen drei Knöpfe „nächste Anweisung“, „eine Anweisung zurück“ und „von vorn“, Rahmen mit Variablen, der Hauptspeicher des Modells, die Ausgabe und ein Kasten mit einem Satz.
- Im Rahmen von `findMin` und von `swap` steht kein Array. Dort steht der Zeiger `pa` mit dem Wert „Adresse von a“. Es gibt nur ein Array, im Rahmen von `main`.
- Farben: Gelb unterlegt ist eine Variable, die neu ist oder gerade einen neuen Wert bekommen hat. Grün markiert ist im Array von `main` das gefundene kleinste Element oder das getauschte Paar. Ein Block mit violettem Rand im Hauptspeicher ist ein Zeiger.
- Ein Schritt der Demo ist ein Aufruf von `findMin`, die Prüfung `minIndex != pos` ohne Tausch oder ein Aufruf von `swap`. Die Demo hat 20 Schritte und zeigt alle neun Runden.
- Die neun Runden: Runde 1 tauscht 42 und 3. Runde 2 tauscht nicht. Runde 3 tauscht 19 und 9. Runde 4 tauscht 88 und 14. Runde 5 tauscht 42 und 19. Runde 6 tauscht nicht. Runde 7 tauscht 71 und 42. Runde 8 tauscht 88 und 60. Runde 9 tauscht 88 und 71.
- Am Ende: 9 Aufrufe von `findMin`, 7 Aufrufe von `swap`, kein kopiertes Element. Die Ausgabe ist `[3 7 9 14 19 25 42 60 71 88]`.
- Nach der Demo „Ein Array, viele Zeiger“: Das Array gibt es nur einmal, jeder Tausch geschieht im Rahmen von `main`.
- Unter „Der Hauptspeicher des Modells“: Ein `int` belegt 8 Zellen, das Array die 80 Zellen von 100 bis 179. Der Zeiger `pa` belegt 8 Zellen, in ihnen steht die Zahl 100. Die Adressen sind erfunden.
- Eine Tabelle „Vier Programme im Vergleich“ nennt Vergleiche, Tausche und kopierte Elemente: Bubble Sort mit Wertübergabe 45, 23 und 910. Bubble Sort mit Zeigern 45, 23 und 0. Selection Sort mit Wertübergabe 45, 7 und 230. Selection Sort mit Zeigern 45, 7 und 0. Darunter steht: Die Zahl der Vergleiche und Tausche gehört zum Verfahren. Die Zahl der kopierten Elemente gehört zur Art der Übergabe.
- Hinter der Demo „Teste dich“ mit drei Fragen: In Runde 2 liefert `findMin(&a, 1)` den Wert 1, `swap` wird nicht aufgerufen. In den Zellen von `pa` steht immer die Zahl 100. Bei einem Array mit 1000 Elementen belegt `pa` weiter 8 Zellen, das Array 8000.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Array und das Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.3
- 7.4.1

## Schritt 4: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort sieht der Student das Programm und seine Ausgabe und einen Satz, wie er die Lektion im Editorlotsen öffnet.
- Ein Programm: „Selection Sort mit Zeigern“. Es ist das ganze Programm mit den zwei Funktionen und `main` mit der äußeren Schleife. Die Ausgabe: `Start: [42 7 19 88 3 25 71 14 60 9]`, neun Zeilen „Nach Runde 1“ bis „Nach Runde 9“ und `Sortiert: [3 7 9 14 19 25 42 60 71 88]`. Sie ist die gleiche wie im Programm mit Kopien.
- Unter „Zum Weiterdenken“ stehen drei Aufgaben ohne Lösung: eine Funktion `selectionSort(pa *[10]int)` schreiben, `findMin` mit einer Rückgabe vom Typ `*int` schreiben, die Meldung zu einem fehlenden `&` nachsehen.
- Zur ersten Aufgabe: In `selectionSort` ist `pa` schon die Adresse des Arrays. Die Aufrufe lauten `findMin(pa, pos)` und `swap(pa, pos, minIndex)`, ohne `&`.
- Zur dritten Aufgabe: Go meldet `cannot use a (variable of type [10]int) as *[10]int value in argument to swap`.
- Fragt der Student nach einer Lösung, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Der Stand der Demo sagt, welches Programm gewählt ist, ob der Student es geändert hat und was der letzte Lauf ausgegeben oder gemeldet hat. Die Programmzeilen sind das Programm im Editor.
- Am Ende des Schritts steht „Nächste Schritte“:
  - Das andere Verfahren: „Bubble Sort mit Zeigern“ und „Bubble Sort rekursiv“.
  - Zeiger im Speicher: Lektion „Speichermodell: Zeiger“.
  - Weitere Verfahren: Programmierübungen „Insertion Sort“ und „Quicksort“.
  - Quiz: „Funktionen, Zeiger und Rekursion“.

### Handgriffe

- Das Programm ansehen.
- Im Editor schreiben, „Ausführen“, „Stopp“ oder „Programm zurücksetzen“ wählen, wenn der Editorlotse die Lektion ausliefert.

### Abschnitte des Kurstexts

- 7.3
- 7.4

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Tabelle mit fünf Zeilen: Abschnitt 5.3.2, 7.2, 7.3, 7.4 mit Hinweis 7.4 und 7.4.1, jeweils mit den gedruckten Seiten und einem Satz, was das Programm daraus verwendet.
- Unter der Tabelle steht: Die Fragen in „Wo wir stehen“ und „Teste dich“ sind eigene Beispiele. Unter „Warum Zeiger im Sortierprogramm?“ stammt aus dem Kurstext, dass eine Funktion auch zum Lesen einen Zeiger auf einen Verbund bekommen kann (8.2.7, Seiten 210–211). Die übrigen Gründe ergänzt die Übung.
- Unter „Selection Sort im Kurstext“ steht: Selection Sort kommt im Kurstext nicht vor. Das Muster für die Zeiger ist negToZeroPointer in Listing 7.2.
- Unter „Was über den Kurstext hinausgeht“ steht: Der Hauptspeicher des Modells mit erfundenen Adressen und die Tabelle mit vier Programmen ergänzen die Übung.

### Handgriffe

- Mit den Reitern oben oder mit „Zurück zu Schritt 4“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3
- 7.4
