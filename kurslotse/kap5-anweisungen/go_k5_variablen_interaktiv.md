# Variablen in Go

Die Seite ist Lektion 1 zu Kapitel 5 im Neuaufbau. Sie nimmt zusammen, was der Kurstext in Abschnitt 5.1 zur Deklaration von Variablen sagt, und greift den Gültigkeitsbereich aus Abschnitt 3.4 auf. Sie baut auf der Lektion „Speichermodell“ auf und erklärt die Regeln mit deren Namenstabelle im Modell. Schritt 1 zeigt `var` ohne Typ und ohne Wert und den Null-Wert, Schritt 2 mehrere Variablen in einer Deklaration, `var ( … )`, die Mischform und die doppelte Deklaration. Schritt 3 zeigt den Gültigkeitsbereich mit einer globalen Variable, zwei Funktionen und einem inneren Block, dazu das Verdecken eines Namens. Schritt 4 zeigt Fallstricke, Schritt 5 Faustregeln aus der Praxis, Schritt 6 ein Quiz mit vier Fragen, Schritt 7 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit vier Fragen zum Vorwissen.

Die Seite hat zehn Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 7 und Bezug zum Kurstext als Schritt 8. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Die Lektion verwendet eigene Beispiele, nicht die Listings des Kurstexts. Das ist Thomas' Beschluss vom 2026-11-15. Die Abschnitte und Listings des Kurstexts nennt nur der Reiter „Bezug zum Kurstext“.
- Aus dem Einstieg „Das erste eigene Programm“ kennt der Student nur `var x int = 5` mit Typ und Wert, `x := 5` und die Zuweisung mit `=`. Den Null-Wert, `var` ohne Typ oder ohne Wert und alle übrigen Regeln lehrt erst diese Lektion. Das ist Thomas' Beschluss vom 2026-11-15.
- Die Namenstabelle kennt der Student aus der Lektion „Speichermodell“: Sie ordnet im Modell jedem Namen Typ und Adresse zu, der Wert steht in den Zellen. Diese Lektion erweitert das Modell: Die Tabelle hat für jeden Block einen eigenen Teil. Eine Deklaration trägt den Namen in den Teil ihres Blocks ein. Ein Name steht nur so lange in der Tabelle, wie sein Block läuft. Das Programm sucht einen Namen zuerst im laufenden Block, dann in den umgebenden Blöcken derselben Funktion, zuletzt bei den globalen Variablen. Eine zweite Deklaration desselben Namens im selben Block meldet einen Fehler, in einem inneren Block ist sie erlaubt und verdeckt die äußere Variable.
- Die Namenstabelle gibt es so nicht. Die Seite sagt das gleich im Kopf, wo die Namenstabelle zum ersten Mal vorkommt, dann im Kasten unter „Worum es geht“ („nur ein Modell“) und in Schritt 3: Go prüft die Regeln schon beim Übersetzen, das laufende Programm schlägt keine Namen nach. Erklärt der Kurslotse mit der Tabelle, sagt er „im Modell“.
- Die Unterweisung steht nach Thomas' Regel vom 2026-11-16 Satz für Satz in eigenen Zeilen, ebenso die Erklärungen in den Demos.
- Die Programme kommen ohne `if` und ohne Schleife aus. Beides kommt erst ab Lektion 4 zu Kapitel 5.
- Jeder Schritt 1 bis 5 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei Fragen, in Schritt 3 mit drei, und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Die Meldung zur ungenutzten Variable steht im Kurstext als `b declared but not used`. Go schreibt `declared and not used: b`. Gemeint ist das Gleiche.
- Auf der Seite läuft kein Go.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf vier früheren aufbaut, vor allem auf „Speichermodell“, und der Student die vier Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit aufklappbarer Auflösung. Die Fragen nehmen den Stoff dieser Lektion nicht vorweg:
  - Was legt der Typ einer Variable im Modell fest? Wie viele Zellen zur Variable gehören und wie ihre Bits zu lesen sind. Link auf Schritt 1 der Lektion „Speichermodell“.
  - `var a int8 = 5`, dann `a = 17`: Was ändert die zweite Zeile im Modell? Sie schreibt 17 in die Zelle von `a`. Die Namenstabelle bleibt gleich: Nur eine Deklaration trägt eine neue Zeile ein, eine Zuweisung nicht. Link auf Schritt 1 der Lektion „Speichermodell“.
  - Welchen Typ hat `x` nach `x := 5`, welchen `r` nach `r := 2.5`? `int` und `float64`, die Standardtypen der Literale. Links auf Schritt 3 der Lektion „Das erste eigene Programm“ und Schritt 5 der Lektion „Gleitkommazahlen“.
  - `n := 3` und `x := 1.5`: Übersetzt Go `fmt.Println(n * x)`? Nein, Go meldet `invalid operation: n * x (mismatched types int and float64)`. Link auf Schritt 1 der Lektion „Typkonvertierung in Go“. Die Frage bereitet das Programm „Rabatt als ganze Zahl“ in Schritt 7 vor.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2
- 3.3.3
- 4.4.2
- 4.7

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Eine Karte mit Text, ohne Demo.
- Der Text nennt, was aus dem Einstieg bekannt ist (`var x int = 5`, `x := 5`, `x = 7`), und dass die Lektion „Speichermodell“ gezeigt hat, was dabei im Rechner geschieht.
- Eine Liste nennt die drei Aufgaben der Deklaration im Modell: erzeugen (Zellen reservieren), belegen (Initialwert als Bitmuster in die Zellen), benennen (neue Zeile in der Namenstabelle).
- Ein gelber Kasten sagt, dass die Namenstabelle nur ein Modell für die Arbeit des Compilers ist.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Variablen deklarieren?“ mit vier Punkten: der passende Typ, `var klein int8 = 42` statt `klein := 42`; ein nachvollziehbarer Anfangswert durch den Null-Wert, anders als in C; Namen ohne Konflikt, weil ein Name nur in seinem Block gilt; Fehler früh finden, weil Go ungenutzte lokale Variablen meldet.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die acht Schritte der Lektion, Schritt 8 ist der Bezug zum Kurstext. Zu Schritt 7 steht dort: vier Programme, die einen Preis mit Rabatt berechnen.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.1

## Schritt 1: Ausführliche Deklaration

Reiter: var

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: eine Deklaration zusammenstellen“ mit einer kurzen Einleitung. Darin zwei Reihen Knöpfe: Typ (`int`, `float64`, `string`, `bool`) und Form (mit Typ und Wert, ohne Typ, ohne Wert, ohne Typ und ohne Wert). Darunter steht die Zeile, zum Beispiel `var menge int = 3`, ein Feld mit Ergebnis oder Meldung, „Typ in der Namenstabelle“ und „Wert in den Zellen“, und ein Kasten mit der Erklärung. Name und Wert stehen je Typ fest: `menge` mit 3, `preis` mit 19.99, `artikel` mit `"Heft"`, `bezahlt` mit `true`.
- Bei „ohne Typ und ohne Wert“ meldet Go `syntax error: unexpected newline, expected type`, der Kasten ist rot umrandet.
- Nach der Demo unter „Die Form mit var“: Der Text nennt `var menge int = 3` als bekannte Form aus dem Einstieg: Bezeichner, Typ, Initialwert. Im Modell trägt die Zeile `menge` mit dem Typ `int` in die Namenstabelle ein und schreibt 3 in die Zellen.
- Unter „Der Typ oder der Wert darf fehlen“: ohne Typ ermittelt Go den Typ aus dem Initialwert, mit dem Standardtyp `int` für ein Integer-Literal und `float64` für ein Gleitkomma-Literal; in der Namenstabelle steht danach der ermittelte Typ. Ohne Wert belegt Go die Variable mit dem Null-Wert. Ein Satz erinnert an `var a int8` aus dem Speichermodell: Die Zelle ist mit Nullen gefüllt. Bei den Typen der Lektion ergeben Zellen, deren Bits alle 0 sind, den Null-Wert. Eine Tabelle nennt die Null-Werte: 0 für alle Typen für Zahlen, `false` für `bool`, `""` für `string`. Typ und Wert dürfen nicht zugleich fehlen, im Modell fehlte sonst die Zahl der Zellen.
- Unter „Wozu der Null-Wert gut ist“ steht der Vergleich mit C: Dort enthält eine Variable ohne Initialwert das Bitmuster, das zufällig noch in ihren Zellen steht.
- „Teste dich“: Typ und Wert von `z` nach `var z float64` (`float64`, 0); Ausgabe von `var a int`, `var b = 4`, `fmt.Println(a + b)` (4).

### Handgriffe

- Einen Typ und eine Form wählen. Zeile, Ergebnis und Erklärung ändern sich sofort.

### Abschnitte des Kurstexts

- 5.1.1

## Schritt 2: Kurze Deklaration

Reiter: kurz

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was nach menge := 3 erlaubt ist“ mit einer kurzen Einleitung. Darin sechs Knöpfe für Zeile 7: `menge = 5`, `menge := 5`, `var menge int = 5`, `preis = 2.5`, `preis := 2.5`, `menge, preis := 5, 2.5`. Darunter das ganze Programm mit Zeilennummern, Zeile 6 `menge := 3` mit grünem Strich, Zeile 7 gelb. Darunter die Namenstabelle im Modell für den Block von `main` mit den Spalten Name und Typ: immer `menge` mit `int`, bei `preis := 2.5` und der Mischform zusätzlich `preis` mit `float64`, gelb hinterlegt als neu eingetragen. Ein Satz darunter erklärt, was Zeile 7 in der Tabelle tut, dazu der Satz „Die Adresse lässt die Demo weg.“ Darunter Ergebnis oder Meldung, die Ausgabe und eine Erklärung.
- Die Meldungen: `no new variables on left side of :=`, `menge redeclared in this block`, `undefined: preis`, jeweils mit Datei, Zeile und Spalte.
- Nach der Demo unter „Die kurze Form“: Der Text nennt die kurze Deklaration als bekannt aus dem Einstieg, stellt `var menge = 3` und `menge := 3` gegenüber und nennt den Deklarationsoperator `:=`. Drei Regeln: Der Initialwert ist Pflicht, ein Typ lässt sich nicht angeben, die kurze Deklaration ist nur in einer Funktion erlaubt.
- Unter „Mehrere Variablen in einer Deklaration“ vier Zeilen mit `tag, monat, jahr` (15, 11, 2026), `artikel, preis, bezahlt` (`"Heft"`, 2.5, `false`) und `a, b, c` und eine Erklärung je Zeile. Darunter dieselben Deklarationen mit `var ( … )`.
- Unter „Die doppelte Deklaration im Modell“: `menge := 3` trägt `menge` neu in die Namenstabelle ein und schreibt 3 in die Zellen. `menge = 5` trägt nichts ein, sondern schlägt `menge` nach und schreibt 5 in die Zellen; fehlt der Name, meldet Go `undefined`. Ein Name darf im selben Block nur einmal in der Tabelle stehen, eine zweite Deklaration meldet einen Fehler, mit `var` wie mit `:=` ohne neuen Bezeichner links. Die vierte Zeile `tag, monat, jahr := …` darf deshalb nicht im selben Block stehen wie die erste. Was ein anderer Block ändert, zeigt Schritt 3.
- Unter „Die Mischform“: `a := 1`, dann `a, b := 2, 3`, beide im selben Block. Ein Teil der Bezeichner links darf schon im selben Block deklariert sein. Für jeden neuen Bezeichner trägt `:=` eine Zeile ein, ein Bezeichner, der im selben Block schon in der Tabelle steht, bekommt nur den neuen Wert. Steht der Name nur in einem umgebenden Block, deklariert `:=` eine neue Variable, das zeigt Schritt 3. Mindestens einer muss neu sein. Wozu das dient, zeigt sich erst bei Funktionen mit mehreren Rückgabewerten.
- „Teste dich“: `a, b := 1, 2`, `b, c := 3, 4`, Ausgabe `1 3 4`; welche Zeile erzeugt drei Variablen vom Typ `float64` mit dem Wert 0 (`var x, y, z float64`, die kurze Form mit `0` ergibt `int`).

### Handgriffe

- Einen der sechs Knöpfe wählen. Programm, Ergebnis und Erklärung ändern sich sofort.
- Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.1.1
- 5.1.2

## Schritt 3: Gültigkeitsbereich

Reiter: gueltigkeit

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Anweisung für Anweisung“ mit einer kurzen Einleitung. Darin ein Programm mit 24 Zeilen: globale Variable `summe` (Zeile 5), Funktion `buche` mit `preis := 4.5` (Zeile 7 bis 11), `main` mit `preis := 12.0`, dem Aufruf `buche()` in Zeile 17 und einem inneren Block in Zeile 18 bis 22 mit `rabatt := 2.0`. Knöpfe „Nächste Anweisung“, „Bis zum Ende“, „Von vorn“.
- Vier Kästen sind die Teile der Namenstabelle im Modell: rot der Teil für das Paket mit `summe`, blau die Teile für den Block von `main` mit `preis`, für den inneren Block mit `rabatt` und für den Block von `buche` mit `preis`. Jeder Teil zeigt Name, Typ (immer `float64`) und die Spalte „Wert in den Zellen“, die nach der Legende nicht zur Namenstabelle gehört. Die Adresse zeigt die Demo nicht, das sagt die Legende. Steht ein Name gerade nicht in der Tabelle, steht da „steht noch nicht in der Namenstabelle“ oder „steht nicht mehr in der Namenstabelle“. Der Teil des laufenden Blocks ist gelb umrandet, eine gerade geänderte Zeile gelb hinterlegt.
- Darunter die Erklärung zur aktuellen Zeile, das Programm mit gelber aktueller Zeile und grünem Strich an gelaufenen Zeilen und die Ausgabe bisher.
- Der Lauf hat 15 Anweisungen. Die ganze Ausgabe: `main:  12 12`, `buche: 4.5 16.5`, `Block: 2 14.5`, `main:  12 14.5`. `fmt.Println` schreibt 12.0 als 12.
- Nach der Demo unter „Blöcke“: Der Text erklärt Block und Gültigkeitsbereich, die lokale Variable (gilt von der Deklaration bis zum Ende ihres Blocks und in jedem Block darin) und die globale Variable (gilt in allen Funktionen des Pakets, nur mit `var`). Ein Block darf auch allein in einer Funktion stehen. Ab der Lektion zur if-Anweisung bildet jeder Zweig einen Block.
- Unter „Der Gültigkeitsbereich im Modell“ drei Regeln: Eintragen (eine Deklaration trägt den Namen in den Teil ihres Blocks ein), Streichen (ein Name steht nur so lange in der Tabelle, wie sein Block läuft), Nachschlagen (erst der laufende Block, dann die umgebenden Blöcke derselben Funktion, zuletzt die globalen Variablen; sonst `undefined`). Danach: Die doppelte Deklaration betrifft nur denselben Block. Ein innerer Block darf einen äußeren Namen erneut deklarieren, dann gibt es zwei Variablen, die äußere ist im inneren Block verdeckt. Das gilt auch für die Mischform: Ein Programm mit `a := 1` außen und `a, b := 2, 3` samt `fmt.Println(a, b)` im inneren Block und `fmt.Println(a)` danach gibt `2 3` und darunter `1` aus. Im inneren Block erzeugt `a, b := 2, 3` ein neues `a`, das äußere behält den Wert 1. Ein gelber Kasten sagt, dass Go diese Regeln schon beim Übersetzen prüft und die Demo die Tabelle nur zur Anschauung während des Laufs zeigt.
- Unter „Eine zweite Funktion“ wird die Funktion `buche` ohne Parameter erklärt: `buche()` in `main` ruft sie auf, danach macht `main` hinter dem Aufruf weiter. Eigene Funktionen mit Parametern und Rückgabewerten kommen später.
- Unter „Was der Lauf zeigt“: die globale Variable teilen sich alle Funktionen, jede Funktion hat ihre eigenen lokalen Variablen, `rabatt` gilt nur bis Zeile 22. Steht in Zeile 23 `rabatt`, meldet Go `undefined: rabatt`.
- „Teste dich“ mit drei Fragen: ein Programm mit innerem Block, in dem `b` deklariert ist, und `fmt.Println(b)` danach (Go meldet `undefined: b`); ein Programm mit globalem `n`, `verdopple()` und der Ausgabe 10; ein Programm mit `k := 1` außen und `k := 2` im inneren Block, Ausgabe 2 und darunter 1, weil die innere Variable die äußere verdeckt.

### Handgriffe

- „Nächste Anweisung“ führt eine Anweisung aus, „Bis zum Ende“ springt ans Ende, „Von vorn“ fängt neu an.
- Fragt der Student nach einer Zeile, zu der der Lauf noch nicht gekommen ist, bekommt er einen Hinweis und nicht gleich den Wert.

### Abschnitte des Kurstexts

- 3.4
- 5.1.3

## Schritt 4: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: sechs Programme“ mit einer kurzen Einleitung. Darin sechs Knöpfe: „nachlass wird nie gelesen“ (`declared and not used: nachlass`), „nachlass wird ausgegeben“ (Ausgabe 59.9 und 11.98), „Ausgabe auskommentiert, mit _“ (Ausgabe 59.9), „nachlass ist global“ (Ausgabe 59.9), „:= außerhalb von main“ (`syntax error: non-declaration statement outside function body`), „2.5 als int“ (`cannot use 2.5 (untyped float constant) as int value in variable declaration (truncated)`). Darunter das ganze Programm mit gelb markierten Zeilen, Ergebnis oder Meldung, Ausgabe und Erklärung.
- Unter „Ungenutzte Variablen“: Go übersetzt ein Programm nicht, wenn eine lokale Variable nie gelesen wird. Zuweisungen zählen nicht. Andere Sprachen warnen nur. `_ = nachlass` liest den Wert und verwirft ihn. Für globale Variablen gibt es die Meldung nicht.
- Unter „Zwei fehlerhafte Deklarationen“: die kurze Deklaration außerhalb einer Funktion und `var menge int = 2.5`. Ein Satz verweist für `:=` bei einer bestehenden Variable auf Schritt 2.
- „Teste dich“: `summe := 0` und `summe := summe + 5` (Go meldet `no new variables on left side of :=`); `zahl := 4` und `fmt.Println("zahl")` (Go meldet `declared and not used: zahl`, weil das String-Literal die Variable nicht liest).

### Handgriffe

- Eines der sechs Programme wählen. Die Programmzeilen lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 5.1.3
- 5.1.5

## Schritt 5: Aus der Praxis

Reiter: praxis

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: vier Deklarationen, eine Variable“ mit einer kurzen Einleitung. Darin vier Knöpfe: `text := ""`, `var text string`, `var text = ""`, `var text string = ""`. Darunter, ob die Zeile in einer Funktion und außerhalb erlaubt ist, und wann man sie nimmt. Nur `text := ""` ist außerhalb nicht erlaubt.
- Nach der Demo unter „Faustregeln“: Fünf Faustregeln: kurze Deklaration bei wichtigem Anfangswert (`zaehler := 0`), `var` mit Typ ohne Wert, wenn der Anfangswert keine Rolle spielt (`var ergebnis int`), `var` mit Typ und Wert für einen anderen Typ als den Standardtyp (`var klein int8 = 42`), globale Variable immer mit `var`, mehrere Variablen in einer Deklaration nur, wo es dem Lesen hilft.
- Unter „Wann der Typ dastehen sollte“: `stueck := 7`, `personen := 2`, `anteil := stueck / personen` ergibt 3 vom Typ `int`. Mit `var anteil int = …` sieht der Leser den Typ, mit `var anteil float64 = …` meldet Go `cannot use stueck / personen (value of type int) as float64 value in variable declaration`.
- „Teste dich“: welche Deklaration für `gesamt` passt, wenn der Anfangswert keine Rolle spielt (`var gesamt float64`); Typ von `stufe := 3` (`int`) und die Deklaration mit `int8` (`var stufe int8 = 3`).

### Handgriffe

- Eine der vier Zeilen wählen.

### Abschnitte des Kurstexts

- 5.1.4
- 5.1.2

## Schritt 6: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: Was geschieht im Modell mit den Zeilen eines Blocks in der Namenstabelle, wenn der Block endet? A) Das Modell streicht sie, richtig, B) sie bleiben bis zum Programmende, C) sie bleiben, und die Variablen bekommen wieder den Null-Wert, D) sie wandern in den umgebenden Block.
  - Frage 2: Welche Zeile übersetzt Go außerhalb jeder Funktion nicht? A) `var a = 1`, B) `var b int`, C) `c := 3`, richtig, D) `var d, e = 4, "x"`.
  - Frage 3: `z := 4`, `z, w := 6, 8`, `fmt.Println(z, w)`. A) 4 8, B) 6 8, richtig, C) und D) zwei Meldungen.
  - Frage 4: `a := 5`, innerer Block mit `a = 7`, `b := 1`, `fmt.Println(a, b)`, danach `fmt.Println(a)`. Richtig ist D) 7 1 und darunter 7.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 5.1.1
- 5.1.2
- 5.1.3

## Schritt 7: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Drei Vorschläge: den Rabatt auf `30.0` setzen und vorher rechnen (Nachlass 17.97, Endpreis 41.93); die letzte Zeile mit `fmt.Printf` löschen (Go meldet `declared and not used: endpreis`); das Programm „Rabatt als ganze Zahl“ so ändern, dass Go es übersetzt, zum Beispiel mit `rabatt := 20.0` oder `var rabatt float64 = 20`.
- Ein Kasten mit vier Programmen:
  - „Preis mit Rabatt“: `var preis float64 = 59.90`, `rabatt := 20.0 // Prozent`, `nachlass := preis * rabatt / 100`, `endpreis := preis - nachlass` und drei Ausgaben mit `%6.2f`. Ausgabe: Preis 59.90, Nachlass 11.98, Endpreis 47.92 Euro.
  - „Rabatt ohne Wert“: `var rabatt float64` ohne Wert. Nachlass 0.00, Endpreis 59.90.
  - „Kurz deklariert“: `preis, rabatt := 59.90, 20.0`. Gleiche Ausgabe wie das erste Programm.
  - „Rabatt als ganze Zahl“: `rabatt := 20` bekommt den Typ `int`. Go meldet in Zeile 8 `invalid operation: preis * rabatt (mismatched types float64 and int)`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe.
- Unter „Nächste Schritte“: die nächste Lektion „Konstanten in Go“, die Lektion „Bezeichner und Schlüsselwörter in Go“, die Lektion „Funktionen in Go“ aus Kapitel 7, die im Modell einen Rahmen je Funktion mit ihren lokalen Variablen zeigt, und der „Selbsttest zur Variablendeklaration“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 5.1.1
- 5.1.2
- 4.2.1

## Schritt 8: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Eine Tabelle hat je Schritt eine Zeile: Abschnitt mit Seiten, was aus dem Kurstext stammt, was nicht.
  - Wo wir stehen und Worum es geht: 5.1, Seiten 113–114, 3.3.3, Seiten 29–30, und 2.2, Seiten 8–10. Die Namenstabelle im Modell stammt aus der Lektion „Speichermodell“, nicht aus dem Kurstext. Unter „Warum Variablen deklarieren?“ stammen aus dem Kurstext: der Null-Wert als nachvollziehbarer Anfangswert (Seite 115) und die ungenutzte Variable als Hinweis auf Probleme im Code (Seite 122). Den passenden Typ und die Namen ohne Konflikt unter „Warum Variablen deklarieren?“ ergänzt die Lektion.
  - 1 Ausführliche Deklaration: 5.1.1, Seiten 114–116, mit Sprachvergleich 5.1.
  - 2 Kurze Deklaration: 5.1.1, Seiten 115–116, und 5.1.2, Seiten 116–118, mit Hinweis 5.2 und Expertenwissen 5.3. Der Kurstext nimmt `x := 8`, `s` und `t` und das Datum 24.12.2006.
  - 3 Gültigkeitsbereich: 3.4, Seiten 37–41, und 5.1.3, Seiten 119–120, mit Hinweis 5.5. Im Kurstext zeigt Listing 5.1 das mit `klima` und `wetter`. Einen Block allein in einer Funktion zeigt der Kurstext nicht. Auch das Verdecken eines Namens im inneren Block steht nicht im Kurstext.
  - 4 Fallstricke: 5.1.5, Seiten 122–123, und 5.1.3, Seite 119.
  - 5 Aus der Praxis: 5.1.4, Seite 121, und Hinweis 5.4, Seite 118. Die Faustregeln stammen aus [DK15].
  - 6 Quiz und 7 Selbst ausprobieren: eigene Beispiele, dazu 4.2.1, Seiten 54–57, und 4.7, Seiten 109–111.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2 mit der Lektion „Speichermodell“, 3.3.3 mit der Lektion „Das erste eigene Programm“, 3.3.4 mit der Lektion „Bezeichner und Schlüsselwörter in Go“, 5.2 mit der Lektion „Konstanten in Go“, 7.1.2 für die Mischform.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.1
- 5.1.1
- 5.1.2
- 5.1.3
- 5.1.4
- 5.1.5
- 3.4
