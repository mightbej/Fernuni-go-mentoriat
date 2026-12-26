# Binäre Suche in einem Verbund-Array

Die Seite ist die Lektion zur binären Suche im Neuaufbau von Kapitel 8. Sie erklärt die binäre Suche aus Abschnitt 8.4.1 des Kurstexts, Seiten 221–225, an einem eigenen Beispiel: Die Funktion `sucheMatrikel` sucht in einem Kurs mit zehn Studenten, der nach dem Feld `name` sortiert ist, und liefert die Matrikelnummer oder −1. Listing 8.1 mit dem Typ `person` und der Funktion `binSuche` nennt nur der Reiter „Bezug zum Kurstext“.

Die Seite hat neun Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 6 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-26 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Der Typ: `type student struct { name string; matrikel int; punkte [6]int }`, wie in der Lektion „Verbund in Go“. Das Feld `punkte` behält bei allen zehn Studenten den Null-Wert. Die Bilder der Seite lassen es weg.
- Der Kurs der Seite ist sortiert: Index 0 Arnold 3310, 1 Becker 5522, 2 Fischer 6398, 3 Huber 4456, 4 Koch 7745, 5 Lange 8127, 6 Meier 4711, 7 Schulz 1234, 8 Wagner 9081, 9 Zimmer 2063. Im Programm steht er als `kurs := [10]student{{name: "Arnold", matrikel: 3310}, …}`. Es ist der Kurs der Lektion „Bubblesort auf einem Verbund-Array“, nachdem er sortiert ist.
- Die Funktion, mit den Zeilennummern der Seite:
  - 1 und 2: `func sucheMatrikel(kurs *[10]student, links, rechts int, name string) int {`
  - 3 bis 5: `if rechts < links { return -1 }`
  - 6: `mitte := links + (rechts-links)/2`
  - 7 bis 9: `if kurs[mitte].name == name { return kurs[mitte].matrikel }`
  - 10 bis 12: `if kurs[mitte].name > name { return sucheMatrikel(kurs, links, mitte-1, name) }`
  - 13: `return sucheMatrikel(kurs, mitte+1, rechts, name)`
  - 14: `}`
- `links` und `rechts` sind der erste und der letzte Index des Suchbereichs, beide gehören dazu. Der erste Aufruf lautet `sucheMatrikel(&kurs, 0, 9, name)`. `kurs[mitte].name` ist die Kurzschreibweise für `(*kurs)[mitte].name`.
- Die Funktion hat zwei Zweige ohne Aufruf: Der Suchbereich ist leer, oder der Name ist gefunden. So nennt auch die Lektion „Rekursion in Go“ den Zweig, in dem sich eine rekursive Funktion nicht mehr aufruft. In der Funktion stehen zwei rekursive Aufrufe, bei jedem Lauf wird höchstens einer ausgeführt. Die Rekursion ist linear, nicht kaskadenartig.
- Die Seite nennt einen Vergleich mit dem Namen am Index `mitte` einen „Blick“. Das Wort steht nicht im Kurstext.
- Die Blicke für jeden Namen: Koch 1 Blick. Becker und Schulz 2 Blicke. Arnold, Fischer, Lange und Wagner 3 Blicke. Huber, Meier und Zimmer 4 Blicke. Abel 3 Blicke und danach ein Aufruf mit leerem Bereich, Maier und Zuse 4 Blicke und danach ein Aufruf mit leerem Bereich. Mehr als 4 Blicke braucht der Kurs nie.
- Die Aufrufe mit `links`, `rechts` und `mitte`:
  - Arnold: (0, 9) mitte 4 Koch, (0, 3) mitte 1 Becker, (0, 0) mitte 0 Arnold gefunden, 3310.
  - Becker: (0, 9) mitte 4, (0, 3) mitte 1 gefunden, 5522.
  - Fischer: (0, 9) mitte 4, (0, 3) mitte 1, (2, 3) mitte 2 gefunden, 6398.
  - Huber: (0, 9) mitte 4 Koch, (0, 3) mitte 1 Becker, (2, 3) mitte 2 Fischer, (3, 3) mitte 3 Huber gefunden, 4456.
  - Koch: (0, 9) mitte 4 gefunden, 7745.
  - Lange: (0, 9) mitte 4, (5, 9) mitte 7 Schulz, (5, 6) mitte 5 gefunden, 8127.
  - Meier: (0, 9) mitte 4, (5, 9) mitte 7, (5, 6) mitte 5, (6, 6) mitte 6 gefunden, 4711.
  - Schulz: (0, 9) mitte 4, (5, 9) mitte 7 gefunden, 1234.
  - Wagner: (0, 9) mitte 4, (5, 9) mitte 7, (8, 9) mitte 8 gefunden, 9081.
  - Zimmer: (0, 9) mitte 4, (5, 9) mitte 7, (8, 9) mitte 8, (9, 9) mitte 9 gefunden, 2063.
  - Abel: (0, 9) mitte 4, (0, 3) mitte 1, (0, 0) mitte 0 Arnold, dann (0, −1) leer, −1.
  - Maier: (0, 9) mitte 4 Koch, (5, 9) mitte 7 Schulz, (5, 6) mitte 5 Lange, (6, 6) mitte 6 Meier, dann (6, 5) leer, −1.
  - Zuse: (0, 9) mitte 4, (5, 9) mitte 7, (8, 9) mitte 8, (9, 9) mitte 9 Zimmer, dann (10, 9) leer, −1.
- Die Suche von vorn sieht die Elemente der Reihe nach an. Sie braucht für den Namen am Index i genau i + 1 Vergleiche und für einen fehlenden Namen 10.
- Go vergleicht zwei Strings Byte für Byte. Die Namen der Seite haben einen großen Anfangsbuchstaben und keine Umlaute, die Reihenfolge von Go ist deshalb die alphabetische.
- Die binäre Suche setzt voraus, dass das Array nach dem Feld sortiert ist, nach dem gesucht wird. Kommt ein Name zweimal vor, findet die Suche einen der beiden Studenten.
- Für jeden Aufruf hält der Rechner Speicherplatz für dessen Variablen bereit. Die Demo in Schritt 3 zeichnet dafür einen Rahmen, wie in Schritt 1 der Lektion „Funktionen in Go“. Adressen und Zellen des Hauptspeichers zeigt diese Lektion nicht.
- Im Kurstext steht keine Begründung, warum `mitte` als `links + (rechts-links)/2` gerechnet wird und nicht als `(links+rechts)/2`. Beide liefern hier den gleichen Wert. Die Seite nennt in einem Kasten einen Vorteil der ersten Form: Die Summe kann bei sehr großen Indizes den Wertebereich überschreiten, die Differenz nicht. Dieser Kasten geht über den Kurstext hinaus.
- Die Schreibweise O(log n) steht nicht im Kurstext. Dort heißt die Laufzeit „logarithmisch“.
- Die Schritte 1 bis 4 haben drei Teile: zuerst „Ausprobieren“ mit der Demo, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei oder drei Fragen und aufklappbarer Auflösung.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos lassen `package main`, `import "fmt"` und die Deklaration des Typs `student` weg und deuten das Literal des Arrays nur an. Die Suche im binären Baum steht in Abschnitt 9.3.2 auf Seite 240.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Zu den Vorschlägen in „Selbst ausprobieren“ gibt es auf der Seite keine Lösung. Fragt der Student danach, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektionen „Verbund in Go“ und „Rekursion in Go“. Diese Lektion bringt beides zusammen.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Wie viele Vergleiche braucht die Suche von vorn in einem Array mit zehn Elementen im schlechtesten Fall? Zehn. Link auf den Exkurs „Wie die Laufzeit mit der Datenmenge wächst“.
  - Was liefert `summeBis(3)`, und wie viele Aufrufe laufen? 6, mit vier Aufrufen. Der Codeblock zeigt `summeBis` mit `if n == 0 { return 0 }` und `return n + summeBis(n-1)`. Link auf Schritt 2 der Lektion „Rekursion in Go“.
  - Was vergleicht Go bei `"Koch" < "Lange"`? Byte für Byte, K hat den Wert 75, L den Wert 76, das Ergebnis ist `true`. Link auf Schritt 2 der Lektion „Wahrheitswerte in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.5.2
- 7.5

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einem festen Codeblock mit dem Typ `student`. Eine Demo gibt es hier nicht.
- Der Text sagt: Der Exkurs zur Laufzeit hat die binäre Suche genannt, hier wird sie zum Programm. Die Suche von vorn sieht im schlechtesten Fall alle zehn Namen an. Die binäre Suche vergleicht mit dem Namen in der Mitte und schließt mit jedem Vergleich die Hälfte der Namen aus.
- Ein Absatz sagt, dass das Feld `punkte` den Null-Wert behält und die Bilder es weglassen.
- Vor der Liste der Schritte ein Block „Warum die binäre Suche?“ mit drei Punkten: wie im Telefonbuch, sortiert nach Namen findet sich die Nummer zu einem Namen schnell, der Name zu einer Nummer nur mühsam; große Datenmengen, bei 1.000 Studenten höchstens 10 Blicke statt bis zu 1.000 Vergleichen von vorn; Fehlen schnell feststellen, auch ein fehlender Name ist ebenso schnell erkannt.
- Eine Liste nennt die sechs Schritte der Lektion. Der Reiter „Bezug zum Kurstext“ zählt nicht als Schritt.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.4.1

## Schritt 1: Die Idee

Reiter: idee

### Aufbau der Darstellung

- Oben steht „Ausprobieren: wie verkleinert die Suche den Bereich?“. Ein Streifen zeigt die zehn Studenten nebeneinander. Jeder Eintrag zeigt oben den Index, in der Mitte den Namen, darunter die Matrikelnummer und darunter die Wörter „links“, „mitte“ oder „rechts“, wenn der Index eine Grenze oder die Mitte des Suchbereichs ist.
- Grau und gestrichelt sind Einträge außerhalb des Suchbereichs. Gelb ist der Eintrag in der Mitte, mit dem die Suche gerade vergleicht. Grün ist ein gefundener Eintrag. Ein blauer Rand markiert den gesuchten Namen.
- Neben „Namen, die fehlen:“ stehen drei Knöpfe: Abel, Maier und Zuse.
- Darunter stehen die Knöpfe „Nächster Blick“ und „Von vorn“ und ein Kasten mit einem Satz. Nach dem letzten Blick nennt der Satz auch, wie viele Namen die Suche von vorn angesehen hätte.
- Die Unterweisung hat zwei Teile. „In der Mitte nachsehen“ nennt die drei Fälle: gleich, kleiner, größer. „Der Suchbereich“ erklärt `links` und `rechts` und sagt, dass bei einer geraden Zahl von Elementen das linke der zwei mittleren genommen wird, bei den Indizes 0 bis 9 der Index 4.
- „Teste dich“ hat drei Fragen: Blicke für Becker (zwei), welcher Name mit einem Blick (Koch), mit welchen Namen die Suche nach Wagner vergleicht (Koch, Schulz, Wagner).
- In diesem Schritt gibt es kein Programm. Die Funktion steht in Schritt 2.

### Handgriffe

- Einen der zehn Namen im Streifen anklicken oder einen der drei fehlenden Namen wählen. Die Suche beginnt dann von vorn.
- „Nächster Blick“ oder „Von vorn“ wählen.
- Einen eigenen Namen kann der Student nicht eingeben.

### Abschnitte des Kurstexts

- 8.4.1

## Schritt 2: Die Funktion

Reiter: funktion

### Aufbau der Darstellung

- Oben steht „Ausprobieren: wann läuft welcher Teil der Funktion?“. Fünf Knöpfe wählen einen Teil der Funktion: „Der Suchbereich ist leer“ (Zeilen 3 bis 5), „Die Mitte berechnen“ (Zeile 6), „Gefunden“ (Zeilen 7 bis 9), „Links weitersuchen“ (Zeilen 10 bis 12), „Rechts weitersuchen“ (Zeile 13).
- Darunter steht die Funktion mit Zeilennummern. Die Zeilen des gewählten Teils sind gelb.
- Ein Feld nennt die Art des Teils (Zweig ohne Aufruf, Rechnung, rekursiver Aufruf) und ein Beispiel. Ein Text darunter erklärt den Teil in einigen Sätzen.
- Die Beispiele: `links = 6, rechts = 5` liefert −1. `links = 0, rechts = 9` ergibt `mitte = 4`. `name = "Koch", mitte = 4` liefert 7745. `name = "Becker", links = 0, mitte = 4` führt zum Aufruf mit 0 und 3. `name = "Schulz", mitte = 4, rechts = 9` führt zum Aufruf mit 5 und 9.
- Die Unterweisung: „Die Parameter“ mit dem Zeiger auf das Array, den Grenzen und dem Namen, dazu der erste Aufruf `m := sucheMatrikel(&kurs, 0, 9, "Huber")` als fester Codeblock. „Zwei Zweige ohne Aufruf“. „Zwei rekursive Aufrufe, von denen einer ausgeführt wird“ mit dem Wort lineare Rekursion und dem Grund für `mitte-1` und `mitte+1`: Der Name in der Mitte ist schon verglichen, und der Bereich wird mit jedem Aufruf kleiner.
- Ein gelber Kasten vergleicht `links + (rechts-links)/2` mit `(links+rechts)/2` und verlinkt die Lektion zum Überlauf.
- „Teste dich“ hat drei Fragen: `mitte` für `links` 5 und `rechts` 9 (7), welche Zeile läuft, wenn der gesuchte Name kleiner ist (Zeile 11, Aufruf mit `links` und `mitte-1`), ob eine Funktion mit zwei Selbstaufrufen je Lauf linear oder kaskadenartig rekursiv ist (kaskadenartig, bei sucheMatrikel läuft dagegen höchstens ein Aufruf, also linear).

### Handgriffe

- Einen der fünf Teile wählen.
- Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 8.4.1
- 7.4
- 7.5

## Schritt 3: Aufruf für Aufruf

Reiter: aufrufe

### Aufbau der Darstellung

- Oben steht „Ausprobieren: welchen Weg nimmt die Matrikelnummer zurück zu main?“. Drei Knöpfe wählen einen Lauf: „Huber, steht im Kurs“, „Maier, fehlt“, „Zuse, fehlt“.
- Der Streifen aus Schritt 1 zeigt den Suchbereich des jüngsten Aufrufs, mit den gleichen Farben.
- Die Demo zeigt links ein Programm mit 20 Zeilen: in Zeile 1 bis 14 `sucheMatrikel`, in Zeile 16 bis 20 `main`. `main` legt in Zeile 17 den Kurs an, ruft in Zeile 18 `m := sucheMatrikel(&kurs, 0, 9, "…")` mit dem Namen des gewählten Laufs auf und gibt in Zeile 19 `m` aus.
- Rechts stehen die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, darunter die Rahmen, die Anzeige „Rückgabe“, ein Kasten mit einem Satz zur Zeile und die Ausgabe.
- Die Rahmen: einer für `main` mit `kurs` („zehn Studenten“) und später `m`, einer für jeden laufenden Aufruf von `sucheMatrikel`. Sie heißen „Aufruf 1“, „Aufruf 2“ und so weiter und zeigen `links`, `rechts` und, sobald gerechnet, `mitte`. Die Parameter `kurs` und `name` haben in jedem Aufruf den gleichen Wert, die Demo lässt sie weg. Ein eben beendeter Aufruf hat einen gestrichelten Rahmen. Ein gelber Kasten im Rahmen ist im letzten Schritt entstanden.
- Gelb ist die Zeile, die das Programm gerade ausführt. Ein grüner Strich zeigt eine Zeile, die schon gelaufen ist. Ein blauer Strich zeigt eine Zeile, in der ein Aufruf auf das Ende des nächsten wartet: Zeile 18 für `main`, Zeile 11 oder 13 für einen Aufruf von `sucheMatrikel`. Hinter der Zeile steht ein Schild: „Aufruf“, „Bedingung: true“, „Bedingung: false“ oder „zurück zu Zeile …“.
- Die Anzeige „Rückgabe“ erscheint, sobald ein Aufruf einen Wert liefert, und bleibt, während jeder wartende Aufruf den Wert unverändert weitergibt.
- Ein Schritt der Demo ist: der Beginn von `main`, das Anlegen des Kurses, je Aufruf der Eintritt, die Prüfung `rechts < links`, die Rechnung von `mitte`, der Vergleich auf Gleichheit, der Vergleich mit `>`, dann je Aufruf die Rückkehr mit dem Wert, die Zuweisung an `m`, die Ausgabe und das Ende von `main`. Der Lauf mit Huber hat 28 Schritte, die Läufe mit Maier und Zuse haben 32.
- Die Läufe: Huber mit vier Aufrufen und der Ausgabe 4456. Maier mit fünf Aufrufen und der Ausgabe −1. Zuse mit fünf Aufrufen und der Ausgabe −1. Die Aufrufe im Einzelnen stehen oben unter „Für alle Schritte gilt“.
- Die Unterweisung: „Jeder Aufruf hat einen eigenen Rahmen“: Für jeden Aufruf hält der Rechner Speicherplatz bereit, mit dem Link auf die Lektion „Funktionen in Go“. Das Array gibt es nur einmal, in `main`. „Der Weg hinein“: Die Funktion ruft sich immer wieder auf, der Suchbereich wird kleiner, die älteren Aufrufe warten in ihrer return-Anweisung. „Der Weg zurück“: Jeder wartende Aufruf gibt den Wert unverändert weiter. Bei `summeBis` hat jeder Aufruf auf dem Rückweg noch addiert.
- „Teste dich“ hat drei Fragen: `links` und `rechts` im dritten Aufruf der Suche nach Abel (0 und 0), Ergebnis und Zahl der Aufrufe für Abel (−1, vier Aufrufe), welchen Wert der zweite Aufruf bei der Suche nach Fischer liefert, wenn der dritte den Namen am Index 2 findet und 6398 liefert (6398).

### Handgriffe

- Einen der drei Läufe wählen. Die Demo beginnt dann von vorn.
- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Das Programm und der Kurs lassen sich hier nicht ändern. Andere Namen sucht der Student in Schritt 1 oder in Schritt 6.

### Abschnitte des Kurstexts

- 8.4.1
- 7.5
- 7.4

## Schritt 4: Aufwand

Reiter: aufwand

### Aufbau der Darstellung

- Oben steht „Ausprobieren: wie wächst die Zahl der Blicke mit der Länge des Arrays?“. Die Tabelle nennt für die Längen 10, 20, 1.000, 2.000 und 1.000.000, wie viele Blicke die binäre Suche höchstens braucht (4, 5, 10, 11, 20) und wie viele Vergleiche die Suche von vorn höchstens braucht (so viele wie Elemente).
- Die Unterweisung „Jeder Blick halbiert“: Zehn Elemente sind nach höchstens vier Blicken durchsucht. Bei doppelt so vielen Elementen kommt ein Blick dazu. Die Laufzeit ist logarithmisch, ein Link führt zum Exkurs „Wie die Laufzeit mit der Datenmenge wächst“.
- Unter „Was die Suche voraussetzt“ stehen drei Punkte: Das Array ist sortiert, jeder Name steht einmal da, die Suche springt mit `kurs[mitte]` direkt an jeden Index. Dazu der Satz, dass Sortieren viel mehr kostet als Suchen und sich lohnt, wenn ein Programm einmal sortiert und oft sucht.
- „Teste dich“ hat zwei Fragen: Blicke für 1.000 Elemente (zehn: 1.000 ist kleiner als 2^10 = 1.024, nach neun Blicken bleibt höchstens ein Element übrig, der zehnte Blick prüft es). Was `sucheMatrikel(&kurs, 0, 9, "Meier")` liefert, wenn der Kurs unsortiert mit Meier, Schulz, Becker, Wagner, Arnold, Koch, Zimmer, Fischer, Lange, Huber beginnt: −1, obwohl Meier am Index 0 steht. Der erste Blick trifft Arnold am Index 4, Meier ist größer, die Funktion sucht nur noch rechts. Go meldet nichts.
- Eine Demo zum Klicken gibt es hier nicht.

### Handgriffe

- Die Auflösungen aufklappen. Den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.4.1
- 8.4.2

## Schritt 5: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Fünf Fragen mit je vier Antworten. Nach einem Klick steht unter der Frage, ob die Antwort stimmt und warum. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
  - Frage 1: `mitte` für `links = 2` und `rechts = 7`. Richtig ist 4.
  - Frage 2: Blicke höchstens bei 15 Elementen. Richtig ist 4.
  - Frage 3: Was liefert `sucheMatrikel(&kurs, 0, 9, "Zuse")`? Richtig ist −1. Der letzte Aufruf bekommt `links = 10` und `rechts = 9` und greift auf den Index 10 nicht zu.
  - Frage 4: In Zeile 11 steht `mitte` statt `mitte-1`, gesucht ist Abel. Richtig: Das Programm bricht mit `fatal error: stack overflow` ab, denn der Bereich bleibt bei `links = 0` und `rechts = 0` stehen.
  - Frage 5: Welches Array kann `sucheMatrikel` richtig nach einem Namen durchsuchen? Eines, das aufsteigend nach dem Feld `name` sortiert ist.
- Solange eine Frage nicht beantwortet ist, nennt der Kurslotse die Lösung nicht. Er gibt einen Hinweis.

### Handgriffe

- Je Frage eine Antwort anklicken.

### Abschnitte des Kurstexts

- 8.4.1

## Schritt 6: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Editor mit drei Programmen, die der Student ändert und ausführt. Zum Ausführen braucht er den Editorlotsen oder kopiert das Programm in seine Go-Installation.
  - „Binäre Suche“: der Typ `student`, `sucheMatrikel` und `main` mit dem sortierten Kurs. `main` sucht Huber und Maier. Ausgabe: 4456 und −1.
  - „Gerüst: Suche mit Schleife“: `sucheMitSchleife(kurs *[10]student, name string) int` mit `links, rechts := 0, len(kurs)-1` und `for links <= rechts`. Der Schleifenrumpf fehlt, an seiner Stelle stehen zwei Kommentare und `break`. Ausgabe vorerst −1 und −1, mit dem fertigen Rumpf 4456 und −1.
  - „Unsortiertes Array“: `sucheMatrikel` mit dem unsortierten Kurs. `main` sucht Meier und Arnold. Ausgabe: −1 und 3310. Arnold steht zufällig am Index 4, in der Mitte.
- Fünf Vorschläge: den Rumpf der Schleife schreiben, andere Namen suchen, vor der Berechnung von `mitte` die Werte von `links` und `rechts` ausgeben, das unsortierte Array, und als Frage zum Weiterdenken, warum die Funktion nicht den Namen zu einer Matrikelnummer findet.
- Zum Gerüst: Der Rumpf berechnet `mitte`, liefert bei Gleichheit die Matrikelnummer und setzt sonst `rechts` auf `mitte-1` oder `links` auf `mitte+1`. Der Kurslotse gibt Hinweise auf diesen Weg und schreibt den Rumpf nicht hin.
- Zur Frage zum Weiterdenken: Der Kurs ist nach `name` sortiert und nicht nach `matrikel`. Erst ein Array, das nach der Matrikelnummer sortiert ist, lässt sich nach ihr durchsuchen.
- Unter „Nächste Schritte“ stehen Links auf die Lektion „Bubblesort auf einem Verbund-Array“, auf die Programmierübung „Ein Telefonbuch als Verbund-Array“ und als Ausblick auf Kapitel 9 auf die Lektionen „Verkettete Listen“ und „Binäre Suchbäume“.

### Handgriffe

- Ein Programm wählen, ändern, ausführen und zurücksetzen.
- Die Lektion speichert keine Eingaben.

### Abschnitte des Kurstexts

- 8.4.1
- 8.4.2
- 9.2
- 9.3.1

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 8.4.1, Seiten 221–222, dazu 7.5, Seiten 185–193, und 4.5.2, Seiten 96–98. Unter „Warum die binäre Suche?“ stammen das Telefonbuch, das schnelle Feststellen eines fehlenden Namens und die logarithmische Laufzeit aus dem Kurstext, Seiten 221–222. Die Zahlen für 1.000 Studenten ergänzt die Lektion.
  - 1 Die Idee: 8.4.1, Seiten 221–222. Das Halbieren stammt aus dem Kurstext, dort ist das Beispiel ein Telefonbuch.
  - 2 Die Funktion: 8.4.1, Seiten 224–225, Listing 8.1. Die Parameter mit Zeiger und Grenzen, die Berechnung von `mitte` und der Wert −1 stammen aus Listing 8.1. Dort heißt die Funktion `binSuche`, der Typ `person` mit den Feldern `name` und `telefonnummer`, das Array `telbuch`. Listing 8.1 sammelt das Ergebnis in einer Variable `ergebnis` und hat eine return-Anweisung am Ende. Die Lektion schreibt in jeden Zweig eine eigene return-Anweisung.
  - 3 Aufruf für Aufruf: 8.4.1, Seiten 223–224. Im Kurstext werden sechs Fälle genannt: Der Name steht vorn, hinten oder dazwischen, oder er fehlt und ist kleiner als alle, größer als alle oder liegt zwischen zwei Namen.
  - 4 Aufwand: 8.4.1, Seiten 221–222. Die Aussage zum Halbieren und die logarithmische Laufzeit stehen im Kurstext. Die Tabelle und das Beispiel mit dem unsortierten Array sind ergänzt.
  - 5 Quiz und 6 Selbst ausprobieren: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen: Abschnitt 8.1 mit der Suche von vorn, Abschnitt 7.5 mit der Lektion „Rekursion in Go“, Abschnitt 8.4.2 mit der Lektion „Bubblesort auf einem Verbund-Array“, Abschnitt 9.3 mit der Lektion „Binäre Suchbäume“, ohne Abschnitt im Kurstext das Halbieren beim Zahlenraten im Exkurs „Von der Problemstellung zum Go-Programm“, Stufe 3, und der Exkurs „Wie die Laufzeit mit der Datenmenge wächst“.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.5
- 8.1
- 8.4.1
- 8.4.2
- 9.3
