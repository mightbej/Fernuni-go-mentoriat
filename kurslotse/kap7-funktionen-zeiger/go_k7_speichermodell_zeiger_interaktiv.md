# Speichermodell: Zeiger in Go

Die Seite zeigt im Modell, was ein Zeiger im Hauptspeicher ist: eine Variable, in deren Zellen die Adresse einer anderen Variable steht. Schritt 1 zeigt, was nach `p := &b` in den Zellen von `p` steht. Schritt 2 zeigt, welche Variable der Rechner bei `*p = 2000` liest und welche er beschreibt. Schritt 3 lässt den Studenten im Modell ein Bit der Adresse umschalten. Schritt 4 ist ein Quiz mit fünf Fragen, Schritt 5 bietet vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Kapitel 7 und zu Abschnitt 7.4 des Kurstexts. Sie ist die dritte von vier HTML-Seiten mit dem gleichen Modell.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben. Die Reiterfolge ist die aller neuen Lektionen.

Für alle Schritte gilt:

- Der Hauptspeicher ist eine Reihe von Zellen. Jede Zelle fasst 8 Bit, also 1 Byte. Jede Zelle hat eine Nummer, ihre Adresse.
- Neben dem Hauptspeicher zeigt die Seite eine Namenstabelle im Modell. In jeder Zeile stehen ein Name, ein Typ und eine Adresse. Der Wert einer Variable steht nur im Hauptspeicher.
- Die Seite sagt dazu wörtlich: „Diese Tabelle gibt es so nicht. Sie ist ein Modell dafür, wie der Compiler einem Namen einen Typ und eine Adresse zuordnet. Das laufende Programm kennt nur noch Adressen.“ Der Rechner führt keine solche Tabelle und schlägt beim Lauf keinen Namen nach. Auch die kleinen Adressen 100 bis 115 gibt es so nicht. Ein echter Rechner hat Milliarden von Zellen und entsprechend große Adressen.
- Ein Zeiger ist eine Variable. In ihren Zellen steht eine Zahl, die Adresse einer anderen Variable. Im Modell belegt jeder Zeiger 8 Zellen, gleich auf welchen Typ er zeigt, weil auf einem 64-Bit-Rechner jede Adresse 64 Bit hat.
- Ein Typ wie `*int32` heißt Zeiger-Typ. Er legt zweierlei fest: In den Zellen steht eine Adresse, und an dieser Adresse liegt ein `int32`, also 4 Zellen.
- `&` ist der Adressoperator, `*` vor einem Zeiger der Dereferenzierungsoperator. So heißen sie im Kurstext.
- `&b` liest keine Zelle. Im Modell hat der Compiler die Adresse von `b` beim Übersetzen festgelegt, sie steht in der Namenstabelle. Die echte Adresse entsteht erst, wenn das Programm läuft, und ist bei jedem Lauf eine andere.
- `*p` braucht immer zuerst einen Lesezugriff auf `p`: Der Rechner liest die Adresse aus den Zellen des Zeigers. Erst danach liest oder beschreibt er die Zellen an dieser Adresse.
- Die Darstellung markiert die ganze Variable und nicht einzelne Zellen. Eine Markierung umschließt alle Zellen der Variable, die der letzte Teilschritt gelesen oder beschrieben hat. An der Markierung hängt ein Schild: „gelesen“ auf blauem Grund oder „beschrieben“ auf magentafarbenem Grund. Über dem Hauptspeicher steht dazu eine Legende. Läuft eine Variable über zwei Reihen von Zellen, hat jede Reihe ein Stück der Markierung mit eigenem Schild, und die Markierung ist an der Bruchstelle offen.
- Eine Programmzeile besteht aus einem oder zwei Teilschritten. Jeder Klick auf „nächster Teilschritt“ führt einen Teilschritt aus. In einem Teilschritt liest der Rechner höchstens eine Variable, oder er beschreibt eine. Lesen und Schreiben geschehen nie im selben Klick.
- Der Pfeil im Hauptspeicher führt vom Zeiger zu der Zelle, deren Adresse in ihm steht. Er gehört nur zur Darstellung. Im Hauptspeicher steht kein Pfeil, sondern eine Zahl.
- Das Modell vereinfacht. Die Adressen sind erfunden. Ein Wert aus mehreren Zellen steht im Modell so, dass die vorderen Bits in der Zelle mit der kleineren Adresse stehen. Ein echter Rechner mit Intel- oder AMD-Prozessor legt die Zellen in umgekehrter Reihenfolge ab. Das steht nicht auf der Seite und nicht im Kurstext.
- Zellen, die Adressen 100 bis 115 und die Namenstabelle im Modell stehen nicht im Kurstext. Die Seite sagt das. Im Kurstext heißt es in Abschnitt 7.4: Der Wert eines Zeigers ist die Adresse, unter der eine Variable im Speicher abgelegt ist.
- In Go lässt sich eine Adresse nicht von Hand verstellen und mit einem Zeiger lässt sich nicht rechnen. Nur das Modell erlaubt in Schritt 3, ein Bit im Zeiger umzuschalten. Die Seite sagt das deutlich.
- `new` und Variablen ohne Namen behandelt diese Lektion nicht. Sie stehen in der Lektion „Zeiger als Rückgabe, Lebenszeit und new“. `nil` kommt auf der Seite nicht vor.
- Die Lektion setzt das Modell aus den Lektionen „Speichermodell: Name, Typ und Adresse“ zu Kapitel 4 und „Speichermodell: Arrays“ zu Kapitel 6 voraus, dazu aus der Lektion „Zeiger in Go“ den Adressoperator und den Dereferenzierungsoperator.
- Jeder Schritt 1 bis 3 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt den blauen Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung.
- Die Abschnitte des Kurstexts nennt die Seite nur im Reiter „Bezug zum Kurstext“, nicht im Text der Schritte.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. In den Schritten 1 bis 3 kann der Student keinen eigenen Code eingeben.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf den Lektionen „Speichermodell: Name, Typ und Adresse“, „Speichermodell: Arrays“ und „Zeiger in Go“ aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung und einem Link:
  - Was steht in der Namenstabelle im Modell, und was nicht? Zu jedem Namen der Typ und die Adresse, der Wert nicht. Die Auflösung sagt, dass es die Tabelle so nicht gibt. Link auf Schritt 1 der Lektion „Speichermodell: Name, Typ und Adresse“.
  - `var a [4]int16` beginnt an der Adresse 100. Wo beginnt `a[3]`? An 100 + 3 · 2 = 106. Der Rechner rechnet mit Adressen wie mit jeder anderen Zahl. Link auf Schritt 2 der Lektion „Speichermodell: Arrays“.
  - Was liefert `&b`, was bedeutet `*p`? `&b` liefert die Adresse von `b`, `*p` steht für die Variable, deren Adresse in `p` steht. Link auf Schritt 2 der Lektion „Zeiger in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.4

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text stellt die Frage der Lektion: Was steht in den Zellen eines Zeigers?
- Ein Absatz erinnert an das Modell mit Zellen, Adressen und der Namenstabelle im Modell. Danach steht, dass es die Tabelle und die kleinen Adressen 100 bis 115 so nicht gibt.
- Ein Absatz führt zum Zeiger: Eine Adresse ist selbst nur eine Zahl, eine Zahl lässt sich in einer Variable ablegen, eine Variable mit einer Adresse in ihren Zellen ist ein Zeiger.
- Unter „Was die Darstellung zeigt“ steht: Der Rechner liest und beschreibt immer alle Zellen einer Variable zusammen. Deshalb umschließt eine Markierung alle Zellen der Variable, mit dem Schild „gelesen“ oder „beschrieben“. Eine Programmzeile braucht einen oder zwei Teilschritte, jeder Klick führt einen aus.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum der Blick in den Hauptspeicher?“ mit vier Punkten: den Stern verstehen, `*p = 2000` ändert `b`, ohne `b` zu nennen; die Kosten einer Übergabe abschätzen, ein Zeiger belegt 8 Zellen, gleich wie groß die Variable ist, deshalb kopiert `kulanz(&punkte)` nur eine Adresse; die Regeln von Go verstehen, Go lässt kein Rechnen mit Zeigern zu, Schritt 3 zeigt im Modell, was eine verstellte Adresse anrichten würde; Vorbereitung auf Kapitel 9, Zeiger verbinden Variablen zu verketteten Listen und binären Bäumen.
- Unter „Wie die Lektion vorgeht“ nennt eine Liste die fünf Schritte.
- Ein gelber Kasten sagt, dass das Modell vereinfacht und dass Zellen, Adressen und Namenstabelle nicht im Kurstext stehen.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.4

## Schritt 1: Ein Zeiger im Speicher

Reiter: zeiger

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was steht nach Zeile 3 in den Zellen von p?“ mit einer kurzen Einleitung. Der Student soll das Programm bis zum Ende von Zeile 3 ausführen. Das sind vier Teilschritte.
- Das Programm steht als nummerierte Liste mit fünf Zeilen: `var b int32`, `b = 1000`, `p := &b`, `*p = 2000`, `fmt.Println(b)`. Die Zeilen stehen im Rumpf von `main`. Die Zeile, zu der der letzte Teilschritt gehört, steht weiß auf dunklem Grund mit gelbem Strich. Die Zeilen davor sind hell, die Zeilen danach blass.
- Darunter stehen drei Knöpfe: „nächster Teilschritt“, „einen Teilschritt zurück“ und „von vorn“.
- Links liegt der Hauptspeicher: 16 Zellen mit den Adressen 100 bis 115, auf einem breiten Bildschirm in zwei Reihen zu je 8 Zellen. In jeder Zelle steht oben die Adresse und darunter das Bitmuster aus acht Bits.
- Über dem Hauptspeicher steht die Legende: ein blaues Schild „gelesen“ mit dem Satz „Diese Variable hat der Teilschritt gelesen.“ und ein magentafarbenes Schild „beschrieben“ mit dem Satz „Diese Variable hat der Teilschritt beschrieben.“
- Eine freie Zelle ist weiß mit grauer Schrift. Die Zellen von `b` sind grün, die Zellen von `p` gelb. Die gleiche Farbe steht vor dem Namen in der Namenstabelle. Einzelne Zellen werden nicht rot oder blau umrandet.
- Die Markierung mit dem Schild umschließt alle Zellen der Variable, die der letzte Teilschritt gelesen oder beschrieben hat. `p` belegt die Zellen 104 bis 111 und läuft über zwei Reihen. Seine Markierung besteht dann aus zwei Stücken, jedes mit Schild.
- Unter dem Hauptspeicher steht eine Zelle groß: acht Bits als Knöpfe, über jedem Bit seine Wertigkeit. Darüber steht, zu welcher Variable die Zelle gehört. Darunter steht, wie der Typ die Zellen zusammen als Zahl oder als Adresse liest. Für eine Zelle von `p` steht dort zusätzlich, wohin die Adresse führt und welche Zellen `*p` erreicht.
- Rechts steht die „Namenstabelle im Modell“ mit den Spalten Name, Typ, Adresse und Zellen. Darunter steht der Kasten „Was der Rechner in dieser Zeile tut“. Er nennt oben die Zeile und den Teilschritt, zum Beispiel „Zeile 3, Teilschritt 1 von 2“, und darunter die Teilschritte dieser Zeile als nummerierte Liste. Frühere Teilschritte der Zeile sind grau. Der Kasten nennt die Zellen mit ihren Adressen, zum Beispiel „Der Rechner schreibt 1000 in die Zellen 100 bis 103“.
- Die sieben Teilschritte des ganzen Programms:
  - Zeile 1, ein Teilschritt: Der Rechner reserviert die Zellen 100 bis 103 für `b` und schreibt 0 hinein. `b` ist als „beschrieben“ markiert.
  - Zeile 2, ein Teilschritt: Der Rechner schreibt 1000 in die Zellen 100 bis 103, Bitmuster 00000000 00000000 00000011 11101000. `b` ist als „beschrieben“ markiert.
  - Zeile 3, Teilschritt 1: `&b` ist die Adresse 100 aus der Namenstabelle. Der Rechner liest keine Zelle. Keine Variable ist markiert, in der Namenstabelle ist die Zeile von `b` gelb hinterlegt.
  - Zeile 3, Teilschritt 2: Der Rechner reserviert die Zellen 104 bis 111 für `p` und schreibt die Zahl 100 hinein. In Zelle 111 steht 01100100, in den Zellen 104 bis 110 stehen Nullen. `p` ist als „beschrieben“ markiert. Der Pfeil führt von Zelle 104 zu Zelle 100.
  - Zeile 4, Teilschritt 1: Der Rechner liest die Zellen 104 bis 111 und findet die Zahl 100. `p` ist als „gelesen“ markiert.
  - Zeile 4, Teilschritt 2: Der Rechner schreibt 2000 in die Zellen 100 bis 103, Bitmuster 00000000 00000000 00000111 11010000. `b` ist als „beschrieben“ markiert.
  - Zeile 5, ein Teilschritt: Der Rechner liest die Zellen 100 bis 103, `b` ist als „gelesen“ markiert. Die Ausgabe ist `2000` und steht unten im Kasten.
- Nach der Demo unter „Ein Zeiger ist eine Variable“: `p` hat in der Namenstabelle eine Zeile wie jede Variable, Name `p`, Typ `*int32`, Adresse 104. In seinen Zellen steht die Zahl 100, die Adresse von `b`.
- Unter „Was der Typ `*int32` festlegt“: Der Zeiger-Typ legt fest, dass in den Zellen eine Adresse steht und dass an dieser Adresse ein `int32` liegt, also 4 Zellen.
- Unter „Jeder Zeiger belegt 8 Zellen“: Auf einem 64-Bit-Rechner hat jede Adresse 64 Bit. Ein `int8` belegt 1 Zelle, ein Zeiger vom Typ `*int8` 8 Zellen. Für die Adresse 100 genügt die Zelle 111.
- Unter „`&b` liest keine Zelle“: Der Adressoperator liefert die Adresse, die der Compiler festgelegt hat. Der Wert 1000 spielt keine Rolle. Deshalb zeigt der erste Teilschritt von Zeile 3 keine Markierung.
- Unter „Der Pfeil“: Er gehört nur zur Darstellung. Im Hauptspeicher steht die Zahl 100.
- Am Ende steht der blaue Kasten „Teste dich“ mit drei Fragen:
  - `var k int16` beginnt an der Adresse 100, danach `q := &k`. Welche Zellen belegt `q`, welche Zahl steht darin? Die Zellen 102 bis 109, darin die Zahl 100.
  - Ändert `b = 5` die Zahl in den Zellen von `p`? Nein, `b` bleibt an der Adresse 100.
  - Welcher Zeiger belegt mehr Zellen, `*int32` oder `*int8`? Beide belegen 8 Zellen.

### Handgriffe

- „nächster Teilschritt“ wählen: Der Rechner führt den nächsten Teilschritt aus.
- „einen Teilschritt zurück“ wählen: Der Stand vor dem letzten Teilschritt kommt zurück, auch von Hand umgeschaltete Bits.
- „von vorn“ wählen: Alle Zellen sind wieder frei, die Namenstabelle zeigt noch keine Zeile.
- Eine Zelle im Hauptspeicher anklicken: Sie erscheint unten groß. Der Mauszeiger über einer Zelle hebt die Zellen ihrer Variable hervor.
- Eine Zeile der Namenstabelle anklicken: Die letzte Zelle der Variable erscheint unten groß.
- Ein Bit der groß gezeigten Zelle anklicken: Es wechselt zwischen 0 und 1.
- Das Programm lässt sich nicht ändern.
- Fragt der Student nach einer Frage aus „Teste dich“, deren Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich das Ergebnis.

### Abschnitte des Kurstexts

- 7.4
- 4.3.4

## Schritt 2: Zugriff über den Zeiger

Reiter: zugriff

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: welche Zellen liest und beschreibt der Rechner bei *p = 2000?“ mit einer kurzen Einleitung. Der Knopf „bis Zeile 3 ausführen“ führt das Programm von vorn bis zum Ende von Zeile 3 aus und zeigt Zelle 111 groß.
- Darunter steht dieselbe Demo wie in Schritt 1, mit demselben Stand. Was der Student in Schritt 1 getan hat, ist hier zu sehen, und umgekehrt.
- Zeile 4, `*p = 2000`, braucht zwei Teilschritte: Im ersten ist `p` als „gelesen“ markiert, der Rechner liest die Zellen 104 bis 111 und findet die Zahl 100. Im zweiten ist `b` als „beschrieben“ markiert, der Rechner schreibt 2000 in die Zellen 100 bis 103.
- Zeile 5, `fmt.Println(b)`, braucht einen Teilschritt: `b` ist als „gelesen“ markiert, die Ausgabe ist `2000`.
- Nach der Demo unter „Zwei Teilschritte für `*p = 2000`“: `*p` heißt, geh zu der Adresse, die in `p` steht. Eine Liste nennt die zwei Teilschritte.
- Unter „Woher der Rechner die Zahl der Zellen kennt“: In `p` steht nur die Adresse 100. Der Typ `*int32` legt fest, dass dort 4 Zellen liegen.
- Unter „`b` ändert sich, ohne genannt zu werden“: Zu den Zellen 100 bis 103 führen zwei Wege, der Name `b` und die Adresse in `p`.
- Unter „Lesen über den Zeiger“: Für `fmt.Println(*p)` liest der Rechner zuerst `p` und dann die 4 Zellen ab der Adresse 100. Das sind zwei Lesezugriffe in zwei Teilschritten. Diese Zeile steht nicht im Programm der Demo.
- Am Ende steht der blaue Kasten „Teste dich“ mit drei Fragen:
  - Welche Variable ist im ersten Teilschritt von Zeile 4 markiert, mit welchem Schild? `p` mit „gelesen“, erst danach `b` mit „beschrieben“.
  - Ein Programm mit `var t int32`, `t = 7`, `u := &t`, `*u = *u + 1`, `fmt.Println(t)`: Die Ausgabe ist `8`. Für `*u` rechts liest der Rechner `u` und dann `t`, für `*u` links liest er `u` und beschreibt `t`.
  - Was wollte `p = 2000` ohne Stern beschreiben? Die Zellen von `p` selbst, 104 bis 111. Go übersetzt die Zeile nicht und meldet dazu `cannot use 2000 (untyped int constant) as *int32 value in assignment`.

### Handgriffe

- „bis Zeile 3 ausführen“ wählen.
- Alle Handgriffe der Demo aus Schritt 1: Teilschritte ausführen, zurück, von vorn, Zellen anklicken, Bits umschalten.
- Das Programm lässt sich nicht ändern.

### Abschnitte des Kurstexts

- 7.4

## Schritt 3: Die Adresse verstellen

Reiter: verstellen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was geschieht, wenn in p die Zahl 101 steht?“. Die Einleitung sagt: In Go lässt sich eine Adresse nicht von Hand verstellen. Nur das Modell erlaubt es, damit der Student sieht, dass eine Adresse eine Zahl ist.
- Eine Anleitung in vier Punkten: „bis Zeile 3 ausführen“ wählen, danach zeigt die Demo Zelle 111 groß, sie enthält 01100100; das Bit mit der Wertigkeit 1 einschalten, die Zelle enthält dann 01100101 und in `p` steht die Zahl 101; ansehen, wohin der Pfeil führt und welche Zellen die gestrichelte Linie umschließt; die Zeilen 4 und 5 ausführen.
- Darunter steht dieselbe Demo wie in Schritt 1 und 2, mit demselben Stand.
- Nur in diesem Schritt umschließt eine gestrichelte schwarze Linie mit dem Schild `*p` die 4 Zellen, die `*p` erreicht. Die Legende hat dafür einen dritten Eintrag: „Diese Zellen erreicht `*p`.“
- Mit der Zahl 101 in `p` führt der Pfeil zu Zelle 101. Die gestrichelte Linie umschließt die Zellen 101 bis 104: 3 Zellen von `b` und 1 Zelle von `p`. Unter der großen Zelle steht: „Die Adresse 101 liegt mitten in b. *p erreicht die Zellen 101 bis 104: 3 Zellen von b und 1 Zelle von p. In Go kann das nicht geschehen.“
- Führt der Student dann Zeile 4 aus, liest der Rechner im ersten Teilschritt `p` und findet 101. Im zweiten Teilschritt schreibt das Modell 2000 in die Zellen 101 bis 104. Die Markierung „beschrieben“ umschließt diese vier Zellen und damit keine einzelne Variable. Danach hat `b` den Wert 7, denn in den Zellen 100 bis 103 steht 00000000 00000000 00000000 00000111. In `p` steht die Zahl 14987979559889010789, denn in Zelle 104 steht jetzt 11010000. Diese Adresse gibt es im Modell nicht, der Pfeil und die gestrichelte Linie verschwinden. Zeile 5 gibt im Modell `7` aus. Das alles ist nur im Modell möglich und nicht mit Go nachzustellen.
- Steht in `p` eine Zahl, ab der keine 4 Zellen des Modells liegen, führt das Modell Zeile 4 nicht aus und sagt das im Kasten.
- Nach der Demo unter „Eine Adresse ist eine Zahl“: 01100100 steht für 100, 01100101 für 101.
- Unter „Was `*p` mit der Adresse 101 erreicht“: Der Typ `*int32` gilt weiter, `*p` erreicht die Zellen 101 bis 104. Der Rechner würde sie als eine einzige Zahl lesen oder beschreiben. Im Modell hat `b` nach Zeile 4 den Wert 7, und in `p` steht keine Adresse des Modells mehr.
- Unter „Warum das in Go nicht geschehen kann“: Eine Adresse entsteht in Go mit `&` oder über `new`, mit Link auf die Lektion „Zeiger als Rückgabe, Lebenszeit und new“. Mit einem Zeiger lässt sich nicht rechnen. Für `p++` meldet Go `invalid operation: p++ (non-numeric type *int32)`, für `p = p + 1` meldet Go `invalid operation: p + 1 (mismatched types *int32 and untyped int)`. Eine Adresse in einem Zeiger vom Typ `*int32` führt deshalb immer zum Anfang eines `int32`.
- Am Ende steht der blaue Kasten „Teste dich“ mit drei Fragen:
  - In `p` steht 102. Welche Zellen erreicht `*p`? 102 bis 105, zwei Zellen von `b` und zwei von `p`.
  - In Zelle 111 steht 01101000. Welche Zahl steht in `p`, wohin führt der Pfeil? 64 + 32 + 8 = 104, zur ersten Zelle von `p` selbst.
  - Welches Bit macht aus 100 die Zahl 108? Das Bit mit der Wertigkeit 8. `*p` erreicht dann die Zellen 108 bis 111.
  - Warum lässt Go das Rechnen mit Zeigern nicht zu? Eine errechnete Adresse kann mitten in einer Variable liegen, ein Zugriff trifft dann Zellen von zwei Variablen. Ohne Rechnen führt jede Adresse zum Anfang einer Variable mit dem passenden Typ.

### Handgriffe

- „bis Zeile 3 ausführen“ wählen.
- Alle Handgriffe der Demo aus Schritt 1: Teilschritte ausführen, zurück, von vorn, Zellen anklicken, Bits umschalten.
- Das Programm lässt sich nicht ändern. Die Adresse in `p` ändert der Student nur über die Bits im Hauptspeicher. In Go selbst lässt sich ein Bit nicht so von Hand umschalten.

### Abschnitte des Kurstexts

- 7.4

## Schritt 4: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Fünf Fragen mit je vier Antworten als Knöpfe A bis D: welche Zahl in `q` steht, wenn `x` im Modell an der Adresse 200 beginnt und der Zeiger `q` mit `q := &x` direkt dahinter liegt (200); was ein Programm mit `*z = 40` für `n` ausgibt (40); welche Zellen der Rechner für `&b` liest (keine); welche Zellen `*z` erreicht, wenn in einem Zeiger vom Typ `*int32` die Zahl 302 steht (302 bis 305); wie viele Zellen ein Zeiger auf ein Array vom Typ `[100]int16` belegt (8).
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 7.4

## Schritt 5: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz sagt: vier kleine Programme, das erste ist das Programm aus den Schritten 1 bis 3. Der Student soll vorab die Ausgabe oder die Meldung von Go überlegen.
- Drei Vorschläge: im Programm „Ein Programm im Speicher“ die Zeile `fmt.Println(p)` ergänzen; dort `fmt.Println(b)` durch `fmt.Println(*p)` ersetzen; im Programm „Zellen zählen“ den Typ von `k` in `int16` ändern.
- Ein Kasten mit vier Programmen zur Auswahl. Dort steht ein Editor mit „Ausführen“, wenn die Lektion im Editorlotsen läuft:
  - „Ein Programm im Speicher“: das Programm aus den Schritten 1 bis 3. Ausgabe `2000`. Mit `fmt.Println(p)` gibt Go zusätzlich eine Adresse als Hexadezimalzahl aus, zum Beispiel `0xc8a31b060d0`. Anders als im Modell entsteht die echte Adresse erst, wenn das Programm läuft. Die Zahl ist deshalb auf jedem Rechner und bei jedem Lauf eine andere. Mit `fmt.Println(*p)` statt `fmt.Println(b)` bleibt die Ausgabe `2000`.
  - „Zwei Zeiger, eine Variable“: `q := p` kopiert die Adresse, `*q = 3000`. Ausgabe `3000 3000 3000` und `true`. In `p` und `q` steht die gleiche Adresse, beide führen zu `b`.
  - „Zellen zählen“: `fmt.Println(unsafe.Sizeof(b), unsafe.Sizeof(p))` und das Gleiche für `k` vom Typ `int8` und `q := &k`. Ausgabe `4 8` und `1 8`. Mit `k` vom Typ `int16` lautet die zweite Zeile `2 8`. Das Programm importiert `fmt` und `unsafe`. `unsafe.Sizeof` nennt die Zahl der Byte einer Variable. Das Paket `unsafe` kommt im Kurstext nicht vor und dient hier nur zum Nachzählen, die Seite sagt das.
  - „Mit einem Zeiger rechnen“: mit der Zeile `p++`. Go übersetzt das Programm nicht und meldet in Zeile 9: `invalid operation: p++ (non-numeric type *int32)`.
- Jedes Programm hat `package main`, einen Import und `func main`. Keines verwendet `new` oder Slices.
- Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Zeiger als Rückgabe, Lebenszeit und new“, die drei weiteren Lektionen mit demselben Modell zu Kapitel 4, 6 und 8 und das Quiz „Funktionen, Zeiger und Rekursion“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 7.4

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion zu Abschnitt 7.4 gehört. Ein zweiter sagt, dass im Kurstext steht, dass der Wert eines Zeigers eine Adresse ist.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
- Aus dem Kurstext stammen: der Zeiger als Variable, deren Wert eine Adresse ist, der Zeiger-Typ, der Adressoperator, der Dereferenzierungsoperator und die Zuweisung über einen Zeiger (7.4, Seiten 173–178); die Größe von `int32` in Bit (4.3.4, Seite 63).
- Nicht im Kurstext stehen: Zellen mit Adressen, die Namenstabelle im Modell, Markierungen, Schilder und Teilschritte, dass ein Zeiger 8 Zellen belegt, dass `&b` keine Zelle liest, der Pfeil, das Umschalten eines Bits im Zeiger, die zwei Meldungen von Go zum Rechnen mit einem Zeiger, das Paket `unsafe`, alle Fragen und Programme.
- Zum Block „Warum der Blick in den Hauptspeicher?“: Dass Zeiger die verketteten Listen und binären Bäume in Kapitel 9 tragen, stammt aus dem Kurstext (7.4.6, Seite 184). Die übrigen Gründe ergänzt die Lektion.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2, Seiten 8–10, Speicherplatz, mit der Lektion „Variablen, Typen und Speicher“, Schritt 4; 4.3.4, Seite 63, mit der Lektion „Speichermodell: Name, Typ und Adresse“, Schritt 1; 7.3 und 7.4, Seiten 171–178, mit der Lektion „Zeiger in Go“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2
- 4.3.4
- 7.3
- 7.4
