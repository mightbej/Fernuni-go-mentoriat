# Bits verknüpfen und schieben in Go

Die Seite ist eine Vertiefung zur Lektion „Bytes und Zeichen“. Sie zeigt die Operatoren auf Bit-Ebene an Werten vom Typ `byte`: Schritt 1 die Verknüpfungen AND, OR, XOR, AND NOT und NOT an zwei einzelnen Bits, Schritt 2 dieselben Verknüpfungen an zwei Bytes, Schritt 3 das Schieben mit `<<` und `>>`, Schritt 4 Verdoppeln und Halbieren durch Schieben, Schritt 5 Masken zum Setzen, Löschen, Umschalten und Prüfen einzelner Bits. Schritt 6 zeigt vier Fallstricke, Schritt 7 ein Quiz mit vier Fragen, Schritt 8 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit vier Fragen zum Vorwissen. Die Seite gehört zu den Abschnitten 4.3.7.2.1 und 4.3.7.2.2 des Kurstexts.

Die Seite hat elf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 8 und Bezug zum Kurstext als Schritt 9. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Alle Beispiele rechnen mit `byte`, einem Alias für `uint8`. Beide Namen bezeichnen denselben Typ. Der Kurstext rechnet in seinen Beispielen mit `uint8` und rät, für Bitmuster einen Typ ohne Vorzeichen zu nehmen.
- Die Bits eines Bytes zählen von rechts, das rechte Bit ist Bit 0, das linke Bit 7. Die Wertigkeiten sind 128, 64, 32, 16, 8, 4, 2 und 1.
- Ein Byte steht als acht Kästchen da, über jedem die Wertigkeit, nach vier Bits eine kleine Lücke. Ein Bit auf 1, das der Student einstellt, ist grün hinterlegt. Ein Ergebnis-Bit auf 1 ist blau hinterlegt. Ein Bit auf 0 ist weiß mit grauer Ziffer.
- In Go ist `^` mit zwei Operanden XOR, mit einem Operanden NOT. `^` ist keine Potenz. Dass `^` keine Potenz ist, steht nicht ausdrücklich im Kurstext.
- Bindungsstärken nach Abschnitt 4.1: `&`, `&^`, `<<` und `>>` binden so stark wie `*` und `/`, `|` und `^` so stark wie `+` und `-`. Gleich starke Operatoren wertet Go von links aus. Deshalb ist `b &^ 1<<5` dasselbe wie `(b &^ 1) << 5`, während `b | 1<<5` dasselbe ist wie `b | (1 << 5)`.
- Jeder Schritt 1 bis 5 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo.
- Über den Kurstext hinaus zeigt die Lektion die Wahrheitstafel, das Wort „Maske“ für ein Bitmuster, das Umschalten mit `^`, das Prüfen eines Bits mit `&` und `!= 0` und das Beispiel, dass `'A'` und `'a'` sich nur in Bit 5 unterscheiden. Die arithmetische Verschiebung bei Typen mit Vorzeichen zeigt die Seite nicht.
- Auf der Seite läuft kein Go. Der Browser rechnet.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Vertiefung auf der Lektion „Bytes und Zeichen“ aufbaut.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit aufklappbarer Auflösung und einem Link auf den passenden Schritt der Lektion „Bytes und Zeichen“:
  - Welche Wertigkeit hat Bit 5? 32. Link auf Schritt 1 „Acht Bits“.
  - Welchen Wert hat `0b0001_0010`? 18. Link auf Schritt 2 „Literale“.
  - Was gibt `fmt.Printf("%08b", b)` für `b` gleich 6 aus? `00000110`. Link auf Schritt 6 „Ausgabe“.
  - Wie unterscheiden sich die Nummern von `'A'` und `'a'`? Um 32, also nur im Bit mit der Wertigkeit 32. Link auf Schritt 4 „Ein Byte als Zeichen“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.1
- 4.3.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text erklärt, wozu man einzelne Bits braucht: Ein Byte kann acht Schalter speichern, und ein Programm soll einen davon einschalten, ohne die anderen zu verändern.
- Eine Tabelle nennt die sieben Operatoren mit Name: `a & b` AND, `a | b` OR, `a ^ b` XOR, `a &^ b` AND NOT oder bit-clear, `^a` NOT, `a << n` und `a >> n`.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum Bitoperatoren?“ mit drei Punkten: mehrere Rechte in einem Wert, unter Linux regeln drei Bits die Rechte des Besitzers einer Datei, `|` setzt mehrere zugleich, `&` prüft eines; mit Zweierpotenzen rechnen, Schieben verdoppelt oder halbiert ohne Multiplikation und Division; ein Byte zerlegen, `b >> 4` und `b & 0x0F` liefern die zwei hexadezimalen Ziffern.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die neun Schritte der Lektion, Schritt 9 ist der Bezug zum Kurstext.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.7.2
- 4.3.6

## Schritt 1: Ein Bit verknüpfen

Reiter: gatter

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: zwei Bits“ mit einer kurzen Einleitung. Darunter steht eine Spalte mit den Eingängen `a` und `b` als anklickbare Kästchen, darunter nach einem Strich die Ergebnisse von AND, OR, XOR und AND NOT, nach einem weiteren Strich NOT `^a`. Rechts neben jedem Ergebnis steht seine Regel. Zu Beginn ist `a` gleich 1 und `b` gleich 0.
- Nach der Demo unter „Vier Verknüpfungen“: Eine Liste nennt die Regeln: AND ergibt 1, wenn beide Bits 1 sind, OR, wenn mindestens ein Bit 1 ist, XOR, wenn genau ein Bit 1 ist, AND NOT, wenn `a` 1 und `b` 0 ist. NOT `^a` dreht ein Bit um. Ein Satz sagt, dass `^` mit zwei Operanden XOR ist und mit einem NOT, ein weiterer, dass man bei AND NOT die Operanden nicht vertauschen darf.
- Unter „Die Wahrheitstafel“ eine Tabelle mit vier Zeilen für die Bits 00, 01, 10 und 11 und den Spalten `a`, `b`, `a & b`, `a | b`, `a ^ b`, `a &^ b`. Die Zeile mit den Bits aus der Demo ist gelb hinterlegt.
- Der blaue Kasten „Teste dich“ fragt, wann OR und XOR verschieden sind (nur bei a und b gleich 1), und welche Verknüpfungen bei `a` gleich 1 das Gegenteil von `b` liefern (XOR und AND NOT).

### Handgriffe

- Das Kästchen von `a` oder `b` anklicken: Es wechselt zwischen 0 und 1. Die Ergebnisse und die gelbe Zeile der Wahrheitstafel ändern sich sofort.

### Abschnitte des Kurstexts

- 4.3.7.2.1

## Schritt 2: Zwei Bytes verknüpfen

Reiter: bytes

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: zwei Bytes“ mit einer kurzen Einleitung. Darunter zwei Eingabefelder für `a` und `b` und drei Knöpfe mit Beispielen: „10 und 12“, „240 und 60“, „'A' und 32“. Zu Beginn ist `a` gleich 10 und `b` gleich 12.
- Darunter eine Bit-Tabelle: oben die Wertigkeiten, dann `a` und `b` mit anklickbaren Bits, nach einem Strich die Zeilen `a & b`, `a | b`, `a ^ b`, `a &^ b`, nach einem weiteren Strich `^a`. Rechts steht jeweils der Wert.
- Darunter ein Codeblock mit `var a byte = 0b…`, `var b byte = 0b…` und je einer Zeile `fmt.Printf("%08b\n", …)` für jede Verknüpfung, rechts als Kommentar die Ausgabe.
- Nach der Demo unter „Stelle für Stelle“: Der Text erklärt: Go wendet die Regeln auf jede der acht Stellen an, jedes Ergebnis-Bit hängt nur von den zwei Bits an derselben Stelle ab, einen Übertrag gibt es nicht.
- Ein Codeblock zeigt das Beispiel mit 0000 1010 und 0000 1100 und die vier Ergebnisse: AND 0000 1000, OR 0000 1110, XOR 0000 0110, AND NOT 0000 0010. Ein Satz sagt, dass `^a` 1111 0101 ist, also 255 − 10 = 245.
- Der blaue Kasten „Teste dich“ fragt nach `a & b` und `a | b` für 0110 0101 und 0011 1100 (36 und 125) und nach `^b` für 83 (172).

### Handgriffe

- Ein Bit von `a` oder `b` anklicken oder einen Wert von 0 bis 255 eingeben. Werte außerhalb übernimmt die Seite nicht.
- Einen der drei Knöpfe mit Beispielen wählen.

### Abschnitte des Kurstexts

- 4.3.7.2.1

## Schritt 3: Schieben

Reiter: schieben

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: ein Bitmuster schieben“ mit einer kurzen Einleitung. Darunter ein Eingabefeld für `a`, ein Zähler für n mit den Knöpfen − und +, drei Knöpfe mit Beispielen: „13 um 1 Stelle“, „13 um 4 Stellen“, „200 um 1 Stelle“.
- Die Bit-Tabelle hat drei Zeilen: oben `a << n`, in der Mitte `a` mit anklickbaren Bits, unten `a >> n`. Rechts steht der Wert. Herausgefallene Bits stehen rot durchgestrichen am Rand, links neben der oberen und rechts neben der unteren Zeile. Nachgerückte Bits sind blau gestrichelt umrandet.
- Ein grüner Kasten erklärt beide Zeilen in Sätzen, mit der Rechnung a · 2^n und a / 2^n. Passt a · 2^n nicht in ein Byte, steht dort in Rot, dass das Ergebnis übergelaufen ist.
- Ein Codeblock zeigt `var a byte = …` und zwei Zeilen `fmt.Printf("%08b %d\n", …)` mit der Ausgabe als Kommentar.
- Nach der Demo unter „Nach links und nach rechts“: Der Text erklärt `a << n` und `a >> n`: Links beziehungsweise rechts fallen n Bits heraus, auf der anderen Seite rücken Nullen nach. Beispiel 13: `13 << 1` ergibt 26, `13 >> 1` ergibt 6. Das Byte bleibt acht Bits breit, das Ergebnis hat den Typ von `a`, n darf nicht negativ sein. Bei `byte` heißt das Schieben nach rechts logische Verschiebung. Bei einem Typ mit Vorzeichen rückt links das Vorzeichen-Bit nach.
- Der blaue Kasten „Teste dich“ fragt nach `b << 2` und `b >> 3` für 0010 0110 (152 und 4) und nach dem herausfallenden Bit bei `b << 1` für 1100 0001 (das Bit mit der Wertigkeit 128, Ergebnis 130).

### Handgriffe

- Ein Bit von `a` anklicken oder einen Wert von 0 bis 255 eingeben.
- n mit − und + einstellen, n reicht von 0 bis 8.
- Einen der drei Knöpfe mit Beispielen wählen. Schritt 3 und Schritt 4 zeigen dasselbe `a`.

### Abschnitte des Kurstexts

- 4.3.7.2.2

## Schritt 4: Verdoppeln und halbieren

Reiter: verdoppeln

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: viermal schieben“ mit einer kurzen Einleitung. Darunter drei Knöpfe mit Beispielen: „a = 13“, „a = 200“, „a = 255“.
- Die Bit-Tabelle hat neun Zeilen: oben `a << 4` bis `a << 1`, in der Mitte `a` mit anklickbaren Bits, unten `a >> 1` bis `a >> 4`. Rechts steht jeweils der Wert mit der Rechnung, etwa „26 = 13 · 2“ oder „3 = 13 / 4, abgerundet“. Ein übergelaufenes Ergebnis steht rot da, mit dem richtigen Produkt.
- Ein Satz darunter vergleicht `a << 1` mit `a + a`. Beide liefern immer dasselbe, auch beim Überlauf.
- Nach der Demo unter „Wertigkeit und Schieben“: Der Text erklärt: `a << n` multipliziert mit 2^n, `a >> n` teilt durch 2^n und rundet ab, die herausfallenden Bits sind der Rest. Das Verdoppeln stimmt nur, solange das Ergebnis in acht Bits passt. Ist `a` gleich 200, ergibt `a << 1` 144 wie `a + a`, und Go meldet nichts.
- Der blaue Kasten „Teste dich“ fragt nach `b << 2` und `b >> 2` für 45 (180 und 11) und nach `b << 2` für 100 (144, übergelaufen).

### Handgriffe

- Ein Bit von `a` anklicken oder ein Beispiel wählen. Den Wert von `a` stellt der Student auch in Schritt 3 ein.

### Abschnitte des Kurstexts

- 4.3.7.2.2
- 4.3.8

## Schritt 5: Masken

Reiter: masken

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: eine Maske anwenden“ mit einer kurzen Einleitung. Darunter drei Knöpfe mit Beispielen: „'A' und 1<<5“, „'a' und 1<<5“, „60 und 1<<7 | 1<<6 | 1<<1 | 1<<0“. Zu Beginn ist `b` gleich 65 und `maske` gleich 32.
- Die Bit-Tabelle hat oben die Nummern der Bits 7 bis 0 und die Wertigkeiten, dann `b` und `maske` mit anklickbaren Bits. Rechts neben `b` steht der Wert und, bei einem sichtbaren Zeichen aus ASCII, das Zeichen. Rechts neben `maske` steht der Ausdruck mit `1<<i`, der die Maske erzeugt. Nach einem Strich folgen die Zeilen `b | maske` (setzen), `b &^ maske` (löschen), `b ^ maske` (umschalten) und `b & maske` (prüfen), jeweils mit Wert und Zeichen.
- Ein Codeblock zeigt `var b byte = …`, `var maske byte = …`, die vier Verknüpfungen mit `%08b` und `fmt.Println(b&maske != 0)` mit `true` oder `false` als Kommentar.
- Nach der Demo unter „Masken bauen“: Der Text erklärt `1 << i`: genau Bit i ist gesetzt, der Wert ist 2^i. Mit `|` fügt man mehrere solche Bitmuster zusammen, `1<<7 | 1<<0` ist 1000 0001. Ein solches Bitmuster heißt Maske.
- Eine Tabelle nennt vier Absichten: Bit setzen mit `b | maske`, Bit löschen mit `b &^ maske`, Bit umschalten mit `b ^ maske`, Bit prüfen mit `b&maske != 0`, jeweils mit dem Grund.
- Ein Absatz zeigt das Beispiel `'A' | 1<<5` ergibt `'a'` und `'a' &^ (1 << 5)` ergibt `'A'`. Die Klammer beim Löschen ist nötig, Schritt 6 zeigt, warum.
- Der blaue Kasten „Teste dich“ fragt nach `b | 1<<6` und `b &^ (1 << 2)` für 0000 1111 (79 und 11) und nach `b&(1<<4) != 0` und `b&(1<<3) != 0` für 80 (`true` und `false`).

### Handgriffe

- Ein Bit von `b` oder von `maske` anklicken. Die vier Ergebniszeilen und der Code rechnen sofort mit.
- Einen der drei Knöpfe mit Beispielen wählen.

### Abschnitte des Kurstexts

- 4.3.7.2.2
- 4.3.7.2.1
- 4.3.6

## Schritt 6: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Vier Kästen mit je einem kurzen Programm. Die Zeilen stehen im Rumpf von `main`. Unter jedem Programm steht eine aufklappbare „Auflösung“ mit der Ausgabe und dem Grund.
- „`^` ist keine Potenz“: `fmt.Println(2 ^ 3)`. Ausgabe `1`, weil `^` XOR ist. Für 2^3 schreibt man `1 << 3`.
- „Löschen ohne Klammer“: `var b byte = 'a'`, `fmt.Println(b &^ 1<<5)` und `fmt.Println(b &^ (1 << 5))`. Ausgabe `0` und `65`, weil `&^` und `<<` gleich stark binden und Go von links auswertet: erst `b &^ 1` gleich 96, dann `96 << 5`, wobei alle Einsen herausfallen.
- „Prüfen liefert die Wertigkeit“: `var b byte = 0b0001_0100`, `fmt.Println(b & (1 << 4))`. Ausgabe `16`, nicht `1` und nicht `true`.
- „Verdoppeln über den Rand“: `var b byte = 200`, `fmt.Println(b << 1)`. Ausgabe `144`, ohne Meldung.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 4.1
- 4.3.7.2.1
- 4.3.8

## Schritt 7: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `a & b` für 0101 1100 und 0011 0110. A) 0001 0100, also 20, richtig, B) 126, C) 106, D) 163.
  - Frage 2: `fmt.Println(5 ^ 2)`. A) 25, B) 7, richtig, C) 10, D) Go übersetzt das Programm nicht.
  - Frage 3: `var b byte = 0b1011_0000`, `fmt.Println(b >> 4)`. A) 176, B) 0, C) 11, richtig, D) 2816.
  - Frage 4: Welche Zeile löscht Bit 3 von `b` und lässt alle übrigen Bits, wie sie sind? A) `b = b & (1 << 3)`, B) `b = b | (1 << 3)`, C) `b = b ^ (1 << 3)`, D) `b = b &^ (1 << 3)`, richtig.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 4.3.7.2.1
- 4.3.7.2.2

## Schritt 8: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Vier Vorschläge zum Ausprobieren: im Programm „Bits verknüpfen“ `^a` durch `^b` ersetzen, Ausgabe dann `10011001`; im Programm „Groß und klein“ den Anfangswert `'q'` nehmen, Ausgabe `q q Q` und `true true`; im Programm „Verdoppeln und halbieren“ 13 durch 200 ersetzen, Ausgabe `144 32 64 128 0` und `100 50 25 12`; im Programm „Zu weit geschoben“ 8 durch 7 ersetzen, Ausgabe `128`.
- Ein Kasten mit vier Programmen zur Auswahl. Unter dem Programm steht ein Editor mit „Ausführen“, wenn die Seite im Editorlotsen läuft:
  - „Bits verknüpfen“: `var a byte = 0b1100_1010`, `var b byte = 0b0110_0110` und fünf Zeilen `fmt.Printf("%08b\n", …)` für `a&b`, `a|b`, `a^b`, `a&^b` und `^a`. Ausgabe `01000010`, `11101110`, `10101100`, `10001000`, `00110101`.
  - „Groß und klein“: `var c byte = 'G'`, `var klein byte = c | 1<<5`, `var gross byte = klein &^ (1 << 5)`, `fmt.Printf("%c %c %c\n", c, klein, gross)`, `fmt.Println(c&(1<<5) != 0, klein&(1<<5) != 0)`. Ausgabe `G g G` und `false true`.
  - „Verdoppeln und halbieren“: `var b byte = 13`, `fmt.Println(b<<1, b<<2, b<<3, b<<4, b<<5)`, `fmt.Println(b>>1, b>>2, b>>3, b>>4)`. Ausgabe `26 52 104 208 160` und `6 3 1 0`. `b<<5` ist übergelaufen.
  - „Zu weit geschoben“: `var b byte = 1 << 8`, `fmt.Println(b)`. Go übersetzt das Programm nicht und meldet in Zeile 6: `cannot use 1 << 8 (untyped int constant 256) as byte value in variable declaration (overflows)`.
- Jedes Programm hat `package main`, `import "fmt"` und `func main` und kommt ohne `if` und ohne Schleife aus.
- Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: zurück zur Lektion „Bytes und Zeichen“, die nächste Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“ und das Quiz „Selbsttest: Bitverschiebung“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 4.3.7.2.1
- 4.3.7.2.2
- 4.3.8

## Schritt 9: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion zusammenfasst, was der Kurstext zu den Operatoren auf Bit-Ebene erklärt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht, 4.3.7.2, Seite 72, und 4.3.6, Seite 67: Operatoren auf Bit-Ebene für Typen ohne Vorzeichen, Bit-Masken als Einsatzzweck. Fragen zum Vorwissen und Übersicht der Operatoren ergänzt die Lektion. Die Gründe unter „Warum Bitoperatoren?“ ergänzt die Lektion.
  - 1 Ein Bit verknüpfen, 4.3.7.2.1, Seiten 72–73, Expertenwissen 4.9 und 4.10: Operatoren, Regeln, nur `&^` nicht kommutativ. Wahrheitstafel und anklickbare Bits ergänzt die Lektion.
  - 2 Zwei Bytes verknüpfen, 4.3.7.2.1, Seiten 73–74, Expertenwissen 4.11: das Beispiel mit 10 und 12, `%08b`, Typ ohne Vorzeichen. `byte` statt `uint8`, die Demo und 255 − a ergänzt die Lektion.
  - 3 Schieben, 4.3.7.2.2, Seite 75: Operatoren, Nullen, logische Verschiebung, Beispiel 13. Die Demo ergänzt die Lektion, die arithmetische Verschiebung lässt sie weg.
  - 4 Verdoppeln und halbieren, 4.3.7.2.2, Seiten 75–77, Tabelle 4.2, Fußnote 24, und 4.3.8, Seiten 78–84: a · 2^n, abgerundete Division, Werte für 13, Überlauf. Den Vergleich mit `a + a` ergänzt die Lektion.
  - 5 Masken, 4.3.7.2.2, Seite 78, Expertenwissen 4.13, und 4.3.7.2.1, Seite 73: `1 << i`, `|`, das Beispiel `1<<7 | 1<<6 | 1<<1 | 1<<0`, `&^` löscht. Maske, Umschalten, Prüfen und das Beispiel mit `'A'` ergänzt die Lektion.
  - 6 Fallstricke, 4.1, Seiten 50–51, und 4.3.8: Bindungsstärke, Linksassoziativität, Überlauf ohne Meldung. Dass `^` keine Potenz ist, sagt der Kurstext nicht ausdrücklich.
  - 7 Quiz und 8 Selbst ausprobieren, 4.3.7.2.1 und 4.3.7.2.2, Seiten 72–78: eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.3 Ausdrücke und Zuweisungen, wie ein Rechner Operationen auf der binären Darstellung ausführt.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.7.2.1
- 4.3.7.2.2
- 4.3.6
- 4.1
