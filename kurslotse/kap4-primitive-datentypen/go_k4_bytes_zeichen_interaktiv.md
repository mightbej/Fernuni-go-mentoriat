# Bytes und Zeichen in Go

Die Seite nimmt alles zusammen, was der Kurstext zum Typ `byte` sagt, und folgt dabei nicht der Reihenfolge des Kurstexts. Schritt 1 zeigt ein Byte aus acht Bits mit ihren Wertigkeiten. Schritt 2 zeigt die vier Literale für dasselbe Byte. Schritt 3 zeigt den Wertebereich 0 bis 255 und den Überlauf. Schritt 4 liest das Byte als Zeichen nach ASCII. Schritt 5 zeigt vier Fallstricke, Schritt 6 die Ausgabe mit `fmt.Printf`, Schritt 7 ein Quiz mit vier Fragen, Schritt 8 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 4.3.1 bis 4.3.3, 4.3.6 und 4.3.8 des Kurstexts, dazu 4.6 und 4.6.2.1 für ASCII.

Die Seite hat elf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 8 und Bezug zum Kurstext als Schritt 9. Sichtbar ist immer nur ein Reiter. Die Reiterfolge mit „Wo wir stehen“ vorn und dem Quiz vor „Selbst ausprobieren“ ist Thomas' Beschluss vom 2026-11-04.

Für alle Schritte gilt:

- `byte` ist ein Alias für `uint8`. Beide Namen bezeichnen denselben Typ. Nach Abschnitt 4.3.6 schreibt man im Quelltext `byte`, wenn ein Wert als Bitmuster gemeint ist, und `uint8`, wenn es um die Zahl geht.
- Die Bits eines Bytes zählen von rechts, das rechte Bit ist Bit 0, das linke Bit 7. Die Wertigkeiten sind 128, 64, 32, 16, 8, 4, 2 und 1. Der Wert ist die Summe der Wertigkeiten aller Bits, die auf 1 stehen.
- Schritt 1 bis 4 und Schritt 6 zeigen dasselbe Byte. Was der Student in einem Schritt einstellt, steht im nächsten wieder da. Zu Beginn hat das Byte den Wert 65, das Bitmuster 0100 0001.
- Ein Byte steht als acht große Knöpfe da, über jedem Knopf die Wertigkeit. Ein Bit auf 1 ist grün hinterlegt, ein Bit auf 0 ist weiß mit grauer Ziffer.
- Über den Kurstext hinaus zeigt die Lektion das Zeichen in einfachen Anführungszeichen wie `'A'` und das Verb `%c`. Thomas hat am 2026-11-04 entschieden, dass beide bleiben. Im Text der Schritte steht dazu kein Hinweis, nur der Reiter „Bezug zum Kurstext“ nennt sie unter „Was nicht im Kurstext steht“. `%08b` steht im Kurstext, in Abschnitt 4.3.7.2.1.
- Jeder Schritt 1 bis 6 hat drei Teile, Thomas am 2026-11-04: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Die Fragen in „Teste dich“ nehmen andere Werte als Unterweisung und Demo, damit sie das Verfahren prüfen. Schritt 5 Fallstricke besteht aus vier Programmen mit Auflösung und hat keinen eigenen Kasten.
- Der Kurstext nennt für `fmt.Printf` die Verben `%d`, `%b`, `%o`, `%O`, `%x`, `%X`, `%f`, `%v` und `%q`, das Flag `#` und in Abschnitt 4.3.7.2.1 `%08b` mit Mindestbreite 8 und dem Flag 0, das mit Nullen auffüllt. `%c` nennt er nicht.
- Auf der Seite läuft kein Go. Der Browser rechnet.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf zwei früheren aufbaut und der Student die drei Fragen vor dem Weitergehen beantworten soll.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Wie viele Bits fasst eine Zelle im Modell des Hauptspeichers? 8 Bit, also 1 Byte. Link auf Schritt 1 der Lektion „Speichermodell: Name, Typ und Adresse“.
  - Was legt der Typ einer Variable fest? Wie viele Zellen zur Variable gehören und wie ihre Bits zu lesen sind. Link auf dieselbe Lektion.
  - `a` hat den Wert 65, was gibt `fmt.Println(a)` aus? `65`. Hinweis auf Schritt 4 der Lektion „Das erste eigene Programm“, mit Link.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text erklärt `byte` als Alias für `uint8` und wann man im Quelltext `byte` und wann `uint8` schreibt. Das steht in Abschnitt 4.3.6, die HTML-Seite nennt den Abschnitt erst im Reiter „Bezug zum Kurstext“.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Bytes?“ mit drei Punkten: Text speichern, jedes Zeichen liegt als Zahl im Speicher, A als 65; Dateien lesen, eine Datei ist eine Folge von Bytes, erst das Programm legt ihre Bedeutung fest; hexadezimal lesen, zwei hexadezimale Ziffern stehen für ein Byte, `0xFF` für 255, etwa in Farbangaben wie `#FF8800`.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die neun Schritte der Lektion, darunter Schritt 7 „Quiz“ und Schritt 9, den Bezug zum Kurstext; Schritt 8 nennt vier kleine Programme. Ein Satz sagt, dass Schritt 1 bis 4 und 6 dasselbe Byte zeigen.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.6

## Schritt 1: Acht Bits

Reiter: bits

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Byte“ mit einer kurzen Einleitung. Darunter stellen fünf Knöpfe Beispiele ein: 0000 0000, 0100 0001, 0111 1111, 1000 0000 und 1111 1111.
- Darunter steht das Byte und unter ihm die Rechnung, zum Beispiel „64 + 1 = 65“. Steht kein Bit auf 1, steht dort „Kein Bit steht auf 1, der Wert ist 0“.
- Darunter steht die Vorrechnung wie bei der schriftlichen Addition, untereinander und rechtsbündig. Jedes Bit hat eine Zeile, vom rechten Bit 0 bis zum linken Bit 7, auch die Bits mit 0: Bit · 2^Stelle = Produkt, zum Beispiel „1 · 2^0 = 1“ und „+ 0 · 2^5 = 0“. Ab der zweiten Zeile steht vorn ein Pluszeichen wie bei der schriftlichen Addition. Zeilen mit einem Bit auf 0 sind grau. Unter einem Summenstrich steht der Wert des Bytes. Thomas am 2026-11-03.
- Die Demo endet mit einem Link auf Schritt 3 der Lektion „Speichermodell“.
- Nach der Demo unter „Bits und Wertigkeit“: Der Text erklärt Wertigkeit und Stellenwert im Binärsystem.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Welchen Wert hat 0010 1100? Welches Bitmuster hat 129? Unter jeder Frage steht eine aufklappbare „Auflösung“: 44 und 1000 0001.

### Handgriffe

- Ein Bit anklicken: Es wechselt zwischen 0 und 1. Die Rechnung und die Vorrechnung darunter ändern sich sofort.
- Einen der fünf Knöpfe mit Beispielen wählen.

### Abschnitte des Kurstexts

- 2.2
- 4.3.1

## Schritt 2: Literale

Reiter: literale

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Byte, vier Literale“ mit einer kurzen Einleitung. Darunter steht das Byte und darunter eine Tabelle mit den vier Zahlensystemen, Präfix, Basis und dem Literal für das eingestellte Byte, jeweils als Zeile `var b byte = …`. Beim Byte 65 sind das `65`, `0b01000001`, `0o101` und `0x41`. Das binäre Literal steht immer mit acht Ziffern.
- Nach der Demo unter „Vier Zahlensysteme“: Der Text erklärt Literal und Präfix: `0b` für binär, `0o` für oktal, `0x` für hexadezimal, ohne Präfix dezimal.
- Ein Satz sagt, dass ein Unterstrich lange Ziffernfolgen gliedern darf, zum Beispiel `0b0100_0001`.
- Der Teil „Schreibweise und Wert“ erklärt die syntaktische und die semantische Ebene, ohne den Kurstext zu nennen (sie stammt aus Abschnitt 4.3.3), mit dem Beispiel des Kurstexts: `123` und `0x7b` sind zwei Literale mit demselben Wert. Im Speicher steht nur das Bitmuster, Go merkt sich die Schreibweise nicht.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage: Welche der Zeilen `var b byte = 0x42`, `0o102`, `0x66` oder `0b01000010` gibt `b` nicht den Wert 66? Die Auflösung: `0x66`, das ist 102.

### Handgriffe

- Ein Bit anklicken: Die vier Literale rechnen sofort mit.

### Abschnitte des Kurstexts

- 4.3.1
- 4.3.3

## Schritt 3: Wertebereich

Reiter: wertebereich

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: über den Rand hinaus“ mit einer kurzen Einleitung. Darunter vier Knöpfe: „b = b + 1“, „b = b - 1“ und zwei Beispiele, 254 und 1.
- Darunter steht das Byte, darunter „b = …“ mit dem Wert.
- Ein Kasten darunter beschreibt die letzte Rechnung. Er ist grün umrandet, wenn das Ergebnis in acht Bits passt, und rot bei einem Überlauf. Vor der ersten Rechnung bittet er, eine der Rechnungen zu wählen.
- Nach der Demo unter „Der Wertebereich“: Der Text erklärt: 2^8 = 256 Bitmuster, kein Vorzeichen, also 0 bis 255. Eine Tabelle zeigt `byte` und `uint8` mit 8 Bit, kleinstem Wert 0000 0000 und größtem Wert 1111 1111.
- Der Teil „Überlauf“ erklärt: Es bleiben nur die acht rechten Bits übrig, 255 + 1 wird 0, 0 − 1 wird 255. Go meldet das nicht.
- Danach steht die Meldung des Compilers zu `var b byte = 256`: `cannot use 256 (untyped int constant) as byte value in variable declaration (overflows)`. Ein Literal prüft der Compiler beim Übersetzen, eine Rechnung mit einer Variable findet erst beim Lauf statt.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage: `b` hat den Wert 254, was ergibt `b = b + 3`? Die Auflösung: 1, denn 257 − 256 = 1.

### Handgriffe

- „b = b + 1“ oder „b = b - 1“ wählen: Das Byte ändert sich, der Kasten beschreibt die Rechnung.
- Ein Beispiel wählen oder ein Bit anklicken: Der Kasten fängt von vorn an.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.6
- 4.3.8

## Schritt 4: Ein Byte als Zeichen

Reiter: zeichen

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: welches Zeichen“ mit einer kurzen Einleitung. Darunter stellen sechs Knöpfe Beispiele ein: `'A'`, `'B'`, `'Z'`, `'a'`, `'0'` und `' '`.
- Darunter steht das Byte und ein Kasten mit vier Zeilen: Nummer, Zeichen in Worten, was `fmt.Println(b)` ausgibt und was `fmt.Printf("%c", b)` ausgibt.
- Bei den Nummern 0 bis 31 und 127 nennt der Kasten ein Steuerzeichen aus ASCII, bei 9 den Tabulator und bei 10 den Zeilenumbruch. Ab 128 nennt er ein Zeichen aus Unicode, nicht aus ASCII, zum Beispiel È bei 200. `%c` gibt dann das Unicode-Zeichen mit dieser Nummer aus. Von 128 bis 159 sind das Steuerzeichen.
- Nach der Demo unter „Zeichen als Nummern“: Der Text erklärt ASCII mit 128 Zeichen und den Nummern 0 bis 127. Go verwendet Unicode, dessen erste 128 Nummern mit ASCII übereinstimmen.
- Eine Tabelle nennt sechs Zeichen mit Nummer und Bitmuster: Leerzeichen 32, `0` 48, `A` 65, `Z` 90, `a` 97, `z` 122.
- Ein Satz sagt: Zwischen einem Großbuchstaben und dem zugehörigen Kleinbuchstaben liegen immer 32, das ist das Bit mit der Wertigkeit 32.
- Der Teil „Das Zeichen im Quelltext“ erklärt: `'A'` steht für die Nummer 65, `var b byte = 'A'` gibt `b` den Wert 65. Im Kurstext hat im String `"Abo"` das erste Byte den Wert 65, das steht in Abschnitt 4.6.2.1, die HTML-Seite nennt den Abschnitt hier nicht. `fmt.Println(b)` gibt 65 aus, das Zeichen gibt `fmt.Printf` mit `%c` aus. `'A'` und `%c` stehen nicht im Kurstext, die HTML-Seite sagt das hier nicht.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage: Welche Nummer hat der Buchstabe g? Die Auflösung: 103, über 97 + 6 oder über G mit 71 + 32.

### Handgriffe

- Ein Beispiel wählen oder ein Bit anklicken: Der Kasten zeigt sofort das neue Zeichen.

### Abschnitte des Kurstexts

- 4.6
- 4.6.2.1

## Schritt 5: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Vier Kästen mit je einem kurzen Programm. Die Zeilen stehen im Rumpf von `main`. Unter jedem Programm steht eine aufklappbare „Auflösung“ mit der Ausgabe und dem Grund.
- „Eine führende Null“: `var b byte = 010` und `fmt.Println(b)`. Ausgabe `8`, weil eine führende 0 eine Oktalzahl einleitet. Die Auflösung sagt: „Der Kurstext warnt ausdrücklich davor.“ Gemeint ist Hinweis 4.6.
- „Ein Überlauf ohne Meldung“: `var b byte = 255`, `b = b + 1`, `fmt.Println(b)`. Ausgabe `0`.
- „Eine Zahl statt eines Zeichens“: `var b byte = 'A'` und `fmt.Println(b)`. Ausgabe `65`.
- „Über das Alphabet hinaus“: `var b byte = 'Z'` und `fmt.Printf("%c\n", b+3)`. Ausgabe `]`, weil nach Z in ASCII `[`, `\` und `]` folgen. Zurück zu A führt erst der Rest einer Division, mit Link auf Schritt 3 der Lektion „Rechnen mit Ganzzahlen“.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 4.3.1
- 4.3.8

## Schritt 6: Ausgabe

Reiter: ausgabe

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Byte, acht Verben“ mit einer kurzen Einleitung. Darunter steht das Byte.
- Eine Tabelle zeigt acht Verben mit Erklärung und der Ausgabe für das eingestellte Byte: `%d`, `%b`, `%08b`, `%o`, `%x`, `%X`, `%#x` und `%c`. Die dritte Spalte heißt „Ausgabe für b“. Beim Byte 65 sind die Ausgaben 65, 1000001, 01000001, 101, 41, 41, 0x41 und A.
- Ein Link führt zur Lektion „Formatierte Ausgabe mit fmt.Printf“.
- Nach der Demo unter „Println und Printf“: Der Text erklärt: `fmt.Println` gibt ein Byte dezimal aus, für eine andere Darstellung nimmt man `fmt.Printf` und ein Verb.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit einer Frage: `b` hat den Wert 5, was gibt `fmt.Printf("%b", b)` aus? Die Auflösung: `101`, mit `%08b` `00000101`.

### Handgriffe

- Ein Bit anklicken: Die Tabelle rechnet sofort mit.

### Abschnitte des Kurstexts

- 4.3.2
- 4.3.7.2.1
- 4.2

## Schritt 7: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: Welchen Wert hat das Byte 0010 0100? A) 36, richtig, B) 18, C) 24, D) 72.
  - Frage 2: Welche Zeile übersetzt Go nicht? Die Zeile steht im Rumpf von main, danach folgt fmt.Println(b). Ohne diesen Zusatz meldete Go bei jeder Zeile „declared and not used: b“. A) `var b byte = 0xff`, B) `var b byte = 0b1_0000_0000`, richtig, weil 256, C) `var b byte = 0o377`, D) `var b byte = 'z'`.
  - Frage 3: `var b byte = 0`, `b = b - 1`, `fmt.Println(b)`. A) -1, B) 0, C) 255, richtig, D) Go übersetzt das Programm nicht.
  - Frage 4: `var b byte = 'a'`, `fmt.Printf("%c\n", b-32)`. A) a, B) 65, C) Go übersetzt das Programm nicht, D) A, richtig.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die übergreifenden Quizseiten stehen nicht hier, sondern unter „Nächste Schritte“ in Schritt 8.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.3.1
- 4.3.8

## Schritt 8: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Drei Vorschläge zum Ausprobieren: im Programm „Vier Schreibweisen“ die 71 durch `0x7f` oder 255 ersetzen; im Programm „Buchstabe verschieben“ um 32 statt um 3 verschieben; dort den Anfangswert `'g'` nehmen und `b + 3` durch `b - 32` ersetzen, Ausgabe `103 71` und `g wird zu G`.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Vier Schreibweisen“: `var b byte = 71`, `fmt.Println(b)`, `fmt.Printf("%d %08b %o %x\n", b, b, b, b)`. Ausgabe `71` und `71 01000111 107 47`.
  - „Buchstabe verschieben“: `var b byte = 'G'`, `var c byte = b + 3`, `fmt.Println(b, c)`, `fmt.Printf("%c wird zu %c\n", b, c)`. Ausgabe `71 74` und `G wird zu J`.
  - „Überlauf“: `var b byte = 255`, `b = b + 1`, `fmt.Println(b)`. Ausgabe `0`.
  - „Zu großes Literal“: `var b byte = 256`, `fmt.Println(b)`. Go übersetzt das Programm nicht und meldet in Zeile 6: `cannot use 256 (untyped int constant) as byte value in variable declaration (overflows)`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“ zu Ganzzahlen mit Vorzeichen, die Lektion „Bits verknüpfen und schieben“ als Vertiefung, mit `&`, `|`, `^`, `<<` und `>>` und die Quiz „Integer-Literale und Zahlensysteme“ und „Zahlensysteme umrechnen“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.3.1
- 4.3.8

## Schritt 9: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion nicht der Reihenfolge des Kurstexts folgt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht, 2.2, Seiten 8–10, und 4.3.6, Seiten 66–68: `byte` für Bitmuster steht in 4.3.6. Die Fragen zum Vorwissen gibt die Lektion dazu. Unter „Warum Bytes?“ stammen das Einlesen von Dateien (4.3.6, Seite 67) und zwei hexadezimale Ziffern für ein Byte (4.3.1, Seite 61) aus dem Kurstext. Den Grund „Text speichern“ und die Farbangabe ergänzt die Lektion.
  - 1 Acht Bits, 2.2, Seiten 8–10, und 4.3.1, Seiten 59–61: Bits im Speicher und Stellenwert stammen aus dem Kurstext. Das anklickbare Byte ergänzt die Lektion.
  - 2 Literale, 4.3.1, Seiten 59–61, und 4.3.3, Seite 63: Präfixe, Unterstrich und die zwei Ebenen mit `123` und `0x7b` stammen aus dem Kurstext. Die vier Literale für 65 sind ein eigenes Beispiel.
  - 3 Wertebereich, 4.3.4, Seite 63, 4.3.6, Seiten 66–68, und 4.3.8, Seiten 78–84: Wertebereich, Alias, 255 + 1 ergibt 0 und die Meldung des Compilers stammen aus dem Kurstext. Die Knöpfe ergänzt die Lektion.
  - 4 Ein Byte als Zeichen, 4.6, Seite 99, und 4.6.2.1, Seiten 105–107: ASCII, Unicode und das Byte 65 in `"Abo"` stammen aus dem Kurstext. `'A'`, `%c` und die Tabelle der Nummern ergänzt die Lektion.
  - 5 Fallstricke, 4.3.1, Hinweis 4.6, und 4.3.8: führende Null und Überlauf stammen aus dem Kurstext. Die Programme sind eigene Beispiele.
  - 6 Ausgabe, 4.3.2, Seiten 62–63, 4.3.7.2.1, Seiten 72–74, und 4.2, Seiten 53–58: `%d`, `%b`, `%o`, `%x`, `%X` und `#` stammen aus 4.3.2, `%08b` aus 4.3.7.2.1. `%c` ergänzt die Lektion.
  - 7 Quiz, 4.3.1 bis 4.3.8: Literale, Wertebereich und Überlauf stammen aus dem Kurstext. Die vier Fragen sind eigene Beispiele.
  - 8 Selbst ausprobieren: Die Meldung zu `256` entspricht der im Kurstext zu `200 + 80`. Die Programme sind eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 4.3.5 Zweierkomplement, 4.3.7.2 Bit-Operatoren mit der Vertiefung „Bits verknüpfen und schieben“, 4.6.2 Strings als Bytes mit der Lektion „Strings in Go“.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.1
- 4.3.3
- 4.3.4
- 4.3.6
- 4.3.8
