# Programmierübung: Ein Telefonbuch als Verbund-Array

Die Seite ist eine Programmierübung. Drei Funktionen arbeiten auf einem Array von Verbünden: `indexJüngste` sucht die jüngste Person, `zähleDoppelte` zählt Paare mit dem gleichen Namen, `umkehren` kehrt die Reihenfolge um. Die Seite gehört zu Kapitel 8 des Kurstexts, Abschnitt 8.4, Seiten 221–226. Die Funktionen selbst stehen nicht im Kurstext.

Die Seite hat sieben Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 4 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-26 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Der Typ ist `person` mit den Feldern `name string`, `telefonnummer int` und `alter int`. Das Feld `alter` kommt im Kurstext bei diesem Typ nicht vor. `person` ist ein zweites Beispiel neben dem Typ `student` aus den Lektionen zu Kapitel 8.
- Das Telefonbuch: `telbuch := [6]person{{"Meier", 4711, 34}, {"Becker", 5522, 58}, {"Koch", 7745, 19}, {"Meier", 9081, 41}, {"Arnold", 3310, 27}, {"Becker", 1234, 63}}`.
- Jede Funktion bekommt einen Zeiger auf das Array, `a *[6]person`. Der Aufruf lautet zum Beispiel `indexJüngste(&telbuch)`. Kopiert wird eine Adresse und kein Verbund. Das Muster ist `bubblesort(a *[10]person)` in Listing 8.2.
- `len(a)` liefert auch für einen Zeiger auf ein Array dessen Länge, hier 6. `a[i]` ist die Kurzschreibweise für `(*a)[i]`.
- In den Demos steht ein Element des Arrays als `{Name Telefonnummer Alter}`, zum Beispiel `{Meier 4711 34}`. Grün sind die Elemente, die der letzte Schritt gelesen oder getauscht hat.
- Jede Demo zeigt über dem Programm von Anfang an den Rahmen von `main` mit dem Telefonbuch, auch bevor eine Anweisung ausgeführt ist. Darunter stehen das Programm und die drei Knöpfe. Unter den Knöpfen steht der Rahmen der Funktion mit dem Zeiger `a` und ihren übrigen Variablen, dann die Ausgabe und ein Kasten mit einem Satz.
- Schritt 1 bis 3 haben den gleichen Aufbau: zuerst „Ausprobieren“ mit einer kurzen Einleitung und der Demo, danach die Erklärung, am Ende ein blauer Kasten „Teste dich“ mit drei Fragen. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt.
- Einen Hauptspeicher mit Zellen und Adressen zeigt diese Übung nicht. Die Speichersicht für Zeiger auf ein Array steht in den Programmierübungen zu Kapitel 7.
- Die Ausgabe des ganzen Programms: „Jüngste Person: Koch 19“, „Älteste Person: Becker 63“, „Paare mit gleichem Namen: 2“ und „Umgekehrt: [{Becker 1234 63} {Arnold 3310 27} {Meier 9081 41} {Koch 7745 19} {Becker 5522 58} {Meier 4711 34}]“.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays. Ein Element aus einem Array zu entfernen, zeigt die Seite deshalb nicht.
- Auf der Seite läuft kein Go. Die Demos stellen den Lauf im Browser nach. Ausführen und ändern lässt sich das Programm nur in Schritt 4, „Selbst ausprobieren“, wenn der Editorlotse die Lektion ausliefert.
- Zu den Aufgaben unter „Zum Weiterdenken“ gibt es auf der Seite keine Lösung. Fragt der Student danach, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Die Lektionen, auf die die Seite verweist: „Verbund in Go“ und „Zeiger auf Verbünde“ zu Kapitel 8, „Zeiger in Go“ zu Kapitel 7, „Zuweisungen in Go“ zu Kapitel 5 und die Programmierübung „Selection Sort mit Zeigern“.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung drei Dinge aus den Lektionen „Verbund in Go“ und „Zeiger auf Verbünde“ voraussetzt, beide verlinkt.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Das Array `kurs` hat den Typ `[3]student`, der Typ `student` hat ein Feld `name`. Der Name des zweiten Studenten ist `kurs[1].name`: Der Index wählt den Verbund aus, der Feldname hinter dem Punkt das Feld. Link auf Schritt 5 der Lektion „Verbund“.
  - `s` ist ein `student` mit dem Namen Anna. `t := s`, `t.name = "Ben"`, `fmt.Println(s.name, t.name)`: Ausgabe `Anna Ben`. Die Zuweisung kopiert alle Felder, `s` und `t` sind zwei getrennte Variablen. Link auf Schritt 4 der Lektion „Verbund“.
  - Eine Funktion soll einen Verbund von `main` ändern: Der Parameter ist ein Zeiger, zum Beispiel `p *student`, im Aufruf steht `&s`. Mit einem Parameter vom Typ `student` änderte die Funktion nur eine Kopie. `p.name` steht für `(*p).name`. Link auf Schritt 2 der Lektion „Zeiger auf Verbünde“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Eine „Auflösung“ aufklappen.
- Einem Link zu einer Lektion folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.2.3
- 8.2.4

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einem Codeblock mit dem Typ `person` und dem Telefonbuch. Eine Demo gibt es hier nicht.
- Der Text sagt: In Abschnitt 8.4 des Kurstexts stehen die binäre Suche und Bubblesort auf einem Array von Verbünden. Die Übung ergänzt drei einfachere Aufgaben. Die Literale der sechs Einträge stehen ohne Feldnamen da, die Werte gehen der Reihe nach an die Felder.
- Unter „Womit das Programm auskommt“ stehen Links auf die Lektionen „Verbund in Go“, „Zeiger auf Verbünde“, „Zeiger in Go“ (Schritt 4, Zeiger auf ein Array), „Zuweisungen in Go“ (Schritt 4, Tupel-Zuweisung) und auf die Programmierübung „Selection Sort mit Zeigern“ mit `findMin`.
- Unter „Die Schritte“ steht, was jeder der vier Schritte zeigt. Der Reiter „Bezug zum Kurstext“ zählt nicht als Schritt.
- Am Ende der Karte, nach „Die Schritte“, ein Block „Warum ein Array von Verbünden?“ mit drei Punkten: ein Eintrag, ein Element, mit dem Index der jüngsten Person kennt das Programm auch Name und Nummer; ganze Einträge bewegen, `umkehren` tauscht ganze Verbünde, Name, Nummer und Alter bleiben zusammen; doppelte Namen erkennen, Meier und Becker stehen je zweimal im Telefonbuch, die binäre Suche im Kurstext setzt voraus, dass kein Name doppelt vorkommt.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.4
- 8.2

## Schritt 1: Die jüngste Person

Reiter: juengste

### Aufbau der Darstellung

- Der Schritt beginnt mit „Ausprobieren: welchen Index hat minIndex am Ende?“. Eine kurze Einleitung sagt, worauf der Student achten soll: auf die Variable `minIndex`.
- Über dem Programm steht der Rahmen von `main` mit dem Telefonbuch. Darunter stehen die neun Zeilen von `indexJüngste`, die drei Knöpfe „nächste Anweisung“, „eine Anweisung zurück“ und „von vorn“, der Rahmen von `indexJüngste`, die Ausgabe und ein Kasten mit einem Satz.
- Die Variable `j` aus `main`, die den Rückgabewert aufnimmt, steht nicht im Rahmen von `main`. Der Rückgabewert 2 steht im Satz des letzten Schritts und in der Ausgabe.
- Die Funktion merkt sich in `minIndex` den Index der jüngsten Person bisher. Sie beginnt bei 0 und vergleicht `a[i].alter < a[minIndex].alter` für i von 1 bis 5.
- Der Lauf: 58 < 34 ist false. 19 < 34 ist true, `minIndex` wird 2. 41 < 19, 27 < 19 und 63 < 19 sind false. Die Funktion liefert 2.
- Die Demo hat 8 Schritte. Die Ausgabe am Ende ist „Jüngste Person: Koch 19“.
- Unter der Demo erklären „Den Index merken“ und „Index statt Verbund“ die Funktion: Sie gibt den Index zurück und keinen Verbund. Über den Index greift `main` auf den Eintrag im Array selbst zu, `telbuch[j].name`.
- `indexÄlteste` vergleicht mit `>` und liefert 5, Becker mit 63 Jahren. Die Funktion steht in Schritt 4.
- „Teste dich“ mit drei Fragen:
  - Was hat `main` vom Index, das eine Kopie des Verbunds nicht bietet? Mit dem Index kann `main` den Eintrag im Array ändern, zum Beispiel `telbuch[j].telefonnummer = 1111`.
  - Die sechs Personen haben das Alter 40, 22, 35, 51, 22 und 30. `indexJüngste` liefert 1, weil `22 < 22` false ist. Mit `<=` wäre es der Index 4.
  - `indexÄlteste` liefert für das Telefonbuch der Demo 5.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Eine „Auflösung“ aufklappen.
- Das Telefonbuch lässt sich nicht ändern.

### Abschnitte des Kurstexts

- 8.4
- 8.2.3

## Schritt 2: Doppelte Namen

Reiter: doppelt

### Aufbau der Darstellung

- Der Schritt beginnt mit „Ausprobieren: wie viele Paare haben den gleichen Namen?“ und einer kurzen Einleitung.
- Die Demo zeigt die elf Zeilen von `zähleDoppelte`: eine äußere Schleife über i von 0 bis 4, eine innere Schleife über j von i+1 bis 5, den Vergleich `a[i].name == a[j].name` und `anzahl++`.
- Ein Schritt der Demo ist ein ganzer Durchlauf der inneren Schleife für ein i. Die Demo hat 7 Schritte. Grün sind der Eintrag am Index i und jeder spätere Eintrag mit dem gleichen Namen.
- Der Lauf: Bei i = 0 steht am Index 3 der gleiche Name Meier. Bei i = 1 steht am Index 5 der gleiche Name Becker. Bei i = 2, 3 und 4 ist kein Name gleich. Die Funktion liefert 2.
- Unter der Demo erklärt „Jedes Paar genau einmal“ die zwei Schleifen. Zusammen sind es 5 + 4 + 3 + 2 + 1 = 15 Vergleiche, nach der Formel n · (n − 1) / 2.
- `a[i].name == a[j].name` vergleicht nur die Namen. `a[i] == a[j]` ergäbe nur dann true, wenn alle drei Felder übereinstimmen.
- „Teste dich“ mit drei Fragen:
  - `telbuch[0] == telbuch[3]` ist false: `==` vergleicht alle Felder, und Telefonnummer und Alter sind verschieden.
  - Steht ein Name dreimal im Array, liefert die Funktion 3, denn sie zählt Paare.
  - Für vier Einträge braucht die Funktion 3 + 2 + 1 = 6 Vergleiche.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Eine „Auflösung“ aufklappen.

### Abschnitte des Kurstexts

- 8.2.5
- 8.4.2

## Schritt 3: Umkehren

Reiter: umkehren

### Aufbau der Darstellung

- Der Schritt beginnt mit „Ausprobieren: wie viele Tausche kehren das Telefonbuch um?“ und einer kurzen Einleitung.
- Die Demo zeigt die fünf Zeilen von `umkehren`: `for i, j := 0, len(a)-1; i < j; i, j = i+1, j-1` und im Rumpf `a[i], a[j] = a[j], a[i]`.
- Der Lauf: Tausch der Indizes 0 und 5, dann 1 und 4, dann 2 und 3. Danach ist i gleich 3 und j gleich 2, die Schleife endet. Es sind drei Vertauschungen.
- Die Demo hat 9 Schritte. Die Ausgabe am Ende ist die Zeile „Umgekehrt: …“ mit Becker 1234 vorn und Meier 4711 hinten.
- Unter der Demo erklärt „Zwei Indizes“ die Schleife, eine Liste erklärt die drei Tupel-Schreibweisen der Funktion.
- „Warum der Zeiger“: Die Funktion hat keine Rückgabe. Sie ändert das Array von `main` über den Zeiger. Mit einem Parameter vom Typ `[6]person` würde sie eine Kopie umkehren.
- „Teste dich“ mit drei Fragen:
  - Sechs Elemente: drei Vertauschungen.
  - Fünf Elemente: zwei Vertauschungen, das mittlere Element mit dem Index 2 bleibt stehen.
  - Mit dem Parameter `[6]person` und dem Aufruf `umkehren(telbuch)` steht in `telbuch[0]` weiter Meier.

### Handgriffe

- „nächste Anweisung“, „eine Anweisung zurück“ oder „von vorn“ wählen.
- Eine „Auflösung“ aufklappen.

### Abschnitte des Kurstexts

- 5.3.2
- 7.4

## Schritt 4: Selbst ausprobieren

Reiter: ausprobieren

Früher hieß der Schritt „Das ganze Programm“ und hatte den Anker `programm`. Die Adresse mit `#programm` öffnet diesen Reiter. Einen Knopf weiter zum Reiter „Bezug zum Kurstext“ gibt es nicht.

### Aufbau der Darstellung

- Ein Text nennt die zwei ganzen Programme mit `package main` und `func main()`: „Telefonbuch“ mit dem Typ `person`, den vier Funktionen `indexJüngste`, `indexÄlteste`, `zähleDoppelte` und `umkehren` und mit `main`. „Gerüst für zwei Funktionen“ mit `zähleÄlterAls` und `istSortiert`, deren Rümpfe fehlen.
- In `main` heißt eine Variable `ä`. Go erlaubt Umlaute in Bezeichnern, der Kurstext verwendet sie auch.
- Unter „Zum Weiterdenken“ stehen vier Aufgaben ohne Lösung: den Rumpf von `zähleÄlterAls` ergänzen, den Rumpf von `istSortiert` ergänzen, die Frage nach zwei gleich alten Personen, `umkehren` ohne Zeiger.
- Zur ersten Aufgabe: Für die Grenze 40 ist das Ergebnis 3, das sind Becker mit 58, Meier mit 41 und Becker mit 63.
- Zur zweiten Aufgabe: `istSortiert` vergleicht jedes Element mit seinem rechten Nachbarn, das sind höchstens 5 Vergleiche. Für das Telefonbuch der Übung ist das Ergebnis false.
- Zur vierten Aufgabe: Ohne Zeiger gibt `main` das Telefonbuch in der ursprünglichen Reihenfolge aus.
- Darunter der Kasten zum Ausprobieren. Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort sieht der Student das gewählte Programm und seine Ausgabe, einen Satz, wie er die Lektion im Editorlotsen öffnet, und den Knopf „Dieses Programm kopieren“.
- Die Ausgabe von „Telefonbuch“ sind die vier Zeilen, die oben unter „Für alle Schritte gilt“ stehen.
- Die Ausgabe des unveränderten Gerüsts: `Älter als 40: 0` und `Sortiert: false`. Mit den fertigen Rümpfen lautet sie `Älter als 40: 3` und `Sortiert: false`.
- Der Stand der Demo sagt, welches Programm gewählt ist, ob der Student es geändert hat und was der letzte Lauf ausgegeben oder gemeldet hat. Die Programmzeilen sind das Programm im Editor.
- Am Ende unter „Nächste Schritte“ stehen Links auf die Lektionen „Binäre Suche“, „Bubblesort auf einem Verbund-Array“ und „Verkettete Listen“. Der Bubblesort sortiert dort einen Kurs von Studenten, das gleiche Verfahren sortiert auch das Telefonbuch.

### Handgriffe

- Ein Programm wählen.
- Im Editor schreiben, „Ausführen“, „Stopp“ oder „Programm zurücksetzen“ wählen, wenn der Editorlotse die Lektion ausliefert.
- Ohne Editorlotsen „Dieses Programm kopieren“ wählen und das Programm auf dem eigenen Rechner mit `go run` ausführen.

### Abschnitte des Kurstexts

- 8.4
- 7.4

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Tabelle mit sechs Zeilen: Abschnitt 5.3.2, Kapitel 6, Abschnitt 7.4, 8.2.3, 8.2.5 und 8.4.2, jeweils mit den gedruckten Seiten und einem Satz, was das Programm daraus verwendet.
- Darüber steht: Die vier Funktionen kommen im Kurstext nicht vor.
- Unter der Tabelle steht außerdem: Die Funktionen sind eigene Beispiele. Der Zeiger auf das Array folgt Listing 8.2 auf Seite 226. Die Formel für die Zahl der Vergleiche in Schritt 2 steht in Abschnitt 8.4.2 auf Seite 225. Im Kurstext hat der Typ `person` die Felder `name` und `telefonnummer`, das Feld `alter` ergänzt die Übung. Den Grund „Ein Eintrag, ein Element“ unter „Warum ein Array von Verbünden?“ ergänzt die Übung. Das Tauschen ganzer Verbünde steht in Abschnitt 8.4.2, Seiten 225–226, die Annahme der binären Suche ohne doppelte Namen in Abschnitt 8.4.1, Seiten 221–222.

### Handgriffe

- Mit „Zum Anfang“ zum ersten Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.4
- 8.4.2
