# Programmierübung: Bubble Sort mit Zeigern

Die Seite ist eine Programmierübung. Sie stellt die Funktionen `isGreater` und `swap` aus der Übung „Bubble Sort mit Funktionen“ auf Zeiger um. Die Funktionen bekommen die Adresse des Arrays, das Programm kopiert kein Element mehr. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 7 des Kurstexts, Abschnitt 7.3 und 7.4, Seiten 171–180.

Die Seite hat sieben Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 4 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das Array ist `a := [10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`. Sortiert lautet es `[3 7 9 14 19 25 42 60 71 88]`.
- Das Verfahren ändert sich nicht: 45 Vergleiche, 23 Tausche.
- `swap(pa *[10]int, i int)` tauscht in dem Array, auf das `pa` zeigt, die Nachbarn an den Indizes `i` und `i+1`. Die Funktion hat keine Rückgabe. Der Aufruf lautet `swap(&a, i)`.
- `isGreater(pa *[10]int, i int) bool` liefert `pa[i] > pa[i+1]`. Der Aufruf lautet `isGreater(&a, i)`.
- `pa *[10]int` ist ein Zeiger auf ein Array vom Typ `[10]int`. `&a` liefert die Adresse von `a`, `&` heißt Adressoperator.
- `pa[i]` ist die Kurzschreibweise für `(*pa)[i]`. Das steht in Hinweis 7.4 des Kurstexts. Ohne Klammern wäre `*pa[i]` falsch: Go meldet `invalid operation: cannot indirect pa[i] (variable of type int)`.
- Eine Funktion, die eine Variable außerhalb ihres Rumpfs ändert, hat einen Seiteneffekt. Das steht in Abschnitt 7.4.1.
- Auch ein Zeiger wird als Kopie übergeben, Go kennt nur call-by-value. Kopiert wird eine Adresse und kein Element.
- Unter den Rahmen der zwei Demos steht der „Hauptspeicher“ als Modell: je Variable ein Block mit ihren Zellen, ihrem Typ und ihrem Inhalt. Ein Block mit violettem Rand ist ein Zeiger, in ihm steht die Zahl 100, die Adresse des Arrays. Die Adressen sind erfunden, ein echtes Programm bekommt bei jedem Start andere. Ein `int` und ein Zeiger belegen im Modell je 8 Zellen. Endet eine Funktion, verschwinden die Blöcke ihrer Variablen.
- Die Blöcke in Schritt 1: `a` in den Zellen 100 bis 179, `pa` von `swap` in den Zellen 180 bis 187 mit dem Inhalt 100, der Parameter `i` in den Zellen 188 bis 195.
- Die Blöcke in Schritt 3: `a` in den Zellen 100 bis 179, `i` von `main` ab 180. `pa` von `isGreater` oder `swap` in den Zellen 188 bis 195 mit dem Inhalt 100, der Parameter `i` ab 196.
- Die Lektion „Zeiger in Go“ zeigt das Muster an `verdopple(p *int)` und an `kulanz(pa *[6]int)` mit dem Aufruf `kulanz(&punkte)`.
- Die Funktionen `isGreater` und `swap` stehen nicht im Kurstext. Im Kurstext führt Listing 7.2 den Zeiger als Parameter mit `negToZeroPointer` ein, den Seiteneffekt zeigt Abschnitt 7.4.1 an `incr`.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Auf der Seite läuft kein Go. Die Demos stellen im Browser nach, was das Programm tut. Ausführen und ändern lässt sich das Programm nur in Schritt 4, „Selbst ausprobieren“, wenn der Editorlotse die Lektion ausliefert.
- Schritt 1 bis 3 enden mit einem blauen Kasten „Teste dich“ mit zwei oder drei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt. In Schritt 1 und 3 steht der Kasten hinter der Demo.
- Zu den Aufgaben unter „Zum Weiterdenken“ gibt es auf der Seite keine Lösung. Fragt der Student danach, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung die Programmierübung „Bubble Sort mit Funktionen“ und die Lektion „Zeiger in Go“ voraussetzt. Die Zeilen der Fragen stehen jeweils im Rumpf von `main`.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Warum `main` in „Bubble Sort mit Funktionen“ `a = swap(a, i)` schreibt: `swap` tauscht in einer Kopie, erst die Zuweisung kopiert die Rückgabe nach `main`. Ohne `a =` bleibt das Array unsortiert, und Go meldet nichts. Link auf Schritt 2 der Programmierübung „Bubble Sort mit Funktionen“.
  - `x := 21`, `p := &x`, `*p = *p * 2`, `fmt.Println(x)`: Ausgabe `42`. `*p` ist die Variable, auf die `p` zeigt. Link auf Schritt 2 der Lektion „Zeiger in Go“.
  - `kulanz(pa *[6]int)` hebt jede Punktzahl unter 10 auf 10. `punkte := [6]int{18, 25, 9, 30, 22, 14}`, `kulanz(&punkte)`, `fmt.Println(punkte)`: Ausgabe `[18 25 10 30 22 14]`. Der Aufruf kopiert kein Element. Link auf Schritt 4 der Lektion „Zeiger in Go“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 7.2
- 7.3
- 7.4

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und den zwei Funktionen des Programms mit Kopien. Eine Demo gibt es hier nicht.
- Eine Liste nennt, was am Programm mit Kopien stört: der Umweg über `a = swap(a, i)` und die 910 kopierten Elemente.
- Unter „Womit das Programm auskommt“ stehen Links auf die Lektion „Zeiger in Go“, Schritt 1 zu Adresse und Zeiger-Typ, Schritt 3 mit `verdopple` und Schritt 4 mit `kulanz` und dem Parameter `pa *[6]int`, und auf den Exkurs „Das Kopier-Problem“.
- Vor „Die vier Schritte“ ein Block „Warum Zeiger im Sortierprogramm?“ mit drei Punkten: große Arrays, die Zahl der kopierten Elemente wächst schneller als das Array, ein Zeiger bleibt gleich groß; so sortiert auch der Kurstext, in Kapitel 8 bekommt `bubblesort` einen Zeiger auf ein Array von Verbünden; ein Muster für die folgenden Übungen, auch Insertion Sort und Quicksort bekommen einen Zeiger auf das Array.
- Unter „Die vier Schritte“ steht, dass in Schritt 1 und 3 zuerst mit der Demo ausprobiert wird. Eine Liste sagt, was die Schritte 1 bis 4 zeigen. Ein letzter Punkt sagt, dass der Reiter „Bezug zum Kurstext“ nicht als Schritt zählt.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- Den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren. Die erste Demo steht in Schritt 1.

### Abschnitte des Kurstexts

- 7.3
- 7.2

## Schritt 1: swap mit einem Zeiger

Reiter: tausch

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: wo tauscht swap die zwei Elemente?“ mit einer kurzen Einleitung: Die Demo führt einen einzigen Aufruf `swap(&a, 0)` aus. Ein zweiter Absatz stellt den Hauptspeicher als Modell vor und sagt, dass die Adressen erfunden sind.
- Die Demo zeigt neun Zeilen als nummerierte Liste auf dunklem Grund: `swap` in den Zeilen 1 bis 3 und `main` in den Zeilen 5 bis 9 mit dem Array, dem Aufruf `swap(&a, 0)` und `fmt.Println(a)`.
- Darunter stehen drei Knöpfe „nächste Anweisung“, „eine Anweisung zurück“ und „von vorn“, Rahmen mit Variablen, der Hauptspeicher mit Blöcken, die Ausgabe und ein Kasten mit einem Satz.
- Die Demo hat 5 Schritte: `main` legt das Array an. `main` ruft `swap(&a, 0)` auf, `pa` bekommt die Adresse von `a`, `i` bekommt 0. Die Tupel-Zuweisung tauscht `a[0]` und `a[1]` im Array von `main`. Die Funktion endet ohne Rückgabe. `fmt.Println` gibt `[7 42 19 88 3 25 71 14 60 9]` aus. Kopiert wird kein Element.
- Im Rahmen von `swap` steht kein Array. Dort steht `pa` mit dem Wert „Adresse von a“ und `i`. Im Hauptspeicher steht für `pa` die Zahl 100.
- Nach der Demo unter „Die Funktion“: ein Codeblock mit `swap` und dem Parameter `pa *[10]int`. Eine Liste nennt die vier Änderungen: Parameter, Rumpf mit `pa[i]`, keine Rückgabe, Aufruf `swap(&a, i)`. Die Funktion wirkt durch einen Seiteneffekt.
- Der Teil „Was im Hauptspeicher steht“: `a` belegt 80 Zellen von 100 bis 179, `pa` 8 Zellen von 180 bis 187 mit der Zahl 100. Für ein Array mit einer Million Elementen wären es auch 8 Zellen. Ein Link führt zur Lektion „Speichermodell: Zeiger“.
- Ein gelber Kasten sagt: Auch der Zeiger wird kopiert, Go kennt nur call-by-value.
- Hinter der Demo der blaue Kasten „Teste dich“ mit drei Fragen: Der Aufrufer sieht die Wirkung an seinem Array, `a[0]` und `a[1]` haben den Platz getauscht. Nach zwei Aufrufen `swap(&a, 0)` gibt `fmt.Println(a[0], a[1])` `42 7` aus. Wer `&` vergisst und `swap(a, 0)` schreibt, bekommt die Meldung `cannot use a (variable of type [10]int) as *[10]int value in argument to swap`.
- Die Demo stand früher im Exkurs „Das Kopier-Problem“, dort mit `swap(&a, 0, 1)` und drei Parametern. Hier hat `swap` die Signatur der Übung mit einem Index.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Array und das Programm der Demo lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.3
- 7.4.1
- 7.4

## Schritt 2: isGreater mit einem Zeiger

Reiter: vergleich

### Aufbau der Darstellung

- Der Text sagt: `isGreater` ändert das Array nicht. Das Programm mit der Kopie liefert das richtige Ergebnis, kopiert aber bei 45 Vergleichen 450 Elemente. Für den Zeiger sprechen der Aufwand und die Einheitlichkeit.
- Ein Codeblock zeigt `isGreater` mit dem Parameter `pa *[10]int`.
- Unter „Die zwei Programme im Vergleich“ stellt eine Tabelle sie gegenüber: Aufruf `isGreater(a, i)` mit 450 kopierten Elementen, Aufruf `isGreater(&a, i)` mit keinem.
- Ein gelber Kasten sagt: Am Aufruf `isGreater(&a, i)` sieht man nicht, ob die Funktion das Array ändert.
- Die Abwägung steht nicht im Kurstext.
- Am Ende der blaue Kasten „Teste dich“ mit zwei Fragen: `isGreater` braucht keinen Zeiger, damit das Programm richtig sortiert, der Zeiger spart nur die Kopie. `fmt.Println(isGreater(&a, 0), isGreater(&a, 2))` gibt `true false` aus.
- Eine Demo gibt es hier nicht.

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren. Die Codeblöcke sind fest.

### Abschnitte des Kurstexts

- 7.3
- 7.2

## Schritt 3: Ein Durchgang

Reiter: durchgang

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: wie viele Elemente kopiert der erste Durchgang jetzt?“ mit einer kurzen Einleitung.
- Die Demo zeigt 17 Zeilen: `isGreater` in den Zeilen 1 bis 3, `swap` in den Zeilen 5 bis 7 und `main` mit einer Schleife für einen Durchgang in den Zeilen 9 bis 17.
- Darunter stehen drei Knöpfe „nächste Anweisung“, „eine Anweisung zurück“ und „von vorn“, Rahmen mit Variablen, der Hauptspeicher mit Blöcken, die Ausgabe und ein Kasten mit einem Satz.
- Im Rahmen von `isGreater` und von `swap` steht kein Array. Dort steht der Zeiger `pa` mit dem Wert „Adresse von a“. Es gibt nur ein Array, im Rahmen von `main`.
- Grün markiert sind im Array von `main` die zwei Elemente, die der letzte Aufruf gelesen oder getauscht hat.
- Ein Schritt der Demo ist ein Aufruf von `isGreater` oder ein Aufruf von `swap`. Die Demo hat 19 Schritte.
- Der erste Durchgang: 9 Vergleiche, 8 Tausche, kein kopiertes Element. Die Ausgabe am Ende ist `[7 19 42 3 25 71 14 60 9 88]`.
- Nach der Demo „Was die Demo zeigt“ und „Was im Hauptspeicher steht“.
- Hinter der Demo der blaue Kasten „Teste dich“ mit drei Fragen: Während `swap` läuft, gibt es ein Array. In den Zellen von `pa` steht im Modell die Zahl 100, und sie ändert sich nicht. Der erste Durchgang kopiert kein Element, im Programm mit Kopien waren es 250.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Array und das Programm der Demo lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.3
- 7.4.1

## Schritt 4: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Der Reiter hieß früher „Das ganze Programm“ und „Selbst ausprobieren“. Die alte Adresse `#programm` führt hierher.
- Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort sieht der Student das Programm und seine Ausgabe und einen Satz, wie er die Lektion im Editorlotsen öffnet.
- Ein Programm: „Bubble Sort mit Zeigern“ mit den zwei Funktionen und `main` mit zwei Schleifen. In der inneren Schleife steht `if isGreater(&a, i) { swap(&a, i) }`. Die Ausgabe ist die gleiche wie im Programm mit Kopien: `Start:`, neun Zeilen „Nach Durchgang 1“ bis „Nach Durchgang 9“ und `Sortiert: [3 7 9 14 19 25 42 60 71 88]`.
- Eine Tabelle „Die Bilanz“ vergleicht drei Programme: Kapitel 6 mit allem in `main`, Funktionen mit Wertübergabe, Funktionen mit Zeigern. Alle haben 45 Vergleiche und 23 Tausche. Kopierte Elemente: 0, 910 und 0.
- Unter „Zum Weiterdenken“ stehen drei Aufgaben ohne Lösung: die lange Form `(*pa)[i]` schreiben, eine Funktion `sortiere(pa *[10]int)` schreiben, die Ausgabe von `fmt.Println(&a)` vorhersagen. Die Antwort auf die dritte steht im Kurstext in Abschnitt 7.4: `fmt.Println` gibt für die Adresse eines Arrays das Zeichen `&` und dahinter das Array aus. Der Aufruf zur zweiten lautet `sortiere(&a)`.
- Der Stand der Demo sagt, ob der Student das Programm geändert hat und was der letzte Lauf ausgegeben oder gemeldet hat. Die Programmzeilen sind das Programm im Editor.
- Am Ende des Schritts steht „Nächste Schritte“:
  - Der Zeiger im Speicher: die Lektion „Speichermodell: Zeiger“.
  - Die nächste Stufe: nach der Lektion „Rekursion in Go“ die Programmierübung „Bubble Sort rekursiv“.
  - Das andere Verfahren: „Selection Sort mit Zeigern“.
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

- Zu sehen ist eine Tabelle mit sechs Zeilen: Abschnitt 5.3.2, 7.2, 7.3, 7.4 mit Hinweis 7.4, 7.4.1 und 8.4.2, jeweils mit den gedruckten Seiten und einem Satz, was das Programm daraus verwendet.
- Unter der Tabelle steht: Die Fragen in „Wo wir stehen“ und „Teste dich“ sind eigene Beispiele. Unter „Warum Zeiger im Sortierprogramm?“ stammt aus dem Kurstext, dass `bubblesort` in Listing 8.2 einen Zeiger auf das Array bekommt (8.4.2, Seiten 225–226). Die übrigen Gründe ergänzt die Übung.
- Unter „Was im Kurstext anders ist“ steht: Listing 7.2 führt den Zeiger als Parameter mit `negToZeroPointer` ein, den Seiteneffekt zeigt `incr`. Die Funktionen `isGreater` und `swap` und die Abwägung zwischen Kopie und Zeiger für eine Funktion, die nur liest, stehen nicht im Kurstext.
- Unter „Was über den Kurstext hinausgeht“ steht: Der Hauptspeicher mit Blöcken ist ein Modell dieser Übung, die Adressen sind erfunden.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3
- 7.4
- 8.4.2
