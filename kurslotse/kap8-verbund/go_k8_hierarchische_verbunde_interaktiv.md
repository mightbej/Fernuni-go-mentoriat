# Hierarchische Verbünde

Die Seite ist die neue Lektion 4 zu Kapitel 8. Sie zeigt Verbünde, die einen Verbund als Feld enthalten: Jeder Student bekommt eine Anschrift. Schritt 1 zeigt den Verbund als Feld mit dem Literal im Literal und dem Zugriff `s.wohnt.ort`. Schritt 2 zeigt, dass eine Zuweisung die Anschrift kopiert. Schritt 3 zeigt den Zeiger als Feld, mit dem zwei Studenten auf dieselbe Anschrift zeigen. Schritt 4 stellt die zwei Bauweisen in einer Tabelle nebeneinander. Schritt 5 ist ein Quiz mit fünf Fragen, Schritt 6 hat fünf Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 8.3 des Kurstexts.

Die Seite hat neun Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 6 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-26 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das begleitende Beispiel sind zwei Typen: `anschrift` mit den Feldern `strasse string` und `ort string`, und `student` mit den Feldern `name string`, `matrikel int` und `wohnt`. In den Schritten 1 und 2 hat das Feld `wohnt` den Typ `anschrift`, in Schritt 3 den Typ `*anschrift`. Die Punktzahlen der früheren Lektionen lässt die Lektion weg.
- Die Studenten: Anna, Matrikelnummer 4711, und Ben, 4712. Ihre Anschrift ist zuerst „Feldweg 3“ in „Hagen“, nach dem Umzug „Uferweg 8“ in „Bonn“. Cem hat in Schritt 3 keine Anschrift.
- „Anschrift“ ist in dieser Lektion der Ort, an dem ein Student wohnt. „Adresse“ ist immer die Stelle im Speicher, an der eine Variable liegt. Der Kurslotse hält die zwei Wörter auseinander.
- Fachwörter wie im Kurstext: Verbund, Plural „Verbünde“, hierarchischer Verbund, Verbund-Typ, Verbund-Variable, Feld, Verbund-Literal, Zeiger, dereferenzieren, Null-Wert. Die zwei Bauweisen heißen „Verbund als Feld“ und „Zeiger als Feld“.
- In den Demos enthält der Rahmen „Funktion main“ die Variablen. Ein Verbund hat eine Zeile je Feld, links der Feldname, rechts der Wert. Ist ein Feld selbst ein Verbund, steht rechts wieder ein Verbund mit seinen Feldern. Ist ein Feld ein Zeiger, hat seine Zeile einen orangefarbenen Rand, in ihr steht „Adresse“ oder „nil“, und von ihr geht ein orangefarbener Pfeil zu der Variable, auf die der Zeiger zeigt.
- Ein grüner Bereich „Variablen ohne gültigen Namen“ enthält die Anschrift, die das Literal mit `&` anlegt. Er stammt aus der Lektion „Zeiger als Rückgabe, Lebenszeit und new“. Das Wort „Heap“ verwendet die Lektion nicht.
- Adressen als Zahlen zeigt die Lektion nicht, auch keinen Hauptspeicher mit Zellen. Fragt ein Student danach, verweist der Kurslotse auf die Lektion „Speichermodell: Verbund“.
- In den Demos im Einzelschritt gilt: Gelb markiert ist die Zeile, die das Programm gerade ausführt. Ein grüner Strich links zeigt eine Zeile, die schon gelaufen ist. Grün ist das Feld, das die Zeile geändert hat. Gelb ist, was die Zeile liest oder neu anlegt.
- Die Demos lassen `package main`, `import "fmt"` und die Deklarationen der zwei Typen weg. Meldungen erscheinen ohne Zeilen- und Spaltennummer, vom Abbruch zur Laufzeit zeigt die Seite nur die erste Zeile.
- Die Lektion verwendet eigene Beispiele statt der Beispiele des Kurstexts. Die Typen `auto`, `besitzerW` und `besitzerZ`, die Personen Mike, Olaf und Olga und den Zeiger `pMikesAuto` nennt nur der Reiter „Bezug zum Kurstext“.
- Was im Kurstext steht, die Lektion aber auslässt: der Zeiger auf ein Feld, im Kurstext `pMikesAuto`. Anonyme Felder aus Abschnitt 8.3.2 und rekursive Verbund-Typen aus Abschnitt 8.3.1 haben eigene Lektionen.
- Jeder Schritt 1 bis 3 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, die erklärt, was die Demo gezeigt hat, zuletzt der blaue Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als die Demo: Dana, 4714, und Emil, 4715, mit der Anschrift „Am Markt 1“ in „Soest“.
- Die Programme verwenden nur, was bis zu dieser Lektion eingeführt ist. Slices und Funktionen mit Verbund-Parametern kommen nicht vor.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektionen „Verbund in Go“ und „Zeiger auf Verbünde“.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Was kopiert `t := s`, wenn `s` den Typ `student` hat? Alle Felder des Verbunds. Link auf Schritt 4 der Lektion „Verbund in Go“.
  - Wofür steht `p.name`, wenn `p` den Typ `*student` hat? Für `(*p).name`. Link auf Schritt 1 der Lektion „Zeiger auf Verbünde“.
  - Was liefert `&student{name: "Anna"}`? Die Adresse einer neuen Verbund-Variable ohne Namen, der Ausdruck hat den Typ `*student`. Link auf Schritt 3 der Lektion „Zeiger auf Verbünde“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.2.3
- 8.2.4

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Oben stehen fest die Deklarationen der Typen `anschrift` und `student`, mit dem Feld `wohnt anschrift`.
- Der Text: Eine Anschrift besteht selbst aus mehreren Werten. Statt zweier Felder in `student` bekommt sie einen eigenen Typ. Ein Verbund, der einen Verbund als Feld enthält, heißt hierarchischer Verbund.
- Zwei Bauweisen: Mit `wohnt anschrift` enthält jeder Student seine eigene Anschrift. Mit `wohnt *anschrift` enthält er die Adresse einer Anschrift, und zwei Studenten können auf dieselbe Anschrift zeigen.
- Ein Hinweis „Anschrift und Adresse“ trennt die zwei Wörter.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum ein Verbund als Feld?“ mit drei Punkten: den Typ mehrfach verwenden, auch ein Typ für eine Hochschule kann ein Feld vom Typ `anschrift` bekommen; die Anschrift als Ganzes zuweisen, `ben.wohnt = anna.wohnt`, Straße und Ort wechseln gemeinsam; eine Änderung für alle, zeigen zwei Studenten auf dieselbe Anschrift, ändert das Programm die Straße an einer Stelle.
- „Wie die Lektion vorgeht“ zählt die sechs Schritte auf. Der Reiter „Bezug zum Kurstext“ zählt nicht als Schritt.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.3

## Schritt 1: Ein Verbund als Feld

Reiter: feld

### Aufbau der Darstellung

- Unter „Ausprobieren: wie gibt Go einen Verbund in einem Verbund aus?“ steht eine Demo im Einzelschritt mit einem Programm aus sieben Zeilen: in Zeile 2 `s := student{name: "Anna", matrikel: 4711, wohnt: anschrift{strasse: "Feldweg 3", ort: "Hagen"}}`, in Zeile 3 `s.wohnt.ort = "Bonn"`, in Zeile 4 `fmt.Println(s.wohnt.ort)`, in Zeile 5 `fmt.Println(s.wohnt)`, in Zeile 6 `fmt.Println(s)`. Die Ausgabe ist `Bonn`, `{Feldweg 3 Bonn}` und `{Anna 4711 {Feldweg 3 Bonn}}`.
- Oben steht das Programm mit Zeilennummern, darunter stehen die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, der Rahmen „Funktion main“, ein Satz zur Zeile und die Ausgabe.
- Im Rahmen steht der Verbund `s` mit drei Zeilen. In der Zeile `wohnt` steht rechts ein kleinerer Verbund mit den Zeilen `strasse` und `ort`.
- „Das Feld ist ein Verbund“: Ein Feld darf jeden Typ haben, auch einen Verbund-Typ. `s` enthält vier Werte: Name, Matrikelnummer, Straße und Ort.
- „Ein Literal im Literal“: Im Literal von `student` steht für das Feld `wohnt` ein zweites Literal, das mit `anschrift` beginnt. Ein Codeblock zeigt das Literal über mehrere Zeilen. Ohne den Namen `anschrift` meldet Go `missing type in composite literal`. Fehlt das Feld `wohnt` im Literal, bekommt es den Null-Wert, eine Anschrift mit zwei leeren Strings.
- „Zwei Punkte“: `s.wohnt` ist die Anschrift, `s.wohnt.ort` ihr Feld `ort`. Der Ausdruck wird von links nach rechts gelesen. `student` selbst hat kein Feld `ort`.
- „Die Ausgabe“: Ein Verbund im Verbund bekommt bei `fmt.Println` eigene Klammern.
- „Teste dich“ hat vier Fragen zu `t := student{name: "Dana", matrikel: 4714, wohnt: anschrift{strasse: "Am Markt 1", ort: "Soest"}}`: die Typen von `t.wohnt` und `t.wohnt.strasse` (`anschrift` und `string`), der Ausdruck für die Straße (`t.wohnt.strasse`), die Meldung zu `fmt.Println(t.ort)` (`t.ort undefined (type student has no field or method ort)`), und die Ausgabe von `fmt.Println(u)` nach `var u student` (`{ 0 { }}`).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Programm lässt sich hier nicht ändern.

### Abschnitte des Kurstexts

- 8.3

## Schritt 2: Kopie

Reiter: kopie

### Aufbau der Darstellung

- Unter „Ausprobieren: wo wohnt Ben nach dem Umzug?“ steht eine Demo im Einzelschritt mit einem Programm aus neun Zeilen: in Zeile 2 `anna := student{…}` mit der Anschrift Feldweg 3 in Hagen, in Zeile 3 `ben := student{name: "Ben", matrikel: 4712}`, in Zeile 4 `ben.wohnt = anna.wohnt`, in Zeile 5 `anna.wohnt.strasse = "Uferweg 8"`, in Zeile 6 `anna.wohnt.ort = "Bonn"`, in Zeile 7 `fmt.Println(anna.name, anna.wohnt)`, in Zeile 8 `fmt.Println(ben.name, ben.wohnt)`. Die Ausgabe ist `Anna {Uferweg 8 Bonn}` und `Ben {Feldweg 3 Hagen}`.
- Die Geschichte dazu: Anna und Ben gründen eine Wohngemeinschaft, Zeile 4 gibt Ben die Anschrift von Anna. Später zieht die Wohngemeinschaft um, und das Programm trägt die neue Anschrift nur bei Anna ein.
- Im Rahmen stehen die Verbünde `anna` und `ben` untereinander, jeder mit einer eigenen Anschrift im Feld `wohnt`. Nach Zeile 3 enthält die Anschrift von `ben` zwei leere Strings. Nach Zeile 4 stehen zwei Anschriften mit den gleichen Werten da.
- „Die Zuweisung kopiert die Anschrift“: `ben.wohnt = anna.wohnt` weist einen Verbund zu, Go kopiert Straße und Ort.
- „Jeder hat seine eigene Anschrift“: Die Zeilen 5 und 6 ändern nur die Anschrift in `anna`. Speicherst du die Anschrift als Verbund im Feld, musst du sie bei jedem Bewohner einzeln ändern.
- „Auch die Kopie eines Studenten kopiert die Anschrift“: `t := anna` kopiert alle Felder und damit auch die Anschrift. Das Gleiche gilt für einen Parameter vom Typ `student`.
- „Teste dich“ hat drei Fragen zu Dana und Emil nach `emil.wohnt = dana.wohnt` und `emil.wohnt.strasse = "Am Markt 2"`: die Ausgabe von `fmt.Println(dana.wohnt.strasse, emil.wohnt.strasse, emil.wohnt.ort)` (`Am Markt 1 Am Markt 2 Soest`), wie viele Variablen vom Typ `anschrift` es gibt (zwei), und die Ausgabe nach `x := dana` und `x.wohnt.ort = "Unna"` (`Soest Unna`).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 8.2.3
- 8.3

## Schritt 3: Ein Zeiger als Feld

Reiter: zeiger

### Aufbau der Darstellung

- Oben steht fest die Deklaration von `student` mit dem Feld `wohnt *anschrift`.
- Unter „Ausprobieren: wo wohnt Ben diesmal?“ steht eine Demo im Einzelschritt mit einem Programm aus elf Zeilen: in Zeile 2 `wg := &anschrift{strasse: "Feldweg 3", ort: "Hagen"}`, in Zeile 3 `anna := student{name: "Anna", matrikel: 4711, wohnt: wg}`, in Zeile 4 `ben := student{name: "Ben", matrikel: 4712, wohnt: wg}`, in Zeile 5 `anna.wohnt.strasse = "Uferweg 8"`, in Zeile 6 `anna.wohnt.ort = "Bonn"`, in Zeile 7 `fmt.Println(ben.name, *ben.wohnt)`, in Zeile 8 `fmt.Println(anna.wohnt == ben.wohnt)`, in Zeile 9 `var cem student`, in Zeile 10 `fmt.Println(cem.wohnt == nil)`. Die Ausgabe ist `Ben {Uferweg 8 Bonn}`, `true` und `true`.
- In der Demo stehen links der Rahmen „Funktion main“ mit dem Zeiger `wg` und den Verbünden `anna`, `ben` und `cem` und rechts der grüne Bereich mit der einen Anschrift, beschriftet „anschrift, ohne Namen, aus Zeile 2“. Von `wg`, vom Feld `wohnt` in `anna` und vom Feld `wohnt` in `ben` führt je ein Pfeil zu ihr. Im Feld `wohnt` von `cem` steht „nil“, von ihm geht kein Pfeil aus.
- „Eine Anschrift, mehrere Zeiger“: Die Anschrift gibt es nur einmal, `anna.wohnt == ben.wohnt` ergibt `true`.
- „Der Zugriff bleibt gleich“: Auch mit einem Zeiger im Feld heißt es `anna.wohnt.ort`, Go dereferenziert von selbst. Die lange Schreibweise ist `(*anna.wohnt).ort`. `*ben.wohnt` liest Go als `*(ben.wohnt)`, das ist die Anschrift. Ohne den Stern gibt `fmt.Println` für das Feld `&{Uferweg 8 Bonn}` aus. `fmt.Println(ben)` gibt für das Feld `wohnt` nur die Adresse als Zahl aus.
- „Eine Änderung wirkt für alle“: Die Zeilen 5 und 6 ändern die eine Anschrift, auch Ben wohnt für das Programm in Bonn. Zieht nur Anna um, braucht sie eine neue Anschrift: `anna.wohnt = &anschrift{strasse: "Uferweg 8", ort: "Bonn"}`.
- „Der Null-Wert ist nil“: Das Feld `wohnt` von `cem` ist `nil`, damit lässt sich ausdrücken, dass keine Anschrift bekannt ist. `cem.wohnt.ort` übersetzt Go, das Programm bricht zur Laufzeit ab mit `panic: runtime error: invalid memory address or nil pointer dereference`. Vor dem Zugriff prüft man mit `cem.wohnt != nil`.
- „Teste dich“ hat vier Fragen. Die vierte: `fritz := student{name: "Fritz", matrikel: 4716}` hat im Feld `wohnt` den Wert `nil`, `fmt.Println(fritz.wohnt.ort)` bricht zur Laufzeit ab mit `panic: runtime error: invalid memory address or nil pointer dereference`, davor schützt `if fritz.wohnt != nil`. Die ersten drei gehören zu `a := &anschrift{strasse: "Am Markt 1", ort: "Soest"}`, Dana und Emil mit `wohnt: a` und `emil.wohnt.strasse = "Am Markt 2"`: die Ausgabe von `fmt.Println(dana.wohnt.strasse)` (`Am Markt 2`), die Typen von `dana.wohnt` und `*dana.wohnt` (`*anschrift` und `anschrift`), und die Ausgabe von `fmt.Println(dana.wohnt.ort, emil.wohnt.ort, dana.wohnt == emil.wohnt)` nach `emil.wohnt = &anschrift{strasse: "Hauptweg 9", ort: "Unna"}` (`Soest Unna false`).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 7.4
- 8.2.4
- 8.3

## Schritt 4: Wert oder Zeiger

Reiter: vergleich

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Eine Tabelle stellt die zwei Bauweisen nebeneinander, mit den Spalten Frage, Feld `wohnt anschrift` und Feld `wohnt *anschrift`:
  - Was enthält das Feld? Die Anschrift selbst. Die Adresse einer Variable vom Typ `anschrift`.
  - Was kopiert `t := s`? Auch die Anschrift. Nur die Adresse, `s` und `t` zeigen auf dieselbe Anschrift.
  - Wer sieht die Änderung `s.wohnt.ort = "Bonn"`? Nur `s`. Alle Studenten, deren Feld auf diese Anschrift zeigt.
  - Was vergleicht `s.wohnt == t.wohnt`? Straße und Ort. Die zwei Adressen.
  - Welchen Null-Wert hat das Feld? Eine Anschrift mit zwei leeren Strings. `nil`.
  - Kann `s.wohnt.ort` scheitern? Nein. Ja, bei `nil` bricht das Programm zur Laufzeit ab.
  - Wie groß ist das Feld? So groß wie die ganze Anschrift. So groß wie eine Adresse.
- „Wann du was nimmst“: Hat jeder Verbund seinen eigenen Wert, nimmt man den Verbund als Feld. Teilen sich mehrere Verbünde einen Wert oder darf der Wert fehlen, nimmt man den Zeiger als Feld.
- „Ausblick: ein Zeiger auf den eigenen Typ“: Ein Feld vom Typ `student` im Typ `student` erlaubt Go nicht. Ein Feld vom Typ `*student` ist erlaubt. So entsteht in Kapitel 9 die verkettete Liste.
- „Teste dich“ hat drei Fragen: welche Bauweise für zwei Studenten, die immer die gleiche Anschrift haben sollen (Zeiger als Feld), bei welcher Bauweise eine Sicherungskopie `alt := s` den alten Ort behält (Verbund als Feld), und wie sich „keine Anschrift“ ausdrücken lässt (`nil` beim Zeiger, beim Verbund nur zwei leere Strings).

### Handgriffe

- Die Auflösungen aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.3
- 8.3.1

## Schritt 5: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Fünf Fragen mit je vier Antworten. Alle verwenden die Typen `verlag` mit den Feldern `name string` und `ort string`, `buch` mit den Feldern `titel string` und `haus verlag` und `heft` mit den Feldern `titel string` und `haus *verlag`.
- Nach einem Klick auf eine Antwort steht darunter, ob sie stimmt und warum. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die Fragen: der Ausdruck für den Ort des Verlags (`b.haus.ort`); `c := b` und `c.haus.ort = "Ulm"` bei einem Verbund als Feld (`Köln`); `h2 := h1` und `h2.haus.ort = "Ulm"` bei einem Zeiger als Feld (`Ulm Ulm`); `var h heft` und `fmt.Println(h.haus.ort)` (Go übersetzt, das Programm bricht zur Laufzeit ab); die Ausgabe von `fmt.Println(b)` (`{Go {Alpha Köln}}`).
- Solange eine Frage nicht beantwortet ist, nennt der Kurslotse die Lösung nicht und gibt einen Hinweis.

### Handgriffe

- Zu jeder Frage eine Antwort wählen.

### Abschnitte des Kurstexts

- 8.3

## Schritt 6: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Editor mit fünf Programmen zur Wahl. Mit einem Lotsen auf dem eigenen Rechner führt „Ausführen“ das Programm mit Go aus. Ohne Lotsen zeigt die Seite, was Go zum unveränderten Programm ausgibt oder meldet.
- Die ersten zwei Programme verwenden die Typen `person` mit den Feldern `name string` und `ort string` und `kurs` mit den Feldern `titel string` und `mentor`.
- Die fünf Programme:
  1. „Kurs mit Mentor“, mit `mentor person`: `k := kurs{titel: "Imperative Programmierung", mentor: person{name: "Dana", ort: "Hagen"}}`, `k.mentor.ort = "Bonn"` und drei Ausgaben. Ausgabe: `Imperative Programmierung`, `Dana Bonn`, `{Imperative Programmierung {Dana Bonn}}`.
  2. „Gerüst: Zwei Kurse, ein Mentor“, mit `mentor *person`: `dana := &person{name: "Dana", ort: "Hagen"}`, die Kurse `a` mit dem Titel „Go“ und `b` mit dem Titel „Java“ zeigen beide auf `dana`, dann `a.mentor.ort = "Bonn"`. Ausgabe: `Go Dana Bonn` und `Java Dana Bonn`.
  3. „Wohngemeinschaft mit Kopie“: das Programm aus Schritt 2. Ausgabe: `Anna {Uferweg 8 Bonn}` und `Ben {Feldweg 3 Hagen}`.
  4. „Wohngemeinschaft mit Zeiger“: das Programm aus Schritt 3. Ausgabe: `Ben {Uferweg 8 Bonn}`, `true`, `true`.
  5. „Keine Anschrift“: `var cem student`, `fmt.Println(cem.name == "", cem.wohnt == nil)` und `fmt.Println(cem.wohnt.ort)`. Ausgabe: `true true`, danach bricht das Programm ab mit `panic: runtime error: invalid memory address or nil pointer dereference`.
- Fünf Vorschläge: mit `j := k` einen zweiten Kurs anlegen und prüfen, dass `k` unverändert bleibt; dem Kurs `b` im Gerüst einen eigenen Mentor Emil aus Hagen geben; dem Typ `person` ein Feld `wohnt` vom Typ `anschrift` geben, der Ort ist dann `k.mentor.wohnt.ort`; „Wohngemeinschaft mit Zeiger“ so ändern, dass nur Anna umzieht und das Programm `Ben {Feldweg 3 Hagen}` und `false` ausgibt; in „Keine Anschrift“ mit einer `if`-Anweisung den Abbruch vermeiden.
- Der Kasten „Nächste Schritte“ verweist auf die Lektionen „Binäre Suche in einem Verbund-Array“, „Anonyme Felder“ und „Verkettete Listen“ und auf eine Quizseite mit den Beispielen des Kurstexts.
- Bei den Vorschlägen gibt der Kurslotse Hinweise und nicht die fertige Lösung.

### Handgriffe

- Ein Programm wählen, ändern und ausführen.
- „Programm zurücksetzen“ stellt das ursprüngliche Programm wieder her.

### Abschnitte des Kurstexts

- 8.3

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 8.2.3, Seiten 204–205; 8.2.4, Seiten 205–206; 8.3, Seite 212. Unter „Warum ein Verbund als Feld?“ stammt aus dem Kurstext, dass sich zwei Verbünde über einen Zeiger denselben Verbund teilen, Seiten 212–214. Die mehrfache Verwendung des Typs und die Zuweisung der ganzen Anschrift ergänzt die Lektion.
  - 1 Ein Verbund als Feld: 8.3, Seite 212. Im Kurstext heißt der Typ `besitzerW` mit den Feldern `name`, `ort` und `fahrzeug`, und `fahrzeug` hat den Typ `auto`.
  - 2 Kopie: 8.3, Seiten 212–213; 8.2.3, Seiten 204–205. Im Kurstext steht daneben ein Zeiger `pMikesAuto` auf das Feld `fahrzeug`. Die Lektion lässt ihn aus.
  - 3 Ein Zeiger als Feld: 8.3, Seiten 213–214; 7.4, Seiten 173–178. Im Kurstext heißt der Typ `besitzerZ`, das Feld `fahrzeug` hat den Typ `*auto`, und Olaf und Olga teilen sich ein Auto. Das Feld mit dem Wert `nil` und den Abbruch zur Laufzeit ergänzt die Lektion.
  - 4 Wert oder Zeiger: 8.3, Seite 214; 8.3.1, Seiten 215–216. Im Kurstext steht, dass Zeiger als Felder flexibler einsetzbar sind. Die Tabelle ergänzt die Lektion.
  - 5 Quiz und 6 Selbst ausprobieren: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen diese Abschnitte:
  - Abschnitt 2.2, Seiten 8–10, Datenverbund: eine Person mit Vorname, Nachname, Adresse und Telefonnummer, die Adresse ist selbst zusammengesetzt.
  - Abschnitt 8.2.3, Seiten 204–205, Zuweisung eines Verbunds. Lektion: Verbund in Go, Schritt 4.
  - Abschnitt 8.2.4, Seiten 205–207, Zeiger auf einen Verbund. Lektion: Zeiger auf Verbünde.
  - Abschnitt 8.3.1, Seiten 215–216, rekursive Verbund-Typen. Lektion: Rekursive Verbund-Typen.
  - Abschnitt 8.3.2, Seiten 216–220, anonyme Felder. Lektion: Anonyme Felder.
  - Kapitel 9, verkettete Listen. Lektion: Verkettete Listen.

### Handgriffe

- Mit den Reitern oben oder mit „Zurück zu Schritt 6“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2
- 7.4
- 8.2.3
- 8.2.4
- 8.3
- 8.3.1
- 8.3.2
