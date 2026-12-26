# Rekursive Verbund-Typen

Die Seite ist die neue Lektion zu Abschnitt 8.3.1 des Kurstexts, Seiten 215–216. Sie zeigt, warum ein Verbund sich nicht selbst als Feld enthalten darf, wohl aber einen Zeiger auf den eigenen Typ, wie aus solchen Verbünden eine Kette entsteht und wie eine Schleife der Kette folgt. Sie bereitet die Lektion „Verkettete Listen“ zu Kapitel 9 vor. Schritt 4 ist ein Quiz mit fünf Fragen, Schritt 5 hat vier Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen.

Die Seite hat acht Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 5 und Bezug zum Kurstext, der nicht als Schritt zählt (Thomas am 2026-12-22). Sichtbar ist immer nur ein Reiter. Seit 2026-12-26 folgt die Seite den Regeln vom 2026-12-22: ein Absatz je Sinneinheit statt eines Zeilenumbruchs nach jedem Satz, Schlüsselwörter fett als roter Faden, und jede Demo stellt in ihrer Überschrift eine Frage. Der Inhalt ist dabei gleich geblieben.

Für alle Schritte gilt:

- Das begleitende Beispiel ist eine Warteliste für ein Seminar mit dem Typ `platz`: `type platz struct { name string; naechster *platz }`. Auf der Warteliste stehen Anna, Ben und Cem, in dieser Reihenfolge.
- Die Kette entsteht in allen Demos mit diesen drei Zeilen: `cem := &platz{name: "Cem"}`, `ben := &platz{name: "Ben", naechster: cem}`, `erster := &platz{name: "Anna", naechster: ben}`. `erster` zeigt auf den Platz von Anna.
- Fachwörter: rekursiver Verbund-Typ, Verbund, Verbund-Typ, Feld, Zeiger-Typ, Verbund-Literal, Null-Wert, `nil`. Die Reihe der Plätze heißt Kette. Im Kurstext heißt ein solcher Typ auch rekursive Datenstruktur.
- In der Zeichnung der Kette steht in der oberen Reihe links die Zeiger-Variable `erster`, dahinter stehen die Plätze in der Reihenfolge der Zeiger, am Ende steht `nil`, gestrichelt umrandet. Ein Platz ist ein Verbund mit den Zeilen `name` und `naechster`. Für eine Adresse steht ein orangefarbener Punkt, von dem ein Pfeil zu dem Verbund führt, auf den der Zeiger zeigt. In der unteren Reihe stehen die übrigen Zeiger-Variablen von `main`: `ben`, `cem` und in Schritt 3 `p`. Ihre Pfeile führen nach oben zu ihrem Platz.
- Adressen als Zahlen und einen Hauptspeicher zeigt die Lektion nicht.
- In den Demos im Einzelschritt gilt: Gelb markiert ist die Zeile, die das Programm gerade ausführt. Ein grüner Strich links zeigt eine Zeile, die schon gelaufen ist. Eine gelbe Variable ist neu angelegt, ein gelbes Feld wird gelesen. Eine grüne Variable und ein grüner Pfeil zeigen, was die Zeile eben geändert hat.
- Die Lektion verwendet ein eigenes Beispiel. Den Typ `mensch` mit den Feldern `vater` und `mutter` und den Stammbaum des Kurstexts nennt nur der Reiter „Bezug zum Kurstext“.
- Die Typen `element` und `liste` und das Einfügen in eine Kette kommen in dieser Lektion nicht vor. Fragt ein Student danach, verweist der Kurslotse auf die Lektion „Verkettete Listen“. Zwei Zeiger je Verbund behandelt die Lektion „Binäre Suchbäume“.
- Jeder Schritt 1 bis 3 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als die Demo.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos in Schritt 2 und 3 lassen `package main`, `import "fmt"` und die Deklaration des Typs `platz` weg. Meldungen stehen ohne Zeilen- und Spaltennummer da.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektionen „Zeiger auf Verbünde“ und „Hierarchische Verbünde“. Neu ist: Das Feld zeigt auf einen Verbund des eigenen Typs.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Was enthält ein Feld vom Typ `*anschrift`? Die Adresse eines Verbunds vom Typ `anschrift` oder `nil`, nicht den Verbund selbst. Link auf Schritt 3 der Lektion „Hierarchische Verbünde“.
  - Was liefert `&student{name: "Anna"}`? Die Adresse eines neuen Verbunds ohne Namen, der Ausdruck hat den Typ `*student`. Link auf Schritt 3 der Lektion „Zeiger auf Verbünde“.
  - Was bedeutet `nil` in einem Feld mit einem Zeiger-Typ? Das Feld zeigt auf keinen Verbund, ein Feld-Zugriff über `nil` bricht das Programm ab. Link auf Schritt 5 der Lektion „Zeiger auf Verbünde“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.2.4
- 8.3

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einem festen Codeblock. Eine Demo gibt es hier nicht.
- Der Text beschreibt die Warteliste für ein Seminar: Sie wächst und schrumpft, während das Programm läuft. Ein Array passt dazu schlecht, denn seine Länge steht schon im Typ fest, `[3]string` fasst nie einen vierten Namen.
- Der Codeblock zeigt `type platz struct { name string; naechster *platz }`, je Feld eine Zeile. Der Text sagt: Jeder Platz kennt einen Namen und den Platz dahinter. Ein Typ, der in seiner eigenen Deklaration den Typ `*platz` nennt, heißt rekursiver Verbund-Typ.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum ein rekursiver Verbund-Typ?“ mit zwei Punkten: Einfügen ohne Verschieben, für einen Namen in der Mitte der Warteliste bekommen nur zwei Zeiger einen neuen Wert, die Lektion „Verkettete Listen“ in Kapitel 9 zeigt es, mit Link; Beziehungen abbilden, ein Verbund kann auf zwei Verbünde seiner Art zeigen, im Kurstext entsteht so ein Stammbaum mit Vater und Mutter.
- Unter „Wie die Lektion vorgeht“ nennt eine Liste die fünf Schritte. Der Reiter „Bezug zum Kurstext“ zählt nicht als Schritt.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.3.1

## Schritt 1: Der Typ selbst als Feld

Reiter: verbot

### Aufbau der Darstellung

- Unter „Ausprobieren: welche der zwei Deklarationen übersetzt Go?“ stehen zwei Knöpfe: „naechster platz“ und „naechster *platz“. Darunter erscheinen die vier Zeilen der gewählten Deklaration mit Zeilennummern, Zeile 3 ist gelb markiert, dazu die Meldung des Compilers, ein Bild und ein Satz.
- „naechster platz“: Go meldet `invalid recursive type: platz refers to itself`. Das Bild zeigt einen Verbund mit den Zeilen `name` und `naechster`. In der Zeile `naechster` steckt wieder ein ganzer Verbund, darin der nächste, vier Verbünde tief, danach steht „und so weiter, ohne Ende“.
- „naechster *platz“: Go meldet nichts und übersetzt die Deklaration. Das Bild zeigt zwei Plätze nebeneinander, den von Anna und den von Ben. Vom Feld `naechster` im Platz von Anna führt ein Pfeil zum Platz von Ben, von dessen Feld `naechster` ein Pfeil zu `nil`.
- „Der Verbund enthielte sich selbst“: Die Felder eines Verbunds liegen im Verbund. Ein Feld vom Typ `platz` wäre ein ganzer Platz im Platz, die Deklaration käme nie an ein Ende, und der Verbund wäre unendlich groß.
- „Ein Zeiger ist immer gleich groß“: Ein Feld vom Typ `*platz` enthält eine Adresse. Der Platz, auf den es zeigt, liegt an anderer Stelle. Eine Adresse belegt immer gleich viel Speicherplatz. Mit `nil` im Feld `naechster` bekommt die Reihe der Plätze ein Ende.
- „Rekursiver Verbund-Typ“: Ein Verbund-Typ mit einem Zeiger auf den eigenen Typ heißt rekursiver Verbund-Typ. In der Lektion „Rekursion in Go“ ruft eine Funktion sich selbst auf, hier nennt ein Typ sich selbst. Was bei der Funktion der Zweig ohne Aufruf leistet, leistet beim Typ `nil`. Eine Tabelle stellt die zwei Felder gegenüber.
- „Teste dich“ hat drei Fragen: warum ein Zeiger auf den eigenen Typ erlaubt ist (das Feld enthält nur eine Adresse, und die ist immer gleich groß), wie viele Felder `platz` hat (zwei) und welche Werte die Felder nach `var p platz` haben (der leere String und `nil`).

### Handgriffe

- Eine der zwei Deklarationen wählen.
- Die Auflösungen aufklappen.
- Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 8.3.1

## Schritt 2: Eine Kette

Reiter: kette

### Aufbau der Darstellung

- Unter „Ausprobieren: wohin zeigt der neue Pfeil?“ steht eine Demo im Einzelschritt mit einem Programm aus sechs Zeilen: in Zeile 2 `cem := &platz{name: "Cem"}`, in Zeile 3 `ben := &platz{name: "Ben", naechster: cem}`, in Zeile 4 `erster := &platz{name: "Anna", naechster: ben}`, in Zeile 5 `fmt.Println(erster.name, erster.naechster.name)`. Die Ausgabe ist `Anna Ben`. Der Lauf hat sechs Schritte.
- Oben steht das Programm mit Zeilennummern, darunter stehen die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, die Zeichnung der Kette, ein Satz zur Zeile und die Ausgabe.
- Die Kette wächst von hinten nach vorn. Nach Zeile 2 steht in der oberen Reihe der Platz von Cem mit einem Pfeil zu `nil`, in der unteren Reihe der Zeiger `cem`. Nach Zeile 3 steht der Platz von Ben davor, sein Feld `naechster` zeigt auf den Platz von Cem. Nach Zeile 4 steht die ganze Kette da: `erster`, Anna, Ben, Cem, `nil`. Der neue Platz ist gelb, sein Pfeil grün.
- „Von hinten nach vorn“: Jeder Platz entsteht mit einem Literal und dem Adressoperator. Das Feld `naechster` bekommt die Adresse des Platzes dahinter, und diese Adresse muss es schon geben. Deshalb entsteht zuerst Cem, dann Ben, dann Anna.
- „Das Ende ist nil“: Das Literal für Cem nennt das Feld `naechster` nicht, es bekommt den Null-Wert `nil`.
- „Ein Zeiger genügt“: Über `erster` erreicht das Programm alle drei Plätze. Die Variablen `ben` und `cem` waren nur für den Aufbau nötig. Wie lang die Kette ist, steht in keinem Typ, darin liegt der Unterschied zum Array.
- „Teste dich“ hat drei Fragen: auf welchen Platz `erster.naechster` zeigt (auf den von Ben), welchen Wert `naechster` beim letzten Platz hat (`nil`) und die Ausgabe von `fmt.Println(y.naechster.name, x.naechster == nil)` nach `x := &platz{name: "Dana"}` und `y := &platz{name: "Emil", naechster: x}` (`Dana true`).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Programm lässt sich hier nicht ändern.

### Abschnitte des Kurstexts

- 8.2.4
- 8.3.1

## Schritt 3: Dem Zeiger folgen

Reiter: folgen

### Aufbau der Darstellung

- Unter „Ausprobieren: wohin zeigt p als Nächstes?“ steht eine Demo im Einzelschritt mit einem Programm aus neun Zeilen. Die Zeilen 2 bis 4 bauen die Kette aus Schritt 2 auf. Zeile 5 ist `fmt.Println(erster.naechster.naechster.name)`. Zeile 6 ist `for p := erster; p != nil; p = p.naechster {`, Zeile 7 `fmt.Println(p.name)`. Die Ausgabe ist `Cem`, `Anna`, `Ben`, `Cem`. Der Lauf hat 13 Schritte.
- In der unteren Reihe der Zeichnung steht ab Zeile 6 der Zeiger `p`. Sein Pfeil führt erst zum Platz von Anna, dann zum Platz von Ben, dann zum Platz von Cem. Der Platz, auf den `p` zeigt, hat einen gelben Rand. Zuletzt steht in der Variable `p` das Wort `nil`.
- Zeile 6 ist viermal an der Reihe. Hinter ihr steht ein Schild, das den Teil der for-Klausel nennt: „p := erster“ beim ersten Mal, danach „p = p.naechster“.
- „Punkt für Punkt“: `erster.naechster.naechster.name` ist eine Reihe von Feld-Zugriffen. Go folgt bei jedem Punkt hinter einem Zeiger dem Zeiger von selbst, das ist die kurze Schreibweise aus „Zeiger auf Verbünde“.
- „Die Schleife über die Kette“: `for p := erster; p != nil; p = p.naechster`. Eine Tabelle stellt sie neben die for-Klausel über ein Array: Anfang `i := 0` und `p := erster`, Bedingung `i < len(a)` und `p != nil`, Weiter `i++` und `p = p.naechster`, Zugriff `a[i]` und `p.name`. Das Array kennt seine Länge, die Schleife über die Kette erkennt das Ende an `nil`.
- „Vor jedem Zugriff prüfen“: Ein Feld-Zugriff über `nil` bricht das Programm ab. Die Schleife prüft `p != nil` vor jedem Schleifendurchlauf. Ein Ausdruck wie `erster.naechster.naechster.name` prüft nichts.
- „Teste dich“ hat drei Fragen: was die Schleife bei einer leeren Kette ausgibt (nichts, der Rumpf läuft nie), was bei `fmt.Println(erster.naechster.naechster.naechster.name)` geschieht (Go übersetzt, das Programm bricht ab mit `panic: runtime error: invalid memory address or nil pointer dereference`) und wie oft die Schleife bei drei Plätzen die Bedingung prüft (viermal).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Programm lässt sich hier nicht ändern.

### Abschnitte des Kurstexts

- 8.3.1

## Schritt 4: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Fünf Fragen mit je vier Antworten. Nach einem Klick steht unter der Frage, ob die Antwort stimmt und warum. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Die Fragen 2 bis 5 verwenden den Typ `station` mit den Feldern `name string` und `weiter *station`, die Haltestellen einer Buslinie.
- Frage 1: Welches Feld macht aus einem Verbund-Typ `konto` eine Deklaration, die Go nicht übersetzt? Richtig ist `vorgaenger konto`.
- Frage 2: Die Kette Bahnhof, Markt, Dom entsteht mit den Zeigern `a`, `b` und `c`. `a.weiter.weiter.name` liefert `Dom`.
- Frage 3: Eine Schleife zählt ab `b`. Das Ergebnis ist `2`.
- Frage 4: `var s station` und `fmt.Println(s.weiter == nil)` ergibt `true`.
- Frage 5: Nach `x.weiter = x` liefert `x.weiter.weiter.weiter.name` den Wert `Hafen`. Eine Schleife mit `p != nil` würde hier nie enden.
- Solange eine Frage nicht beantwortet ist, nennt der Kurslotse die Lösung nicht und gibt einen Hinweis.

### Handgriffe

- Je Frage eine Antwort anklicken.

### Abschnitte des Kurstexts

- 8.3.1

## Schritt 5: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Vier Programme zur Wahl, die sich im Editorlotsen ändern und ausführen lassen. Ohne Editorlotsen zeigt die Seite das Programm und die festgehaltene Ausgabe oder Meldung.
- „Warteliste“: das Programm aus Schritt 3 mit der Deklaration des Typs. Ausgabe `Cem`, `Anna`, `Ben`, `Cem`.
- „Gerüst: Plätze zählen“: `func anzahl(erster *platz) int` mit `n := 0`, einem Kommentar an der Stelle der Schleife und `return n`. `main` baut die Kette auf und gibt `Plätze: 0` aus. Mit der Schleife aus Schritt 3 und `n++` im Rumpf gibt das Programm `Plätze: 3` aus.
- „Ein Platz zu weit“: `fmt.Println(erster.naechster.naechster.naechster.name)` bricht ab mit `panic: runtime error: invalid memory address or nil pointer dereference`.
- „Der Typ selbst als Feld“: die Deklaration mit `naechster platz`. Go meldet `invalid recursive type: platz refers to itself`.
- Sechs Vorschläge: die Plätze zählen, Dana hinter Cem anhängen mit einer Zuweisung an `cem.naechster`, Emil vor Anna stellen und `erster` auf ihn zeigen lassen, nur den letzten Namen ausgeben mit einer Schleife, die läuft, solange `p.naechster != nil` gilt, den Abbruch vermeiden, die Meldung mit einem Zeichen beheben.
- Der Kasten „Nächste Schritte“ nennt die Lektionen „Verkettete Listen“, „Binäre Suchbäume“ und die Vertiefung „Anonyme Felder und eingebettete Verbünde“.
- Bei den Vorschlägen gibt der Kurslotse Hinweise und nicht das fertige Programm.

### Handgriffe

- Ein Programm wählen, ändern und ausführen.

### Abschnitte des Kurstexts

- 8.3.1

## Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Eine Tabelle nennt zu jedem Schritt den Abschnitt und die Seiten im Kurstext und trennt, was aus dem Kurstext stammt und was die Lektion ergänzt. In der Zeile „Wo wir stehen und Worum es geht“ stammen beide Gründe unter „Warum ein rekursiver Verbund-Typ?“ aus dem Kurstext: das Einfügen ohne Verschieben aus Abschnitt 9.2, Seiten 229–236, der Stammbaum aus Abschnitt 8.3.1, Seiten 215–216.
- Unter „Der Stammbaum des Kurstexts“ steht der Typ `mensch` mit den Feldern `name` und `vater, mutter *mensch`. Im Kurstext entsteht daraus ein Stammbaum aus sieben Verbünden, und `erik.vater.vater.name` liefert den Namen eines Großvaters. Das Programm dazu heißt `S224_rekursive_verbunde_demo.go`. Ein Verbund-Typ, dessen Felder Zeiger auf Verbünde des gleichen Typs enthalten, heißt im Kurstext rekursive Datenstruktur.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen die Abschnitte 7.3, 7.4, 7.5, 8.2.4, 8.3, 9.2 und 9.3 mit ihren Lektionen.

### Handgriffe

- Den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.3.1
- 9.2
- 9.3
