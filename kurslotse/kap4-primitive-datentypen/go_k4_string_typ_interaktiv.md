# Strings in Go

Die Seite fasst zusammen, was der Kurstext zum Typ `string` sagt, und folgt dabei nicht der Reihenfolge des Kurstexts. Schritt 1 zeigt interpretierte und rohe String-Literale mit ihren Escape-Sequenzen, auch `\u` und `\U`. Schritt 2 zeigt einen String als Reihe von Bytes mit `len` und dem Index-Ausdruck `s[i]`. Schritt 3 zeigt UTF-8, Unicode-Nummern und den Typ `rune`. Schritt 4 zeigt Verketten mit `+` und das Vergleichen von Strings, Schritt 5 die Unveränderbarkeit, Schritt 6 die Ausgabe mit `fmt.Printf`, Schritt 7 ein Quiz mit vier Fragen, Schritt 8 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 4.6 des Kurstexts mit 4.6.1, 4.6.2, 4.6.2.1 und 4.6.2.2, dazu 4.5.2 für den Vergleich von Strings.

Die Seite hat elf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 8 und Bezug zum Kurstext als Schritt 9. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Jeder Schritt mit Demo hat seit dem Umbau vom 2026-12-09 drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt den blauen Kasten „Teste dich“.
- Ein Wert vom Typ `string` ist im Speicher eine Folge von Bytes. Ein ASCII-Zeichen belegt ein Byte, jedes andere Unicode-Zeichen zwei bis vier Bytes, nach dem Format UTF-8.
- `len(s)` liefert die Zahl der Bytes, nicht die Zahl der Zeichen. `s[i]` liefert ein einzelnes Byte vom Typ `byte`, keinen String.
- Schritt 2, 3 und 6 zeigen denselben String `s`. Was der Student in einem dieser Schritte einstellt, steht in den anderen wieder da. Zu Beginn ist `s` der String `"Abo"`.
- Der Typ `rune` ist ein anderer Name für `int32` und steht für die Unicode-Nummer eines Zeichens. Ein Zeichen in einfachen Anführungszeichen wie `'ü'` steht für seine Nummer. Das steht so nicht im Kurstext, der Kurstext nennt `rune` nur als Nummer eines Zeichens und als Alias für `int32`.
- Der Kurstext nennt für `fmt.Printf` die Verben `%d`, `%b`, `%o`, `%O`, `%x`, `%X`, `%f`, `%v` und `%q`. `%q` steht in Abschnitt 4.6.2 bei Strings, `%v` in Abschnitt 4.2 als Standardformat. `%s` und `%c` nennt der Kurstext nicht, `%x` nur für ganze Zahlen und mit `%#x` für einzelne Bytes eines Strings.
- Teile eines Strings mit dem Slice-Ausdruck `s[low:high]`, den Typ `[]rune` und Schleifen zeigt diese Seite nicht. Das zeigt die Lektion „Strings: Bytes und Zeichen“.
- Auf der Seite läuft kein Go. Der Browser rechnet. Alle Programme, Ausgaben und Meldungen sind mit Go 1.26 nachgeprüft.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf zwei früheren aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Welche Nummer hat der Buchstabe A in ASCII? 65. Link auf die Lektion „Bytes und Zeichen“, Schritt 4.
  - `b` hat den Typ `byte` und den Wert 66, was gibt `fmt.Printf("%c", b)` aus? `B`. Link auf dieselbe Lektion.
  - Welchen Typ und welchen Wert hat `7 < 3`? `bool` und `false`. Link auf die Lektion „Wahrheitswerte“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.5.2
- 4.6

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text erklärt: Ein String ist eine Folge von Zeichen beliebiger Länge, im Speicher eine Reihe von Bytes. Seine Größe ist anders als bei `byte` oder `int` nicht fest.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die acht Schritte der Lektion. Ein Satz sagt, dass Schritt 2, 3 und 6 denselben String zeigen.
- Ein gelber Kasten sagt, dass auf der Seite kein Go läuft.

### Handgriffe

- Mit den Reitern oder den Knöpfen unten zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.6.2

## Schritt 1: Literale

Reiter: literale

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: vom Literal zum Wert“ mit einer kurzen Einleitung. Darin zwei Knöpfe für die Form, „interpretiert "…"“ und „roh `…`“, daneben ein Eingabefeld zwischen den festen Begrenzern und der Knopf „lesen“. Darunter sieben Knöpfe mit Beispielen: `"Zeile 1\nZeile 2"`, `"Name\tOrt"`, `"Er sagte \"Hallo\""`, `"T\u00fcr"`, `"C:\\neu\\tabelle.txt"`, `"C:\neu\tabelle.txt"` und `` `C:\neu\tabelle.txt` ``.
- Ein Kasten darunter sagt, ob Go das Literal übersetzt, und warum. Er ist rot umrandet, wenn nicht. Darunter steht schwarz hinterlegt, was `fmt.Println(s)` ausgibt, und eine Anzeige mit der Zahl der Zeichen im Literal, der Zahl der Zeichen im Wert, `len(s)` und den Escape-Sequenzen.
- Das vierte Beispiel `"T\u00fcr"` zeigt, wie aus `\u00fc` das ü wird. Das sechste Beispiel `"C:\neu\tabelle.txt"` ist ein Fallstrick: `\n` und `\t` werden zu Zeilenumbruch und Tabulator. Ausgabe in zwei Zeilen: `C:` und `eu`, Tabulator, `abelle.txt`.
- Nach der Demo unter „Zwei Formen“: Der Text erklärt das interpretierte String-Literal in doppelten Anführungszeichen. Darin ist der Backslash das Escape-Zeichen, Backslash und folgendes Zeichen bilden eine Escape-Sequenz, im Wert steht dafür ein Zeichen.
- Eine Tabelle nennt vier Escape-Sequenzen: `\n` Zeilenumbruch, `\t` Tabulator, `\\` Backslash, `\"` Anführungszeichen. Ein Satz nennt `\a`, `\b`, `\f`, `\r` und `\v`.
- Der Teil „Zeichen über ihre Nummer“: Jedes Zeichen hat im Zeichensatz Unicode eine Nummer, Schritt 3 erklärt ihn genauer. Im interpretierten Literal steht die Nummer hexadezimal mit vier Ziffern hinter `\u` oder mit acht Ziffern hinter `\U`, vorn mit Nullen aufgefüllt. Das ü hat die Nummer fc, `"T\u00fcr"` ist derselbe String wie `"Tür"`. Der Smiley 😀 hat die Nummer 1f600 und braucht `\U`: `"\U0001f600"`.
- Ein Absatz nennt `\x` mit zwei Hexadezimalziffern und `\` mit drei Oktalziffern, die ein einzelnes Byte über seine Nummer angeben: `"\x41"` und `"\101"` ergeben beide `"A"`. Der Kurstext zeigt diese beiden Formen nicht, die Demo liest sie nicht. Trägt der Student sie in die Demo ein, sagt die Demo: Go übersetzt das Literal, die Demo liest diese Escape-Sequenz nicht und zeigt deshalb keinen Wert. Das gilt für \x41, \101 und \0.
- Mit manchen Zeichen beginnt keine Escape-Sequenz, zum Beispiel mit d. Folgt ein solches Zeichen auf den Backslash, übersetzt Go das Programm nicht. Bei `"C:\daten"` meldet der Compiler `unknown escape`.
- Der Text erklärt das rohe String-Literal in Backquotes: keine Escape-Sequenzen, jedes Zeichen kommt so in den Wert, wie es dasteht, nur der Backquote selbst nicht; es darf über mehrere Zeilen gehen. Ein gelber Kasten sagt, wie man den Backquote auf einer deutschen Tastatur tippt.
- Ein Satz sagt: Dem Wert sieht man nicht an, aus welchem Literal er stammt, wie bei `65` und `0x41`.
- Am Ende des Schritts der blaue Kasten „Teste dich“ mit zwei Fragen: Wie viele Bytes hat der Wert von `"x\\ny"`? 4. Wie schreibt man `Pfad: "D:\daten"` als rohes Literal? `` `Pfad: "D:\daten"` ``.

### Handgriffe

- Die Form wählen, einen Text mit höchstens 40 Zeichen zwischen die Begrenzer schreiben und „lesen“ wählen oder die Eingabetaste drücken.
- Einen der sieben Knöpfe mit Beispielen wählen.
- Escape-Sequenzen mit `\x` oder Oktalziffern liest die Demo nicht. Sie gibt es in Go, der Kurstext zeigt sie nicht. Die Demo sagt dazu: „deshalb liest die HTML-Seite sie nicht“.

### Abschnitte des Kurstexts

- 4.6.1

## Schritt 2: Eine Reihe von Bytes

Reiter: bytes

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Bytes auswählen“ mit einer kurzen Einleitung. Darin ein Eingabefeld mit dem Knopf „anzeigen“ und vier Beispiele: Abo, anrufen, Hallo Welt, Go!.
- Darunter die Reihe in drei Zeilen: oben die Zeichen, jedes so breit wie seine Bytes, mit der Unicode-Nummer in der Form U+0041; in der Mitte die Bytes als Knöpfe, dezimal groß und hexadezimal klein darunter; unten der Index. Das gewählte Byte und sein Index sind blau.
- Eine Anzeige darunter nennt `len(s)`, `s[i]` mit Wert, hexadezimal und Typ `byte`, und was `fmt.Printf("%c", s[i])` ausgibt. Ein Kasten darunter beschreibt das gewählte Byte und nennt den größten Index.
- Gehört das gewählte Byte zu einem Zeichen mit mehreren Bytes, sagt der Kasten: `%c` macht daraus nicht das Zeichen, sondern das Zeichen mit der Nummer dieses Bytes, zum Beispiel aus 195 das Ã und aus 188 das ¼. Erklärt wird das in Schritt 3.
- Nach der Demo unter „Bytes im Speicher“: Der Text erklärt: Im Speicher ist ein String eine Reihe von Bytes. Bei ASCII-Zeichen belegt jedes Zeichen ein Byte mit seiner Nummer, `"Abo"` hat die Bytes 65, 98 und 111. Der leere String hat kein Byte.
- Der Teil „Die Länge mit len“: `len` liefert die Länge in Bytes als `int`, `len("Abo")` ist 3.
- Der Teil „Ein Byte mit dem Index-Ausdruck“: `s[i]` liefert ein Byte vom Typ `byte`, Index von 0 bis n − 1. Ein Codeblock mit `var s string = "Abo"`, `len(s)` gleich 3, `s[0], s[2]` gleich `65 111`, `fmt.Printf("%c\n", s[0])` gleich `A`.
- Zwei Sätze: `var x string = s[0]` übersetzt Go nicht, Meldung `cannot use s[0] (value of type byte) as string value in variable declaration`. `s[3]` übersetzt Go, das Programm bricht beim Lauf ab mit `panic: runtime error: index out of range [3] with length 3`.
- Am Ende des Schritts der blaue Kasten „Teste dich“: `s` ist `"Kino"`, was sind `len(s)`, der letzte Index und `s[0]`? 4, 3 und 75.

### Handgriffe

- Einen String mit höchstens 16 Zeichen eintragen und „anzeigen“ wählen, einen der vier Knöpfe mit Beispielen wählen oder ein Byte anklicken.
- Ein Klick auf ein Zeichen wählt sein erstes Byte.

### Abschnitte des Kurstexts

- 4.6.2
- 4.6.2.1

## Schritt 3: UTF-8

Reiter: utf8

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeichen und Bytes“ mit einer kurzen Einleitung. Darin ein Eingabefeld mit „anzeigen“ und sechs Beispiele: Tür, Maßstab, Grüße, ∞, €, 😀. Darunter dieselbe Reihe wie in Schritt 2. Zeichen mit einem Byte sind grün umrandet, Zeichen mit mehreren Bytes orange, das gewählte Zeichen ist blau umrahmt.
- Eine Anzeige nennt `len(s)` in Bytes, `utf8.RuneCountInString(s)` in Zeichen, das gewählte Zeichen, seine Unicode-Nummer dezimal und hexadezimal, seine Bytes in UTF-8, dazu `var r rune = '…'` mit dem, was `fmt.Println(r)` und `fmt.Printf("%c", r)` ausgeben.
- Nach der Demo unter „Unicode“: Der Text erklärt Unicode: über 120.000 Zeichen mit einer Nummer, die ersten 128 wie ASCII. Die Nummer heißt in Go auch rune.
- Eine Tabelle mit fünf Zeichen, Nummer, hexadezimal und Bytes in UTF-8: A 65 41 1, ü 252 fc 2, ß 223 df 2, € 8364 20ac 3, 😀 128512 1f600 4.
- Der Teil „Wie die Nummer in den String kommt“: UTF-8 legt fest, wie die Nummer als Bytes im String steht. ASCII ein Byte, andere zwei bis vier. `len("Tür")` ist 4. Das ü belegt die Bytes 195 und 188, keines davon ist 252. `utf8.RuneCountInString` aus dem Paket `unicode/utf8` zählt die Zeichen, für `"Tür"` 3.
- Der Teil „Der Typ rune“: `rune` ist ein anderer Name für `int32`. Ein Codeblock: `var r rune = 'ü'`, `fmt.Println(r)` gibt 252 aus, `fmt.Printf("%c %x\n", r, r)` gibt `ü fc` aus. Ein Wert vom Typ `rune` fasst jede Unicode-Nummer, ein `byte` nur Nummern bis 255: `var b byte = '€'` übersetzt Go nicht: `cannot use '€' (untyped rune constant 8364) as byte value in variable declaration (overflows)`.
- Am Ende des Schritts der blaue Kasten „Teste dich“: `len("Öl")` ist 3, `len("Preis: 5 €")` ist 12.

### Handgriffe

- Einen String mit höchstens 16 Zeichen eintragen und „anzeigen“ wählen, einen der sechs Knöpfe wählen, ein Zeichen oder ein Byte anklicken.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.6
- 4.6.1
- 4.6.2

## Schritt 4: Verketten und vergleichen

Reiter: verketten

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: zwei Strings“ mit einer kurzen Einleitung. Darin zwei Eingabefelder q und r mit dem Knopf „vergleichen“ und sieben Beispiele: Maus, Katze; Katzen, Katze; affe, Ziege; 56, 199; Haus, haus; Öl, Zoo; Go, Go. Die Paare Maus und Katze, Katzen und Katze, affe und Ziege, 56 und 199 stammen aus dem Kurstext, die übrigen drei sind eigene Beispiele.
- Darunter ein Codeblock mit `var q`, `var r` und den Ausgaben von `q + r`, `q == r`, `q != r`, `q < r` und `q > r` hinter `//`.
- Darunter eine Tabelle mit beiden Strings Zeichen für Zeichen und ihren Nummern. Gleiche Paare sind grau, das entscheidende Paar oder die Stelle, an der ein String endet, ist gelb.
- Ein Kasten darunter erklärt in einem Satz, welches Paar entscheidet.
- Nach der Demo der Teil „Verketten mit +“: `+` hängt den rechten String an den linken und liefert einen neuen String, Verkettungs- oder Konkatenationsoperator. Go fügt kein Leerzeichen ein: `"Sonnen" + "schein"` ergibt `"Sonnenschein"`, `"3" + "4"` ergibt `"34"`. Beide Operanden müssen Strings sein. Bei `"Alter: " + 25` meldet der Compiler `invalid operation: "Alter: " + 25 (mismatched types untyped string and untyped int)`.
- Der Teil „Vergleichen“: `==`, `!=`, `<`, `<=`, `>`, `>=` für Strings, jeder Vergleich liefert einen `bool`. Die Regel in drei Punkten: Zeichen für Zeichen von links; das erste verschiedene Paar entscheidet, größer ist die größere Nummer; endet ein String vorher, ist der längere größer. Ziffern sind kleiner als Großbuchstaben, diese kleiner als Kleinbuchstaben, `"Haus" < "haus"` ist `true`, Umlaute stehen hinter z.
- Go vergleicht in Wirklichkeit Byte für Byte. Bei UTF-8 ergibt das die gleiche Ordnung wie der Vergleich der Unicode-Nummern. Die Seite erklärt den Vergleich deshalb mit den Nummern der Zeichen.
- Am Ende des Schritts der blaue Kasten „Teste dich“: `"Bern" < "Berlin"` ist `false`, weil n (110) größer ist als l (108). `"Tag" + "es" + "zeit"` ergibt `"Tageszeit"`.

### Handgriffe

- In q und r je einen Text mit höchstens 14 Zeichen eintragen und „vergleichen“ wählen, oder ein Beispiel wählen.
- Eine Zahl ohne Anführungszeichen lässt sich hier nicht eingeben. Was Go bei String und Zahl meldet, steht im Text.

### Abschnitte des Kurstexts

- 4.5.2
- 4.6.2.2

## Schritt 5: Unveränderbar

Reiter: unveraenderbar

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein neuer String entsteht“ mit einer kurzen Einleitung. Darin ein Satz zum Modell: Die Kästen zeigen nur, welchen Wert jede Variable hat. Getrennte Kästen gibt es im Speicher so nicht. Zwei Variablen mit dem gleichen String dürfen sich dieselben Bytes teilen, weil kein String sich ändern kann.
- Ein Programm mit fünf nummerierten Zeilen: `var a string = "Haus"`, `var b string = a`, `a = a + "tür"`, `fmt.Println(a)`, `fmt.Println(b)`. Die zuletzt ausgeführte Zeile ist gelb markiert, frühere grün am Rand.
- Darunter zwei Kästen für a und b, gestrichelt, solange die Variable nicht deklariert ist, gelb, wenn sie gerade einen Wert bekommen hat. Darunter die Ausgabe des Programms schwarz hinterlegt und ein Kasten mit einem Satz zur letzten Zeile.
- Ausgabe am Ende: `Haustür` und `Haus`.
- Nach der Demo unter „Unveränderbare Strings“: Der Text erklärt: Ein String ist unveränderbar, englisch immutable. `s[0]` darf nie links in einer Zuweisung stehen. Codeblock: `var s string = "Hand"` und `s[0] = 'L'`, Go übersetzt die Zeile nicht und meldet `cannot assign to s[0] (neither addressable nor a map index expression)`. Die Variable `s` ist veränderbar: `s = "Land"` geht. Auch `+` ändert keinen String, es baut einen neuen.
- Am Ende des Schritts der blaue Kasten „Teste dich“: Programm mit `x = "Rad"`, `y = x`, `x = "Rat"`, `fmt.Println(y)`. Ausgabe `Rad`.

### Handgriffe

- „nächste Zeile ausführen“, „eine Zeile zurück“, „von vorn“. Das Programm lässt sich nicht ändern.

### Abschnitte des Kurstexts

- 4.6.2.2

## Schritt 6: Ausgabe

Reiter: ausgabe

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein String, fünf Verben“ mit einer kurzen Einleitung. Darin vier Knöpfe mit Beispielen: `"Tür"`, `"eins\nzwei"`, `"Er sagte \"Hallo\""`, `"Name\tOrt"`. Ein Satz sagt: derselbe String wie in Schritt 2 und 3.
- Eine Tabelle mit sechs Zeilen: `fmt.Println(s)`, `%s`, `%v`, `%q`, `%x`, `%X`, je mit Erklärung und der Ausgabe für den eingestellten String in der Spalte „Ausgabe für s“. Ein Zeilenumbruch im String erscheint dort als neue Zeile. Unsichtbare Zeichen wie das geschützte Leerzeichen U+00A0 oder U+200B schreibt die Zeile `%q` wie Go mit `\u` und vier Hexadezimalziffern.
- Ein Link führt zur Lektion „Formatierte Ausgabe mit fmt.Printf“.
- Nach der Demo unter „Println und Printf“: Der Text erklärt: `fmt.Println` gibt einen String ohne Anführungszeichen aus. Eine Liste der Verben: `%s` der String selbst, `%v` das Standardformat, beim String wie `%s`, `%q` als interpretiertes Literal in Anführungszeichen, Steuerzeichen, Anführungszeichen und Backslashes im Wert als Escape-Sequenz, `%x` und `%X` jedes Byte als zwei Hexadezimalziffern.
- Ein Codeblock: `var s string = "Tür"` und `fmt.Printf("%s %q %x\n", s, s, s)` mit der Ausgabe `Tür "Tür" 54c3bc72`. Ein Satz: `54` ist das T, `c3 bc` das ü, `72` das r.
- Am Ende des Schritts der blaue Kasten „Teste dich“: `fmt.Printf("%q", "a\tb")` gibt `"a\tb"` aus, `fmt.Printf("%x", "Hi")` gibt `4869` aus.

### Handgriffe

- Einen der vier Knöpfe wählen. Einen eigenen String stellt der Student in Schritt 2 oder 3 ein.

### Abschnitte des Kurstexts

- 4.2
- 4.6.2

## Schritt 7: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: vier Fragen zu dieser Lektion, nach dem Klick steht darunter, ob die Antwort stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `len("Glück")`? A) 5, B) 4, C) 10, D) 6, richtig.
  - Frage 2: `var s string = "Go"`, `fmt.Println(s[1])`. A) o, B) 111, richtig, C) 1, D) Go übersetzt das Programm nicht.
  - Frage 3: Welche Zeile übersetzt Go nicht? Danach folgt `fmt.Println(s)`. A) `var s string = "a" + "b"`, B) `var s bool = "a" < "b"`, C) `var s string = "Nr. " + 7`, richtig, D) `` var s string = `C:\neu` ``.
  - Frage 4: `fmt.Println("Zebra" < "affe")`. A) true, richtig, B) false, C) Zebra, D) Go übersetzt das Programm nicht.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot, darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.5.2
- 4.6.2
- 4.6.2.1
- 4.6.2.2

## Schritt 8: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Drei Vorschläge zum Ausprobieren: im Programm „Initialen“ den eigenen Namen einsetzen, mit einem Umlaut ist die Länge in Bytes größer als die Zahl der Zeichen; dort den Vornamen `"Özlem"` setzen, die Ausgabe ist dann `Özlem Hopper`, `Initialen: ÃH` und `Länge in Bytes: 13`, weil `vorname[0]` nur das erste Byte 195 des Ö ist und `%c` daraus das Zeichen mit der Nummer 195 macht; im Programm „Vergleichen“ `a` auf `"Apfelbaum"` und `b` auf `"Apfel"` setzen, Ausgabe `false false`, `ApfelbaumApfel` und `false`. `a < b` wird `false`, weil `"Apfel"` vorher endet und der längere String der größere ist; `gleich` wird `false`, weil `a` nicht mehr `"Apfel"` ist.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Initialen“: `vorname` ist `"Grace"`, `nachname` ist `"Hopper"`, `name` ist `vorname + " " + nachname`. Ausgabe `Grace Hopper`, `Initialen: GH`, `Länge in Bytes: 12`. Die Initialen gibt `fmt.Printf("Initialen: %c%c\n", vorname[0], nachname[0])` aus.
  - „Bytes und Zeichen“, mit `import "unicode/utf8"`: `s` ist `"Grüße"`. Ausgabe `7`, `5`, `195 188` für `s[2], s[3]` und `"Grüße" 4772c3bcc39f65` für `%q %x`.
  - „Vergleichen“: `a` ist `"Apfel"`, `b` ist `"apfel"`. Ausgabe `false true` für `a == b, a < b`, `Apfelapfel` und `true` für `var gleich bool = a == "Apfel"`.
  - „Ein Zeichen ändern“: `var s string = "Hand"` und `s[0] = 'L'`. Go übersetzt das Programm nicht und meldet in Zeile 7: `cannot assign to s[0] (neither addressable nor a map index expression)`.
- Jedes Programm hat `package main`, `import` und `func main` und kommt ohne `if`, ohne Schleife und ohne Slice aus.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Die erste Initiale eines Namens mit Umlaut vorn lässt sich ohne Slice-Ausdruck, `[]rune` oder Typkonvertierung nicht richtig ausgeben. Das zeigen erst die Lektionen „Strings: Bytes und Zeichen“ und „Typkonvertierung“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Typkonvertierung“ mit Link auf ihren Schritt 5 „Zahl und Zeichen“, die Lektionen „Strings: Bytes und Zeichen“ und „Strings in Go: Literale, Verkettung und Unveränderbarkeit“ als Vertiefung und die Quiz „Quiz zum Typ string“ und „Selbsttest zu den Strings“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.6.2
- 4.6.2.1
- 4.6.2.2

## Schritt 9: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion nicht der Reihenfolge des Kurstexts folgt und den Vergleich von Strings aus dem Abschnitt zum Typ `bool` hinzunimmt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 4.6.2, Seiten 102–105.
  - 1 Literale: 4.6.1, Seiten 99–102. `\u` und `\U` mit dem Smiley stammen aus dem Kurstext. Das Beispiel `"T\u00fcr"`, `\x` und Oktalziffern, die Meldung `unknown escape` und die Demo ergänzt die Lektion.
  - 2 Eine Reihe von Bytes: 4.6.2, Seiten 102–105, und 4.6.2.1, Seiten 105–107. Die Meldung zu `var x string = s[0]`, der Abbruch bei `s[3]` und `%c` ergänzt die Lektion.
  - 3 UTF-8: 4.6.1, Seite 99, 4.6.2, Seiten 102–105, 4.3.4, Seite 63, und 4.3.6, Seiten 66–68. Die Variable vom Typ `rune` mit `'ü'`, die Bytes 195 und 188 und die Meldung zu `'€'` ergänzt die Lektion.
  - 4 Verketten und vergleichen: 4.6.2.2, Seite 107, und 4.5.2, Seiten 96–98. Die Meldung des Compilers und die Regel in drei Punkten ergänzt die Lektion.
  - 5 Unveränderbar: 4.6.2.2, Seiten 107–108, Expertenwissen 4.19. Die Meldung und das Programm mit `"Haus"` ergänzt die Lektion.
  - 6 Ausgabe: 4.2, Seiten 53–58, und 4.6.2, Seiten 102–105. `%s`, `%x` und `%X` für einen ganzen String ergänzt die Lektion.
  - 7 Quiz und 8 Selbst ausprobieren: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.2 Zeichenketten mit der Lektion „Variablen, Typen und Speicher“, 3.2 und 3.3.7 das erste String-Literal und die erste Verkettung, Kapitel 6 für Index- und Slice-Ausdruck mit der Lektion „Strings: Bytes und Zeichen“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.5.2
- 4.6
- 4.6.1
- 4.6.2
- 4.6.2.1
- 4.6.2.2
