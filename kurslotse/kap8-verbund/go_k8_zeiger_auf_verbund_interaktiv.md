# Zeiger auf Verbünde

Die Seite ist die neue Lektion 3 zu Kapitel 8. Sie zeigt, wie ein Zeiger auf einen Verbund zeigt: den Feld-Zugriff über einen Zeiger in der langen und in der kurzen Schreibweise, den Verbund als Parameter einmal als Kopie und einmal als Zeiger, die Adresse eines Verbund-Literals und den Verbund-Zeiger als Rückgabe. Schritt 5 zeigt drei Fallstricke, Schritt 6 ist ein Quiz mit fünf Fragen, Schritt 7 hat fünf Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 8.2.4, 8.2.6 und 8.2.7 des Kurstexts. Sie nimmt auch den Stoff der früheren Lektion „Verbünde und Funktionen: Zeiger oder Kopie“ auf.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-26 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das begleitende Beispiel ist der Typ `student` mit den Feldern `name string`, `matrikel int` und `punkte [6]int`, wie in der Lektion „Verbund in Go“. Die drei Studenten: Anna, Matrikelnummer 4711, Punktzahlen 18, 25, 9, 30, 22, 14. Ben, 4712, Punktzahlen 20, 17, 28, 12, 26, 19. Cem, 4713, Punktzahlen 11, 30, 24, 27, 8, 21.
- Die Funktionen der Lektion sind eigene Beispiele: `befoerdere` erhöht die Matrikelnummer um 1, `neuerStudent(name string, matrikel int) *student` liefert die Adresse eines neuen Verbunds zurück, `bonus(p *student, aufgabe int)` gibt in einer Aufgabe zwei Punkte dazu. Die Namen haben keinen Umlaut.
- Fachwörter wie im Kurstext: Verbund, Plural „Verbünde“, Verbund-Typ, Verbund-Variable, Feld, Verbund-Literal, Zeiger-Typ, Adressoperator, dereferenzieren, Rückgabe-Typ, call-by-value, Seiteneffekt, Null-Wert, anonyme Variable. Eine Funktion „liefert zurück“.
- Für jeden laufenden Aufruf zeichnet die Demo einen Rahmen mit seinen Variablen. Ein Verbund hat eine Zeile je Feld, links der Feldname, rechts der Wert. Das Feld `punkte` ist eine Reihe von sechs Elementen mit dem Index darüber. Ein Zeiger hat einen orangefarbenen Rand, in ihm steht „Adresse“, und von ihm geht ein orangefarbener Pfeil zu dem Verbund, auf den er zeigt.
- Ein grüner Bereich „Variablen ohne gültigen Namen“ enthält die Verbünde, die keinen Namen haben. Er stammt aus der Lektion „Zeiger als Rückgabe, Lebenszeit und new“. Das Wort „Heap“ verwendet die Lektion nicht.
- Adressen als Zahlen zeigt die Lektion nicht, auch keinen Hauptspeicher mit Zellen. Fragt ein Student danach, verweist der Kurslotse auf die Lektionen „Speichermodell: Zeiger“ und „Speichermodell: Verbund“.
- In den Demos im Einzelschritt gilt: Gelb markiert ist die Zeile, die das Programm gerade ausführt. Ein grüner Strich links zeigt eine Zeile, die schon gelaufen ist. Ein blauer Strich zeigt die Zeile, in der `main` auf das Ende eines Aufrufs wartet. Grün ist das Feld oder das Element, das die Zeile geändert hat. Gelb ist, was die Zeile liest oder neu anlegt. Ein gestrichelter Rahmen gehört zu einer Funktion, die eben zu Ende gegangen ist.
- Die Demos lassen `package main`, `import "fmt"` und die Deklaration des Typs `student` weg. Meldungen erscheinen ohne Zeilen- und Spaltennummer, vom Abbruch zur Laufzeit zeigt die Seite nur die erste Zeile.
- Die Lektion verwendet eigene Beispiele statt der Beispiele des Kurstexts. Die Typen `person`, `rgb` und `auto`, den Zeiger `pPer` und die Funktionen `fügeHinzu`, `werIstÄlter`, `tüvErneuern` und `tüvErneuernWert` nennt nur der Reiter „Bezug zum Kurstext“.
- Was im Kurstext steht, die Lektion aber auslässt: das Literal als Argument mit `fügeHinzu(&rgb{0, 255, 10})` und was links vom Gleichheitszeichen stehen darf, zum Beispiel `werIstÄlter(&otto1, &otto2).nachname += " senior"`. Fragt ein Student danach, verweist der Kurslotse auf Abschnitt 8.2.4 und 8.2.6 im Kurstext.
- Jeder Schritt 1 bis 5 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt der blaue Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als die Demo.
- Die Programme verwenden nur, was bis zu dieser Lektion eingeführt ist: Variablen, Zuweisungen, `if`, beide Formen von `for`, Arrays, Funktionen, Zeiger, `new` und Verbünde. Slices kommen nicht vor.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektionen „Zeiger in Go“ und „Verbund in Go“. Diese Lektion führt beides zusammen: Ein Zeiger zeigt auf einen Verbund.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Was gibt `main` nach `kulanz(punkte)` aus, wenn `kulanz(a [6]int)` eine Kopie bekommt und `punkte` vorher `[18 25 9 30 22 14]` war? `[18 25 9 30 22 14]`, die Funktion hat nur ihre Kopie geändert. Link auf Schritt 6 der Lektion „Funktionen in Go“.
  - Wofür steht `pa[i]`, wenn `pa` ein Zeiger auf ein Array ist? Für `(*pa)[i]`. Link auf Schritt 4 der Lektion „Zeiger in Go“.
  - Was kopiert `t := s`, wenn `s` den Typ `student` hat? Alle Felder, auch das Array mit den sechs Punktzahlen. Link auf Schritt 4 der Lektion „Verbund in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.2
- 7.4
- 8.2.3

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Oben steht fest die Deklaration des Typs `student`.
- Der Text: Übergibt `main` einen Studenten an eine Funktion, kopiert Go alle acht Werte in den Parameter. Die Funktion arbeitet mit ihrer Kopie, der Student von `main` bleibt unverändert. Vor dem gleichen Problem stand `kulanz` beim Array der Punktzahlen, und die Lösung ist die gleiche: Die Funktion bekommt die Adresse.
- Zu jedem Typ gibt es einen Zeiger-Typ, also auch `*student`. Neu ist, wie man über einen solchen Zeiger ein Feld erreicht und wie ein Verbund ohne Namen entsteht.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum ein Zeiger auf einen Verbund?“ mit zwei Punkten: Kopieren sparen, auch eine Funktion, die nur liest, bekommt oft einen Zeiger, kopiert wird dann eine Adresse statt aller acht Werte; Verbünde zur Laufzeit anlegen, `neuerStudent` aus Schritt 4 legt bei jedem Aufruf einen neuen Verbund an, in Kapitel 9 entstehen so die Elemente einer verketteten Liste.
- „Wie die Lektion vorgeht“ zählt die sieben Schritte auf. Der Reiter „Bezug zum Kurstext“ zählt nicht als Schritt.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.2.4
- 8.2.7

## Schritt 1: Feld-Zugriff über einen Zeiger

Reiter: zugriff

### Aufbau der Darstellung

- Unter „Ausprobieren: was gibt Zeile 7 aus, wenn die Zeilen 4 bis 6 nur p benutzen?“ steht eine Demo im Einzelschritt mit einem Programm aus acht Zeilen: in Zeile 2 `s := student{name: "Anna", matrikel: 4711, punkte: [6]int{18, 25, 9, 30, 22, 14}}`, in Zeile 3 `p := &s`, in Zeile 4 `(*p).matrikel = 4720`, in Zeile 5 `p.name = "Anna Maier"`, in Zeile 6 `p.punkte[2] = 10`, in Zeile 7 `fmt.Println(s.name, s.matrikel, s.punkte[2])`. Die Ausgabe ist `Anna Maier 4720 10`.
- Oben steht das Programm mit Zeilennummern, darunter stehen die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, der Rahmen „Funktion main“, ein Satz zur Zeile und die Ausgabe.
- Im Rahmen stehen der Verbund `s` mit drei Zeilen und darunter der Zeiger `p`. Von `p` führt ein Pfeil zu `s`. Die Zeilen 4 bis 6 ändern Felder von `s`, ohne `s` zu nennen. Das geänderte Feld ist grün.
- „Ein Zeiger auf einen Verbund“: `&s` liefert die Adresse von `s`, `p` hat den Zeiger-Typ `*student`, man sagt: `p` zeigt auf `s`. Den Verbund gibt es weiterhin nur einmal.
- „Die lange Schreibweise“: `*p` steht für den Verbund, auf den `p` zeigt. `(*p).matrikel` geht zuerst vom Zeiger zum Verbund, danach zum Feld. Die Klammern sind nötig, denn der Punkt bindet stärker als der Stern. Ohne Klammern liest Go `*p.matrikel` als `*(p.matrikel)`.
- „Die kurze Schreibweise“: Statt `(*p).name` darf `p.name` stehen. Go dereferenziert den Zeiger beim Zugriff auf ein Feld von selbst. Beide Schreibweisen bedeuten das Gleiche, üblich ist die kurze. Das Muster ist das gleiche wie bei `pa[i]`.
- „Teste dich“ hat drei Fragen: die Ausgabe nach `t := student{name: "Ben", matrikel: 4712}`, `q := &t`, `q.matrikel++`, `fmt.Println(t.matrikel)` (`4713`), der Typ von `q` (`*student`) und die Meldung zu `*q.name = "Benjamin"` (`invalid operation: cannot indirect q.name (variable of type string)`).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Programm lässt sich hier nicht ändern.

### Abschnitte des Kurstexts

- 8.2.4

## Schritt 2: Ein Verbund als Parameter

Reiter: parameter

### Aufbau der Darstellung

- Unter „Ausprobieren: welche Matrikelnummer gibt main am Ende aus?“ steht eine Demo im Einzelschritt mit zwei Programmen zur Wahl, „befoerdere mit Kopie“ und „befoerdere mit Zeiger“. Die Funktion `befoerdere` soll die Matrikelnummer eines Studenten um 1 erhöhen.
- „befoerdere mit Kopie“ hat zehn Zeilen: `func befoerdere(s student)` mit `s.matrikel++` und `fmt.Println("in befoerdere:", s.matrikel)`, in `main` die Variable `anna` mit der Matrikelnummer 4711, in Zeile 8 `befoerdere(anna)`, in Zeile 9 `fmt.Println("in main:", anna.matrikel)`. Die Ausgabe ist `in befoerdere: 4712` und `in main: 4711`. Während des Aufrufs stehen in der Demo zwei Rahmen, und den Verbund gibt es zweimal: `anna` in `main` und die Kopie `s` in `befoerdere`.
- „befoerdere mit Zeiger“ hat neun Zeilen: `func befoerdere(p *student)` mit `p.matrikel++`, in Zeile 7 `befoerdere(&anna)`, in Zeile 8 `fmt.Println("in main:", anna.matrikel)`. Die Ausgabe ist `in main: 4712`. Im Rahmen von `befoerdere` steht nur der Zeiger `p`, und ein Pfeil führt zu `anna` im Rahmen von `main`.
- „Der Parameter ist eine Kopie“: In Go gilt call-by-value. Go kopiert den Namen, die Matrikelnummer und die sechs Punktzahlen in den Parameter. Die Funktion ändert die Kopie, `anna` bleibt unverändert.
- „Der Parameter ist ein Zeiger“: Das Argument ist `&anna`. Auch die Adresse wird kopiert, aber sie ist ein einziger Wert. `p.matrikel++` erhöht das Feld von `anna`. Das ist ein Seiteneffekt, und hier ist er gewollt. Genauso hat `kulanz` mit dem Parameter `pa *[6]int` das Array von `main` geändert.
- „Wann du was nimmst“: Soll die Funktion den Verbund ändern, braucht sie einen Zeiger. Liest sie nur und ist der Verbund groß, nimmt man oft auch einen Zeiger. Darf sie den Verbund auf keinen Fall ändern, nimmt man die Kopie.
- „Teste dich“ hat drei Fragen: die Ausgabe eines Programms mit `umbenennen(s student)`, das `s.name = "Benjamin"` setzt (`Ben`), welche zwei Stellen zu ändern sind, damit es `Benjamin` ausgibt (Typ des Parameters `*student` und Argument `&ben`), und wie viele Werte die zwei Aufrufe der Demo kopieren (acht und einen).

### Handgriffe

- Eines der zwei Programme wählen.
- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 7.2
- 8.2.7

## Schritt 3: Die Adresse eines Literals

Reiter: literal

### Aufbau der Darstellung

- Unter „Ausprobieren: was ergeben die zwei Vergleiche?“ steht eine Demo im Einzelschritt mit einem Programm aus neun Zeilen: in Zeile 2 `p := &student{name: "Anna", matrikel: 4711}`, in Zeile 3 `q := &student{name: "Anna", matrikel: 4711}`, in Zeile 4 `fmt.Println(p == q)`, in Zeile 5 `fmt.Println(*p == *q)`, in Zeile 6 `q.matrikel = 4712`, in Zeile 7 `fmt.Println(p.matrikel, q.matrikel)`, in Zeile 8 `fmt.Println(*p == *q)`. Die Ausgabe ist `false`, `true`, `4711 4712`, `false`.
- In der Demo stehen links der Rahmen „Funktion main“ mit den Zeigern `p` und `q` und rechts der grüne Bereich „Variablen ohne gültigen Namen“ mit zwei Verbünden, beschriftet „student, ohne Namen, aus Zeile 2“ und „aus Zeile 3“. Von jedem Zeiger führt ein Pfeil zu seinem Verbund.
- „Ein Verbund ohne Namen“: `&student{…}` legt eine neue Verbund-Variable mit den Werten des Literals an und liefert ihre Adresse zurück. Die Variable hat keinen Namen, das Programm erreicht sie nur über den Zeiger.
- „Die Kurzschreibweise für new“: Das Literal mit `&` steht für `p := new(student)` mit den Zuweisungen `p.name = "Anna"` und `p.matrikel = 4711`. Vor einem Literal wie `4711` ist der Adressoperator nicht erlaubt, Go meldet `invalid operation: cannot take address of 4711 (untyped int constant)`.
- „Zeiger vergleichen, Verbünde vergleichen“: `p == q` vergleicht die zwei Adressen, `*p == *q` vergleicht die zwei Verbünde Feld für Feld. Zwei Zeiger sind genau dann gleich, wenn sie auf dieselbe Variable zeigen oder beide `nil` sind.
- „Teste dich“ hat drei Fragen: die Ausgabe von `fmt.Println(a == b, a == c, *a == *b)` nach `a := &student{name: "Cem"}`, `b := &student{name: "Cem"}`, `c := a` (`false true true`), wie viele Verbünde es dabei gibt (zwei), und `r := &student{matrikel: 4713}` mit `new` geschrieben (`r := new(student)` und `r.matrikel = 4713`).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 8.2.4
- 8.2.5

## Schritt 4: Ein Verbund-Zeiger als Rückgabe

Reiter: rueckgabe

### Aufbau der Darstellung

- Unter „Ausprobieren: wie viele Verbünde entstehen?“ steht eine Demo im Einzelschritt mit einem Programm aus elf Zeilen: `func neuerStudent(name string, matrikel int) *student` mit der einen Zeile `return &student{name: name, matrikel: matrikel}`, in `main` in Zeile 6 `a := neuerStudent("Anna", 4711)`, in Zeile 7 `b := neuerStudent("Ben", 4712)`, in Zeile 8 `a.punkte[0] = 18`, in Zeile 9 `fmt.Println(a.name, a.punkte[0])`, in Zeile 10 `fmt.Println(b.name, b.punkte[0])`. Die Ausgabe ist `Anna 18` und `Ben 0`.
- In der Demo stehen der Rahmen „Funktion main“ mit den Zeigern `a` und `b`, der grüne Bereich mit den zwei Verbünden „student, ohne Namen, 1. Aufruf“ und „2. Aufruf“ und während eines Aufrufs rechts der Rahmen „Funktion neuerStudent“ mit den Parametern `name` und `matrikel`. Eine gestrichelte Anzeige „Rückgabe“ zeigt „die Adresse des neuen Verbunds“.
- „Der Rückgabe-Typ *student“: Die Funktion legt einen Verbund ohne Namen an und liefert seine Adresse zurück. Der Verbund bleibt nach dem Ende der Funktion bestehen, denn `main` erreicht ihn über den Zeiger.
- „Jeder Aufruf legt einen neuen Verbund an“: `a` und `b` zeigen auf zwei verschiedene Verbünde. `a.punkte[0] = 18` ändert nur den ersten. Die Punktzahlen haben sonst den Null-Wert.
- „Wozu das dient“: Ein Array hat eine feste Länge. Mit einer Funktion wie `neuerStudent` legt ein Programm so viele Verbünde an, wie es zur Laufzeit braucht. In Kapitel 9 entstehen so die Elemente einer verketteten Liste.
- „Teste dich“ hat drei Fragen: die Ausgabe nach drei Aufrufen mit „Cem“, „Cem“ und „Dana“ und `a.name = "Ben"` (`Ben Cem Dana`), wie viele Verbünde es danach gibt (drei), und Typ und Wert von `neuerStudent("Eva", 4715).matrikel` (`int`, 4715).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 7.4.2
- 8.2.6

## Schritt 5: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Unter „Ausprobieren: übersetzt Go das Programm, und was geschieht dann?“ stehen drei Knöpfe. Jeder zeigt ein Programm mit einer gelb markierten Zeile, darunter die Meldung, den Abbruch oder die Ausgabe und einen Satz.
- Die drei Programme:
  1. „Feld-Zugriff über nil“: `var p *student` und `fmt.Println(p.name)`. Go übersetzt das Programm. Zur Laufzeit bricht es ab: `panic: runtime error: invalid memory address or nil pointer dereference`.
  2. „& vergessen“: `befoerdere(p *student)` und der Aufruf `befoerdere(anna)`. Go meldet `cannot use anna (variable of struct type student) as *student value in argument to befoerdere`. Richtig ist `befoerdere(&anna)`.
  3. „Kopie geändert“: `kopie := anna`, `befoerdere(&kopie)`, `fmt.Println(anna.matrikel)`. Go meldet nichts, die Ausgabe ist `4711`, gemeint war 4712.
- Die Unterweisung hat zu jedem Fall einen Abschnitt. Zum ersten: Ein Zeiger ohne Anfangswert hat den Null-Wert `nil`, mit `p != nil` lässt sich das prüfen. Zum zweiten: Go wandelt einen Verbund nicht von selbst in seine Adresse um, die Kurzschreibweise gilt nur für den Zugriff auf ein Feld. Zum dritten: Das Gleiche geschieht mit `for _, s := range kurs`, denn `s` ist eine Kopie des Elements.
- „Teste dich“ hat eine Frage mit drei Programmen zum Typ `buch` mit den Feldern `titel string`, `jahr int` und `seiten int`: a) `var b *buch` und `b.seiten = 10` bricht zur Laufzeit ab. b) `kuerze(b *buch)` mit dem Aufruf `kuerze(x)` übersetzt Go nicht: `cannot use x (variable of struct type buch) as *buch value in argument to kuerze`. c) `kuerze(b buch)` mit `b.seiten -= 50` läuft und gibt `300` aus, gemeint war 250.

### Handgriffe

- Eines der drei Programme wählen.
- Die Auflösung aufklappen.
- Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 7.4
- 8.2.7

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Fünf Fragen mit je vier Antworten. Alle verwenden den Typ `buch` mit den Feldern `titel string`, `jahr int` und `seiten int`.
- Nach einem Klick auf eine Antwort steht darunter, ob sie stimmt und warum. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die Fragen: Feld-Zugriff über `p := &b` mit `p.seiten += 20` (320); welcher Ausdruck das Gleiche bedeutet wie `p.jahr` (`(*p).jahr`); eine Funktion `altere(b buch)` mit einer Kopie (2020); `q := r` bei zwei Zeigern und `q.titel = "Rust"` (`Rust true`); zwei Aufrufe von `neuesBuch("A")` mit `a == c` und `*a == *c` (`false true`).
- Solange eine Frage nicht beantwortet ist, nennt der Kurslotse die Lösung nicht und gibt einen Hinweis.

### Handgriffe

- Zu jeder Frage eine Antwort wählen.

### Abschnitte des Kurstexts

- 8.2.4
- 8.2.6
- 8.2.7

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Editor mit fünf Programmen zur Wahl. Mit einem Lotsen auf dem eigenen Rechner führt „Ausführen“ das Programm mit Go aus. Ohne Lotsen zeigt die Seite, was Go zum unveränderten Programm ausgibt oder meldet.
- Die fünf Programme:
  1. „Bonus für alle“: `bonus(p *student, aufgabe int)` mit `p.punkte[aufgabe] += 2`, das Array `kurs` mit Anna, Ben und Cem, die Schleife `for i := range kurs { bonus(&kurs[i], 2) }` und die Ausgabe mit `fmt.Println(s.name, s.punkte)`. Ausgabe: `Anna [18 25 11 30 22 14]`, `Ben [20 17 30 12 26 19]`, `Cem [11 30 26 27 8 21]`.
  2. „Gerüst: Der Bonus kommt nicht an“: das gleiche Programm mit der Schleife `for _, s := range kurs { bonus(&s, 2) }`. Die Punktzahlen bleiben unverändert, denn `s` ist eine Kopie des Elements. Ausgabe: `Anna [18 25 9 30 22 14]`, `Ben [20 17 28 12 26 19]`, `Cem [11 30 24 27 8 21]`.
  3. „befoerdere mit Kopie“: das erste Programm aus Schritt 2. Ausgabe: `in befoerdere: 4712` und `in main: 4711`.
  4. „Neue Studenten“: das Programm aus Schritt 4. Ausgabe: `Anna 18` und `Ben 0`.
  5. „Feld-Zugriff über nil“: Das Programm bricht zur Laufzeit ab mit `panic: runtime error: invalid memory address or nil pointer dereference`.
- Sechs Vorschläge: das Gerüst reparieren, eine Obergrenze von 30 Punkten in `bonus`, `bonus` mit dem Index 6 aufrufen (Go übersetzt, das Programm bricht mit `index out of range [6] with length 6` ab), „befoerdere mit Kopie“ auf einen Zeiger umstellen, einen dritten Studenten anlegen und den Abbruch im letzten Programm vermeiden.
- Der Kasten „Nächste Schritte“ verweist auf die Lektionen „Hierarchische Verbünde“ und „Binäre Suche in einem Verbund-Array“ und auf zwei Quizseiten mit den Beispielen des Kurstexts.
- Bei den Vorschlägen gibt der Kurslotse Hinweise und nicht die fertige Lösung.

### Handgriffe

- Ein Programm wählen, ändern und ausführen.
- „Programm zurücksetzen“ stellt das ursprüngliche Programm wieder her.

### Abschnitte des Kurstexts

- 8.2.7

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 7.2, Seiten 169–170; 7.4, Seiten 176–177, Hinweis 7.4; 8.2.3, Seiten 204–205. Unter „Warum ein Zeiger auf einen Verbund?“ stammt das Sparen der Kopie aus Abschnitt 8.2.7, Seiten 210–211. Das Anlegen von Verbünden zur Laufzeit ergänzt die Lektion.
  - 1 Feld-Zugriff über einen Zeiger: 8.2.4, Seiten 205–206, mit Hinweis 8.2 auf Seite 206. Im Kurstext heißt der Typ `person` und der Zeiger `pPer`, beide Schreibweisen weisen dem Feld `nachname` einen Wert zu.
  - 2 Ein Verbund als Parameter: 8.2.7, Seiten 210–211; 7.2, Seiten 169–170. Im Kurstext heißt der Typ `auto` mit den Feldern `marke`, `kennzeichen`, `tachostand` und `tüvJahr`. `tüvErneuern` bekommt einen Zeiger, `tüvErneuernWert` eine Kopie.
  - 3 Die Adresse eines Literals: 8.2.4, Seite 206; Expertenwissen 8.3, Seite 207, das auch zwei Adressen mit `f1 == f2` vergleicht wie die Demo mit `p == q`; 8.2.5, Seite 208. Im Kurstext heißt der Typ `rgb`, das Beispiel ist `&rgb{128, 0, 80}`. Verbund-Literale und Array-Literale heißen dort zusammengesetzte Literale und sind adressierbar. Das Literal als Argument mit `fügeHinzu(&rgb{0, 255, 10})` lässt die Lektion aus.
  - 4 Ein Verbund-Zeiger als Rückgabe: 8.2.6, Seiten 208–209; 7.4.2, Seite 180. Im Kurstext liefert `werIstÄlter` einen von zwei Zeigern auf Verbünde vom Typ `person` zurück. Was links vom Gleichheitszeichen stehen darf, lässt die Lektion aus.
  - 5 Fallstricke: 7.4, Seiten 173–178; 8.2.7, Seiten 210–211. Die drei Programme und die Meldungen ergänzt die Lektion.
  - 6 Quiz und 7 Selbst ausprobieren: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen diese Abschnitte:
  - Abschnitt 7.2, Seiten 169–170, Wertübergabe. Lektion: Funktionen in Go, Schritt 6.
  - Abschnitte 7.3 und 7.4, Seiten 171–180, Zeiger. Lektion: Zeiger in Go.
  - Abschnitte 7.4.2 bis 7.4.6, Seiten 180–184, Zeiger als Rückgabe und `new`. Lektion: Zeiger als Rückgabe, Lebenszeit und new.
  - Abschnitte 8.1 bis 8.2.3 und 8.2.5, Seiten 195–205 und 208, Verbund. Lektion: Verbund in Go.
  - Abschnitt 8.3, Seiten 212–214, Zeiger als Feld. Lektion: Hierarchische Verbünde.
  - Kapitel 9, verkettete Listen. Lektion: Verkettete Listen.

### Handgriffe

- Mit den Reitern oben oder mit „Zurück zu Schritt 7“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 7.2
- 7.4
- 7.4.2
- 8.2.3
- 8.2.4
- 8.2.5
- 8.2.6
- 8.2.7
