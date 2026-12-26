# Anonyme Felder und eingebettete Verbünde in Go

Die Seite erklärt anonyme Felder: ein Feld, das nur mit seinem Verbund-Typ und ohne Namen deklariert ist, und den verkürzten Zugriff auf die Felder des eingebetteten Verbunds. Sie gehört zu Kapitel 8 des Kurstexts, Abschnitt 8.3.2, Seiten 216–220. Die Lektion ist eine Vertiefung: Für Kapitel 9 braucht der Student sie nicht.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-26 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Ein anonymes Feld, englisch anonymous field, ist ein Feld, bei dessen Deklaration nur der Typ dasteht. Ein Verbund in einem anonymen Feld heißt eingebetteter Verbund, englisch embedded struct.
- Ein anonymes Feld hat doch einen Namen: Go verwendet den Bezeichner seines Typs. Der Kurstext nennt das den impliziten Feldnamen.
- Die Typen der Seite: `type anschrift struct { strasse string; ort string }` und `type student struct { name string; matrikel int; anschrift }`. Die Zeile `anschrift` in `student` ist das anonyme Feld.
- Beim Zugriff darf das anonyme Feld fehlen: `s.ort` steht für `s.anschrift.ort`. In einem Literal gibt es diese Abkürzung nicht.
- In der Lektion „Hierarchische Verbünde“ heißt das Feld `wohnt anschrift`, der Zugriff lautet dort `s.wohnt.ort`. Daran knüpft die Seite an.
- Die Seite sagt „Anschrift“ für Straße und Ort. „Adresse“ heißt im Kurs nur die Adresse im Speicher.
- Die Typen des Kurstexts, `punkt`, `kreis` und `rad` aus einem Zeichenprogramm, stehen nur im Reiter „Bezug zum Kurstext“. Dort steht `r.x` für `r.kreis.punkt.x`. Der Kurstext nennt als Quelle der Beispiel-Idee das Buch von Donovan und Kernighan.
- Zwei anonyme Felder desselben Typs in einem Verbund sind nicht erlaubt. Go meldet `anschrift redeclared`.
- Für die verkettete Liste in Kapitel 9 braucht man Abschnitt 8.3.1, die rekursiven Verbund-Typen. Anonyme Felder kommen dort nicht vor.
- Schritt 1 bis 3 haben den gleichen Aufbau: zuerst „Ausprobieren“ mit einer kurzen Einleitung und der Demo, danach die Erklärung, am Ende ein blauer Kasten „Teste dich“. Unter jeder Frage steht eine aufklappbare „Auflösung“. Die Antwort ist verdeckt, bis der Student sie aufklappt.
- Einen Hauptspeicher mit Zellen und Adressen zeigt die Seite nicht.
- Auf der Seite läuft kein Go. Die Demos stellen den Lauf im Browser nach. Ausführen und ändern lässt sich ein Programm nur in Schritt 5, „Selbst ausprobieren“, wenn der Editorlotse die Lektion ausliefert.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Text knüpft an die Lektion „Hierarchische Verbünde“ an. Ein Codeblock zeigt die Typen `anschrift` und `student` mit dem benannten Feld `wohnt anschrift`.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Welchen Typ hat `s.wohnt`? Den Typ `anschrift`. Link auf Schritt 1 der Lektion „Hierarchische Verbünde“.
  - Welcher Ausdruck liefert den Ort? `s.wohnt.ort`. Link auf Schritt 1 der Lektion „Hierarchische Verbünde“.
  - `t := student{name: "Ben"}`: `t.matrikel` hat den Wert 0, weil ein Feld, das im Literal mit Feldnamen fehlt, den Null-Wert seines Typs bekommt. Link auf Schritt 2 der Lektion „Verbund in Go“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Eine „Auflösung“ aufklappen.
- Einem Link zu einer Lektion folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.3
- 8.2.1

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text nennt das Problem: Im hierarchischen Verbund ist der Zugriff lang, `s.wohnt.ort`. Er führt die Begriffe anonymes Feld und eingebetteter Verbund ein und zeigt den Typ `student` mit dem anonymen Feld `anschrift`. Mit diesem Typ genügt `s.ort`.
- Ein Kasten sagt: Die Lektion ist eine Vertiefung. Für Kapitel 9 braucht man die rekursiven Verbund-Typen aus Abschnitt 8.3.1, die anonymen Felder nicht. Link auf die Lektion „Rekursive Verbund-Typen“.
- „Worauf die Lektion aufbaut“ verweist auf die Lektionen „Hierarchische Verbünde“ und „Verbund in Go“, Schritt 2. Ein Satz sagt, dass die Lektion die Punktzahlen der früheren Lektionen weglässt, damit die Ausgaben kurz bleiben.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum ein anonymes Feld?“ mit zwei Punkten: die Ordnung bleibt erhalten, `anschrift` bleibt ein eigener Typ, mit `s.anschrift` erreicht das Programm die ganze Anschrift auf einmal; ein Baustein für mehrere Typen, auch ein Typ für einen Mentor kann `anschrift` einbetten, die Felder `strasse` und `ort` sind nur einmal deklariert.
- „Wie die Lektion vorgeht“ nennt die fünf Schritte. Der Reiter „Bezug zum Kurstext“ zählt nicht als Schritt.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.3
- 8.3.2

## Schritt 1: Drei Varianten

Reiter: varianten

### Aufbau der Darstellung

- Der Schritt beginnt mit „Ausprobieren: wie spricht jede Variante den Ort an?“. Drei Knöpfe wählen eine Variante. Darunter stehen die Deklarationen der Typen und fünf Zeilen mit dem Zugriff, dann ein Kasten mit einem Satz.
- Variante 1, flach: `studentV1` mit den Feldern `name`, `matrikel`, `strasse` und `ort`. Der Zugriff ist kurz, `s1.ort`. Dem Typ ist nicht anzusehen, dass Straße und Ort zusammen eine Anschrift sind.
- Variante 2, hierarchisch: `studentV2` mit `name`, `matrikel` und `wohnt anschrift`. Der Zugriff lautet `s2.wohnt.strasse` und `s2.wohnt.ort`.
- Variante 3, eingebettet: `student` mit `name`, `matrikel` und dem anonymen Feld `anschrift`. Der Zugriff lautet `s.strasse` und `s.ort`.
- Unter der Demo erklärt „Das anonyme Feld“ die dritte Variante: Der Aufbau ist der gleiche wie in Variante 2, der Zugriff so kurz wie in Variante 1.
- „Vier Werte in jeder Variante“: Ein Student besteht in allen drei Varianten aus den gleichen vier Werten. Die Varianten unterscheiden sich nur darin, unter welchem Namen das Programm die Werte anspricht.
- „Teste dich“ mit zwei Fragen:
  - Der Zugriff auf die Straße in Variante 3 lautet `s.strasse`, in Variante 2 `s.wohnt.strasse`.
  - Bekommt auch ein Typ `mentor` Straße und Ort, stehen in Variante 1 die zwei Felder in beiden Typen. In Variante 2 und 3 verwenden beide Typen den Typ `anschrift`.

### Handgriffe

- Eine der drei Varianten wählen.
- Eine „Auflösung“ aufklappen.
- Die Typen lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 8.3.2

## Schritt 2: Zugriff

Reiter: zugriff

### Aufbau der Darstellung

- Der Schritt beginnt mit „Ausprobieren: auf welchen zwei Wegen erreicht das Programm die Anschrift?“. Ein Codeblock zeigt die Typen der Variante 3.
- Die Demo zeigt acht Zeilen aus dem Rumpf von `main`: `var s student`, `s.name = "Anna"`, `s.matrikel = 4711`, `s.strasse = "Seeweg 3"`, `s.ort = "Hagen"`, `fmt.Printf("%+v\n", s)`, `s.anschrift.ort = "Köln"`, `fmt.Println(s.ort)`.
- Darunter stehen die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, der Rahmen von `main` mit der Variable `s`, die Ausgabe und ein Kasten mit einem Satz.
- Die Variable `s` hat eine Zeile je Feld. Gestrichelt umrandet ist darin der eingebettete Verbund `anschrift` mit `strasse` und `ort`. Grün ist das Feld, das die Anweisung geändert oder gelesen hat.
- Die Demo hat 8 Schritte. Zeile 6 gibt `{name:Anna matrikel:4711 anschrift:{strasse:Seeweg 3 ort:Hagen}}` aus, Zeile 8 gibt `Köln` aus.
- Zeile 4 und 5 nehmen den kurzen Weg, Zeile 7 den langen mit dem impliziten Feldnamen. Beide ändern dasselbe Feld.
- Unter der Demo: „Der implizite Feldname“ erklärt, warum `%+v` den Namen `anschrift` ausgibt. „Zwei Wege zum selben Feld“ stellt `s.ort = "Köln"` und `s.anschrift.ort = "Köln"` nebeneinander. `fmt.Println(s.anschrift)` gibt am Ende `{Seeweg 3 Köln}` aus.
- Ein Kasten sagt: Zwei anonyme Felder desselben Typs in einem Verbund sind nicht erlaubt, Go meldet `anschrift redeclared`.
- „Teste dich“ mit drei Fragen:
  - Nach Zeile 5 hat der Ausdruck `s.anschrift` den Typ `anschrift`, und `fmt.Println(s.anschrift)` gibt `{Seeweg 3 Hagen}` aus. Über den Namen des Typs erreicht man den eingebetteten Verbund als Ganzes.
  - `u.ort = "Bonn"`, `u.anschrift.ort = "Kiel"`, `fmt.Println(u.ort)`: Ausgabe `Kiel`.
  - Danach `u.strasse = "Ringstr. 8"`, `fmt.Println(u.anschrift)`: Ausgabe `{Ringstr. 8 Kiel}`.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Eine „Auflösung“ aufklappen.
- Das Programm und seine Werte lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 8.3.2
- 8.2.2

## Schritt 3: Literale

Reiter: literale

### Aufbau der Darstellung

- Der Schritt beginnt mit „Ausprobieren: welche Literale übersetzt Go?“. Fünf Knöpfe wählen ein Literal. Darunter steht, was `fmt.Printf("%+v\n", s)` danach ausgibt, oder die Meldung des Compilers, dann ein Kasten mit einem Satz. Die Meldungen stehen ohne Zeilen- und Spaltennummer da.
- Literal 1: `s = student{"Anna", 4711, anschrift{"Seeweg 3", "Hagen"}}`. Ausgabe `{name:Anna matrikel:4711 anschrift:{strasse:Seeweg 3 ort:Hagen}}`.
- Literal 2: `s = student{name: "Anna", matrikel: 4711, anschrift: anschrift{strasse: "Seeweg 3", ort: "Hagen"}}`. Die gleiche Ausgabe.
- Literal 3: `s = student{name: "Ben", anschrift: anschrift{ort: "Köln"}}`. Ausgabe `{name:Ben matrikel:0 anschrift:{strasse: ort:Köln}}`.
- Literal 4: `s = student{ort: "Hagen"}`. Go übersetzt die Zeile nicht: `unknown field ort in struct literal of type student`.
- Literal 5: `s = student{"Anna", 4711}`. Go übersetzt die Zeile nicht: `too few values in struct literal of type student`.
- Unter der Demo erklärt „Im Literal steht jede Ebene“: Für Literale gibt es keine Abkürzung. Ohne Feldnamen stehen alle Werte da, der eingebettete Verbund bekommt ein eigenes Literal. Mit Feldnamen steht für das anonyme Feld der Name seines Typs, dahinter ein Doppelpunkt und das Literal des eingebetteten Verbunds. Ein Codeblock zeigt Literal 2 über mehrere Zeilen.
- „Teste dich“ mit zwei Fragen:
  - Nach `s = student{name: "Cem"}` gibt `%+v` `{name:Cem matrikel:0 anschrift:{strasse: ort:}}` aus.
  - `s = student{name: "Anna", anschrift{"Seeweg 3", "Hagen"}}` übersetzt Go nicht: `mixture of field:value and value elements in struct literal`. Richtig ist `anschrift: anschrift{"Seeweg 3", "Hagen"}`.

### Handgriffe

- Eines der fünf Literale wählen. Ein eigenes Literal lässt sich nicht eingeben.
- Eine „Auflösung“ aufklappen.

### Abschnitte des Kurstexts

- 8.3.2
- 8.2.1

## Schritt 4: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Codeblock zeigt zwei andere Typen: `verlag` mit `firma string` und `stadt string`, `buch` mit `titel string`, `jahr int` und dem anonymen Feld `verlag`.
- Darunter stehen vier Fragen mit je vier Antworten A bis D. Nach einem Klick steht unter der Frage, ob die Antwort stimmt und warum. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Frage 1: `b := buch{titel: "Go", jahr: 2024, verlag: verlag{firma: "Hanser", stadt: "München"}}`, `fmt.Println(b.stadt)`. Richtig ist A, `München`.
- Frage 2: Welches Literal übersetzt Go? Richtig ist B, `buch{titel: "Go", verlag: verlag{stadt: "Bonn"}}`. A scheitert mit `unknown field stadt`, in C fehlt der Wert für das anonyme Feld, D mischt Werte mit und ohne Feldnamen.
- Frage 3: `d := buch{titel: "Go"}`, `fmt.Printf("%+v\n", d)`. Richtig ist C, `{titel:Go jahr:0 verlag:{firma: stadt:}}`.
- Frage 4: `b.verlag.stadt = "Wien"`, `b.stadt = "Graz"`, `fmt.Println(b.verlag.stadt)`. Richtig ist B, `Graz`.
- Hat der Student eine Frage noch nicht beantwortet, nennt der Kurslotse die Lösung nicht. Er gibt einen Hinweis.

### Handgriffe

- Zu jeder Frage eine Antwort wählen.

### Abschnitte des Kurstexts

- 8.3.2

## Schritt 5: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Ein Text nennt drei ganze Programme mit `package main` und `func main()` zum Typ `student` mit dem anonymen Feld `anschrift`.
- „Student mit Anschrift“: die acht Zeilen der Demo aus Schritt 2 und dazu `fmt.Println(s.anschrift)`. Ausgabe: `{name:Anna matrikel:4711 anschrift:{strasse:Seeweg 3 ort:Hagen}}`, `Köln`, `{Seeweg 3 Köln}`.
- „Kopie mit eingebettetem Verbund“: `s` mit einem Literal, `t := s`, `t.name = "Ben"`, `t.ort = "Ulm"`. Ausgabe: `{Anna 4711 {Seeweg 3 Hagen}}` und `{Ben 4711 {Seeweg 3 Ulm}}`. Die Zuweisung kopiert auch den eingebetteten Verbund, `s` bleibt unverändert.
- „Abkürzung im Literal“: `s := student{ort: "Hagen"}`. Go meldet in Zeile 17: `unknown field ort in struct literal of type student`.
- Vier Vorschläge: jeden kurzen Zugriff durch den langen ersetzen, die Ausgabe bleibt gleich. Eine Variable `a := anschrift{"Am Markt 1", "Soest"}` mit `s.anschrift = a` zuweisen, `fmt.Println(s.strasse, s.ort)` gibt `Am Markt 1 Soest` aus. Das Programm „Abkürzung im Literal“ reparieren. Die Typen `verlag` und `buch` aus dem Quiz in ein eigenes Programm schreiben.
- Zum Reparieren gibt der Kurslotse einen Hinweis und nicht das fertige Programm. Der Hinweis: Im Literal steht für das anonyme Feld der Name seines Typs, `student{anschrift: anschrift{ort: "Hagen"}}`.
- Darunter der Kasten zum Ausprobieren. Im Editorlotsen steht ein Editor mit dem Knopf „Ausführen“. Auf GitHub Pages ist der Reiter grau. Dort sieht der Student das gewählte Programm und seine Ausgabe oder Meldung, einen Satz, wie er die Lektion im Editorlotsen öffnet, und den Knopf „Dieses Programm kopieren“.
- Der Stand der Demo sagt, welches Programm gewählt ist, ob der Student es geändert hat und was der letzte Lauf ausgegeben oder gemeldet hat. Die Programmzeilen sind das Programm im Editor.
- Am Ende unter „Nächste Schritte“ stehen Links auf die Lektionen „Rekursive Verbund-Typen“ und „Binäre Suche“ und auf die Programmierübung „Ein Telefonbuch als Verbund-Array“.

### Handgriffe

- Ein Programm wählen.
- Im Editor schreiben, „Ausführen“, „Stopp“ oder „Programm zurücksetzen“ wählen, wenn der Editorlotse die Lektion ausliefert.
- Ohne Editorlotsen „Dieses Programm kopieren“ wählen und das Programm auf dem eigenen Rechner mit `go run` ausführen.

### Abschnitte des Kurstexts

- 8.3.2

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Tabelle mit sechs Zeilen, eine je Schritt. Jede nennt Abschnitt und Seiten im Kurstext, was aus dem Kurstext stammt und was nicht im Kurstext steht.
- Die Seiten: Wo wir stehen und Worum es geht 8.3, Seiten 212–214, und 8.3.2, Seite 216. Schritt 1 Seiten 216–218. Schritt 2 Seiten 218–219. Schritt 3 Seiten 219–220. Quiz und Selbst ausprobieren Seiten 216–220.
- In der Zeile „Wo wir stehen und Worum es geht“ steht außerdem: Die Gründe unter „Warum ein anonymes Feld?“ ergänzt die Lektion.
- „Die Typen des Kurstexts“ zeigt `punkt` mit `x, y int`, `kreis` mit dem anonymen Feld `punkt` und `radius int`, `rad` mit dem anonymen Feld `kreis` und `speichen int`. Für ein Rad `r` meinen `r.x`, `r.kreis.x` und `r.kreis.punkt.x` dasselbe Feld. Der Kurstext hat damit zwei eingebettete Ebenen, die Seite eine.
- „Wo das Thema im Kurstext noch vorkommt“ nennt Abschnitt 8.3 mit der Lektion „Hierarchische Verbünde“, Abschnitt 8.2.2 mit der Lektion „Verbund in Go“ und Abschnitt 8.3.1, Seiten 215–216, mit der Lektion „Rekursive Verbund-Typen“.

### Handgriffe

- Den Links folgen.
- Mit „Zum Anfang“ zum ersten Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.3.2
- 8.3
- 8.2.2
