# Programmierübung: Bubble Sort mit Funktionen

Die Seite ist eine Programmierübung. Sie zerlegt das Sortierprogramm mit Bubble Sort aus Kapitel 6 in Funktionen: Der Vergleich wird zur Funktion `isGreater`, der Tausch zur Funktion `swap`. Beide bekommen das Array als Kopie, deshalb muss `swap` ihre geänderte Kopie zurückgeben. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 7 des Kurstexts, Abschnitt 7.1 und 7.2, Seiten 163–170.

Die Seite hat sieben Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 4 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das Array ist `a := [10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`. Sortiert lautet es `[3 7 9 14 19 25 42 60 71 88]`.
- Bubble Sort vergleicht in einem Durchgang jedes Paar von Nachbarn und tauscht, wenn das linke Element größer ist. Nach einem Durchgang steht das größte Element am Ende. Für zehn Elemente braucht es neun Durchgänge.
- Das Verfahren ändert sich in dieser Übung nicht. Das Programm vergleicht 45-mal und tauscht 23-mal, wie das Programm aus Kapitel 6.
- `isGreater(a [10]int, i int) bool` liefert `a[i] > a[i+1]`.
- `swap(a [10]int, i int) [10]int` tauscht in ihrer Kopie die Nachbarn an den Indizes `i` und `i+1` und gibt die Kopie zurück. Der Aufrufer schreibt `a = swap(a, i)`. `swap` hat nur einen Index als Parameter, weil Bubble Sort immer zwei Nachbarn tauscht.
- In Go bekommt eine Funktion von jedem Argument eine Kopie, das heißt call-by-value oder Wertübergabe. Zeiger kommen auf dieser Seite nicht vor, sie stehen in der Lektion „Zeiger in Go“ und in der Programmierübung „Bubble Sort mit Zeigern“.
- Die Kopien gezählt: Ein Aufruf von `isGreater` kopiert 10 Elemente. `a = swap(a, i)` kopiert 20, zehn in den Parameter und zehn mit der Zuweisung zurück. Das ganze Programm kopiert 45 · 10 + 23 · 20 = 910 Elemente.
- Die Lektion „Funktionen in Go“ zeigt das gleiche Muster an `kulanz(a [6]int) [6]int` mit `punkte = kulanz(punkte)`.
- Die Funktionen `isGreater` und `swap` stehen nicht im Kurstext. Im Kurstext zeigt Listing 7.1 die Wertübergabe an `negToZeroValue`. Bubblesort steht im Kurstext in Abschnitt 8.4.2, dort mit einem Array von Verbunden.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Einen „Hauptspeicher“ mit Zellen und Adressen zeigt diese Seite nicht. Die Demo zeichnet für jeden laufenden Aufruf einen Rahmen mit seinen Variablen.
- Auf der Seite läuft kein Go. Die Demo stellt im Browser nach, was das Programm tut. Ausführen und ändern lässt sich das Programm nur in Schritt 4, „Selbst ausprobieren“, wenn der Editorlotse die Lektion ausliefert.
- Schritt 1 bis 3 enden mit einem blauen Kasten „Teste dich“ mit drei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt. In Schritt 3 steht der Kasten hinter der Demo.
- Zu den Aufgaben unter „Zum Weiterdenken“ gibt es auf der Seite keine Lösung. Fragt der Student danach, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung die Programmierübung zu Bubble Sort aus Kapitel 6 und die Lektion „Funktionen in Go“ voraussetzt.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Der Handgriff von Bubble Sort und die Zahl der Vergleiche für zehn Elemente: zwei Nachbarn vergleichen und tauschen, wenn der linke größer ist, 9 + 8 + … + 1 = 45 Vergleiche. Link auf Schritt 4 der Programmierübung „Sortieren mit Bubble Sort“.
  - `func bestanden(p int) bool { return p >= 15 }` und `fmt.Println(bestanden(18), bestanden(9))`: Ausgabe `true false`. Link auf Schritt 3 der Lektion „Funktionen in Go“.
  - `kulanz(a [6]int) [6]int` hebt jede Punktzahl unter 10 auf 10. `punkte := [6]int{18, 25, 9, 30, 22, 14}`, `kulanz(punkte)` ohne Zuweisung, `fmt.Println(punkte)`: Ausgabe `[18 25 9 30 22 14]`. Die Funktion ändert nur ihre Kopie, die Rückgabe geht verloren. Link auf Schritt 6 der Lektion „Funktionen in Go“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 7.1
- 7.2
- 8.4.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und dem Kern des Programms aus Kapitel 6: zwei Schleifen, ein Vergleich, ein Tausch. Eine Demo gibt es hier nicht.
- Eine Liste nennt die zwei Teile, die in Funktionen wandern.
- Der Text sagt: Jede der zwei Funktionen bekommt eine Kopie des Arrays, `swap` muss deshalb ihre geänderte Kopie zurückgeben.
- Unter „Womit das Programm auskommt“ stehen Links auf die Programmierübung „Sortieren mit Bubble Sort“ in Kapitel 6 und auf die Lektion „Funktionen in Go“, Schritt 2 und 3 zu Parameter und Rückgabe und Schritt 6 zur Kopie mit `kulanz`. Zeiger braucht das Programm noch nicht.
- Vor „Die vier Schritte“ ein Block „Warum Funktionen im Sortierprogramm?“ mit drei Punkten: einen Teil austauschen, für absteigendes Sortieren ändert sich nur der Vergleich in `isGreater`; einzeln prüfen, `isGreater` und `swap` lassen sich mit einem einzigen Paar prüfen und Fehler eingrenzen; den Anlass für Zeiger sehen, erst die Funktionen machen die Kopien sichtbar, die nächste Übung beseitigt sie mit Zeigern.
- Unter „Die vier Schritte“ steht, dass der Student in Schritt 3 den Ablauf zuerst in der Demo ausprobiert. Danach erklärt der Text, und „Teste dich“ fragt den Inhalt ab. Eine Liste sagt, was die Schritte 1 bis 4 zeigen. Ein letzter Punkt sagt, dass der Reiter „Bezug zum Kurstext“ nicht als Schritt zählt.
- Ein gelber Kasten sagt: Die Funktionen machen das Programm lesbarer und nicht schneller.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- Den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren. Die Demo steht in Schritt 3.

### Abschnitte des Kurstexts

- 7.1
- 7.2
- 8.4.2

## Schritt 1: Der Vergleich als Funktion

Reiter: vergleich

### Aufbau der Darstellung

- Ein Codeblock zeigt `isGreater`. Eine Liste nennt Parameter, Rückgabe und Signatur: Parameter-Typen `[10]int` und `int`, Rückgabe-Typ `bool`.
- Der Teil „Der Aufruf als Bedingung“: Ein Funktionsaufruf mit einer Rückgabe ist ein Ausdruck und darf als Bedingung stehen: `if isGreater(a, i)`.
- Der Teil „Die Länge gehört zum Typ“: Die Funktion nimmt nur Arrays vom Typ `[10]int` an.
- Am Ende der blaue Kasten „Teste dich“ mit drei Fragen: Der Ausdruck `a[i] > a[i+1]` hat den Typ `bool`. `fmt.Println(isGreater(a, 0), isGreater(a, 2))` gibt `true false` aus, weil 42 > 7 erfüllt ist und 19 > 88 nicht. Für `var b [12]int` übersetzt Go `isGreater(b, 0)` nicht und meldet `cannot use b (variable of type [12]int) as [10]int value in argument to isGreater`.
- Eine Demo gibt es hier nicht.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 7.1
- 3.4

## Schritt 2: Der Tausch als Funktion

Reiter: tausch

### Aufbau der Darstellung

- Ein Codeblock zeigt `swap` mit der Rückgabe `[10]int`. Unter „Der Aufruf mit Zuweisung“ zeigt ein zweiter den Aufruf `a = swap(a, i)` in der if-Anweisung.
- Der Teil „Wenn die Zuweisung fehlt“: Fehlt `a =` vor dem Aufruf, übersetzt Go das Programm trotzdem, und es gibt am Ende das unsortierte Array aus. Jeder Aufruf tauscht in einer Kopie, und die Rückgabe geht verloren.
- Ein gelber Kasten verweist auf `kulanz` in der Lektion „Funktionen in Go“: `punkte = kulanz(punkte)`.
- Am Ende der blaue Kasten „Teste dich“ mit drei Fragen: Nach `swap(a, 0)` ohne Zuweisung gibt `fmt.Println(a[0], a[1])` `42 7` aus. Nach `a = swap(a, 0)` und `a = swap(a, 1)` gibt `fmt.Println(a[0], a[1], a[2])` `7 19 42` aus. Die Anweisung `a = swap(a, i)` kopiert 20 Elemente.
- Eine Demo gibt es hier nicht.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 7.2

## Schritt 3: Ein Durchgang

Reiter: durchgang

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: wie viele Elemente kopiert der erste Durchgang?“ mit einer kurzen Einleitung: Die Demo führt den ersten Durchgang mit den zwei Funktionen aus.
- Die Demo zeigt 18 Zeilen als nummerierte Liste auf dunklem Grund: `isGreater` in den Zeilen 1 bis 3, `swap` in den Zeilen 5 bis 8 und `main` mit einer Schleife `for i := 0; i < len(a)-1; i++` in den Zeilen 10 bis 18. Das ist ein einziger Durchgang. Die Zeile, die zuletzt lief, ist hell unterlegt.
- Darunter stehen drei Knöpfe „nächste Anweisung“, „eine Anweisung zurück“ und „von vorn“, Rahmen mit Variablen, die Ausgabe und ein Kasten mit einem Satz.
- Für jeden laufenden Aufruf zeichnet die Demo einen Rahmen mit seinen Variablen. Im Rahmen von `isGreater` und von `swap` steht eine eigene Kopie des Arrays. Grün markiert sind die zwei Elemente des Paars.
- Ein Schritt der Demo ist ein Aufruf von `isGreater`, ein Aufruf von `swap` oder die Zuweisung der Rückgabe von `swap`. Die Demo hat 27 Schritte.
- Der Satz unter der Demo zählt die kopierten Elemente: 10 für jeden Aufruf von `isGreater`, 10 für jeden Aufruf von `swap` und 10 für jede Zuweisung der Rückgabe.
- Der erste Durchgang: 9 Vergleiche, 8 Tausche, 9 · 10 + 8 · 20 = 250 kopierte Elemente. Nicht getauscht wird nur das Paar 42 und 88. Die Ausgabe am Ende ist `[7 19 42 3 25 71 14 60 9 88]`.
- Nach der Demo „Was die Demo zeigt“ und „Was die Kopien kosten“ mit einer Liste der drei Kopien.
- Hinter der Demo der blaue Kasten „Teste dich“ mit drei Fragen: Während `swap` läuft, gibt es zwei Arrays mit zehn Elementen. Der erste Durchgang tauscht nur das Paar 42 und 88 nicht. Bei einem Array mit 1000 Elementen kopiert ein einziger Tausch mit `a = swap(a, i)` 2000 Elemente.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Array und das Programm der Demo lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.2
- 7.1

## Schritt 4: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Der Reiter hieß früher „Das ganze Programm“ und „Selbst ausprobieren“. Die alte Adresse `#programm` führt hierher.
- Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort sieht der Student das Programm und seine Ausgabe und einen Satz, wie er die Lektion im Editorlotsen öffnet.
- Zwei Programme:
  - „Bubble Sort mit Funktionen“: das ganze Programm mit `isGreater`, `swap` und `main` mit zwei Schleifen. Die Laufvariable der äußeren Schleife heißt `durchgang`. Die Ausgabe: `Start: [42 7 19 88 3 25 71 14 60 9]`, neun Zeilen „Nach Durchgang 1“ bis „Nach Durchgang 9“ und `Sortiert: [3 7 9 14 19 25 42 60 71 88]`. Nach Durchgang 7 ist das Array sortiert, die Durchgänge 8 und 9 tauschen nichts mehr.
  - „Ohne die Zuweisung“: das gleiche Programm, aber mit `swap(a, i)` ohne `a =` und ohne die Ausgabe je Durchgang. Die Ausgabe: `Start: [42 7 19 88 3 25 71 14 60 9]` und `Sortiert: [42 7 19 88 3 25 71 14 60 9]`. Das Array bleibt unsortiert, Go meldet nichts.
- Unter „Die Bilanz“ steht: 45 Vergleiche, 23 Tausche, 45 · 10 + 23 · 20 = 910 kopierte Elemente.
- Unter „Zum Weiterdenken“ stehen drei Aufgaben ohne Lösung: eine Funktion `isSorted(a [10]int) bool` schreiben, einen ganzen Durchgang in eine Funktion auslagern, das Programm absteigend sortieren lassen. Für das Auslagern gilt: Die Funktion braucht das Array und die Zahl der Vergleiche und muss das Array zurückgeben. Für absteigend genügt eine Änderung in `isGreater`.
- Der Stand der Demo sagt, welches Programm gewählt ist, ob der Student es geändert hat und was der letzte Lauf ausgegeben oder gemeldet hat. Die Programmzeilen sind das Programm im Editor.
- Am Ende des Schritts steht „Nächste Schritte“:
  - Die Kopien gezählt: der Exkurs „Das Kopier-Problem“.
  - Ohne Kopien: die Lektion „Zeiger in Go“ und die Programmierübung „Bubble Sort mit Zeigern“.
  - Das andere Verfahren: „Selection Sort mit Funktionen“.
  - Quiz: „Funktionen, Zeiger und Rekursion“.

### Handgriffe

- Ein Programm wählen und ansehen.
- Im Editor schreiben, „Ausführen“, „Stopp“ oder „Programm zurücksetzen“ wählen, wenn der Editorlotse die Lektion ausliefert.

### Abschnitte des Kurstexts

- 7.2
- 7.1

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Tabelle mit sieben Zeilen: Abschnitt 3.4, 4.5, 5.3.2, 6.1, 7.1, 7.2 und 8.4.2, jeweils mit den gedruckten Seiten und einem Satz, was das Programm daraus verwendet.
- Unter der Tabelle steht: Die Fragen in „Wo wir stehen“ und „Teste dich“ sind eigene Beispiele. Auch die Gründe unter „Warum Funktionen im Sortierprogramm?“ ergänzt die Übung.
- Unter „Was im Kurstext anders ist“ steht: Listing 7.1 zeigt die Wertübergabe an `negToZeroValue`. Die Zerlegung in `isGreater` und `swap` kommt im Kurstext nicht vor.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.1
- 7.2
- 8.4.2
