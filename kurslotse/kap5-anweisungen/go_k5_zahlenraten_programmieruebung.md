# Programmierübung: Zahlenraten mit Statistik

Die Seite baut ein Go-Programm in sieben Schritten auf: ein Zahlenratespiel über mehrere Runden mit Statistik und Wertung. Sie setzt den Exkurs „Von der Problemstellung zum Go-Programm“ zu Kapitel 3 fort, dessen Ablauf aus Stufe 5 hier zu Go wird. Das Programm braucht fast alle Anweisungen aus Kapitel 5 des Kurstexts.

Die Seite hat neun Reiter: zuerst „Wo wir stehen“ und „Worum es geht“, danach die sieben Schritte. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Das Programm ist ein eigenes Beispiel des Mentoriats und steht nicht im Kurstext. Es ist mit Go 1.26 übersetzt und gespielt.
- In den Schritten 1 bis 5 läuft kein Go. Gespielt wird in Schritt 6, „Selbst ausprobieren“: im Editorlotsen mit Editor und Eingabezeile, ohne Editorlotsen mit dem kopierten Programm in einer Datei `zahlenraten.go` und `go run zahlenraten.go`. Thomas' Beschluss vom 2026-12-20, vorher ließ sich das Programm auf der Seite nur kopieren.
- Ändern und ausführen kann der Student den Code nur im Editorlotsen. Einen Lauf Anweisung für Anweisung gibt es auf dieser Seite nicht.
- Das ganze Programm hat 115 Zeilen und steht in der Funktion `main`. Eigene Funktionen kommen nicht vor.
- Die Regeln des Spiels: Zufallszahl von 1 bis 100, höchstens 7 Versuche je Runde, nach jedem Tipp die Meldung „zu klein“, „zu groß“ oder „richtig“.
- Die drei Konstanten: `MAX_VERSUCHE = 7`, `MIN_ZAHL = 1`, `MAX_ZAHL = 100`.
- Die drei globalen Variablen, die über alle Runden zählen: `anzahlSiege`, `anzahlNiederlagen`, `gesamtVersuche`. `gesamtVersuche` ist die Summe der Versuche aus den gewonnenen Runden.
- Die Variablen einer Runde: `zielZahl` für die gesuchte Zahl, `versuchsZaehler` für die Nummer des Versuchs, `gewonnen` als Flag-Variable, `geratenZahl` für den Tipp.
- Das Programm hat zwei Schleifen ineinander. Die äußere `for {` wiederholt die Runden. Die innere `for versuchsZaehler < MAX_VERSUCHE {` wiederholt die Tipps einer Runde.
- Die Namen der Konstanten in Großbuchstaben mit Unterstrich sind in Go unüblich. Im Kurstext heißen Konstanten zum Beispiel `maxAnzahl`. Go übersetzt beide Schreibweisen.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Übung die Lektionen zu Kapitel 5 in einem Programm zusammenführt. Die Zeilen der Fragen stehen jeweils im Rumpf von `main`.
- Ein blauer Kasten „Was du schon kennst“ mit fünf Fragen, jede mit Code und aufklappbarer Auflösung:
  - `const maxVersuche = 7`, `maxVersuche = 10`, `fmt.Println(maxVersuche)`: Go übersetzt das nicht und meldet `cannot assign to maxVersuche (neither addressable nor a map index expression)`. Einer Konstante lässt sich nichts zuweisen, man ändert die Deklaration. Link auf Schritt 4 der Lektion „Konstanten“.
  - `tipp := 30`, `ziel := 42` und eine if-Anweisung mit `if tipp == ziel`, `else if tipp < ziel` und `else`: Ausgabe `zu klein`. Go prüft die Bedingungen von oben nach unten und führt nur den ersten Zweig aus, dessen Bedingung `true` ergibt. Link auf die Lektion „Die if-Anweisung“.
  - `punkte := 85` und `switch {` ohne switch-Ausdruck mit `case punkte >= 50:` „bestanden“, `case punkte >= 80:` „gut“, `default:` „nicht bestanden“: Ausgabe `bestanden`. Go führt den ersten case-Abschnitt aus, dessen Bedingung `true` ergibt. „gut“ kommt nie an die Reihe, die strengere Bedingung muss zuerst stehen. Link auf Schritt 3 der Lektion „Die switch-Anweisung“.
  - `versuch := 0`, `for versuch < 3 { versuch++; fmt.Println("Versuch", versuch) }`, danach `fmt.Println("Ende:", versuch)`: Der Rumpf läuft dreimal, die Ausgabe ist `Versuch 1`, `Versuch 2`, `Versuch 3`, `Ende: 3`. Link auf Schritt 2 der Lektion „for mit Bedingung“.
  - Zwei Schleifen ineinander: `for runde := 1; runde <= 2; runde++` und darin `for tipp := 1; tipp <= 5; tipp++` mit `if tipp == 2 { break }` vor `fmt.Println(runde, tipp)`, danach `fmt.Println("fertig")`: Ausgabe `1 1`, `2 1`, `fertig`. Das `break` verlässt nur die innere Schleife. Link auf Schritt 3 der Lektion „Die break-Anweisung“.
- Unten führt „Weiter zu „Worum es geht““ zum nächsten Reiter.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen. Jeder Link führt zu einer eigenen HTML-Seite.
- In diesem Reiter lässt sich nichts ausprobieren. Gespielt wird in Schritt 6.

### Abschnitte des Kurstexts

- 5.2
- 5.5.1
- 5.5.2
- 5.5.3.1
- 5.5.3.3

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Code und Demo gibt es hier nicht.
- Oben steht der Bezug zum Exkurs „Von der Problemstellung zum Go-Programm“.
- Die Liste „Was das Programm tun soll“ nennt sechs Aufgaben: Zahl wählen, raten lassen, Runde beenden, mitzählen, bewerten, weiterspielen.
- Darunter steht, dass das ganze Programm in `main` steht und keine eigenen Funktionen vorkommen. Eingeführt werden eigene Funktionen in Abschnitt 3.4, ausführlich behandelt in Kapitel 7, mit Link auf die Lektion „Funktionen in Go“.
- Eine Liste sagt, was die sieben Schritte der Seite zeigen.
- Ein gelber Kasten sagt, dass das Programm mit Go 1.26 übersetzt und gespielt ist, dass in den Schritten 1 bis 5 kein Go läuft und dass der Student in Schritt 6 spielen kann.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- Dem Link zum Exkurs folgen. Er ist eine eigene HTML-Seite.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.5.3
- 5.5.1

## Schritt 1: Rahmen und Aufbau

Reiter: rahmen

### Aufbau der Darstellung

- Oben steht der Rahmen des Programms in einem dunklen Kasten: `package main`, die Importe `fmt` und `math/rand`, die leere Funktion `main` mit einem Kommentar.
- `fmt` ist das Paket für Ausgabe und Eingabe. `math/rand` ist das Paket für Zufallszahlen und steht nicht im Kurstext.
- Der Teil „Der Aufbau in Worten“ ist eine nummerierte Liste mit fünf Punkten: feste Werte benennen, drei Zähler über alle Runden, Begrüßung, die Wiederholung je Runde mit fünf Unterpunkten, Verabschiedung.
- Der Teil „Zwei Schleifen ineinander“ nennt die äußere Schleife für die Runden und die innere Schleife für die Tipps einer Runde. Die innere steht im Schleifenrumpf der äußeren.
- Die Übung baut erst die innere Schleife in Schritt 3 und legt die äußere in Schritt 5 darum.

### Handgriffe

- In diesem Schritt lässt sich nichts einstellen. Der Codeblock ist fest.
- Dem Link zum Exkurs folgen.

### Abschnitte des Kurstexts

- 3.3
- 5.5.3

## Schritt 2: Konstanten und Variablen

Reiter: daten

### Aufbau der Darstellung

- Der erste Codeblock zeigt die Deklarationen zwischen den Importen und `main`: einen Block `const ( … )` mit den drei Konstanten und einen Block `var ( … )` mit den drei Zählern vom Typ `int`.
- Die drei Zähler haben keinen Wert in der Deklaration und bekommen den Null-Wert 0.
- Der Teil „Warum die Zähler nicht in der Schleife stehen“ sagt: Die Zähler müssen ihren Wert von Runde zu Runde behalten. Im Schleifenrumpf der äußeren Schleife begännen sie in jeder Runde bei 0.
- Die Zähler sind als globale Variablen deklariert, außerhalb von `main`. Nötig wäre das nicht: Sie könnten ebenso in `main` vor der äußeren Schleife deklariert sein. Die Übung zeigt damit die globale Deklaration aus Abschnitt 5.1.3.
- Der zweite Codeblock zeigt die Begrüßung, die ersten drei Anweisungen in `main`: eine Zeile mit `fmt.Println` und zwei Zeilen mit `fmt.Printf`.
- `%d` in `fmt.Printf` setzt einen ganzzahligen Wert ein. `\n` steht für einen Zeilenumbruch.
- Die Ausgabe der Begrüßung: „🎯 Willkommen beim Zahlenraten-Spiel!“, „Rate eine Zahl zwischen 1 und 100.“, „Du hast 7 Versuche pro Runde.“

### Handgriffe

- In diesem Schritt lässt sich nichts einstellen. Die Codeblöcke sind fest.
- Den Links zu den Lektionen „Konstanten“ (Schritt 5, Aus der Praxis) und „Variablen“ (Schritt 3, Gültigkeitsbereich) folgen. Beide sind eigene HTML-Seiten.

### Abschnitte des Kurstexts

- 5.2
- 5.1.3
- 4.2

## Schritt 3: Rateschleife

Reiter: raten

### Aufbau der Darstellung

- Der Codeblock zeigt eine Runde des Spiels, 39 Zeilen. Im ganzen Programm sind es die Zeilen 29 bis 67. Dort stehen sie im Schleifenrumpf der äußeren Schleife und sind um zwei Stufen eingerückt. Im Codeblock dieses Schritts beginnen sie am linken Rand.
- Erste Anweisung: `zielZahl := rand.Intn(MAX_ZAHL-MIN_ZAHL+1) + MIN_ZAHL`. `rand.Intn(n)` liefert eine zufällige ganze Zahl von 0 bis n − 1. Mit n gleich 100 und plus 1 ergibt das eine Zahl von 1 bis 100.
- Dann: `versuchsZaehler := 0` und `gewonnen := false`.
- Die Schleife: `for versuchsZaehler < MAX_VERSUCHE {`. Ihre erste Anweisung ist `versuchsZaehler++`. Danach gibt das Programm „Versuch 3/7 - Deine Zahl: “ mit der Nummer des Versuchs aus und liest den Tipp mit `fmt.Scan(&geratenZahl)`.
- Weil `versuchsZaehler++` am Anfang des Schleifenrumpfs steht, nennt die Ausgabe gleich die richtige Nummer des Versuchs: Der Zähler beginnt bei 0 und steht im ersten Schleifendurchlauf auf 1.
- Die if-Anweisung hat drei Zweige. `if geratenZahl == zielZahl`: Glückwunsch, `anzahlSiege++`, `gesamtVersuche += versuchsZaehler`, `gewonnen = true`, `break`. `else if geratenZahl < zielZahl`: Meldung „Zu klein“. `else`: Meldung „Zu groß“.
- `break` verlässt die Rateschleife sofort.
- Hinter der Schleife steht `if !gewonnen {`. Dann meldet das Programm „Leider verloren“ mit der gesuchten Zahl und erhöht `anzahlNiederlagen`.
- Die Schleife endet auf zwei Wegen: durch `break` nach einem Treffer oder regulär, wenn `versuchsZaehler` den Wert 7 hat und `7 < 7` den Wert `false` ergibt.
- Der Teil „Zum Weiterdenken“ fragt, wie der Kopf der Rateschleife ohne `break` lauten müsste. Die Seite nennt die Antwort nicht, sie verweist auf die Faustregel zur Flag-Variable in Schritt 5 der Lektion „Die break-Anweisung“. Die Antwort wäre `for versuchsZaehler < MAX_VERSUCHE && !gewonnen {`.

### Handgriffe

- In diesem Schritt lässt sich nichts einstellen. Der Codeblock ist fest. Tipps lassen sich hier nicht eingeben.
- Den Links folgen: Schritt 2 und Schritt 5 der Lektion „Die break-Anweisung“, dazu zur Vertiefung Schritt 2 der älteren Lektion „break-Anweisung“, die Listing 5.7 Anweisung für Anweisung ausführt. Jede ist eine eigene HTML-Seite.

### Abschnitte des Kurstexts

- 5.5.3.1
- 5.5.1
- 5.5.3.3
- 5.3

## Schritt 4: Statistik und Wertung

Reiter: wertung

### Aufbau der Darstellung

- Der Codeblock zeigt die Ausgabe nach jeder Runde, 31 Zeilen. Im ganzen Programm sind es die Zeilen 69 bis 99.
- `gesamtSpiele := anzahlSiege + anzahlNiederlagen` rechnet die Zahl der gespielten Runden aus.
- Drei Zeilen mit `fmt.Println` zeichnen einen Rahmen aus Strichzeichen mit dem Wort STATISTIK. Danach folgen „Gesamt gespielt“, „Gewonnen“ und „Verloren“.
- `if anzahlSiege > 0 {` berechnet den Durchschnitt nur, wenn es mindestens einen Sieg gibt. Der else-Zweig gibt „Noch keine Siege!“ aus.
- `durchschnitt := float64(gesamtVersuche) / float64(anzahlSiege)`: Ohne die Konversion teilte Go ganze Zahlen ohne Rest. 7 Versuche in 2 gewonnenen Runden ergäben 3 statt 3,5.
- `%.2f` gibt den Durchschnitt mit zwei Nachkommastellen aus.
- Die switch-Anweisung ohne switch-Ausdruck bewertet den Durchschnitt: `case durchschnitt <= 3.0:` Meister, `case durchschnitt <= 4.0:` Experte, `case durchschnitt <= 5.5:` Fortgeschritten, `default:` Anfänger.
- Eine Tabelle auf der Seite nennt die gleichen vier Grenzen in Worten.
- Die Reihenfolge der case-Abschnitte entscheidet: Go nimmt den ersten case-Ausdruck, der `true` ergibt. Ein Durchschnitt von 2,5 erfüllt alle drei Bedingungen und bekommt „Meister“.
- `var kategorie string` ist ausführlich und ohne Wert deklariert. Die Variable bekommt ihren Wert in der switch-Anweisung.

### Handgriffe

- In diesem Schritt lässt sich nichts einstellen. Der Codeblock ist fest.
- Den Links zu den Lektionen „Typkonvertierung“ (Schritt 4, Division) und „Die switch-Anweisung“ (Schritt 3, Varianten) folgen. Beide sind eigene HTML-Seiten.

### Abschnitte des Kurstexts

- 5.5.2
- 4.7
- 5.5.1

## Schritt 5: Mehrere Runden

Reiter: runden

### Aufbau der Darstellung

- Der Codeblock zeigt die äußere Schleife als Gerüst: `for {`, zwei Kommentare an der Stelle der Rateschleife und der Statistik, die Frage „Nochmal spielen? (j/n): “, `var antwort string`, `fmt.Scan(&antwort)`, die if-Anweisung mit `break`, die Ausgabe „--- Neue Runde ---“, `}` und dahinter die Verabschiedung.
- `for {` hat keine Schleifenbedingung. Die Schleife läuft, bis `break` sie verlässt.
- `if antwort == "n" || antwort == "N" {` ist erfüllt, wenn der Spieler ein kleines oder ein großes n eingibt. `||` bedeutet „oder“. Jede andere Eingabe startet eine neue Runde.
- Das Programm enthält zwei `break`. Das `break` nach dem Treffer steht in der Rateschleife und beendet nur die Runde. Das `break` nach der Antwort „n“ steht in der äußeren Schleife und beendet das Spiel.
- Die Verabschiedung lautet „👋 Vielen Dank fürs Spielen! Bis zum nächsten Mal!“.

### Handgriffe

- In diesem Schritt lässt sich nichts einstellen. Der Codeblock ist fest.
- Den Links zu den Lektionen „for mit for-Klausel“ (Schritt 3, Varianten) und „Die break-Anweisung“ (Schritt 3, Varianten) folgen. Beide sind eigene HTML-Seiten.

### Abschnitte des Kurstexts

- 5.5.3.2
- 5.5.3.3
- 4.5

## Schritt 6: Selbst ausprobieren

Reiter: programm

### Aufbau der Darstellung

- Oben sagt der Text, dass der Kasten drei Programme enthält: „Das ganze Programm“, „Stand nach Schritt 3“ und „Stand nach Schritt 4“.
  - Der Stand nach Schritt 3 hat Rahmen, Konstanten, globale Variablen, Begrüßung und eine einzige Runde mit der Rateschleife, ohne Statistik und ohne äußere Schleife. In `main` steht die Rateschleife dort um eine Stufe weniger eingerückt.
  - Der Stand nach Schritt 4 gibt nach dieser einen Runde zusätzlich die Statistik und die Wertung aus.
  - Erst das ganze Programm fragt nach jeder Runde „Nochmal spielen? (j/n)“.
  - Alle drei Programme übersetzt Go 1.26.10 ohne Meldung. Die drei globalen Zähler stören im Stand nach Schritt 3 nicht, auch wenn er sie nicht ausgibt, denn Go meldet nur unbenutzte lokale Variablen.
- Ein Absatz sagt: Im Editorlotsen führt der Student ein Programm aus und gibt die Tipps in die Eingabezeile unter der Ausgabe ein. Ohne Editorlotsen zeigt der Kasten einen festgehaltenen Lauf.
- Die festgehaltenen Läufe stammen aus einer Kopie des Programms, in der die gesuchte Zahl fest war. Die Seite sagt das.
  - Stand nach Schritt 3 und Stand nach Schritt 4: gesuchte Zahl 37, Tipps 50, 25, 37, gewonnen mit 3 Versuchen. Der Stand nach Schritt 4 gibt danach aus: Gesamt gespielt 1, Gewonnen 1, Verloren 0, Durchschnitt 3.00, Kategorie Meister.
  - Das ganze Programm: erste Runde wie oben, dann „j“, zweite Runde mit der gesuchten Zahl 81 und den Tipps 50, 75, 88, 81, dann „n“. Nach der zweiten Runde: Gesamt gespielt 2, Gewonnen 2, Durchschnitt 3.50, Kategorie Experte.
  - Die Eingaben stehen im festgehaltenen Lauf hinter der Frage, so wie im Terminal.
  - Im Editorlotsen wählt `rand.Intn` bei jedem Lauf eine andere Zahl. Der eigene Lauf des Studenten sieht deshalb anders aus.
- „Vorschläge zum Ausprobieren“ nennt drei Aufgaben: immer die Mitte tippen, `MAX_VERSUCHE` auf 5 ändern, eine Runde mit Absicht verlieren.
  - Wer `MAX_VERSUCHE` ändert, ändert nur eine Zeile, im ganzen Programm Zeile 10. Dafür sind Konstanten da.
  - Wer immer die Mitte des möglichen Bereichs tippt, gewinnt jede Runde: Sieben Versuche reichen für 100 Zahlen. Das steht im Exkurs in Stufe 3.
- Darunter steht der Kasten „Selbst ausprobieren“ mit den drei Programmen zur Wahl. Auf GitHub Pages hat er die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Wo die Teile stehen“ steht das ganze Programm noch einmal mit 115 Zeilen in einem dunklen Kasten, mit Zeilennummern am linken Rand.
- Über diesem Programm stehen fünf Knöpfe: „nichts markieren“, „Konstanten und Variablen“, „Rateschleife“, „Statistik und Wertung“, „äußere Schleife“. Der gewählte Knopf ist grün.
- Ein Knopf markiert seinen Teil im Programm gelb: Konstanten und Variablen sind die Zeilen 8 bis 20, die Rateschleife die Zeilen 29 bis 67, Statistik und Wertung die Zeilen 69 bis 99, die äußere Schleife die Zeilen 28 bis 112.
- Gelb bedeutet hier nur: Diese Zeilen gehören zum gewählten Teil. Einen Lauf zeigt diese Darstellung nicht.
- Der Knopf „Programm kopieren“ legt das ganze Programm in die Zwischenablage.
- Wichtige Zeilen: 22 `func main() {`, 28 `for {`, 30 die Zufallszahl, 37 der Kopf der Rateschleife, 38 `versuchsZaehler++`, 43 `fmt.Scan(&geratenZahl)`, 46 der Vergleich auf Gleichheit, 54 das erste `break`, 64 `if !gewonnen {`, 81 die Berechnung des Durchschnitts, 86 `switch {`, 107 die Prüfung der Antwort, 108 das zweite `break`, 114 die Verabschiedung.
- Unter „So startest du das Programm ohne Editorlotsen“ steht: Datei `zahlenraten.go` anlegen, Programm hineinkopieren, im Terminal `go run zahlenraten.go` eingeben.
- Am Ende des Schritts steht „Nächste Schritte“:
  - Nächste Lektion: „Arrays in Go“. Damit beginnt Kapitel 6.

### Handgriffe

- Im Kasten eines der drei Programme wählen.
- Im Editorlotsen das Programm ändern, „Ausführen“ wählen und die Tipps und die Antwort „j“ oder „n“ in die Eingabezeile eingeben.
- Auf GitHub Pages „Diese Lektion im Editorlotsen öffnen“ oder „Dieses Programm kopieren“ wählen.
- Unter „Wo die Teile stehen“ einen der fünf Knöpfe wählen, um einen Teil zu markieren, oder „Programm kopieren“ wählen.

### Abschnitte des Kurstexts

- 5.5.3
- 5.5.1
- 5.2

## Schritt 7: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Tabelle mit vier Spalten: Stelle im Programm, was dort steht, Abschnitt im Kurstext, Lektion dazu. Sie hat zwölf Zeilen.
- Die Zuordnung: Konstanten zu 5.2, globale Variablen zu 5.1.1 und 5.1.3, kurze Variablendeklaration zu 5.1.2, Zuweisungen zu 5.3, `if … else if … else` zu 5.5.1, `switch` zu 5.5.2, die Rateschleife zu 5.5.3.1, `for {` zu 5.5.3.2 mit dem Expertenwissen 5.16, `break` zu 5.5.3.3, `float64(…)` zu 4.7, `||` und `!` zu 4.5, `fmt.Printf` zu 4.2.
- Die letzte Spalte verlinkt je Zeile eine Lektion des Mentoriats: „Konstanten“, „Variablen“, „Zuweisungen“, „Die if-Anweisung“, „Die switch-Anweisung“, „for mit Bedingung“, „for mit for-Klausel“, „Die break-Anweisung“ und zur Vertiefung von Listing 5.7 die ältere Lektion „break-Anweisung“, „Typkonvertierung“, „Wahrheitswerte“ und „Formatierte Ausgabe mit fmt.Printf“.
- Darunter steht, was über den Kurstext hinausgeht: Das Programm ist ein eigenes Beispiel des Mentoriats, mit Go 1.26 übersetzt und gespielt. Das Paket `math/rand` mit `rand.Intn` kommt im Kurstext nicht vor.
- Am Ende steht ein Link zur Übung „Sortieren mit Bubble Sort“ in Kapitel 6.

### Handgriffe

- In diesem Schritt lässt sich nichts einstellen.
- Den Links in der Tabelle folgen. Jede Zeile führt zu einer eigenen HTML-Seite.

### Abschnitte des Kurstexts

- 5.1
- 5.2
- 5.3
- 5.5.1
- 5.5.2
- 5.5.3
