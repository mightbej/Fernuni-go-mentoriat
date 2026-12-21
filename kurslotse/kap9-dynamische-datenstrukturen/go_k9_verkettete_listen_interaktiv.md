# Verkettete Listen

Die Seite ist die neue Lektion zu den Abschnitten 9.1 und 9.2 des Kurstexts, Seiten 227–236. Sie zeigt, warum das Einfügen in ein sortiertes Array Arbeit kostet, wie zwei Zuweisungen ein Element in eine Kette einhängen, welche zwei Verbund-Typen die Liste braucht und wie die Funktionen `ausgeben`, `laenge` und `einfuegen` arbeiten. Sie baut auf der Lektion „Rekursive Verbund-Typen“ auf. Schritt 7 ist ein Quiz mit fünf Fragen, Schritt 8 hat fünf Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit drei Fragen zum Vorwissen.

Die Seite hat elf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 8 und Bezug zum Kurstext als Schritt 9. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Das begleitende Beispiel sind sechs Punktzahlen, die nacheinander kommen: 18, 25, 9, 30, 22 und 14. Sortiert lauten sie 9, 14, 18, 22, 25, 30.
- Die Typen der Lektion: `type element struct { wert int; naechstes *element }` und `type liste struct { kopf *element }`. Namen im Go-Code haben keinen Umlaut.
- Die Funktionen der Lektion: `vornEinfuegen(l *liste, wert int)` in Schritt 3, `ausgeben(l *liste)` und `laenge(l *liste) int` in Schritt 4, `einfuegen(l *liste, wert int)` in Schritt 5.
- Fachwörter: dynamische Datenstruktur, verkettete Liste, genauer einfach verkettete Liste, Element, Verbund, Verbund-Typ, Feld, Feld-Zugriff, Zeiger, Null-Wert, `nil`, rekursiver Verbund-Typ. Die Reihe der Elemente heißt in Schritt 2 Kette, ab Schritt 3 Liste.
- Die Zeichnung der Kette ist ein Modell, das gleiche wie in der Lektion „Rekursive Verbund-Typen“. In der oberen Reihe steht links der Zeiger auf den Anfang: in Schritt 2 die Variable `kopf`, ab Schritt 3 der Verbund der Liste mit der Aufschrift „liste“ und der Zeile `kopf`. Dahinter stehen die Elemente in der Reihenfolge der Zeiger, am Ende steht `nil` in einem gestrichelten Kasten. Ein Element ist ein Kasten mit den Zeilen `wert` und `naechstes`. Für eine Adresse steht ein orangefarbener Punkt, von dem ein Pfeil zum Ziel führt. In der unteren Reihe stehen die Variablen der Funktionen, mit den Aufschriften „main:“ und dem Namen der aufgerufenen Funktion, und ein neues Element, solange es noch nicht in der oberen Reihe steht.
- Farben der Zeichnung: Ein gelber Kasten ist neu angelegt. Ein gelber Rand zeigt das Element, auf das `p` oder `davor` zeigt. Ein gelbes Feld wird gelesen, ein grünes Feld und ein grüner Pfeil sind eben geändert. Ein blasses Element erreicht das Programm nicht mehr.
- Adressen als Zahlen und einen Hauptspeicher zeigt die Lektion nicht.
- In den Demos im Einzelschritt gilt: Gelb markiert ist die Zeile, die das Programm gerade ausführt. Ein grüner Strich links zeigt eine Zeile, die schon gelaufen ist. Blau markiert ist der Aufruf in `main`, der auf das Ende der Funktion wartet.
- Die Lektion verwendet eigene Beispiele. Die Namen `listenElement`, `sortierteListe`, `listeAusgeben`, `längeDerListe` und `elementEinfügen` aus Listing 9.1 und den Güterzug des Kurstexts nennt nur der Reiter „Bezug zum Kurstext“.
- Die Lektion verwendet Arrays und keine Slices. Das Löschen aus der Liste und die doppelt verkettete Liste behandelt sie nicht. Bäume behandelt die Lektion „Binäre Suchbäume“.
- Jeder Schritt 1 bis 6 hat drei Teile: zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als die Demo.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos lassen `package main`, `import "fmt"` und die Deklarationen der Typen weg.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz knüpft an die Lektion „Rekursive Verbund-Typen“ an: Dort entstand aus drei Plätzen eine Kette, hier wird aus der Kette eine Liste, in die eine Funktion neue Werte einfügt.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung und einem Link auf die Lektion „Rekursive Verbund-Typen“:
  - Wie durchläuft eine Schleife eine Kette vom Typ `platz`? Mit `for p := erster; p != nil; p = p.naechster`.
  - Was liefert `&platz{name: "Ben"}`? Die Adresse eines neuen Verbunds, das Feld `naechster` ist `nil`, der Ausdruck hat den Typ `*platz`.
  - Woran erkennt die Schleife das Ende der Kette? Am Wert `nil` im Feld `naechster` des letzten Platzes.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 8.3.1

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text und einer Tabelle. Eine Demo gibt es hier nicht.
- Der Text stellt die Aufgabe: Ein Programm bekommt die sechs Punktzahlen nacheinander, und nach jeder sollen alle bisherigen Werte sortiert vorliegen.
- In einem Array rücken dafür Werte weiter, und seine Länge steht im Typ fest. In einer verketteten Liste steht jeder Wert in einem eigenen Verbund, und ein Zeiger führt zum nächsten. Zum Einfügen genügen zwei Zuweisungen an Zeiger. Eine Datenstruktur, die während des Laufs wächst, heißt dynamische Datenstruktur.
- Die Tabelle stellt das sortierte Array und die sortierte verkettete Liste in drei Fragen gegenüber: Was geschieht beim Einfügen (Werte rücken weiter, zwei Zeiger bekommen einen neuen Wert), wie viele Werte passen hinein (so viele, wie der Typ festlegt, beliebig viele), wie erreicht das Programm den dritten Wert (mit dem Index `a[2]`, nur über die beiden Elemente davor).
- Vor „Wie die Lektion vorgeht“ ein Block „Warum eine verkettete Liste?“ mit zwei Punkten: kein Speicher auf Vorrat, ein Array für jeden Fall lässt viele Elemente leer, die Liste belegt nur so viel Speicherplatz, wie sie braucht; Entfernen ohne Nachrücken, beim Entfernen bekommt nur ein Zeiger einen neuen Wert, im Array rücken alle Werte dahinter nach vorn.
- Unter „Wie die Lektion vorgeht“ nennt eine Liste die neun Schritte, Schritt 9 ist der Bezug zum Kurstext.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 9.1

## Schritt 1: Einfügen im Array

Reiter: array

### Aufbau der Darstellung

- Unter „Ausprobieren: ein Wert kommt hinzu“ stehen vier Knöpfe: „14 einfügen“, „20 einfügen“, „27 einfügen“ und „35 einfügen“. Das Array `punkte` vom Typ `[6]int` enthält 9, 18, 22, 25 und 30, der Platz mit dem Index 5 ist frei.
- Darunter stehen zwei Reihen von sechs Plätzen mit Index, „vorher“ und „nachher“. Der neue Wert ist gelb, die weitergerückten Werte sind grün. Ein freier Platz ist gestrichelt und enthält den Null-Wert 0.
- Ein Kasten nennt den neuen Wert und wie viele Werte weitergerückt sind: bei 14 vier, bei 20 drei, bei 27 einer, bei 35 keiner. Ein Satz erklärt den Fall.
- „Platz schaffen“ zeigt die Zeilen, die im Array Platz schaffen: `i := n`, dann `for i > 0 && punkte[i-1] > wert { punkte[i] = punkte[i-1]; i-- }`, danach `punkte[i] = wert`. Mit `wert := 14` gibt das Programm `[9 14 18 22 25 30]` aus. Der letzte Wert rückt zuerst.
- „Was daran stört“: Im ungünstigsten Fall rücken alle Werte weiter, im Durchschnitt die Hälfte. Große Elemente werden mit allen Feldern kopiert. Das Einfügen gelingt nur, solange das Array einen freien Platz hat.
- „Teste dich“ hat drei Fragen: wie viele Werte beim Einfügen der 5 weiterrücken (alle fünf), warum der letzte Wert zuerst rückt (sonst ginge ein Wert verloren) und was bei einem siebten Wert geschieht (`panic: runtime error: index out of range [6] with length 6`).

### Handgriffe

- Einen der vier Werte wählen.
- Die Auflösungen aufklappen.
- Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 9.1

## Schritt 2: Zwei Zuweisungen

Reiter: zuweisungen

### Aufbau der Darstellung

- Unter „Ausprobieren: zwei Reihenfolgen“ steht eine Demo im Einzelschritt mit zwei Programmen zur Wahl: „Erst neu, dann davor“ und „Erst davor, dann neu“. Jedes hat acht Zeilen und acht Schritte.
- Beide beginnen gleich: in Zeile 2 `kopf := &element{wert: 9, naechstes: &element{wert: 18}}`, in Zeile 3 `davor := kopf`, in Zeile 4 `neu := &element{wert: 14}`. Zeile 7 ist `fmt.Println(kopf.wert, kopf.naechstes.wert, kopf.naechstes.naechstes.wert)`.
- „Erst neu, dann davor“: Zeile 5 ist `neu.naechstes = davor.naechstes`, Zeile 6 `davor.naechstes = neu`. Die Ausgabe ist `9 14 18`. Nach Zeile 5 führt ein Pfeil vom neuen Element zum Element mit der 18, nach Zeile 6 ein Pfeil vom Element mit der 9 zum neuen Element. Bei Zeile 7 zeigt die Zeichnung die drei Elemente in der Reihenfolge der Zeiger.
- „Erst davor, dann neu“: Die Zeilen 5 und 6 sind vertauscht. Die Ausgabe ist `9 14 14`. Nach Zeile 5 ist das Element mit der 18 blass, kein Zeiger zeigt mehr darauf. Nach Zeile 6 zeigt das neue Element auf sich selbst.
- In der oberen Reihe steht die Kette mit `kopf`, in der unteren Reihe stehen `davor`, `neu` und das neue Element.
- „Ein Element der Kette“ zeigt den Typ `element`. Er ist ein rekursiver Verbund-Typ wie `platz`.
- „Erst das neue Element, dann sein Vorgänger“: Die erste Zuweisung gibt dem neuen Element seinen Nachfolger, die zweite hängt es hinter `davor` ein. Kein Element wechselt seinen Platz, nur zwei Zeiger ändern sich.
- „Die andere Reihenfolge“: Die Adresse des Elements mit der 18 steht nur im Feld `davor.naechstes`. Wer das Feld zuerst überschreibt, verliert sie.
- „Teste dich“ hat drei Fragen zu einer Kette mit 40 und 70 und einem neuen Element mit der 55: welche Zuweisung zuerst steht (`neu.naechstes = davor.naechstes`), was `davor.naechstes.naechstes.wert` danach liefert (70) und, bei tausend Elementen und einem neuen hinter dem zehnten, wie viele Zeiger sich ändern (zwei) und wie viele Elemente im Array weiterrücken müssten (990).

### Handgriffe

- Eines der zwei Programme wählen.
- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.
- Die Programme lassen sich hier nicht ändern.

### Abschnitte des Kurstexts

- 9.2

## Schritt 3: Der Typ der Liste

Reiter: typ

### Aufbau der Darstellung

- Unter „Ausprobieren: von der leeren Liste zu zwei Elementen“ steht eine Demo im Einzelschritt mit einem Programm aus 13 Zeilen und 15 Schritten.
- Die Zeilen 1 bis 5 sind die Funktion `vornEinfuegen(l *liste, wert int)`: `neu := &element{wert: wert}`, `neu.naechstes = l.kopf`, `l.kopf = neu`. In `main` stehen in Zeile 8 `l := &liste{}`, in Zeile 9 `fmt.Println(l.kopf == nil)`, in Zeile 10 `vornEinfuegen(l, 18)`, in Zeile 11 `vornEinfuegen(l, 9)`, in Zeile 12 `fmt.Println(l.kopf.wert, l.kopf.naechstes.wert)`. Die Ausgabe ist `true` und `9 18`.
- Links in der oberen Reihe steht der Verbund der Liste mit dem Feld `kopf`. Bei der leeren Liste führt sein Pfeil zu `nil`. Während eines Aufrufs stehen in der unteren Reihe zwei Zeiger `l`, einer von `main` und einer von `vornEinfuegen`. Beide zeigen auf denselben Verbund der Liste.
- „Zwei Typen“ zeigt `element` und `liste`. `kopf` zeigt auf das erste Element.
- „Die leere Liste“: `l := &liste{}` legt den Verbund an, `kopf` ist `nil`. Eine Liste mit `kopf == nil` ist leer.
- „Eine Funktion ändert den Kopf“: Der Parameter hat den Typ `*liste`. Mit einem Parameter vom Typ `liste` änderte die Funktion eine Kopie, und die Liste in `main` bliebe leer. Auch `vornEinfuegen` gibt zuerst dem neuen Element seinen Nachfolger.
- „Teste dich“ hat drei Fragen: wie oft eine Schleife von `l.kopf` bis `nil` direkt nach `l := &liste{}` läuft (keinmal, `l.kopf` ist `nil`), die Ausgabe nach `vornEinfuegen` mit 5, 7 und 3 (`3 7`) und warum der Parameter den Typ `*liste` hat.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Programm lässt sich hier nicht ändern.

### Abschnitte des Kurstexts

- 9.2

## Schritt 4: Durchlaufen

Reiter: durchlaufen

### Aufbau der Darstellung

- Unter „Ausprobieren: vom Kopf bis nil“ steht eine Demo im Einzelschritt mit zwei Programmen zur Wahl, „ausgeben“ und „laenge“. Die Liste enthält 9, 18 und 25. `main` baut sie mit drei Aufrufen von `vornEinfuegen` auf.
- „ausgeben“ hat 13 Zeilen: `func ausgeben(l *liste)` mit `for p := l.kopf; p != nil; p = p.naechstes {` in Zeile 2 und `fmt.Println(p.wert)` in Zeile 3. Die Ausgabe ist `9`, `18`, `25`.
- „laenge“ hat 15 Zeilen: `n := 0` in Zeile 2, die gleiche for-Klausel in Zeile 3, `n++` in Zeile 4, `return n` in Zeile 6. `main` gibt mit `fmt.Println(laenge(l))` den Wert `3` aus.
- In der unteren Reihe steht der Zeiger `p`. Das Element, auf das er zeigt, hat einen gelben Rand. Hinter der Zeile mit `for` steht ein Schild: „p := l.kopf“ beim ersten Mal, danach „p = p.naechstes“. Die Zeile mit `for` ist viermal an der Reihe. Zuletzt steht im Kasten von `p` das Wort `nil`.
- „Vom Kopf bis nil“: Die Schleife beginnt bei `l.kopf`, folgt den Feldern `naechstes` und endet, sobald `p` gleich `nil` ist. Bei einer leeren Liste läuft der Rumpf kein einziges Mal.
- „Zählen statt ausgeben“: Die Länge der Liste steht in keinem Feld. Bei einem Array liefert `len` sie sofort.
- „Kein Index“: Zum dritten Element führt der Weg über die beiden Elemente davor.
- „Teste dich“ hat drei Fragen zu einer Liste mit 40, 55, 70 und 85: wie oft `ausgeben` die Bedingung prüft (fünfmal), was `laenge` für eine leere Liste liefert (`0`) und welcher Ausdruck den dritten Wert liefert (`l.kopf.naechstes.naechstes.wert`, 70).

### Handgriffe

- Eines der zwei Programme wählen.
- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.

### Abschnitte des Kurstexts

- 9.2

## Schritt 5: Einfügen

Reiter: einfuegen

### Aufbau der Darstellung

- Unter „Ausprobieren: sechs Punktzahlen“ steht eine Demo im Einzelschritt mit einem Programm aus 25 Zeilen und 16 Schritten.
- Die Zeilen 1 bis 14 sind die Funktion `einfuegen(l *liste, wert int)`: Zeile 2 `neu := &element{wert: wert}`, Zeile 3 `if l.kopf == nil || wert < l.kopf.wert {`, Zeile 4 `neu.naechstes = l.kopf`, Zeile 5 `l.kopf = neu`, Zeile 6 `return`, Zeile 8 `davor := l.kopf`, Zeile 9 `for davor.naechstes != nil && davor.naechstes.wert < wert {`, Zeile 10 `davor = davor.naechstes`, Zeile 12 `neu.naechstes = davor.naechstes`, Zeile 13 `davor.naechstes = neu`.
- `main` legt in Zeile 17 die leere Liste an, ruft in den Zeilen 18 bis 23 `einfuegen` mit 18, 25, 9, 30, 22 und 14 auf und in Zeile 24 `ausgeben(l)`. Die Ausgabe ist `9`, `14`, `18`, `22`, `25`, `30`.
- Jeder Aufruf hat zwei Schritte. Im ersten steht der Lauf in Zeile 3 oder 9: Die Funktion hat die Stelle gefunden, das neue Element steht in der unteren Reihe, und das Element, auf das `davor` zeigt, hat einen gelben Rand. Im zweiten steht der Lauf in Zeile 5 oder 13, und vor dem Satz steht „Zeile 4 und 5“ oder „Zeile 12 und 13“: Die zwei Zuweisungen sind gelaufen, die neuen Pfeile sind grün. Beim nächsten Aufruf steht das Element in der oberen Reihe.
- Die Fälle der sechs Werte: 18 kommt in die leere Liste (Anfang), 25 ans Ende, 9 an den Anfang, 30 ans Ende, 22 in die Mitte zwischen 18 und 25, 14 in die Mitte zwischen 9 und 18.
- „Drei Fälle“: Anfang (die Liste ist leer, oder der Wert ist kleiner als der im ersten Element, `l.kopf` ändert sich), Mitte (die zwei Zuweisungen aus Schritt 2), Ende (dieselben zwei Zuweisungen, `naechstes` des neuen Elements ist `nil`).
- „Die Stelle suchen“: `davor` rückt weiter, solange es einen Nachfolger gibt und dessen Wert kleiner ist als der neue. Go wertet `&&` von links nach rechts aus und hört auf, sobald das Ergebnis feststeht. Deshalb liest das Programm `davor.naechstes.wert` nur, wenn es einen Nachfolger gibt. Genauso schützt `l.kopf == nil` den Zugriff auf `l.kopf.wert`.
- „Suchen kostet, Einhängen nicht“: Zum Einhängen genügen immer zwei Zuweisungen, die Stelle zu finden dauert länger.
- „Teste dich“ hat drei Fragen zu einer Liste mit 40, 55 und 70: wo `davor` in `einfuegen(l, 60)` stehen bleibt (beim Element mit der 55), welche Zeilen in `einfuegen(l, 30)` laufen (2 bis 6) und wie oft der Rumpf der Schleife in `einfuegen(l, 90)` läuft (zweimal).

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“ oder „Von vorn“ wählen.
- Die Auflösungen aufklappen.
- Das Programm lässt sich hier nicht ändern.

### Abschnitte des Kurstexts

- 9.2

## Schritt 6: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Unter „Ausprobieren: drei Fehler“ stehen drei Knöpfe: „Ein Element zu weit“, „Zuweisungen vertauscht“ und „Den Kopf vergessen“. Darunter erscheinen die fehlerhafte Funktion mit Zeilennummern, die Zeile mit dem Fehler gelb markiert, ein Kasten mit dem, was `main` tut, und der Ausgabe oder dem Abbruch, eine Zeichnung der Liste und ein Satz.
- „Ein Element zu weit“: `func letzter(l *liste) int` mit `p := l.kopf`, `for p != nil { p = p.naechstes }` und `return p.wert` in Zeile 6. Die Liste enthält 9 und 18. Das Programm bricht ab mit `panic: runtime error: invalid memory address or nil pointer dereference`. In der Zeichnung ist `p` gleich `nil`.
- „Zuweisungen vertauscht“: `einfuegen` mit `davor.naechstes = neu` in Zeile 12 und `neu.naechstes = davor.naechstes` in Zeile 13. `main` legt eine Liste mit 9 und 18 an, ruft `einfuegen(l, 14)` auf und gibt die ersten fünf Werte aus: `9`, `14`, `14`, `14`, `14`. In der Zeichnung zeigt das Element mit der 14 auf sich selbst, das Element mit der 18 ist blass.
- „Den Kopf vergessen“: `einfuegen` ohne die Zeilen für den Anfang, `davor := l.kopf` steht in Zeile 3. `main` legt eine Liste mit der 18 an, fügt 25 und 9 ein und ruft `ausgeben(l)` auf. Die Ausgabe ist `18`, `9`, `25`. Bei einer leeren Liste bräche diese Funktion ab.
- Die drei Abschnitte der Unterweisung tragen die Namen der drei Fehler und sagen, wie man sie vermeidet: Wer das letzte Element braucht, lässt die Schleife laufen, solange `p.naechstes != nil` gilt, und prüft vorher, ob die Liste leer ist.
- „Teste dich“ fragt bei drei kurzen Programmen, ob sie abbrechen, falsch laufen oder in Ordnung sind: eine Schleife mit `p.naechstes != nil` über eine leere Liste (bricht ab), `laenge` einer leeren Liste (in Ordnung, `0`) und `l.kopf = neu` ohne die Zuweisung an `neu.naechstes` bei einer Liste mit 40 und 55 (läuft falsch, `laenge` liefert `1`).

### Handgriffe

- Eines der drei Programme wählen.
- Die Auflösungen aufklappen.
- Ein Eingabefeld gibt es nicht. Die ganzen Programme stehen in Schritt 8.

### Abschnitte des Kurstexts

- 9.2

## Schritt 7: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Fünf Fragen mit je vier Antworten. Nach einem Klick steht unter der Frage, ob die Antwort stimmt und warum. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.
- Frage 1: Welche zwei Zuweisungen hängen das neue Element hinter `davor` ein? Richtig ist `neu.naechstes = davor.naechstes`, danach `davor.naechstes = neu`.
- Frage 2: Eine Liste enthält 12, 31 und 47. In `einfuegen(l, 35)` bleibt `davor` beim Element mit der 31 stehen.
- Frage 3: Nach `einfuegen` mit 7, 3 und 5 gibt `fmt.Println(l.kopf.wert, laenge(l))` den Text `3 3` aus.
- Frage 4: Eine Funktion `leeren(l liste)` setzt `l.kopf = nil`. Nach `leeren(*l)` liefert `laenge(l)` weiter `2`, denn die Funktion ändert eine Kopie.
- Frage 5: `var l liste` und `fmt.Println(l.kopf == nil, laenge(&l))` ergibt `true 0`.
- Solange eine Frage nicht beantwortet ist, nennt der Kurslotse die Lösung nicht und gibt einen Hinweis.

### Handgriffe

- Je Frage eine Antwort anklicken.

### Abschnitte des Kurstexts

- 9.2

## Schritt 8: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Fünf Programme zur Wahl, die sich im Editorlotsen ändern und ausführen lassen. Ohne Editorlotsen zeigt die Seite das Programm und die festgehaltene Ausgabe oder Meldung.
- „Sortierte Liste“: die Typen, `einfuegen`, `ausgeben` und `laenge`. `main` fügt die sechs Punktzahlen ein. Ausgabe `9`, `14`, `18`, `22`, `25`, `30` und `Länge: 6`.
- „Gerüst: suchen und summieren“: `enthaelt(l *liste, wert int) bool` liefert noch `false`, `summe(l *liste) int` liefert noch `0`. Ausgabe `enthaelt 22: false`, `enthaelt 20: false`, `Summe: 0`. Mit den fertigen Funktionen lautet sie `enthaelt 22: true`, `enthaelt 20: false`, `Summe: 118`.
- „Ein Element zu weit“, „Zuweisungen vertauscht“ und „Den Kopf vergessen“: die drei Programme aus Schritt 6 als ganze Programme, mit dem Abbruch oder der Ausgabe von dort.
- Sechs Vorschläge: suchen, summieren, in der sortierten Liste früher aufhören, einen Wert zweimal einfügen, die drei Fehler beheben, das erste Element löschen.
- Der Kasten „Nächste Schritte“ nennt die Lektion „Binäre Suchbäume“, den Exkurs zur Blockchain und den Exkurs zur Laufzeit.
- Bei den Vorschlägen gibt der Kurslotse Hinweise und nicht das fertige Programm.

### Handgriffe

- Ein Programm wählen, ändern und ausführen.

### Abschnitte des Kurstexts

- 9.2

## Schritt 9: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Eine Tabelle nennt zu jedem Schritt den Abschnitt und die Seiten im Kurstext und trennt, was aus dem Kurstext stammt und was die Lektion ergänzt. In der Zeile „Wo wir stehen und Worum es geht“ stammen unter „Warum eine verkettete Liste?“ der Speicherplatz nach Bedarf und das Löschen, das wie das Einfügen geht, aus Abschnitt 9.2, Seiten 229–236. Den Vergleich mit dem Array beim Entfernen ergänzt die Lektion.
- „Die Liste des Kurstexts“ zeigt die Typen `listenElement` und `sortierteListe` aus Listing 9.1, `sortierteListe.go`. Das Programm des Kurstexts fügt die Werte 8, 17, 12, 2, 23, 20, 17, 5 und 14 ein. Im Kurstext steht in der ersten Bedingung `<=`, in der Lektion `<`.
- „Der Güterzug“ überträgt das Bild des Kurstexts: Lokomotive ist der Verbund der Liste, Wagon ein Element, Containernummer der Wert, Kupplung das Feld `naechstes`, beim letzten Wagon ist es `nil`.
- „Liste und Array“ nennt die zwei Vorteile der Liste aus dem Kurstext, den Aufwand beim Suchen und die doppelt verkettete Liste, die im Kurstext nur genannt wird.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen Kapitel 6, die Abschnitte 7.3 und 7.4, 8.2.4, 8.3.1 und 9.3 mit ihren Lektionen.

### Handgriffe

- Den Links folgen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 9.1
- 9.2
- 9.3
