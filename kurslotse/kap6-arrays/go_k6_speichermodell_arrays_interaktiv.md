# Speichermodell: Arrays in Go

Die Seite zeigt, wie ein Array im Hauptspeicher liegt und wie der Rechner aus dem Index die Adresse eines Elements berechnet. Schritt 1 zeigt, wie viele Zellen ein Array belegt. Schritt 2 erklärt die Rechnung für die Adresse eines Elements. Schritt 3 führt ein Programm mit sechs Zeilen Teilschritt für Teilschritt aus. Schritt 4 zeigt in derselben Demo, was bei einem Index außerhalb geschieht. Schritt 5 ist ein Quiz mit fünf Fragen, Schritt 6 bietet vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 6 und zu Abschnitt 6.1 des Kurstexts. Sie ist die zweite von vier HTML-Seiten mit dem gleichen Modell.

Die Seite hat neun Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 6 und Bezug zum Kurstext als Schritt 7. Sichtbar ist immer nur ein Reiter. Die Reiterfolge ist die aller neuen Lektionen. Die Gliederung hat Thomas am 2026-12-08 beschlossen.

Für alle Schritte gilt:

- Der Hauptspeicher ist eine Reihe von Zellen. Jede Zelle fasst 8 Bit, also 1 Byte. Jede Zelle hat eine Nummer, ihre Adresse.
- Neben dem Hauptspeicher zeigt die Seite eine Namenstabelle im Modell. In jeder Zeile stehen ein Name, ein Typ und eine Adresse. Der Wert einer Variable steht nur im Hauptspeicher.
- Die Seite sagt dazu wörtlich: „Diese Tabelle gibt es so nicht. Sie ist ein Modell dafür, wie der Compiler einem Namen einen Typ und eine Adresse zuordnet. Das laufende Programm kennt nur noch Adressen.“ Der Rechner führt keine solche Tabelle und schlägt beim Lauf keinen Namen nach.
- Ein Array ist eine Reihe von Elementen desselben Typs, die lückenlos hintereinander liegen, das Element mit dem Index 0 zuerst. Die Namenstabelle hat für das ganze Array eine einzige Zeile mit dem Namen, dem Typ und der Adresse des ersten Elements. Für die Elemente gibt es keine eigene Zeile.
- Zellen des Arrays = Länge · Zellen pro Element. Adresse des Elements = Adresse des Arrays + Index · Zellen pro Element.
- `int16` belegt 2 Zellen, `int32` 4 Zellen, `byte` 1 Zelle, `int` 8 Zellen. `byte` ist ein anderer Name für `uint8`.
- Die Lektion nimmt `int16` statt `int`, damit ein ganzes Array in die Darstellung passt. Die Lektion „Arrays in Go“ arbeitet mit Punktzahlen vom Typ `int`, dort belegt jedes Element 8 Zellen.
- Das Modell vereinfacht. Die Adressen sind erfunden. In Go ordnet der Compiler jedem Namen beim Übersetzen einen Typ und eine Adresse zu. Ein Wert aus mehreren Zellen steht im Modell so, dass die vorderen Bits in der Zelle mit der kleineren Adresse stehen. Ein echter Rechner mit Intel- oder AMD-Prozessor legt die Zellen in umgekehrter Reihenfolge ab. Das steht nicht auf der Seite und nicht im Kurstext.
- Die Rechnung mit Adressen steht nicht im Kurstext. Die Seite sagt das. Im Kurstext steht zu Arrays im Speicher nur eine Fußnote in Kapitel 6: Die Länge eines Arrays ist nicht sein Speicherplatz. Zellen, Adressen und die Namenstabelle im Modell kommen in Kapitel 6 des Kurstexts nicht vor.
- Die Lektion setzt das Modell aus der Lektion „Speichermodell: Name, Typ und Adresse“ zu Kapitel 4 voraus, dazu aus der Lektion „Arrays in Go“ den Array-Typ, den Index ab 0 und `len`. Slices behandelt die Lektion nicht.
- Jeder Schritt 1 bis 4 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt den blauen Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung.
- Die Abschnitte des Kurstexts nennt die Seite nur im Reiter „Bezug zum Kurstext“, nicht im Text der Schritte.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. In den Schritten 1 bis 4 kann der Student keinen eigenen Code eingeben.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf den Lektionen „Speichermodell: Name, Typ und Adresse“ und „Arrays in Go“ aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung und einem Link:
  - Was steht in der Namenstabelle im Modell? Zu jedem Namen der Typ und die Adresse, der Wert nicht. Die Auflösung sagt, dass es die Tabelle so nicht gibt. Link auf Schritt 1 der Lektion „Speichermodell: Name, Typ und Adresse“.
  - Wie viele Zellen belegt ein `int16`? 2 Zellen, denn 16 Bit sind 2 · 8 Bit. Link auf dieselbe Lektion.
  - Welchen Index hat das erste Element eines Arrays? Den Index 0. Link auf Schritt 2 der Lektion „Arrays in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 6.1

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text stellt die Frage der Lektion: Wie findet der Rechner das Element `a[2]`?
- Ein Absatz erinnert an das Modell mit Zellen, Adressen und der Namenstabelle im Modell, mit dem Satz, dass es die Tabelle so nicht gibt.
- Ein Satz sagt, warum die Lektion `int16` statt `int` nimmt.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum ein Speichermodell für Arrays?“ mit drei Punkten: jedes Element gleich schnell, weil der Rechner die Adresse berechnet; der Index ab 0, weil er zählt, wie viele Elemente davor liegen; Laufzeitfehler verstehen, ein Index außerhalb träfe eine andere Variable.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in Schritt 1 bis 4 zuerst ausprobiert wird, danach erklärt der Text, was zu sehen war, und „Teste dich“ fragt es ab. Eine Liste nennt die sieben Schritte, Schritt 7 ist der Bezug zum Kurstext.
- Ein gelber Kasten sagt, dass das Modell vereinfacht und dass die Rechnung mit Adressen nicht im Kurstext steht.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 6
- 6.1

## Schritt 1: Ein Array im Speicher

Reiter: zellen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: drei Arrays im Hauptspeicher“ mit einer kurzen Einleitung. Darin stehen drei Knöpfe: `[4]int16`, `[3]int32` und `[8]byte`. Der gewählte Knopf ist grün. Darunter steht die Zeile `var a …` mit dem gewählten Typ.
- Links zeigt der Hauptspeicher die Zellen 100 bis 115. In jeder Zelle steht oben die Adresse und darunter das Element, zu dem sie gehört, zum Beispiel `a[1]`, oder „frei“. Bitmuster zeigt dieser Schritt nicht. Die Elemente sind abwechselnd hell und dunkel grün.
- `[4]int16` belegt 8 Zellen, 100 bis 107. `[3]int32` belegt 12 Zellen, 100 bis 111. `[8]byte` belegt 8 Zellen, 100 bis 107.
- Rechts steht die Namenstabelle im Modell mit einer Zeile: Name `a`, der Typ, Adresse 100 und die Zahl der Zellen. Darunter rechnet ein Kasten die Zahl der Zellen vor.
- Nach der Demo unter „Lückenlos hintereinander“: Die Unterweisung sagt: Alle Elemente haben denselben Typ, sie liegen lückenlos hintereinander, und jedes belegt so viele Zellen, wie sein Typ braucht.
- Unter „Wie viele Zellen ein Array belegt“ steht die Formel „Zellen des Arrays = Länge · Zellen pro Element“, danach das Beispiel `[4]int16` mit 4 · 2 = 8 Zellen.
- Eine Liste nennt die drei Typen der Demo: `int16` mit 2 Zellen, `int32` mit 4 Zellen, `byte` mit 1 Zelle.
- Unter „Eine Zeile für das ganze Array“ steht: Die Namenstabelle im Modell hat für das Array eine einzige Zeile mit Name, Typ und der Adresse des ersten Elements.
- Am Ende steht der blaue Kasten „Teste dich“ mit zwei Fragen:
  - Wie viele Zellen belegt `[5]int32`? 20, denn 5 · 4 = 20.
  - Wie viele Zeilen hat die Namenstabelle für ein Array mit 1000 Elementen? Eine Zeile.

### Handgriffe

- Einen der drei Typen wählen. Eigene Typen lassen sich nicht eingeben.
- Fragt der Student nach einer Frage aus „Teste dich“, deren Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich das Ergebnis.

### Abschnitte des Kurstexts

- 6
- 4.3.4

## Schritt 2: Die Adresse eines Elements

Reiter: adresse

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: einen Index wählen“ mit einer kurzen Einleitung. Darin stehen vier Knöpfe `a[0]` bis `a[3]`. Darunter erscheint die Rechnung, zum Beispiel „Adresse von a[2] = 100 + 2 · 2 = 104“.
- Der Hauptspeicher zeigt die Zellen 100 bis 115 wie in Schritt 1, das Array `[4]int16` in den Zellen 100 bis 107. Die zwei Zellen des gewählten Elements sind orange umrandet. Rechts stehen die Namenstabelle mit einer Zeile und ein Kasten, der sagt, wie viele Elemente vor dem gewählten liegen und welche Zellen es belegt.
- Die Adressen: `a[0]` 100 und 101, `a[1]` 102 und 103, `a[2]` 104 und 105, `a[3]` 106 und 107.
- Nach der Demo unter „Die Rechnung“: Die Unterweisung sagt: Für `a[2]` gibt es keine Zeile in der Namenstabelle im Modell. Der Rechner kennt die Adresse des Arrays und den Typ und rechnet daraus die Adresse des Elements aus.
- Die Formel steht in einem eigenen Kasten: Adresse des Elements = Adresse des Arrays + Index · Zellen pro Element.
- Danach folgt das Beispiel: `var a [4]int16` beginnt an der Adresse 100, `a[2]` beginnt an 100 + 2 · 2 = 104 und belegt die Zellen 104 und 105.
- Unter „Warum die Zählung bei 0 beginnt“: Der Index gibt an, wie viele Elemente vor dem gesuchten liegen. Vor dem ersten liegt keines: 100 + 0 · 2 = 100.
- Unter „Jedes Element gleich schnell“: Für jedes Element braucht der Rechner genau eine Rechnung. Der Zugriff auf `a[3]` geht so schnell wie auf `a[0]`.
- Am Ende steht der blaue Kasten „Teste dich“ mit drei Fragen:
  - An welcher Adresse beginnt `a[3]`? 100 + 3 · 2 = 106, Zellen 106 und 107.
  - `var b [5]int32` beginnt an der Adresse 200. Wo beginnt `b[3]`? 200 + 3 · 4 = 212, Zellen 212 bis 215.
  - Dauert der Zugriff auf `a[999]` länger als auf `a[0]`? Nein, der Rechner rechnet in beiden Fällen einmal.

### Handgriffe

- Eines der Elemente `a[0]` bis `a[3]` wählen. Ein Index außerhalb lässt sich hier nicht wählen, das zeigt Schritt 4.
- Fragt der Student nach einer Frage aus „Teste dich“, deren Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich das Ergebnis.

### Abschnitte des Kurstexts

- 6.1

## Schritt 3: Ein Programm im Speicher

Reiter: speicher

### Aufbau der Darstellung

- Thomas' Beschluss vom 2026-12-20: Die Demo hat die gleiche Darstellung wie „Speichermodell: Zeiger“, mit einem Rahmen um die ganze Variable, einer Legende und getrennten Teilschritten für Lesen und Schreiben. Bis dahin hatte die Demo jede gelesene und beschriebene Zelle einzeln rot oder blau umrandet. Wie in „Speichermodell: Zeiger“ ist `a` grün und `i` gelb. Blau und Magenta stehen nur für die Rahmen, Rot steht auf den HTML-Seiten für Fehler.
- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: das Programm Zeile für Zeile“ mit einer kurzen Einleitung. Darin steht das Programm als nummerierte Liste: `var a [4]int16`, `a[0] = 17`, `a[2] = 1000`, `i := 3`, `a[i] = a[0] + a[2]`, `fmt.Println(a)`. Die Zeilen stehen im Rumpf von `main`.
- Die zuletzt ausgeführte Zeile steht weiß auf dunklem Grund. Die Zeilen davor sind blass.
- Darunter stehen drei Knöpfe: „nächster Teilschritt“, „einen Teilschritt zurück“ und „von vorn“.
- Jeder Klick führt einen Teilschritt aus. In jedem Teilschritt liest der Rechner höchstens eine Variable, oder er beschreibt eine. Die Zeilen 1 bis 4 und 6 brauchen je einen Teilschritt. Zeile 5 braucht vier: `i` lesen und die Adresse von `a[i]` berechnen, `a[0]` lesen, `a[2]` lesen und die Summe rechnen, `a[3]` beschreiben. Ein Element des Arrays zählt dabei als eigene Variable.
- Links liegt der Hauptspeicher: 32 Zellen mit den Adressen 100 bis 131. Darüber steht eine Legende: das blaue Schild „gelesen“, das magentafarbene Schild „beschrieben“ und „frei“ für graue Zellen. In jeder Zelle steht oben die Adresse und darunter das Bitmuster aus acht Bits.
- Eine freie Zelle ist weiß mit grauer Schrift. Die Zellen einer Variable haben eine Farbe, jede Variable eine andere. Die Elemente des Arrays sind abwechselnd hell und dunkel. Die gleiche Farbe steht vor dem Namen in der Namenstabelle.
- Ein Rahmen umschließt alle Zellen der Variable, die der letzte Teilschritt gelesen oder beschrieben hat, mit dem Schild „gelesen“ in Blau oder „beschrieben“ in Magenta. Bei `var a [4]int16` und `fmt.Println(a)` umschließt er das ganze Array, bei `a[0] = 17` nur die 2 Zellen von `a[0]`, bei `i := 3` die 8 Zellen von `i`. Auf einem schmalen Bildschirm läuft eine Variable über zwei Reihen, der Rahmen bleibt dann an der Bruchstelle offen.
- Unter dem Hauptspeicher steht eine Zelle groß: acht Bits als Knöpfe, über jedem Bit seine Wertigkeit. Darüber steht, zu welchem Element oder welcher Variable die Zelle gehört. Darunter steht, wie der Typ die Zellen zusammen als Zahl liest.
- Rechts steht die „Namenstabelle im Modell“ mit den Spalten Name, Typ, Adresse und Zellen. Darunter steht der Kasten „Was der Rechner in dieser Zeile tut“. Oben nennt er Zeile und Teilschritt, zum Beispiel „Zeile 5, Teilschritt 2 von 4“. Darunter stehen die Handlungen des Rechners als nummerierte Liste, mit den Adressen der Zellen. Die Sätze früherer Teilschritte derselben Zeile stehen grau darüber.
- Nach dem ganzen Programm gilt: `a` beginnt an der Adresse 100 und belegt die Zellen 100 bis 107. `a[0]` hat den Wert 17, `a[1]` den Wert 0, `a[2]` den Wert 1000, `a[3]` den Wert 1017. `i` beginnt an der Adresse 108, belegt die Zellen 108 bis 115 und hat den Wert 3, der in Zelle 115 steht. Die Ausgabe ist `[17 0 1000 1017]`.
- 1000 hat das Bitmuster 00000011 11101000. Die vorderen Bits stehen in Zelle 104, die hinteren in Zelle 105.
- Schaltet der Student ein Bit von Hand um, ändert sich der Wert. Die Namenstabelle bleibt gleich. Die folgenden Zeilen rechnen mit dem geänderten Wert.
- Nach der Demo unter „Was die Darstellung zeigt“: Der Rechner liest und beschreibt immer alle Zellen einer Variable zusammen, ein Element des Arrays ist eine eigene Variable. Deshalb markiert die Darstellung die ganze Variable mit einem Rahmen und einem Schild. Ein Teilschritt liest höchstens eine Variable oder beschreibt eine. Die Seite sagt, dass auch die Teilschritte ein Modell sind: Der Prozessor führt mehrere Maschinenbefehle aus, ihre Reihenfolge legt der Compiler fest.
- Unter „Was jede Zeile tut“: Die Unterweisung erklärt in einer Liste, was die sechs Zeilen tun: Zeile 1 reserviert 8 Zellen und füllt sie mit Nullen. Die Zeilen 2 und 3 beschreiben nur die 2 Zellen eines Elements. Zeile 4 legt `i` vom Typ `int` mit 8 Zellen direkt hinter dem Array an. Zeile 5 braucht vier Teilschritte: Sie liest den Wert von `i` und rechnet damit die Adresse von `a[i]` aus, liest `a[0]` und `a[2]`, rechnet die Summe und beschreibt zuletzt `a[3]`. Zeile 6 gibt alle Elemente in eckigen Klammern aus.
- Am Ende steht der blaue Kasten „Teste dich“ mit drei Fragen:
  - Welche Zellen beschreibt `a[2] = 1000`, mit welchem Bitmuster? 104 und 105, 00000011 11101000.
  - Welche Variable trägt im ersten Teilschritt von Zeile 5 den Rahmen? `i`, mit dem Schild „gelesen“. Erst im vierten Teilschritt trägt `a[3]` den Rahmen „beschrieben“.
  - Was gibt das Programm am Ende aus? `[17 0 1000 1017]`.

### Handgriffe

- „nächster Teilschritt“ wählen: Der Rechner führt den nächsten Teilschritt aus.
- „einen Teilschritt zurück“ wählen: Der Stand vor dem letzten Teilschritt kommt zurück, auch von Hand umgeschaltete Bits.
- „von vorn“ wählen: Alle Zellen sind wieder frei, die Namenstabelle zeigt noch keine Zeile.
- Eine Zelle im Hauptspeicher anklicken: Sie erscheint unten groß. Der Mauszeiger über einer Zelle hebt die Zellen ihres Elements hervor.
- Eine Zeile der Namenstabelle anklicken: Die letzte Zelle des ersten Elements oder der Variable erscheint unten groß.
- Ein Bit der groß gezeigten Zelle anklicken: Es wechselt zwischen 0 und 1.
- Das Programm lässt sich nicht ändern.

### Abschnitte des Kurstexts

- 6
- 6.1

## Schritt 4: Index außerhalb

Reiter: fallstrick

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: i auf 7 stellen“ mit einer kurzen Einleitung. Darin steht eine Anleitung in vier Punkten: das Programm bis Zeile 4 ausführen, Zelle 115 anklicken, das Bit mit der Wertigkeit 4 anschalten, sodass die Zelle 00000111 enthält und `i` den Wert 7 hat, dann den ersten Teilschritt von Zeile 5 ausführen.
- Der Knopf „bis Zeile 4 ausführen“ führt das Programm von vorn bis `i := 3` aus und zeigt Zelle 115 groß.
- Darunter steht dieselbe Demo wie in Schritt 3, mit demselben Stand. Was der Student in Schritt 3 getan hat, ist hier zu sehen, und umgekehrt.
- Mit `i` gleich 7 zeigt der Kasten „Was der Rechner in dieser Zeile tut“ im ersten Teilschritt von Zeile 5, in dem der Rechner `i` liest: Der Index 7 liegt außerhalb, Go bricht ab und meldet `panic: runtime error: index out of range [7] with length 4`. Ohne die Prüfung käme der Rechner auf 100 + 7 · 2 = 114, die Adresse liegt mitten in `i`. Danach ist das Programm abgebrochen. Der Rahmen „gelesen“ bleibt um `i`. Weiter geht es nur mit „einen Teilschritt zurück“ oder „von vorn“.
- Bei einem negativen Index meldet Go die Länge nicht, zum Beispiel `panic: runtime error: index out of range [-1]`. Die Demo gibt die Meldung in dieser Form wieder.
- Nach der Demo unter „Warum Go den Index prüft“: Die Unterweisung sagt: Das Array hat die Indizes 0 bis 3, die Rechnung aus Schritt 2 lässt sich aber mit jedem Index ausführen. Für den Index 7 ergibt sie 100 + 7 · 2 = 114, eine Adresse hinter dem Array in den Zellen einer anderen Variable.
- Go prüft den Index vor jedem Zugriff und bricht das Programm ab, wenn er außerhalb liegt. Ohne die Prüfung würde der Rechner Zellen einer anderen Variable lesen oder überschreiben.
- Bei einem Index aus einer Variable prüft Go zur Laufzeit. Die Seite zeigt die Meldung `panic: runtime error: index out of range [7] with length 4`.
- Bei einem konstanten Index wie `a[7]` meldet schon der Compiler: `invalid argument: index 7 out of bounds [0:4]`.
- Am Ende steht der blaue Kasten „Teste dich“ mit zwei Fragen:
  - `i` hat vor Zeile 5 den Wert 5: Auf welche Adresse käme der Rechner ohne Prüfung, zu welcher Variable gehört sie? 100 + 5 · 2 = 110, die Zellen 110 und 111 gehören zu `i`. Go meldet `index out of range [5] with length 4`.
  - `i` hat den Wert 4: Was meldet Go? `panic: runtime error: index out of range [4] with length 4`. Ohne Prüfung käme der Rechner auf 108, dort beginnt `i`.

### Handgriffe

- „bis Zeile 4 ausführen“ wählen.
- Alle Handgriffe der Demo aus Schritt 3: Teilschritte ausführen, zurück, von vorn, Zellen anklicken, Bits umschalten.
- Das Programm lässt sich nicht ändern. Den Wert von `i` ändert der Student nur über die Bits im Hauptspeicher. In Go selbst lässt sich ein Bit nicht so von Hand umschalten.

### Abschnitte des Kurstexts

- 6.1

## Schritt 5: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Fünf Fragen mit je vier Antworten als Knöpfe A bis D: wie viele Zellen und Zeilen in der Namenstabelle `var w [6]int16` braucht; an welcher Adresse `w[4]` beginnt, wenn `w` an der Adresse 120 beginnt; warum das erste Element den Index 0 hat; was im Programm aus Schritt 3 mit `i := 6` in Zeile 5 geschieht; ob der Zugriff auf `a[499]` länger dauert als auf `a[0]`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 6
- 6.1

## Schritt 6: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz sagt: vier kleine Programme, das erste ist das Programm aus Schritt 3. Der Student soll vorab die Ausgabe oder die Meldung von Go überlegen.
- Drei Vorschläge: im Programm „Ein Programm im Speicher“ `i := 3` durch `i := 4` ersetzen; dort `a[2] = 1000` durch `a[2] = 40000` ersetzen; im Programm „Drei Arrays“ prüfen, ob `len` Elemente oder Zellen zählt.
- Ein Kasten mit vier Programmen zur Auswahl. Dort steht ein Editor mit „Ausführen“, wenn die Lektion im Editorlotsen läuft:
  - „Ein Programm im Speicher“: das Programm aus Schritt 3. Ausgabe `[17 0 1000 1017]`. Mit `i := 4` bricht das Programm zur Laufzeit ab mit `panic: runtime error: index out of range [4] with length 4`. Mit `a[2] = 40000` übersetzt Go das Programm nicht und meldet in Zeile 8: `cannot use 40000 (untyped int constant) as int16 value in assignment (overflows)`.
  - „Index außerhalb“: wie das erste, aber mit `i := 7`. Go übersetzt das Programm. Beim Ausführen bricht es in Zeile 10 der Datei ab, das ist Zeile 5 des Rumpfs, mit `panic: runtime error: index out of range [7] with length 4`. Das ist ein Abbruch zur Laufzeit, keine Meldung des Compilers.
  - „Konstanter Index“: mit `a[7] = a[0] + a[2]`. Go übersetzt das Programm nicht und meldet in Zeile 9: `invalid argument: index 7 out of bounds [0:4]`.
  - „Drei Arrays“: `var x [4]int16`, `var y [3]int32`, `var z [8]byte`, `fmt.Println(x, y, z)`, `fmt.Println(len(x), len(y), len(z))`. Ausgabe `[0 0 0 0] [0 0 0] [0 0 0 0 0 0 0 0]` und `4 3 8`. `len` zählt die Elemente, nicht die Zellen. Im Modell belegt `x` 8, `y` 12 und `z` 8 Zellen.
- Jedes Programm hat `package main`, `import "fmt"` und `func main`. Keines verwendet Slices.
- Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Programmierübung: Sortieren mit Bubble Sort“ und die zwei späteren Lektionen mit demselben Modell, zu Zeigern in Kapitel 7 und zum Verbund in Kapitel 8.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 6
- 6.1

## Schritt 7: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion zu Kapitel 6 und Abschnitt 6.1 gehört. Ein zweiter sagt, dass im Kurstext zu Arrays im Speicher nur eine Fußnote steht.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
- Aus dem Kurstext stammen: das Array als Folge von Elementen desselben Typs unter einem Namen, der Array-Typ mit Länge und Element-Typ und der Null-Wert der Elemente (Kapitel 6, Seiten 151–154); der Index ab 0, der Zugriff mit Index und die Meldungen bei ungültigem Index, beim Übersetzen für einen konstanten Index und zur Laufzeit für einen Index aus einer Variable (6.1, Seiten 154–155); die Größe von `int16`, `int32` und `byte` in Bit (4.3.4, Seite 63).
- Nicht im Kurstext stehen: Zellen mit Adressen, die Namenstabelle im Modell, dass die Elemente lückenlos hintereinander liegen, die Zahl der Zellen eines Arrays, die Rechnung für die Adresse eines Elements, die Adresse ohne Prüfung, das Programm Zeile für Zeile, alle Fragen und Programme. Die Gründe unter „Warum ein Speichermodell für Arrays?“ ergänzt die Lektion.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2, Seiten 8–10, zusammengesetzte Typen, mit der Lektion „Variablen, Typen und Speicher“, Schritt 3; 4.3.4, Seite 63, mit der Lektion „Speichermodell: Name, Typ und Adresse“, Schritt 1; 6.1, Seiten 154–155, mit der Lektion „Arrays in Go“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2
- 4.3.4
- 6
- 6.1
