# Das Kopier-Problem: Arrays als Argument

Die Seite ist ein Exkurs. Sie rechnet an einer Funktion `swap` aus, wie viele Elemente ein Programm kopiert, wenn es ein Array als Wert an eine Funktion übergibt. Am Ende kündigt sie den Ausweg mit einem Zeiger an. Sie steht zwischen der Lektion „Funktionen in Go“ und der Lektion „Zeiger in Go“ und gehört zu Kapitel 7 des Kurstexts, Abschnitt 7.2 und 7.3, Seiten 169–172.

Die Seite hat sieben Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 4 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben. Seit 2026-12-26 ist der frühere Schritt 2 auf zwei Schritte geteilt, auf Thomas' Wunsch: Schritt 2 „Wie viel kopiert wird“ und Schritt 3 „Wie lange eine Kopie dauert“. „Mit einem Zeiger“ ist jetzt Schritt 4.

Für alle Schritte gilt:

- In Go bekommt eine Funktion von jedem Argument eine Kopie des Werts, das heißt call-by-value. Bei einem Array ist das eine Kopie aller Elemente.
- Im Kurstext steht dazu in Abschnitt 7.2: Bei jedem Funktionsaufruf mit einem Array als Argument muss eine Kopie des gesamten Arrays erstellt werden, was Rechenzeit und Speicherplatz beansprucht. Das Beispiel dort ist ein Array vom Typ `[1000][1000]int` mit 1.000.000 Elementen.
- Das Array der Seite ist `a := [10]int{42, 7, 19, 88, 3, 25, 71, 14, 60, 9}`.
- Die Funktion `swap` steht nicht im Kurstext. Sie folgt dem Muster von `negToZeroValue` in Listing 7.1.
- Die Seite zählt kopierte Elemente. Wie lange das Kopieren dauert, schätzt sie in Schritt 3 nur in Größenordnungen ab, die je Rechner schwanken. Ein Compiler darf eine Kopie einsparen, wenn das Ergebnis das gleiche bleibt.
- Der Student kennt an dieser Stelle Funktionen mit Parametern und Rückgabe und die Kopie beim Aufruf, aus der Lektion „Funktionen in Go“. Zeiger kennt er noch nicht. Die Seite erklärt weder den Typ `*[10]int` noch den Stern noch `pa[i]`. Fragt der Student danach, verweist die Antwort auf die Lektion „Zeiger in Go“, die auf den Exkurs folgt. Das Zeichen `&` kennt er nur von `fmt.Scan(&a, &b)`.
- Einen „Hauptspeicher“ mit Blöcken und Adressen als Zahlen gibt es auf dieser Seite nicht.
- Schritt 1 und 2 beginnen mit „Ausprobieren“, danach folgt die Erklärung, am Ende ein blauer Kasten „Teste dich“ mit zwei Fragen. Schritt 3 hat keine Demo und am Ende „Teste dich“ mit einer Frage. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Der Student kann keinen eigenen Code eingeben.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass der Exkurs zwei Dinge voraussetzt: die Kopie beim Funktionsaufruf und die Zahl der Vergleiche beim Sortieren.
- Ein blauer Kasten „Was du schon kennst“ mit zwei Fragen, jede mit aufklappbarer Auflösung:
  - Ein Programm mit `func kulanz(a [6]int)`, die jede Punktzahl unter 10 auf 10 anhebt, und `main` mit `punkte := [6]int{18, 25, 9, 30, 22, 14}`, `kulanz(punkte)` und `fmt.Println(punkte)`. Die Ausgabe ist `[18 25 9 30 22 14]`: `kulanz` ändert nur ihre Kopie. Link auf Schritt 6 der Lektion „Funktionen in Go“.
  - Bubble Sort brauchte für die zehn Zahlen 45 Vergleiche: 9 + 8 + … + 1. Link auf den Exkurs „Wie die Laufzeit mit der Datenmenge wächst“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Der Codeblock ist fest.

### Abschnitte des Kurstexts

- 7.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text nennt die Aussage aus Abschnitt 7.2 und das Beispiel der Seite, die Funktion `swap`.
- Unter „Was dazugehört“ stehen drei Punkte mit Links: die Lektion „Funktionen in Go“ mit Schritt 6 und der Funktion `kulanz`, die zwei Programmierübungen zum Sortieren aus Kapitel 6 und die Lektion „Zeiger in Go“, die auf den Exkurs folgt.
- Vor „Wie der Exkurs vorgeht“ ein Block „Warum die Kopien zählen?“ mit drei Punkten: viele Aufrufe, die Kopien summieren sich; große Arrays, im Kurstext kopiert jeder Aufruf mit `[1000][1000]int` 1.000.000 Elemente; der Maßstab für den Zeiger, ein Tausch kopiert mit Kopie 20 Elemente, mit Zeiger keines.
- Unter „Wie der Exkurs vorgeht“ steht, was die Schritte 1 bis 4 zeigen. In Schritt 3 schätzt der Text ab, wie lange das Kopieren dauert. Schritt 4 ist ein Ausblick.
- Ein gelber Kasten sagt: Der Exkurs zählt Elemente. Ein Compiler darf eine Kopie einsparen.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.2
- 7.3

## Schritt 1: Ein Tausch, zwei Kopien

Reiter: tausch

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wie viele Elemente kopiert ein Aufruf von swap?“. Die Demo zeigt zehn Zeilen auf dunklem Grund: die Funktion `swap(a [10]int, i int, j int) [10]int` mit `a[i], a[j] = a[j], a[i]` und `return a`, darunter `main` mit dem Array, `a = swap(a, 0, 1)` und `fmt.Println(a)`. Die Zeile, die zuletzt lief, ist hell unterlegt.
- Darunter stehen drei Knöpfe „nächste Anweisung“, „eine Anweisung zurück“ und „von vorn“, dann die Rahmen mit Variablen, die Ausgabe und ein Kasten mit einem Satz zur letzten Anweisung. Für jeden laufenden Aufruf zeichnet die Demo einen Rahmen mit seinen Variablen. Ein Array steht als Reihe kleiner Felder da.
- Farben: Gelb unterlegt ist eine Variable, die neu ist oder gerade einen neuen Wert bekommen hat. Grün sind die Elemente, die die letzte Anweisung getauscht hat. Der Rahmen einer beendeten Funktion ist gestrichelt.
- Der Ablauf hat sechs Schritte: Array anlegen. Aufruf: Der Parameter `a` bekommt eine Kopie aller zehn Elemente, kopiert sind 10. Tausch in der Kopie, das Array in `main` ist unverändert. `return a`. Zuweisung in `main`: zehn Elemente zurück, kopiert sind 20. Ausgabe `[7 42 19 88 3 25 71 14 60 9]`.
- Der Satz unter der Demo zählt die kopierten Elemente mit.
- Danach „Hin und zurück“: Der Aufruf kopiert zehn Elemente in den Parameter, die Zuweisung `a = …` kopiert zehn zurück. Die Funktion ändert zwei Elemente, kopiert sind zwanzig. Das Muster ist das gleiche wie bei `punkte = kulanz(punkte)` in der Lektion „Funktionen in Go“, dort sind es zwölf Elemente.
- Am Ende „Teste dich“ mit zwei Fragen: Bei einem Array mit 50 Elementen kopiert `a = swap(a, 0, 1)` 100 Elemente. Steht in `main` nur `swap(a, 0, 1)` ohne `a =`, gibt `fmt.Println(a)` das unveränderte Array `[42 7 19 88 3 25 71 14 60 9]` aus. Go übersetzt das Programm und meldet nichts.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Programm und das Array lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.2

## Schritt 2: Wie viel kopiert wird

Reiter: zaehlen

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wie wächst die Zahl der Kopien mit der Länge des Arrays?“. Die Demo hat vier Knöpfe für die Länge: 10, 100, 1.000 und 1.000.000 Elemente. Eine Tabelle zeigt die kopierten Elemente für einen Aufruf von `swap`, für Selection Sort mit `findMin` und `swap` und für Bubble Sort mit `isGreater` und `swap`. Ein Kasten darunter nennt die Zahl für einen Aufruf von `swap` in einem Satz.
- Die Zahlen: Bei 10 Elementen 20, höchstens 270 und höchstens 1.350. Bei 100 Elementen 200, höchstens 29.700 und höchstens 1.485.000. Bei 1.000 Elementen 2.000, höchstens 2.997.000 und höchstens 1.498.500.000. Bei 1.000.000 Elementen 2.000.000, höchstens 2.999.997.000.000 und höchstens 1.499.998.500.000.000.000.
- Ein `int` belegt auf einem 64-Bit-Rechner 8 Byte. Bei 1.000.000 Elementen kopiert ein Aufruf von `swap` 16 Megabyte. Das sagt der Kasten, wenn diese Länge gewählt ist.
- Danach „Die Rechnung“: Ein Aufruf von `swap` kopiert bei einem Array der Länge n zweimal n Elemente.
- Selection Sort mit `findMin` und `swap`: n − 1 Runden, in jeder Runde kopiert `findMin` n Elemente und `swap` höchstens 2 · n. Die Obergrenze ist 3 · n · (n − 1).
- Bubble Sort mit `isGreater` und `swap`: n · (n − 1) / 2 Vergleiche, jeder kopiert n Elemente, dazu höchstens ebenso viele Tausche mit 2 · n. Die Obergrenze ist 1,5 · n · n · (n − 1).
- Unter „Obergrenzen und die zehn Zahlen“: Für das Array der Programmierübungen sind es weniger als die Obergrenze. Bubble Sort mit 45 Vergleichen und 23 Tauschen kopiert 910 Elemente, Selection Sort mit 9 Runden und 7 Tauschen kopiert 230.
- Am Ende „Teste dich“ mit zwei Fragen: Bei 1000 Elementen und 999 Tauschen kopiert `swap` höchstens 999 · 2000 = 1.998.000 Elemente. Der Unterschied zwischen 910 und 230 kommt aus der Zahl der Aufrufe: Bubble Sort ruft `isGreater` 45-mal und `swap` 23-mal auf, Selection Sort ruft `findMin` neunmal und `swap` siebenmal auf.
- Die Rechnung steht nicht im Kurstext. Wie lange das Kopieren dauert, steht in Schritt 3. Dass die Programme mit Zeigern kein Element kopieren, steht erst in Schritt 4.

### Handgriffe

- Eine der vier Längen wählen.
- Die Auflösungen aufklappen.
- Andere Längen lassen sich nicht eingeben.

### Abschnitte des Kurstexts

- 7.2

## Schritt 3: Wie lange eine Kopie dauert

Reiter: dauer

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einer Tabelle. Eine Demo gibt es hier nicht.
- Die Zahl der kopierten Elemente sagt noch nicht, wie lange das Kopieren dauert, dafür genügt eine Abschätzung der Größenordnung. Die Werte sind Größenordnungen, sie schwanken je Rechner, oft um das Doppelte oder mehr. Wichtig ist, wie weit sie auseinanderliegen. Unter „Die Zugriffszeiten“ eine Tabelle für einen Prozessor mit 3 GHz, ein Takt rund 0,3 ns, mit den Spalten Speicher, Zugriffszeit, Takte und in Menschen-Einheiten (Register = 1 Sekunde): Register 0,3 ns, 1 Takt, 1 Sekunde; L1-Cache rund 1,3 ns, 4 Takte, 4 Sekunden; Hauptspeicher 80 ns, rund 250 Takte, rund 4 Minuten; SSD (NVMe) 50 µs, rund 150.000 Takte, rund 2 Tage; Festplatte 5 bis 10 ms, 15 bis 30 Millionen Takte, rund 6 bis 12 Monate. Register und L1-Cache sind kurz erklärt.
- Unter „Ein großes Array kopieren“ die Datenmenge: Ein `int` belegt auf einem 64-Bit-Rechner 8 Byte, ein Array mit einer Million `int` also 8 MB. Bei rund 10 GB in der Sekunde dauert eine Kopie etwa 1 ms, in Menschen-Einheiten rund ein Monat, 1000 Aufrufe mit je einer Kopie also rund eine Sekunde nur für das Kopieren, in Menschen-Einheiten rund 95 Jahre. Ein Zeiger belegt 8 Byte und passt in ein Register. Mit einem Zeiger dauern 1000 Aufrufe weniger als eine Millisekunde. Reicht der Hauptspeicher nicht, lagert das Betriebssystem Teile auf die SSD oder die Festplatte aus, dann gelten deren Zeiten.
- Am Ende „Teste dich“ mit einer Frage: 1000 Aufrufe mit je einer Kopie eines Arrays mit 100.000 `int` dauern bei 10 GB in der Sekunde rund 0,1 Sekunden: 0,8 MB je Kopie, etwa 0,08 ms, zusammen etwa 80 ms.
- Die Abschätzung der Zeit steht nicht im Kurstext. Dort steht nur, dass die Kopie Rechenzeit und Speicherplatz kostet.

### Handgriffe

- Die Auflösung aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.2

## Schritt 4: Mit einem Zeiger

Reiter: zeiger

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text, einem Codeblock und einer Tabelle. Eine Demo gibt es hier nicht. Der Schritt ist ein Ausblick auf die Lektion „Zeiger in Go“ und erklärt die neue Schreibweise noch nicht.
- Unter „Die Idee“: Die Funktion bekommt nicht das Array, sondern nur die Angabe, wo es im Speicher liegt. Diese Angabe heißt Adresse. Ein Wert, der eine Adresse enthält, heißt Zeiger. Mit der Adresse greift die Funktion auf das Array ihres Aufrufers zu und tauscht dort.
- Der Codeblock stellt zwei Aufrufe gegenüber: `a = swap(a, 0, 1)` mit Kopie, 20 Elemente kopiert, und `swap(&a, 0, 1)` mit Zeiger, kein Element kopiert.
- Das Zeichen `&` kennt der Student von `fmt.Scan(&a, &b)` aus der Lektion „Funktionen in Go“. Wie die Funktion `swap` mit einem Zeiger aussieht, zeigt die Seite nicht. Das steht in der Lektion „Zeiger in Go“ und in der Programmierübung „Bubble Sort mit Zeigern“: Der Parameter ist `pa *[10]int`, im Rumpf steht `pa[i], pa[j] = pa[j], pa[i]`, die Rückgabe entfällt.
- Eine Tabelle vergleicht `swap` mit einer Kopie und `swap` mit einem Zeiger in vier Zeilen: was die Funktion bekommt, wie viele Elemente ein Aufruf kopiert, welches Array die Funktion ändert, was der Aufrufer tun muss.
- Ein gelber Kasten sagt: Auch die Adresse wird kopiert, denn Go kennt nur call-by-value. Die Kopie einer Adresse ist immer gleich groß.
- „Teste dich“ mit zwei Fragen: Bei 1.000.000 Elementen kopiert ein Aufruf mit der Adresse kein Element, mit der Kopie wären es 2.000.000. Bekommt Bubble Sort Funktionen mit Zeigern, bleiben 45 Vergleiche und 23 Tausche, die 910 kopierten Elemente sinken auf 0.
- Am Ende des Schritts unter „Nächste Schritte“ stehen Links auf die Lektion „Zeiger in Go“ und auf die vier Programmierübungen: Bubble Sort und Selection Sort, je mit Funktionen und mit Zeigern.
- Fehlt beim Aufruf mit Zeiger das `&`, übersetzt Go das Programm nicht. Die Meldung lautet `cannot use a (variable of type [10]int) as *[10]int value in argument to swap`. Das steht nicht auf der Seite.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.3

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - 1 Ein Tausch, zwei Kopien, 7.2, Seiten 169–170: Listing 7.1: Die Wertübergabe stammt aus dem Kurstext. In Listing 7.1 bekommt die Funktion negToZeroValue ein Array als Kopie und gibt es zurück. Die Funktion swap ist ein eigenes Beispiel nach diesem Muster.
  - 2 Wie viel kopiert wird, 7.2, Seiten 169–170: Das Beispiel [1000][1000]int mit 1.000.000 Elementen je Aufruf stammt aus dem Kurstext. Die Rechnung steht nicht im Kurstext. Die Zahlen 45, 23, 9 und 7 stammen aus den Programmierübungen zu Kapitel 6. Der Kurstext sagt nur, dass die Kopie Rechenzeit und Speicherplatz kostet. Die Zugriffszeiten, die Rechnung mit 8 MB und 10 GB in der Sekunde, die Menschen-Einheiten und das Auslagern ergänzt der Exkurs.
  - 3 Mit einem Zeiger, 7.3, Seiten 171–172: Listing 7.2: Im Kurstext löst die Funktion negToZeroPointer in Listing 7.2 das gleiche Problem mit einem Zeiger auf das Array. Der Aufruf swap(&a, 0, 1) und die Tabelle mit dem Vergleich sind eigene Beispiele.
- Unter der Tabelle steht: Die Fragen in „Wo wir stehen“ und „Teste dich“ sind eigene Beispiele. Unter „Warum die Kopien zählen?“ stammt das Array `[1000][1000]int` aus dem Kurstext, Abschnitt 7.2, Seiten 169–170. Die übrigen Gründe ergänzt der Exkurs.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen diese Abschnitte:
  - Abschnitt 5.3.2, Seiten 128–129, Tupel-Zuweisung: a, b = b, a. Lektion: Zuweisungen in Go, Schritt 4.
  - Kapitel 6, Seiten 151–162, Arrays: Die Programmierübungen zu Bubble Sort und Selection Sort zählen die Vergleiche und Tausche.
  - Abschnitt 7.4.1, Seiten 178–180, Zeiger als Parameter einer Funktion. Lektion: Zeiger in Go, Schritt 3.

### Handgriffe

- Mit den Reitern oben oder mit „Zurück zu Schritt 4“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.3.2
- 7.2
- 7.3
- 7.4.1
