# Zeiger als Rückgabe, Lebenszeit und new

Die Seite ist die neue, kurze Lektion 4 zu Kapitel 7. Sie zeigt, wie eine Funktion einen Zeiger auf ihre lokale Variable zurückliefert, wie lange eine Variable lebt und wie `new` eine Variable ohne Namen erzeugt. Schritt 4 ist ein Quiz mit fünf Fragen, Schritt 5 hat drei kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 7.4.2 bis 7.4.6 des Kurstexts, Seiten 180–184.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-25 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das begleitende Beispiel ist die Funktion `neuerZaehler`: `func neuerZaehler() *int {`, `z := 0`, `return &z`, `}`. Sie liefert die Adresse ihrer lokalen Variable `z` zurück.
- Am Ende des Aufrufs endet nur der Name `z`. Die Variable bleibt bestehen, solange ein Zeiger auf sie zeigt. Jeder Aufruf erzeugt eine neue Variable.
- Der Gültigkeitsbereich ist der Teil des Programmtexts, in dem der Name einer Variable gilt. Die Lebenszeit ist der Zeitraum im Lauf des Programms, in dem es die Variable gibt. Jeder Zeiger mit der Adresse einer Variable ist ein Verweis auf sie. Gilt der Name nicht mehr und enthält kein Zeiger mehr die Adresse, ist die Variable unerreichbar. Dann endet ihre Lebenszeit, und der Garbage-Collector von Go gibt ihren Speicherplatz frei.
- `new(T)` erzeugt eine Variable vom Typ `T`, gibt ihr den Null-Wert und liefert ihre Adresse vom Typ `*T`. Eine solche Variable heißt anonyme oder unbenannte Variable.
- Die Lektion verwendet eigene Beispiele statt der Beispiele des Kurstexts. `giveMeFive`, `neueIntVar`, `neueIntVarNew` und die Schleife mit `for i := range 10` stehen nur im Reiter „Bezug zum Kurstext“.
- Die Demos im Einzelschritt sind zweispaltig: links das Programm mit Zeilennummern, rechts die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, darunter die Rahmen, in Schritt 1 und 2 der Kasten „Rückgabe“, ein Kasten mit dem Satz zum Schritt und die Ausgabe. Gelb ist die Zeile, die gerade läuft. Ein grüner Strich links zeigt eine Zeile, die schon gelaufen ist, ein blauer Strich die Zeile, in der `main` auf das Ende eines Aufrufs wartet.
- Ein grauer Rahmen steht für eine Funktion, die gerade läuft, mit ihren Variablen als Kästen. Ein gestrichelter grauer Rahmen gehört zu einer Funktion, die eben zu Ende gegangen ist.
- Der grüne Rahmen „Variablen ohne gültigen Namen“ sammelt die Variablen, deren Name nicht mehr gilt oder die nie einen hatten und die das Programm nur über einen Zeiger erreicht. Für diese Variablen hält Go den Speicherplatz weiter bereit, auch wenn der Aufruf geendet hat. Das sagt Schritt 1 unter „Speicherplatz, der den Aufruf überdauert“. Die Kästen dort tragen die Aufschrift „hieß z, 1. Aufruf“, „hieß z, 2. Aufruf“, „hieß z“ oder „int, ohne Namen“.
- Ein Zeiger ist ein Kasten mit orangefarbenem Rand. In ihm steht „Adresse“, „Adresse von x“ oder `nil`. Von ihm geht ein orangefarbener Pfeil zu der Variable, deren Adresse er enthält. Im Zeiger selbst steht eine Zahl, die Adresse.
- Adressen als Zahlen zeigt die Lektion nicht, auch keinen Hauptspeicher mit Zellen. Das zeigt die Lektion „Speichermodell: Zeiger“.
- Jeder Schritt 1 bis 3 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit drei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos lassen `package main` und `import "fmt"` weg.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektion „Zeiger in Go“: Dort ging ein Zeiger in eine Funktion hinein. In dieser Lektion kommt ein Zeiger aus einer Funktion heraus.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Was gibt `x := 4`, `p := &x`, `*p = *p + 1`, `fmt.Println(x)` aus? 5. Link auf Schritt 2 der Lektion „Zeiger in Go“.
  - Welchen Wert hat `p` nach `var p *int`? `nil`. Link auf Schritt 1 der Lektion „Zeiger in Go“.
  - Was geschieht mit Parameter und lokaler Variable am Ende des Aufrufs? Ihre Namen gelten nicht mehr, und in allen Programmen bisher gab es die Variablen danach nicht mehr. Link auf Schritt 2 der Lektion „Funktionen in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.4
- 7.4.1

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einem festen Codeblock mit `neuerZaehler`. Eine Demo gibt es hier nicht.
- Der Text sagt: Bisher hat `main` eine Variable deklariert und ihre Adresse übergeben. Jetzt deklariert die Funktion die Variable und liefert ihre Adresse zurück. Das sieht nach einem Fehler aus, weil es lokale Variablen am Ende des Aufrufs bisher nicht mehr gab. In Go endet aber nur der Name `z`, die Variable bleibt bestehen, solange ein Zeiger auf sie zeigt.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum ein Zeiger als Rückgabe?“ mit drei Punkten: das Anlegen an einer Stelle, für einen anderen Anfangswert ändert sich nur `z := 0`; Speicherlecks vermeiden, solange ein Zeiger auf eine Variable zeigt, gibt Go ihren Speicherplatz nicht frei; Vorbereitung auf Kapitel 9, die Elemente einer verketteten Liste sind Variablen ohne Namen, erreichbar nur über Zeiger.
- Eine Liste nennt die fünf Schritte der Lektion.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.4.2

## Schritt 1: Zeiger als Rückgabe

Reiter: rueckgabe

### Aufbau der Darstellung

- Zuerst „Ausprobieren: was geschieht mit z, wenn neuerZaehler endet?“ mit einer kurzen Einleitung. Die Demo führt dieses Programm aus:
  - Zeile 1 `func neuerZaehler() *int {`, Zeile 2 `z := 0`, Zeile 3 `return &z`, Zeile 4 `}`, Zeile 6 `func main() {`, Zeile 7 `a := neuerZaehler()`, Zeile 8 `b := neuerZaehler()`, Zeile 9 `*a++`, Zeile 10 `*a++`, Zeile 11 `fmt.Println(*a, *b)`, Zeile 12 `fmt.Println(a == b)`, Zeile 13 `}`.
  - Ausgabe: `2 0`, danach `false`.
- Während des Aufrufs steht `z` im grauen Rahmen von `neuerZaehler`. Bei `return &z` wird dieser Rahmen gestrichelt, die Variable steht jetzt im grünen Rahmen mit der Aufschrift „hieß z, 1. Aufruf“, und der Kasten „Rückgabe“ zeigt „die Adresse der Variable, die z hieß“. Danach steht in `a` „Adresse“, und ein Pfeil geht von `a` zu dieser Variable. Der zweite Aufruf erzeugt eine zweite Variable „hieß z, 2. Aufruf“, auf die `b` zeigt.
- In Zeile 9 und 10 wächst die erste Variable auf 1 und 2, die zweite bleibt 0.
- Nach der Demo unter „Ein Zeiger-Typ als Rückgabe-Typ“: Der Rückgabe-Typ ist `*int`, hinter `return` steht `&z`.
- Unter „Der Name endet, die Variable bleibt“: Der Name `z` gilt nur im Rumpf von `neuerZaehler`. Das betrifft den Namen, nicht zwingend die Variable. `main` erreicht sie mit `*a`.
- Unter „Jeder Aufruf erzeugt eine neue Variable“: `a` und `b` zeigen auf zwei verschiedene Variablen, `a == b` ergibt `false`.
- Unter „Speicherplatz, der den Aufruf überdauert“: Endet ein Aufruf, wird der Speicherplatz seiner Variablen in der Regel wieder freigegeben. Für `z` gilt das nicht, solange ein Zeiger auf `z` zeigt. In der Demo stehen solche Variablen im grünen Rahmen.
- Am Ende der blaue Kasten „Teste dich“ mit `func neueZahl() *int { n := 7; return &n }`: `p := neueZahl()`, `q := neueZahl()`, `*p = 9`, `fmt.Println(*p, *q)` gibt `9 7` aus. `fmt.Println(p == q, *p == *q)` gleich nach den Aufrufen gibt `false true` aus. `p := neueZahl()`, `r := p`, `*r = 1`, `fmt.Println(*p)` gibt 1 aus.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Werte und Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.4.2

## Schritt 2: Lebenszeit

Reiter: lebenszeit

### Aufbau der Darstellung

- Zuerst „Ausprobieren: wann wird die Variable aus neuerZaehler unerreichbar?“ mit einer kurzen Einleitung. Die Demo führt dieses Programm aus:
  - Zeilen 1 bis 4 `neuerZaehler` wie in Schritt 1, Zeile 6 `func main() {`, Zeile 7 `x := 8`, Zeile 8 `var p, q *int`, Zeile 9 `p = neuerZaehler()`, Zeile 10 `q = p`, Zeile 11 `*q = 5`, Zeile 12 `fmt.Println(*p)`, Zeile 13 `p = &x`, Zeile 14 `q = nil`, Zeile 15 `fmt.Println(*p)`, Zeile 16 `}`.
  - Ausgabe: `5`, danach `8`.
- Unter der Variable „hieß z“ im grünen Rahmen steht, wie viele Zeiger auf sie zeigen: bei `return &z` „ihre Adresse ist unterwegs zu main“, nach Zeile 9 „1 Zeiger zeigt auf sie“, nach Zeile 10 „2 Zeiger zeigen auf sie“, nach Zeile 13 wieder 1, nach Zeile 14 in roter Schrift „kein Zeiger mehr: unerreichbar“ mit gestricheltem Kasten. In Zeile 15 ist der grüne Rahmen verschwunden.
- Nach Zeile 13 steht in `p` „Adresse von x“, und der Pfeil von `p` geht zu `x` im Rahmen von `main`.
- Nach der Demo unter „Gültigkeitsbereich und Lebenszeit“: die zwei Begriffe. Ohne Zeiger fällt beides zusammen.
- Unter „Ein Zeiger verlängert die Lebenszeit“: Jeder Zeiger mit der Adresse ist ein Verweis. `q = p` kopiert die Adresse und erzeugt einen weiteren Verweis. Die Variable lebt, solange ihr Name gilt oder mindestens ein Zeiger auf sie zeigt.
- Unter „Unerreichbar“: Gilt der Name nicht mehr und steht die Adresse in keinem Zeiger mehr, ist die Variable unerreichbar. Go gibt ihren Speicherplatz frei, der Teil von Go heißt Garbage-Collector.
- Unter „Speicherleck“: Solange ein Zeiger auf eine Variable zeigt, bleibt ihr Speicherplatz belegt, auch wenn das Programm sie nicht mehr braucht. Das heißt Speicherleck, englisch memory leak.
- Am Ende der blaue Kasten „Teste dich“: Unerreichbar ist die Variable nach Zeile 14. Ohne Zeile 14 lebt sie bis zum Ende von `main`, weil `q` weiter auf sie zeigt. Braucht das Programm sie so lange nicht mehr, ist das ein Speicherleck. Der Name `z` gilt von Zeile 2 bis Zeile 4, die Variable entsteht beim Aufruf in Zeile 9 und lebt bis Zeile 14.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Werte und Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.4.3
- 7.4.4

## Schritt 3: new

Reiter: new

### Aufbau der Darstellung

- Zuerst „Ausprobieren: welchen Anfangswert hat die Variable aus new?“ mit einer kurzen Einleitung. Die Demo führt dieses Programm aus:
  - Zeile 1 `func main() {`, Zeile 2 `p := new(int)`, Zeile 3 `fmt.Println(*p)`, Zeile 4 `*p = 15`, Zeile 5 `fmt.Println(*p)`, Zeile 6 `fmt.Println(new(int) == new(int))`, Zeile 7 `}`.
  - Ausgabe: `0`, `15`, `false`.
- Nach Zeile 2 steht im grünen Rahmen ein Kasten „int, ohne Namen“ mit dem Wert 0, und ein Pfeil geht von `p` dorthin. In Zeile 4 bekommt er den Wert 15. In Zeile 6 erscheinen zwei weitere Kästen „int, ohne Namen“ mit dem Wert 0, gestrichelt und mit „kein Zeiger mehr: unerreichbar“, weil das Programm ihre Adressen nur vergleicht und nirgends ablegt.
- Nach der Demo unter „Was new tut“: erzeugen, mit dem Null-Wert vorbelegen, Adresse liefern. `new(float64)` liefert einen Wert vom Typ `*float64`. Die Variable heißt anonyme oder unbenannte Variable.
- Unter „Zwei Schreibweisen, die gleiche Wirkung“: Ein Codeblock zeigt `neuerZaehler` mit `return new(int)`. Für die Variable macht es keinen Unterschied, ob eine Deklaration oder `new` sie erzeugt hat.
- Unter „Jeder Aufruf erzeugt eine neue Variable“: `new(int) == new(int)` ergibt `false`.
- Am Ende der blaue Kasten „Teste dich“: `s := new(string)`, `fmt.Println(*s == "")` gibt `true` aus. `a := new(int)`, `b := a`, `*b = 4`, `fmt.Println(*a)` erzeugt eine einzige `int`-Variable und gibt 4 aus. Nach `p := new(float64)` hat `p` den Typ `*float64` und `*p` den Wert 0.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken. Werte und Programm lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 7.4.5

## Schritt 4: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Fünf Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `func neu() *int { v := 3; return &v }`, `a := neu()`, `b := neu()`, `*a = *a + *b`, `fmt.Println(*a, *b)`. A) `6 6`, B) `6 3`, richtig, C) `3 3`, D) Go übersetzt das Programm nicht.
  - Frage 2: `c := neu()`, `d := c`, `*d = 10`, `fmt.Println(*c)`. A) 3, B) 10, richtig, C) 13, D) Das Programm bricht zur Laufzeit ab.
  - Frage 3: Wann endet die Lebenszeit einer Variable? A) Am Ende der Funktion, in jedem Fall, B) Sobald ihr Name nicht mehr gilt, C) Wenn ihr Name nicht mehr gilt und kein Zeiger mehr auf sie zeigt, richtig, D) Erst am Ende des Programms.
  - Frage 4: `p := new(int)`, `*p += 2`, `*p *= 5`, `fmt.Println(*p)`. A) 0, B) 7, C) 10, richtig, D) Das Programm bricht zur Laufzeit ab.
  - Frage 5: `p := new(int)`, `q := new(int)`, `r := p`, `fmt.Println(p == r, p == q)`. A) `true true`, B) `true false`, richtig, C) `false true`, D) `false false`.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 7.4.2
- 7.4.3
- 7.4.5

## Schritt 5: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Absatz erklärt „Zwei Zähler“: Das Programm zählt, wie viele der sechs Einsendeaufgaben mit `punkte := [6]int{18, 25, 9, 30, 22, 14}` bestanden sind, also mindestens 15 von 30 Punkten haben, und wie viele nicht. Jeder Zähler ist eine Variable aus `neuerZaehler`.
- Drei Vorschläge: den Rumpf von `neuerZaehler` mit `return new(int)` schreiben, die Ausgabe bleibt gleich; einen dritten Zähler `sehrGut` für mindestens 25 Punkte ergänzen, sein Wert ist am Ende 2 (25 und 30); in „Ein Zähler, zwei Zeiger“ `b := a` durch `b := neuerZaehler()` ersetzen, die Ausgabe ist dann `1 1` und `false`.
- Ein Kasten mit drei Programmen zur Auswahl:
  - „Zwei Zähler“: `bestanden := neuerZaehler()`, `offen := neuerZaehler()`, Schleife `for _, p := range punkte` mit `*bestanden++` oder `*offen++`. Ausgabe `bestanden: 4`, `nicht bestanden: 2`, `false`.
  - „Zähler mit new“: das Gleiche mit `bestanden := new(int)` und `offen := new(int)`, ohne `neuerZaehler`. Ausgabe `bestanden: 4`, `nicht bestanden: 2`.
  - „Ein Zähler, zwei Zeiger“: `a := neuerZaehler()`, `b := a`, `*a++`, `*b++`, `fmt.Println(*a, *b)`, `fmt.Println(a == b)`. Ausgabe `2 2`, `true`.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Rekursion“, aus Kapitel 8 die Lektion „Zeiger auf Verbünde“, aus Kapitel 9 die Lektion „Verkettete Listen“ und das Quiz zu Funktionen, Zeigern und Rekursion.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 7.4.2
- 7.4.5

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Absatz sagt, dass die Lektion den Abschnitten 7.4.2 bis 7.4.6 folgt und eigene Beispiele verwendet.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 7.4, Seiten 173–178; 7.4.1, Seiten 178–180; 7.4.2, Seite 180. Unter „Warum ein Zeiger als Rückgabe?“ stammen aus dem Kurstext das Speicherleck (7.4.4, Seiten 182–183) und dass Zeiger die Datenstrukturen in Kapitel 9 tragen (7.4.6, Seite 184). Das Anlegen an einer Stelle ergänzt die Lektion.
  - 1 Zeiger als Rückgabe: 7.4.2, Seite 180. Im Kurstext liefert `giveMeFive` einen Zeiger auf eine Variable mit dem Wert 5. Dort gibt das Programm `5 5`, `true` für `*q == *r`, `false` für `q == r` und nach `*q = *q + *r` die Werte `10 5` aus.
  - 2 Lebenszeit: 7.4.3, Seiten 181–182; 7.4.4, Seiten 182–183. Im Kurstext heißt die Funktion `neueIntVar`, und das Programm gibt die Adressen aus. Die Schleife `for i := range 10` mit `i += i` und `p = &i`, nach der `fmt.Println(*p)` 18 ausgibt, und den Hinweis auf globale Variablen lässt die Lektion aus. Im Kurstext heißt es auch: Die Variable bricht aus der Funktion aus.
  - 3 new: 7.4.5, Seiten 183–184; 7.4.6, Seite 184. Im Kurstext heißt die kurze Funktion `neueIntVarNew`.
  - 4 Quiz: 7.4.2 bis 7.4.5.
  - 5 Selbst ausprobieren: 7.4.2, Seite 180; 7.4.5, Seiten 183–184.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 3.4, Seiten 37–41, und 5.1.3, Seiten 119–120, Gültigkeitsbereich mit Link auf „Variablen“; 7.3, 7.4 und 7.4.1, Seiten 171–180, mit Link auf „Zeiger in Go“; 7.4.6, Seite 184, weitere Einsatzzwecke; 8.2.4, Seiten 205–207, Zeiger auf Verbünde; 9.2, Seiten 229–236, verkettete Listen.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 3.4
- 5.1.3
- 7.3
- 7.4
- 7.4.1
- 7.4.2
- 7.4.3
- 7.4.4
- 7.4.5
- 7.4.6
- 8.2.4
- 9.2
