# Blockchain: eine verkettete Liste mit Fingerabdruck

Die HTML-Seite ist ein Exkurs zu Kapitel 9 für Studenten im ersten Semester. Sie zeigt in vier Schritten, dass hinter einer Blockchain Stoff aus dem Kurs steckt: eine verkettete Liste aus Abschnitt 9.2 und vorzeichenlose Ganzzahlen aus Kapitel 4. Die HTML-Seite bleibt an der Oberfläche. Wer jede Funktion ausgeschrieben und nachgerechnet sehen will, findet sie in der Lektion „Vertiefung: Blockchain in Go“.

Die HTML-Seite hat sieben Reiter. Sichtbar ist immer nur ein Schritt.

Für alle Schritte gilt:

- Blockchain, Hashwert, Bitcoin und Fingerabdruck kommen im Kurstext nicht vor. In Abschnitt 4.3.8 wird die Hashfunktion nur in einem Satz als Beispiel für gewollten Überlauf genannt.
- Jeder Schritt ist gleich gebaut: zuerst „Ausprobieren“ mit einer Demo, dann die Erklärung, am Ende ein blauer Kasten „Teste dich“ mit Fragen und aufklappbarer „Auflösung“. Schritt 2 hat zwei Demos und zweimal „Teste dich“.
- Das Beispiel: Alice, Bob und Charlie haben je ein Konto. Bezahlt wird in Coins, der Geldeinheit des Modells. Ein Eintrag wie „Alice an Bob: 25“ heißt: Alice überweist Bob 25 Coins. Der Herausgeber ist die Stelle, die die Coins ausgegeben hat.
- Die Kette steht auf der HTML-Seite wie die Liste in der Lektion „Verkettete Listen“: links der Kasten „kopf“, direkt dahinter der neueste Block, am Ende der älteste Block und `nil`. Jeder Pfeil ist ein Zeiger `vorgänger`, vom neueren auf den älteren Block. Ein neuer Block kommt immer zwischen `kopf` und den bisher neuesten Block. Vom Kopf aus gelesen geht es in der Zeit zurück. Adressen von Speicherzellen zeigt die HTML-Seite nicht.
- Die Namen der Felder haben Umlaute (`vorgänger`, `vorgängerHash`), anders als in den Lektionen zu Kapitel 9 mit `naechstes`. Sie sind die des Programms `blockchain.go` und der Vertiefung.
- Hashwerte stehen hexadezimal mit acht Ziffern da. Die Hashfunktion heißt FNV-1a und rechnet mit `uint32`. Wie sie rechnet, steht auf dieser HTML-Seite nicht, nur in der Vertiefung.
- Das Programm ist ein Modell: kein echtes Geld und keine echte Blockchain.
- Auf der HTML-Seite läuft kein Go.
- Die HTML-Seite verwendet keine Slices und keine Maps.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität. Die Blockchain gehört nicht zum Stoff des Kurstexts.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und ein blauer Kasten „Was du schon kennst“ mit drei Fragen. Jede hat eine aufklappbare „Auflösung“ mit einem Link zur passenden Lektion.
- Frage 1: Eine Liste enthält 9, 14 und 18. Wohin zeigt `kopf`, und was steht im Zeiger des Elements mit der 18? Antwort: `kopf` zeigt auf das Element mit der 9, der Zeiger des letzten Elements ist `nil`. Link: „Verkettete Listen“.
- Frage 2: `var x uint8 = 0`, dann `x = x - 1`, dann `fmt.Println(x)`. Antwort: 255. Der Wert springt an das obere Ende des Wertebereichs, Go meldet nichts. Link: „Ganzzahlen: Typen, Vorzeichen, Überlauf“, Schritt 4.
- Frage 3: Ein neues Element soll an den Anfang einer Liste. Antwort: Zuerst bekommt der Zeiger des neuen Elements den Wert von `kopf`, danach zeigt `kopf` auf das neue Element. Umgekehrt ginge die Adresse des bisher ersten Elements verloren.

### Handgriffe

- Die „Auflösung“ jeder Frage aufklappen.
- Mit den Reitern oben oder mit „Weiter zu ‚Worum es geht‘“ wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.6
- 9.2

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text erklärt Blockchain als gemeinsames Kassenbuch auf vielen tausend Rechnern, ohne Bank, und nennt Bitcoin seit 2009. Er führt Alice, Bob, Charlie und die Coins ein.
- Unter „Was du aus dem Kurs schon kennst“ stehen die verkettete Liste aus Abschnitt 9.2 und die vorzeichenlosen Typen aus Abschnitt 4.3.6, mit Links auf „Verkettete Listen“ und „Ganzzahlen: Typen, Vorzeichen, Überlauf“.
- Unter „Die Schritte“ steht je ein Satz zu den vier Schritten, dazu Schritt 5, Bezug zum Kurstext.
- Vor „Wie der Exkurs vorgeht“ ein Block „Warum eine Blockchain im Kurs?“ mit zwei Punkten: ein Rechenfehler kostet Geld, ohne Prüfung ergibt 75 − 76 im Typ `uint64` eine riesige Zahl, aus einem fehlenden `if` entstehen Coins, die es nicht gibt; die Regeln stehen im Programm, Funktionen mit `if` entscheiden über Überweisung und Sperre, wer den Code liest, kennt die Regeln.
- Unter „Wie der Exkurs vorgeht“ steht die Reihenfolge je Schritt: Ausprobieren, Erklärung, „Teste dich“.
- Ein gelber Kasten sagt, dass das Thema nicht im Kurstext steht, und verlinkt die Vertiefung und den Exkurs „Vom Eisenbahnzug in den Maschinenraum von Tether“.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 9.2

## Schritt 1: Eine Kette von Blöcken

Reiter: kette

### Aufbau der Darstellung

- Zuerst die Demo „Ausprobieren: Blöcke anhängen“: Der Knopf „Block anhängen“ hängt nacheinander vier Einträge an: „Herausgeber an Alice: 100“, „Herausgeber an Bob: 30“, „Alice an Bob: 25“, „Bob an Charlie: 10“. Der neue Block ist gelb umrandet und steht direkt hinter `kopf`. Ein Kasten erklärt, was beim Anhängen mit `vorgänger` und `kopf` geschieht. Der Student soll vor jedem Klick voraussagen, wo der neue Block erscheint.
- Unter „Der neueste Block steht vorn“: Die Liste aus Kapitel 9 fügt ein Element an der Stelle ein, an die sein Wert gehört. Die Blockchain fügt nie in der Mitte ein, ein neuer Block kommt immer direkt hinter `kopf`. Sein Zeiger zeigt auf den Vorgänger. Der erste Block hat `nil`.
- Ein Codeblock zeigt `block` mit `eintrag string` und `vorgänger *block` und `blockkette` mit `kopf *block`. `block` ist ein rekursiver Verbund-Typ, Link auf „Rekursive Verbund-Typen“.
- Ein zweiter Codeblock zeigt die zwei Zuweisungen zum Anhängen: erst `neuer.vorgänger = k.kopf`, dann `k.kopf = neuer`.
- Ein Link führt zur Vertiefung, Schritt 1. Dort steht, wie die Blöcke im Modell des Hauptspeichers liegen.
- „Teste dich“ mit drei Fragen: Bei vier Blöcken zeigt `kopf` auf Block 3, und Block 0 hat `nil`. Ein fünfter Block bekommt in `vorgänger` die Adresse von Block 3. Vom `kopf` zu Block 1 folgt ein Programm zweimal einem Zeiger `vorgänger`.

### Handgriffe

- „Block anhängen“, höchstens viermal, und „Von vorn“.
- Die „Auflösung“ aufklappen.
- Die Einträge lassen sich nicht ändern.

### Abschnitte des Kurstexts

- 9.2

## Schritt 2: Der Fingerabdruck

Reiter: hash

### Aufbau der Darstellung

- Erste Demo „Ausprobieren: ein Eintrag, eine Zahl“: vier Knöpfe mit Einträgen. Die Hashwerte: „Alice an Bob: 25“ 4e3c6e66, „Alice an Bob: 5“ cd11eb3e, „alice an Bob: 25“ 32fc1386, „Alice an Bob: 26“ 4d3c6cd3. Ein Kasten zeigt den Hashwert des gewählten Eintrags und vergleicht ihn mit „Alice an Bob: 25“. Er nennt, wie viele der acht Ziffern an der gleichen Stelle übereinstimmen. Bei „Alice an Bob: 26“ sind es vier, denn ein Zeichen am Ende mischt die Hashfunktion nur schwach ein.
- Unter „Der Hashwert“: Eine Adresse gilt nur im laufenden Programm auf einem Rechner, deshalb bekommt jeder Block einen Fingerabdruck, Fachwort Hashwert. Zwei Eigenschaften: Gleicher Eintrag, gleiche Zahl. Ein Zeichen anders, andere Zahl: Die zwei Hashwerte unterscheiden sich deutlich.
- Die Hashfunktion rechnet mit `uint32` und lässt den Überlauf bewusst zu, wie in Abschnitt 4.3.8 genannt.
- Erstes „Teste dich“ mit zwei Fragen: Ein Angreifer ändert „Bob an Charlie: 10“ zu „Bob an Charlie: 100“ und lässt den Hashwert stehen: Ein anderer Rechner berechnet den Hashwert neu, und er passt nicht mehr. Acht hexadezimale Ziffern sind 32 Bit.
- Zweite Demo „Ausprobieren: Alice ändert einen alten Block“: vier Blöcke als Karten mit Eintrag, `hash` und `vorgängerHash`. Unter `vorgängerHash` steht auf jeder Karte, von welchem Block der Wert stammt, zum Beispiel „= hash von Block 1, rechts daneben“. Bei Block 0 steht „kein Vorgänger“. Zwei Knöpfe: „Kette unverändert“ und „Alice ändert Block 2“. Alice ändert „Alice an Bob: 25“ in „Alice an Bob: 5“ und berechnet den Hashwert von Block 2 neu. Dann ist `vorgängerHash` in Block 3 rot, weil er nicht mehr zum Hashwert von Block 2 passt.
- Die ungefälschten Hashwerte: Block 0 f34cbfc8, Block 1 2b2ae705, Block 2 bfd83c2e, Block 3 13892aec. Nach der Fälschung hat Block 2 den Hashwert 0ad88e7e.
- Unter „Ein Block merkt sich den Fingerabdruck seines Vorgängers“: Der eigene Hashwert wird aus der Nummer des Blocks, dem Eintrag und `vorgängerHash` berechnet. Um die Fälschung zu verbergen, müsste Alice jeden späteren Block ändern, auf allen Rechnern mit einer Kopie der Kette.
- Ein Link führt zur Vertiefung, Schritt 2 und 3.
- Zweites „Teste dich“ mit zwei Fragen: Ändert Alice Block 0 und berechnet seinen Hashwert neu, passt `vorgängerHash` in Block 1 nicht mehr. Ändert sie den neuesten Block 3 und berechnet seinen Hashwert neu, fällt das in dieser einen Kopie nicht auf, erst im Vergleich mit den Kopien auf anderen Rechnern.

### Handgriffe

- Einen der vier Einträge wählen.
- „Kette unverändert“ oder „Alice ändert Block 2“ wählen.
- Die „Auflösung“ aufklappen.
- Einen eigenen Text kann der Student hier nicht eingeben, das geht in der Vertiefung.

### Abschnitte des Kurstexts

- 4.3.8

## Schritt 3: Guthaben als uint

Reiter: guthaben

### Aufbau der Darstellung

- Zuerst die Demo „Ausprobieren: abziehen mit und ohne Prüfung“: Alice hat 75 Coins. Vier Knöpfe wählen den Betrag 25, 75, 76 oder 100. Zwei Codeblöcke nebeneinander, „Ohne Prüfung“ und „Mit Prüfung“ mit `if betrag > guthaben`, darunter je das Ergebnis. 75 − 76 ergibt ohne Prüfung 18446744073709551615, 75 − 100 ergibt 18446744073709551591.
- Unter „Erst prüfen, dann abziehen“: Ein Codeblock zeigt `konto` mit `name string`, `guthaben uint64` und `gesperrt bool`. Der Text nennt Hinweis 4.7 des Kurstexts: Ergibt eine Rechnung mit einem vorzeichenlosen Typ eine negative Zahl, springt der Wert unbemerkt an das obere Ende des Wertebereichs. Ein Link führt zum Zahlenkreis in der Lektion „Ganzzahlen: Typen, Vorzeichen, Überlauf“, Schritt 4.
- Echte Blockchains verwenden trotzdem vorzeichenlose Typen, oft mit 256 Bit. Darum muss jedes Programm vor dem Abziehen prüfen.
- „Teste dich“ mit drei Fragen: 10 − 10 ergibt 0, ohne Sprung. `uint8` 5 − 6 ergibt 255. Eine Prüfung `if guthaben < 0` nach dem Abziehen hilft nicht, weil ein `uint64` nie kleiner als 0 ist.

### Handgriffe

- Einen der vier Beträge wählen.
- Die „Auflösung“ aufklappen.

### Abschnitte des Kurstexts

- 4.3.6
- 4.3.8

## Schritt 4: Regeln als Programm

Reiter: regeln

### Aufbau der Darstellung

- Zuerst die Demo „Ausprobieren: überweisen und sperren“: Am Anfang hat Alice 75, Bob 45, Charlie 10, und die Kette hat die vier Blöcke aus Schritt 2. Vier Knöpfe: „Alice überweist Bob 25“, „Herausgeber sperrt Alice“, „Alice überweist Charlie 10“, „Bob überweist Charlie 100“, dazu „Von vorn“. Ein Kasten erklärt den letzten Klick. Darunter stehen die drei Konten und die neuesten vier Blöcke.
- Unter „Erst prüfen, dann buchen“: Ein Codeblock zeigt `überweisen(k *blockkette, von *konto, an *konto, betrag uint64) bool`: Sie gibt `false` zurück, wenn der Absender gesperrt ist oder sein Guthaben nicht reicht. Sonst bucht sie und hängt mit `fmt.Sprintf` einen Block mit dem Eintrag an. `fmt.Sprintf` arbeitet wie `fmt.Printf` aus Abschnitt 4.2, gibt den Text aber zurück.
- Die Funktion bekommt Zeiger auf die zwei Konten, Link auf „Zeiger auf Verbünde“. Sie ist kürzer als in der Vertiefung. Dort sucht `überweisen` die Konten selbst und gibt zusätzlich eine Meldung zurück. Dort lehnt die Funktion eine Überweisung auch ab, wenn der Empfänger gesperrt ist.
- Unter „Wer sperren darf“: Sperren darf nur der Herausgeber. Die Sperre steht als eigener Block in der Kette. Eine Funktion zum Aufheben gibt es im Modell nicht.
- „Teste dich“ mit drei Fragen: Bob mit 45 Coins kann 45 überweisen und hat danach 0, Charlie 55. Charlie kann der gesperrten Alice 10 überweisen, weil die Funktion nur `von.gesperrt` prüft. Nach einer Überweisung, einer Sperre und einer abgelehnten Überweisung hat die Kette sechs Blöcke.
- Unter „Was das Modell zeigt“: Eine einzige Stelle entscheidet, wer zahlen darf. Solche Funktionen stehen im Programm des digitalen Dollars USDT, Link auf den Exkurs zu Tether.
- Unter „Nächste Schritte“ stehen Links auf den Exkurs zu Tether, auf die Vertiefung mit dem Programm `blockchain.go` und auf „Binäre Suchbäume“.

### Handgriffe

- Die vier Knöpfe in beliebiger Reihenfolge und „Von vorn“.
- Die „Auflösung“ aufklappen.
- Eine Funktion zum Entsperren gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.1
- 7.4.1

## Schritt 5: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - 1 Eine Kette von Blöcken, 9.2, Seiten 229–236: Güterzug und Listing 9.1: Die Kette mit kopf und Zeigern folgt der Liste aus Listing 9.1. Die Typen sind eigene Beispiele.
  - 2 Der Fingerabdruck, 4.3.8, Seiten 78–84: Überlauf: Der Überlauf, auf dem die Hashfunktion beruht, wird in Abschnitt 4.3.8 behandelt. Die Hashfunktion FNV-1a steht nicht im Kurstext, der Exkurs rechnet sie nicht vor.
  - 3 Guthaben als uint, 4.3.6, Seiten 66–68: Hinweis 4.7; 4.3.8, Seiten 78–84: Hinweis 4.7 und der Überlauf stammen aus dem Kurstext. Was nicht im Kurstext steht: Nichts.
  - 4 Regeln als Programm, kein Abschnitt: Aus dem Kurstext stammt nichts. Die Funktion ist ein eigenes Beispiel.
- Die Fragen in „Wo wir stehen“ und „Teste dich“ sind eigene Beispiele. Die Gründe unter „Warum eine Blockchain im Kurs?“ ergänzt der Exkurs. Die Warnung vor vorzeichenlosen Typen dahinter stammt aus Hinweis 4.7, Abschnitt 4.3.6, Seiten 66–68.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen diese Abschnitte:
  - Abschnitt 9.2, Seiten 229–236, verkettete Liste: Lektion: Verkettete Listen.
  - Abschnitt 4.3.6, Seiten 66–68, vorzeichenlose Typen: Lektion: Ganzzahlen: Typen, Vorzeichen, Überlauf.
  - Abschnitt 4.3.8, Seiten 78–84, Überlauf: Lektion: Ganzzahlen: Typen, Vorzeichen, Überlauf.
  - Vertiefung: Die gleiche Kette mit Hashfunktion, Speichersicht und Sperrliste zeigt die Lektion Vertiefung: Blockchain in Go.
  - Ohne Abschnitt im Kurstext, Tether: Wie echtes digitales Geld mit den gleichen Bausteinen arbeitet, zeigt der Exkurs Vom Eisenbahnzug in den Maschinenraum von Tether.
- Unter „Was über den Kurstext hinausgeht“ steht:
  - Die Blockchain: Sie kommt im Kurstext nicht vor.
  - FNV-1a: Die Hashfunktion ist ein veröffentlichtes Verfahren von Fowler, Noll und Vo.

### Handgriffe

- Mit den Reitern oben oder mit „Zurück zu Schritt 4“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.3.6
- 4.3.8
- 9.2
