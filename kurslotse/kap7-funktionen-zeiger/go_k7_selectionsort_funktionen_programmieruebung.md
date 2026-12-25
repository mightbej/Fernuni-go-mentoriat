# Programmierübung: Selection Sort mit Funktionen

Die Seite ist eine Programmierübung. Sie zerlegt das Sortierprogramm mit Selection Sort aus Kapitel 6 in Funktionen: Die Suche nach dem kleinsten Element wird zur Funktion `findMin`, der Tausch zur Funktion `swap`. Beide bekommen das Array als Kopie. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite baut auf der Lektion „Funktionen in Go“ auf und gehört zu Kapitel 7 des Kurstexts, Abschnitt 7.1 und 7.2, Seiten 163–170.

Die Seite hat sieben Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 4 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das Array ist `a := [10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`. Sortiert lautet es `[3 7 9 14 19 25 42 60 71 88]`.
- Selection Sort arbeitet in Runden. In der Runde mit dem Index `pos` sucht es das kleinste Element ab dem Index `pos` und tauscht es an den Index `pos`. Für zehn Elemente braucht es neun Runden.
- Das Verfahren ändert sich in dieser Übung nicht. Das Programm vergleicht 45-mal und tauscht siebenmal, wie das Programm aus Kapitel 6.
- `findMin(a [10]int, pos int) int` liefert den Index des kleinsten Elements ab dem Index `pos`. Sie liefert den Index und nicht den Wert.
- `swap(a [10]int, i int, j int) [10]int` tauscht in ihrer Kopie die Elemente an den Indizes `i` und `j` und gibt die Kopie zurück. Der Aufrufer schreibt `a = swap(a, pos, minIndex)`.
- Die Variable heißt `minIndex` und nicht `min`, weil es in Go seit Version 1.21 eine eingebaute Funktion `min` gibt und weil die Variable einen Index enthält.
- In Go bekommt eine Funktion von jedem Argument eine Kopie, das heißt call-by-value. Zeiger kommen auf dieser Seite nicht vor, sie stehen in der Programmierübung „Selection Sort mit Zeigern“.
- Einen „Hauptspeicher“ mit Blöcken und Adressen gibt es auf dieser Seite nicht.
- Selection Sort kommt im Kurstext nicht vor.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Schritt 1 bis 3 enden mit einem blauen Kasten „Teste dich“ mit zwei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt. In Schritt 3 steht der Kasten hinter der Demo.
- Auf der Seite läuft kein Go. Die Demo stellt im Browser nach, was das Programm tut. Ausführen und ändern lässt sich das Programm nur in Schritt 4, „Selbst ausprobieren“, wenn der Editorlotse die Lektion ausliefert.
- Zu den Aufgaben unter „Zum Weiterdenken“ gibt es auf der Seite keine Lösung. Fragt der Student danach, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung das Verfahren aus Kapitel 6 und zwei Grundlagen aus der Lektion „Funktionen in Go“ voraussetzt.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Selection Sort sortiert `[42 7 19 88 3 25 71 14 60 9]`. Nach der Suche in Runde 1 ist `minIndex` 4, dort steht die 3. Das Programm tauscht die 42 an der Stelle 0 mit der 3 an der Stelle 4. Link auf Schritt 3 der Programmierübung „Sortieren mit Selection Sort“.
  - `func letztes(w [5]int) int { return w[len(w)-1] }` und `fmt.Println(letztes([5]int{6, 2, 9, 1, 4}))`: Ausgabe `4`. Parameter vom Typ `[5]int`, Rückgabe-Typ `int`. Link auf Schritt 3 der Lektion „Funktionen in Go“.
  - `func nullen(w [5]int) { w[0] = 0 }`, in `main` `w := [5]int{6, 2, 9, 1, 4}`, `nullen(w)`, `fmt.Println(w)`: Ausgabe `[6 2 9 1 4]`. Die Funktion ändert nur ihre Kopie. Link auf Schritt 6 der Lektion „Funktionen in Go“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 7.1
- 7.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und dem Kern des Programms aus Kapitel 6: äußere Schleife über `pos`, innere Schleife für die Suche, Tausch mit der Bedingung `minIndex != pos`. Eine Demo gibt es hier nicht.
- Eine Liste nennt die zwei Teile einer Runde, die Funktionen werden: Suche und Tausch.
- Unter „Womit das Programm auskommt“ stehen Links auf die Programmierübung „Sortieren mit Selection Sort“ in Kapitel 6, auf die Lektion „Funktionen in Go“ mit Schritt 1 bis 3 und Schritt 6 und auf die Programmierübung „Bubble Sort mit Funktionen“. Zeiger braucht das Programm nicht.
- Vor „Die vier Schritte“ ein Block „Warum Funktionen im Sortierprogramm?“ mit drei Punkten: einen Teil wiederverwenden, `findMin(a, 0)` liefert das kleinste Element des ganzen Arrays; Lesbarkeit, `minIndex := findMin(a, pos)` sagt, was die Runde sucht; die Kosten der Zerlegung vergleichen, 230 kopierte Elemente gegen 910 bei Bubble Sort mit Funktionen, den Unterschied macht die Zahl der Aufrufe mit dem ganzen Array.
- Unter „Die vier Schritte“ steht, was die Schritte 1 bis 4 zeigen. Ein letzter Punkt sagt, dass der Reiter „Bezug zum Kurstext“ nicht als Schritt zählt. In Schritt 3 wird zuerst mit der Demo ausprobiert.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.1
- 7.2

## Schritt 1: Die Suche als Funktion

Reiter: minimum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einem Codeblock. Eine Demo gibt es hier nicht.
- Der Codeblock zeigt `findMin` mit der lokalen Variable `minIndex`, einer Schleife ab `pos + 1` und `return minIndex`.
- Eine Liste nennt Parameter, lokale Variable und Rückgabe. `minIndex` gehört der Funktion und ist in `main` nicht sichtbar.
- Die Funktion liest das Array und ändert es nicht. Dass sie eine Kopie bekommt, stört das Ergebnis nicht.
- Am Ende „Teste dich“ mit zwei Fragen: `findMin(a, 0)` liefert 4, dort steht die 3. `findMin(a, 5)` liefert 9: Ab dem Index 5 stehen 25, 71, 14, 60 und 9, der kleinste Wert ist die 9 beim Index 9. Die 3 beim Index 4 liegt vor `pos`.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.1
- 3.4

## Schritt 2: Der Tausch als Funktion

Reiter: tausch

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und zwei Codeblöcken. Eine Demo gibt es hier nicht.
- Der erste Codeblock zeigt `swap` mit zwei Indizes `i` und `j`. Die Funktion gibt ihre geänderte Kopie zurück.
- Unter „Eine Runde mit zwei Aufrufen“ zeigt der zweite Codeblock eine Runde: `minIndex := findMin(a, pos)`, dann `if minIndex != pos { a = swap(a, pos, minIndex) }`.
- Am Ende „Teste dich“ mit zwei Fragen: Bubble Sort tauscht Nachbarn und kommt mit einem Index aus, Selection Sort tauscht das Element beim Index `pos` mit einem beliebigen Element dahinter und braucht zwei Indizes. Steht in Runde 1 nur `swap(a, pos, minIndex)` ohne `a =`, bleibt das Array in `main` `[42 7 19 88 3 25 71 14 60 9]`. Go übersetzt das Programm und meldet nichts.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.2

## Schritt 3: Runde für Runde

Reiter: runden

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wie viele Elemente kopiert das ganze Sortieren?“. Die Demo zeigt 25 Zeilen auf dunklem Grund: `findMin` in den Zeilen 1 bis 9, `swap` in den Zeilen 11 bis 14 und `main` in den Zeilen 16 bis 25. Die Zeile, die zuletzt lief, ist hell unterlegt.
- Darunter stehen drei Knöpfe „nächste Anweisung“, „eine Anweisung zurück“ und „von vorn“, Rahmen mit Variablen, die Ausgabe und ein Kasten mit einem Satz.
- Für jeden laufenden Aufruf zeichnet die Demo einen Rahmen mit seinen Variablen. Im Rahmen von `findMin` und von `swap` steht eine eigene Kopie des Arrays. Der Rahmen einer beendeten Funktion ist gestrichelt.
- Farben: Gelb unterlegt ist eine Variable, die neu ist oder gerade einen neuen Wert bekommen hat. Grün markiert ist das gefundene kleinste Element oder das getauschte Paar.
- Ein Schritt der Demo ist ein Aufruf von `findMin`, die Prüfung `minIndex != pos` ohne Tausch, ein Aufruf von `swap` oder die Zuweisung der Rückgabe von `swap`. Die Demo hat 27 Schritte und zeigt alle neun Runden.
- Der Satz unter der Demo zählt die kopierten Elemente: 10 für jeden Aufruf von `findMin`, 10 für jeden Aufruf von `swap` und 10 für jede Zuweisung der Rückgabe.
- Die neun Runden: Runde 1 tauscht 42 und 3. Runde 2 tauscht nicht, die 7 steht richtig. Runde 3 tauscht 19 und 9. Runde 4 tauscht 88 und 14. Runde 5 tauscht 42 und 19. Runde 6 tauscht nicht, die 25 steht richtig. Runde 7 tauscht 71 und 42. Runde 8 tauscht 88 und 60. Runde 9 tauscht 88 und 71.
- Am Ende: 9 Aufrufe von `findMin`, 7 Aufrufe von `swap`, 230 kopierte Elemente. Die Ausgabe ist `[3 7 9 14 19 25 42 60 71 88]`.
- Die Demo zeigt die Suche in `findMin` nicht Vergleich für Vergleich. Das zeigt Schritt 2 der Programmierübung zu Kapitel 6.
- Nach der Demo „Jeder Aufruf kopiert“: `findMin(a, pos)` kopiert zehn Elemente, `a = swap(a, pos, minIndex)` zehn hin und zehn zurück. In Runde 2 und 6 ruft das Programm `swap` nicht auf.
- Unter „Die Bilanz“ steht: 45 Vergleiche, 7 Tausche, 9 · 10 + 7 · 20 = 230 kopierte Elemente. Bubble Sort mit `isGreater` und `swap` kopiert 910 Elemente, weil es seine Funktionen viel öfter aufruft. Ein Link führt zum Exkurs „Das Kopier-Problem“.
- Hinter der Demo „Teste dich“ mit zwei Fragen: Für ein Array mit 20 Elementen, 19 Runden und zwölf Tauschen kopieren die Aufrufe 19 · 20 + 12 · 40 = 860 Elemente. In Runde 3 liefert `findMin(a, 2)` den Wert 9, `swap(a, 2, 9)` tauscht die 19 mit der 9, das Array lautet danach `[3 7 9 88 42 25 71 14 60 19]`.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Array und das Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.2
- 7.1

## Schritt 4: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort sieht der Student das Programm und seine Ausgabe und einen Satz, wie er die Lektion im Editorlotsen öffnet.
- Ein Programm: „Selection Sort mit Funktionen“. Es ist das ganze Programm mit `package main`, `import "fmt"`, den zwei Funktionen und `main` mit der äußeren Schleife. Die Ausgabe: `Start: [42 7 19 88 3 25 71 14 60 9]`, neun Zeilen „Nach Runde 1“ bis „Nach Runde 9“ und `Sortiert: [3 7 9 14 19 25 42 60 71 88]`.
- Die Zeilen nach den Runden: Runde 1 `[3 7 19 88 42 25 71 14 60 9]`, Runde 2 gleich, Runde 3 `[3 7 9 88 42 25 71 14 60 19]`, Runde 4 `[3 7 9 14 42 25 71 88 60 19]`, Runde 5 `[3 7 9 14 19 25 71 88 60 42]`, Runde 6 gleich, Runde 7 `[3 7 9 14 19 25 42 88 60 71]`, Runde 8 `[3 7 9 14 19 25 42 60 88 71]`, Runde 9 `[3 7 9 14 19 25 42 60 71 88]`.
- Unter „Zum Weiterdenken“ stehen drei Aufgaben ohne Lösung: eine Funktion `findMax` schreiben und absteigend sortieren, die Zeile `if minIndex != pos {` und ihre schließende Klammer weglassen, `findMin` mit zwei Rückgabewerten schreiben.
- Zur zweiten Aufgabe: Ohne die Bedingung sortiert das Programm weiter richtig. Es ruft `swap` dann neunmal auf, auch wenn ein Element mit sich selbst getauscht wird, und kopiert 9 · 10 + 9 · 20 = 270 Elemente.
- Fragt der Student nach einer Lösung, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Der Stand der Demo sagt, welches Programm gewählt ist, ob der Student es geändert hat und was der letzte Lauf ausgegeben oder gemeldet hat. Die Programmzeilen sind das Programm im Editor.
- Am Ende des Schritts steht „Nächste Schritte“:
  - Ohne Kopien: „Selection Sort mit Zeigern“, baut auf der Lektion „Zeiger in Go“ auf.
  - Die Kopien gezählt: Exkurs „Das Kopier-Problem“.
  - Das andere Verfahren: „Bubble Sort mit Funktionen“.
  - Quiz: „Funktionen, Zeiger und Rekursion“.

### Handgriffe

- Das Programm ansehen.
- Im Editor schreiben, „Ausführen“, „Stopp“ oder „Programm zurücksetzen“ wählen, wenn der Editorlotse die Lektion ausliefert.

### Abschnitte des Kurstexts

- 7.1
- 7.2

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Tabelle mit sechs Zeilen: Abschnitt 3.4, 5.3.2, 5.5.3.2, 6.1, 7.1 und 7.2, jeweils mit den gedruckten Seiten und einem Satz, was das Programm daraus verwendet.
- Unter der Tabelle steht: Die Fragen in „Wo wir stehen“ und „Teste dich“ sind eigene Beispiele. Auch die Gründe unter „Warum Funktionen im Sortierprogramm?“ ergänzt die Übung.
- Unter „Selection Sort im Kurstext“ steht: Selection Sort kommt im Kurstext nicht vor. Die Funktion swap folgt dem Muster von negToZeroValue in Listing 7.1.
- Unter „Was über den Kurstext hinausgeht“ steht: Die Rechnung mit 230 und 910 kopierten Elementen ergänzt die Übung. Die Variable heißt minIndex, weil es in Go seit Version 1.21 eine eingebaute Funktion min gibt.

### Handgriffe

- Mit den Reitern oben oder mit „Zurück zu Schritt 4“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.1
- 7.2
