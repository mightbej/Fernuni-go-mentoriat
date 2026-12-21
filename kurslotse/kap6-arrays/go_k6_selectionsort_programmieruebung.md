# Programmierübung: Sortieren mit Selection Sort

Die Seite ist eine Programmierübung. Zehn ganze Zahlen sollen aufsteigend sortiert werden, mit dem Verfahren Selection Sort: erst das kleinste Element suchen, dann mit einem einzigen Tausch an seinen Platz bringen. Die Übung führt in vier Schritten zum Programm, vergleicht es in Schritt 5 mit Bubble Sort und lässt es in Schritt 6 ausprobieren. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 6 des Kurstexts. Selection Sort selbst kommt im Kurstext nicht vor.

Die Seite hat neun Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 6 und Bezug zum Kurstext als Schritt 7. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Das Array ist immer `a := [10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`. Sortiert lautet es `[3 7 9 14 19 25 42 60 71 88]`.
- Links steht der sortierte Teil des Arrays, rechts der Rest. Am Anfang ist der sortierte Teil leer.
- `pos` ist die erste Stelle des Rests. Sie bekommt in dieser Runde ihren Wert.
- `minIndex` ist der Kandidat: der Index des kleinsten Werts, den das Programm im Rest bisher gesehen hat. `minIndex` enthält einen Index und nicht den Wert. Den Wert liefert `a[minIndex]`.
- Eine Runde: den kleinsten Wert des Rests suchen, dann mit dem Element an der Stelle `pos` tauschen.
- Der Tausch ist eine Tupel-Zuweisung: `a[pos], a[minIndex] = a[minIndex], a[pos]`.
- Die Variable heißt `minIndex` und nicht `min`, weil es seit Go 1.21 eine eingebaute Funktion `min` gibt.
- Das Programm kommt ohne Funktionen aus. Es steht ganz in `main`.
- Auf der Seite läuft kein Go. Die Demos stellen den Lauf im Browser nach. Ausführen und ändern lässt sich das Programm nur in Schritt 6, „Selbst ausprobieren“, wenn der Editorlotse die Lektion ausliefert.
- Schritt 1 bis 5 enden mit einem blauen Kasten „Teste dich“ mit zwei oder drei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt. In Schritt 2 und 4 steht der Kasten hinter der Demo.
- Die Lektionen, auf die die Seite verweist: „Arrays in Go“ zu Kapitel 6, „Die for-Anweisung mit for-Klausel“, „Die if-Anweisung“ und „Zuweisungen in Go“ zu Kapitel 5.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung drei Dinge aus den Lektionen zu Kapitel 5 und 6 braucht. Die Zeilen der Fragen stehen jeweils im Rumpf von `main`.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Ein Array vom Typ `[10]int` hat die Indizes 0 bis 9. Das letzte Element hat den Index 9, allgemein `len(a)-1`. Link auf Schritt 2 der Lektion „Arrays in Go“.
  - `w := [5]int{6, 2, 9, 1, 4}` und `for i := 2; i < len(w); i++ { fmt.Println(i, w[i]) }`: Ausgabe `2 9`, `3 1`, `4 4`. Die Schleife beginnt beim Index 2 und lässt die Elemente mit dem Index 0 und 1 aus. Link auf Schritt 3 der Lektion „Arrays in Go“.
  - Das gleiche Array, `w[0], w[3] = w[3], w[0]`, `fmt.Println(w)`: Ausgabe `[1 2 9 6 4]`. Die Tupel-Zuweisung tauscht die zwei Elemente in einer Anweisung. Link auf Schritt 4 der Lektion „Zuweisungen in Go“.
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
- Ein Codeblock zeigt das Array am Start und sortiert.
- Der Text stellt die zwei Verfahren gegenüber: Bubble Sort tauscht Nachbarn sofort und braucht für die zehn Zahlen 23 Tausche. Selection Sort wählt erst aus und tauscht dann, es braucht 7 Tausche. Das englische Wort selection heißt Auswahl.
- Der Teil „Womit das Programm auskommt“ nennt vier Lektionen mit Links: „Arrays in Go“, „Die for-Anweisung mit for-Klausel“, „Die if-Anweisung“ und „Zuweisungen in Go“ mit Schritt 4 zur Tupel-Zuweisung. Funktionen braucht das Programm nicht, sie kommen in Kapitel 7.
- Ein Satz sagt, dass in Schritt 2 und 4 zuerst mit der Demo ausprobiert wird, danach erklärt der Text das Programm, und „Teste dich“ fragt es ab. Eine Liste sagt, was die Schritte 1 bis 7 zeigen; Schritt 7 ist der Bezug zum Kurstext.
- Am Ende der Karte ein Block „Warum sortieren?“ mit drei Punkten: schneller suchen, die binäre Suche in Abschnitt 8.4.1 braucht ein sortiertes Array; die kleinsten Werte zuerst, nach drei Runden stehen die drei kleinsten vorn; gleiche Werte finden durch den Vergleich mit dem Nachbarn.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- Den Links folgen, auch zur Programmierübung zu Bubble Sort.
- In diesem Schritt lässt sich nichts ausprobieren. Die erste Demo steht in Schritt 2.

### Abschnitte des Kurstexts

- 6

## Schritt 1: Die Idee

Reiter: idee

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einem Codeblock. Eine Demo gibt es hier nicht.
- Der Teil „Eine Runde“ nennt drei Handgriffe: die Stelle `pos` nehmen, im Rest ab `pos` das kleinste Element suchen, es mit dem Element an der Stelle `pos` tauschen.
- Der Codeblock zeigt die ersten drei Runden in Worten. Runde 1: Der kleinste Wert ist 3, er wird mit der 42 an der Stelle 0 getauscht, das Array ist danach `[3 7 19 88 42 25 71 14 60 9]`. Runde 2: Der kleinste Wert im Rest ist 7 und steht schon an der Stelle 1. Runde 3: Der kleinste Wert im Rest ist 9, er wird mit der 19 an der Stelle 2 getauscht, das Array ist danach `[3 7 9 88 42 25 71 14 60 19]`.
- Zwei Aufgaben folgen daraus für das Programm: suchen, das ist Schritt 2, und wiederholen, das ist Schritt 4.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: Nach Runde 4 lautet das Array `[3 7 9 14 42 25 71 88 60 19]`, die 14 beim Index 7 tauscht mit der 88 an der Stelle 3. Nach Runde 3 hat der sortierte Teil drei Elemente, der Rest sieben.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren. Der Codeblock ist fest.

### Abschnitte des Kurstexts

- 6.1

## Schritt 2: Das Minimum suchen

Reiter: minimum

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: die Suche Vergleich für Vergleich“ mit einer kurzen Einleitung: Bevor sortiert wird, sucht das Programm den kleinsten Wert. `minIndex` merkt sich den Index des kleinsten Werts bisher. Die Demo zeigt das Programm als nummerierte Liste mit neun Zeilen auf dunklem Grund. Die Zeile, die zuletzt lief, ist hell unterlegt: Zeile 3 beim Setzen des ersten Kandidaten, Zeile 5 bei einem Vergleich ohne neuen Kandidaten, Zeile 6 bei einem neuen Kandidaten.
- Darunter stehen vier Knöpfe: „nächster Schritt“, „ein Schritt zurück“, „Runde zu Ende“ und „von vorn“.
- Das Array steht als Reihe von zehn Kästen da, über jedem Kasten sein Index, unter manchen ein Schild mit `i` oder `minIndex`.
- Farben: Blau unterlegt ist das Element, das gerade mit dem Kandidaten verglichen wird. Gelb ist der Kandidat.
- Ein Kasten darunter nennt den letzten Schritt in Worten und die Zahl der Vergleiche.
- Die Demo hat zehn Schritte: den ersten Kandidaten setzen und neun Vergleiche. `minIndex` wechselt zweimal: bei `i` gleich 1 von 0 auf 1, weil 7 kleiner ist als 42, und bei `i` gleich 4 von 1 auf 4, weil 3 kleiner ist als 7. Danach bleibt der Kandidat. Das Array ändert sich in diesem Schritt nicht.
- Nach der Demo unter „Das Programm“: Ein Codeblock zeigt die Suche: `minIndex := 0`, dann `for i := 1; i < len(a); i++` mit `if a[i] < a[minIndex] { minIndex = i }`. Die Ausgabe: Der Index des kleinsten Werts ist 4, der kleinste Wert ist 3.
- Der Teil „Der Kandidat“: Am Anfang ist der Kandidat der Index 0. Die Schleife beginnt bei 1 und vergleicht jedes Element mit dem Kandidaten. Ist `a[i]` kleiner, wird `i` der neue Kandidat.
- Ein gelber Kasten sagt, dass `minIndex` den Index enthält und nicht den Wert. Das Programm braucht den Index, weil es später an dieser Stelle tauschen will.
- Hinter der Demo der blaue Kasten „Teste dich“ mit drei Fragen: `minIndex` bekommt in der Demo zweimal einen neuen Wert. Bei `[5]int{6, 2, 9, 1, 4}` ist `minIndex` nach der Schleife 3. Die Schleife beginnt bei 1, weil das Element mit dem Index 0 schon der erste Kandidat ist. Mit 0 käme ein Vergleich mit sich selbst hinzu, das Ergebnis bliebe gleich.

### Handgriffe

- „nächster Schritt“ wählen.
- „ein Schritt zurück“ wählen.
- „Runde zu Ende“ wählen: Alle übrigen Vergleiche laufen auf einmal.
- „von vorn“ wählen.
- Die Auflösungen der drei Fragen aufklappen.
- Die Werte des Arrays und das Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 6.1
- 5.5.3.2

## Schritt 3: Eine Runde

Reiter: runde

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und drei Codeblöcken. Eine Demo gibt es hier nicht.
- Das erste Programm sucht ab der Stelle `pos` und tauscht danach: `pos := 0`, `minIndex := pos`, die Schleife beginnt bei `i := pos + 1`, nach der Schleife steht der Tausch. Die Ausgabe: `Start: [42 7 19 88 3 25 71 14 60 9]` und `Nach Runde 1: [3 7 19 88 42 25 71 14 60 9]`.
- Erst suchen, dann tauschen: Die Schleife ändert das Array nicht, sie entscheidet nur.
- Der dritte Codeblock wiederholt die Runde mit `pos = 1`. Die Ausgabe ist wieder `[3 7 19 88 42 25 71 14 60 9]`.
- Die zwei Runden unterscheiden sich nur im Wert von `pos`. Daraus wird in Schritt 4 die äußere Schleife.
- In Runde 2 steht die 7 schon an der Stelle 1. Dann ist `minIndex` gleich `pos`, und das Programm tauscht das Element mit sich selbst. Das ist erlaubt und ändert nichts.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: In Runde 3, mit `pos` gleich 2, ist `minIndex` nach der Suche 9, der Wert dort ist 9. Steht statt der Tupel-Zuweisung `a[pos] = a[minIndex]` und danach `a[minIndex] = a[pos]`, lautet das Array nach Runde 1 `[3 7 19 88 3 25 71 14 60 9]`: Die 42 ist verloren.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 5.3.2
- 6.1

## Schritt 4: Zwei Schleifen

Reiter: schleifen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: das ganze Sortieren“ mit einer kurzen Einleitung: In jeder Runde sucht die Demo das kleinste Element im Rest und tauscht es nach vorn. Die Demo ist gebaut wie in Schritt 2, mit dem Programm aus 14 Zeilen und allen neun Runden. Dazu kommen ein Schild `pos` unter dem Element an der Stelle `pos` und ein dunkles Feld mit der Ausgabe.
- Farben in dieser Demo: Blau unterlegt ist das Element, das gerade verglichen wird. Gelb ist der Kandidat. Rot ist nach einem Tausch das Element, das seinen Platz mit der Stelle `pos` gewechselt hat. Grün sind die Werte, die an ihrem Platz stehen.
- Die hell unterlegte Zeile: Zeile 4 beim Setzen des Kandidaten, Zeile 6 bei einem Vergleich ohne neuen Kandidaten, Zeile 7 bei einem neuen Kandidaten, Zeile 11 beim Tausch, Zeile 10, wenn nicht getauscht wird.
- Die Demo hat 63 Schritte: je Runde einmal den Kandidaten setzen, die Vergleiche und den Abschluss der Runde. Zusammen sind es 45 Vergleiche und 7 Tausche. Die innere Schleife vergleicht in Runde 1 neunmal, in Runde 9 einmal.
- Die Ausgabe am Ende: Nach Runde 1 `[3 7 19 88 42 25 71 14 60 9]`. Nach Runde 2 unverändert. Nach Runde 3 `[3 7 9 88 42 25 71 14 60 19]`. Nach Runde 4 `[3 7 9 14 42 25 71 88 60 19]`. Nach Runde 5 `[3 7 9 14 19 25 71 88 60 42]`. Nach Runde 6 unverändert. Nach Runde 7 `[3 7 9 14 19 25 42 88 60 71]`. Nach Runde 8 `[3 7 9 14 19 25 42 60 88 71]`. Nach Runde 9 `[3 7 9 14 19 25 42 60 71 88]`.
- Unter der Demo ein Text: 45 Vergleiche und 7 Tausche. In Runde 2 und in Runde 6 wird nicht getauscht.
- Nach der Demo unter „Das Programm mit zwei Schleifen“: Ein Codeblock zeigt die zwei Schleifen: außen `for pos := 0; pos < len(a)-1; pos++`, darin `minIndex := pos`, die innere Schleife ab `pos + 1`, dann `if minIndex != pos` mit dem Tausch, dann `fmt.Printf("Nach Runde %d: %v\n", pos+1, a)`.
- Die äußere Schleife läuft bei zehn Elementen neunmal.
- `if minIndex != pos` spart den Tausch, wenn der kleinste Wert schon an der Stelle `pos` steht.
- Hinter der Demo der blaue Kasten „Teste dich“ mit drei Fragen: Die letzte Stelle braucht keine Runde, dort bleibt der größte Wert übrig. In Runde 7, mit `pos` gleich 6, vergleicht die innere Schleife dreimal. Ein schon sortiertes Array braucht keinen Tausch, aber alle Vergleiche.

### Handgriffe

- „nächster Schritt“ wählen.
- „ein Schritt zurück“ wählen.
- „Runde zu Ende“ wählen: Die laufende Runde läuft bis zu ihrem Abschluss.
- „von vorn“ wählen.
- Die Auflösungen der drei Fragen aufklappen.
- Die Werte des Arrays und das Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 5.5.3.2
- 6.1

## Schritt 5: Vergleich mit Bubble Sort

Reiter: vergleich

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit einer Tabelle und Text. Eine Demo gibt es hier nicht.
- Die Tabelle stellt Bubble Sort und Selection Sort in fünf Fragen gegenüber: was verglichen wird, wann getauscht wird, wo der sortierte Teil wächst, wie viele Vergleiche und wie viele Tausche die zehn Zahlen brauchen.
- Bubble Sort vergleicht Nachbarn, tauscht sofort, der sortierte Teil wächst hinten. 45 Vergleiche, 23 Tausche.
- Selection Sort vergleicht mit dem Kandidaten, tauscht einmal am Ende der Runde, der sortierte Teil wächst vorn. 45 Vergleiche, 7 Tausche.
- Beide Verfahren brauchen für n Elemente n · (n − 1) / 2 Vergleiche. Bei doppelt so vielen Elementen sind es etwa viermal so viele. Für große Datenmengen sind beide zu langsam. Ein Link führt zum Exkurs zur Laufzeit.
- Selection Sort tauscht höchstens einmal je Runde. Das zählt, wenn ein Tausch teuer ist.
- Selection Sort braucht auch für ein schon sortiertes Array alle Vergleiche.
- Die Schreibweise O(n²) steht nicht auf dieser Seite. Sie wird im Exkurs zur Laufzeit erklärt.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: Bei 20 Elementen brauchen beide Verfahren 20 · 19 / 2 = 190 Vergleiche. Bei 20 Elementen tauscht Selection Sort höchstens 19-mal, einmal je Runde.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.4.2

## Schritt 6: Selbst ausprobieren

Reiter: ausprobieren

Früher hatte die Seite zusätzlich den Reiter „Das ganze Programm“ mit dem Anker `programm`. Er ist in diesem Reiter aufgegangen. Die Adresse mit `#programm` öffnet diesen Reiter.

### Aufbau der Darstellung

- Ein Text sagt, dass hier das ganze Programm mit `package main` und `func main()` steht. Es sortiert das Array aus den Schritten 2 bis 4 und gibt es nach jeder Runde aus.
- Der Teil „Zum Weiterdenken“ stellt drei Aufgaben ohne Lösung: absteigend sortieren, Vergleiche und Tausche zählen, die Zeile `if minIndex != pos {` löschen.
- Fragt der Student nach einer dieser drei Aufgaben, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm. Hinweise: Für absteigend dreht sich der Vergleich um, und die Variable heißt dann besser `maxIndex`. Zum Zählen braucht es zwei Variablen vom Typ `int`, die vor der äußeren Schleife deklariert sind. Ohne das `if` tauscht das Programm in Runde 2 und 6 ein Element mit sich selbst, die Ausgabe bleibt gleich.
- Darunter der Kasten zum Ausprobieren. Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort sieht der Student das Programm und seine Ausgabe, einen Satz, wie er die Lektion im Editorlotsen öffnet, und den Knopf „Dieses Programm kopieren“.
- Ein Programm: „Selection Sort“ mit 22 Zeilen. Die Ausgabe: `Start:`, die neun Zeilen `Nach Runde …` wie in Schritt 4 und `Sortiert: [3 7 9 14 19 25 42 60 71 88]`.
- Der Stand der Demo sagt, ob der Student das Programm geändert hat und was der letzte Lauf ausgegeben oder gemeldet hat. Die Programmzeilen sind das Programm im Editor.
- Am Ende unter „Nächste Schritte“ stehen Links zur HTML-Seite „Selection Sort mit Funktionen“ in Kapitel 7 und zum Exkurs zur Laufzeit. Quicksort und Mergesort werden als schnellere Verfahren genannt, die Funktionen und meist Rekursion brauchen. Im Kurstext werden sie nicht behandelt.

### Handgriffe

- Das Programm ansehen.
- Im Editor schreiben, „Ausführen“, „Stopp“ oder „Programm zurücksetzen“ wählen, wenn der Editorlotse die Lektion ausliefert.
- Ohne Editorlotsen „Dieses Programm kopieren“ wählen und das Programm auf dem eigenen Rechner mit `go run` ausführen.

### Abschnitte des Kurstexts

- 6.2

## Schritt 7: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit einer Tabelle und Text. Eine Demo gibt es hier nicht.
- Die Tabelle nennt fünf Abschnitte des Kurstexts mit den gedruckten Seiten und was das Programm daraus verwendet: 5.3.2 Tupel-Zuweisung, 5.5.1 if-Anweisung, 5.5.3.2 for-Klausel, 6 Arrays, 6.1 Index-Position.
- Ein Satz sagt, dass die Fragen in „Wo wir stehen“ und „Teste dich“ eigene Beispiele sind.
- Der Teil „Selection Sort im Kurstext“: Selection Sort kommt im Kurstext nicht vor. Das einzige Sortierverfahren dort ist Bubblesort in Abschnitt 8.4.2. In Abschnitt 8.4.2 steht, dass der Vorkurs zwei einfache Sortierverfahren vorgestellt hat. Welche das sind, steht dort nicht. Dort steht auch die Zahl der Vergleiche von Bubblesort. Quicksort und Mergesort behandelt der Kurstext nicht. Den ersten Grund unter „Warum sortieren?“, das schnellere Suchen in einer sortierten Liste, nennt der Kurstext in Abschnitt 8.4.1 auf Seite 221.
- Der Teil „Was über den Kurstext hinausgeht“: das Verfahren selbst, der Vergleich mit Bubble Sort, die Ausgabe mit `%d` und `%v`, alle Programme als eigene Beispiele und der Name `minIndex`, weil es seit Go 1.21 eine eingebaute Funktion `min` gibt. Die übrigen Gründe unter „Warum sortieren?“ in „Worum es geht“ ergänzt die Übung.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 6
- 8.4.2
