# Binäre Suchbäume

Die Seite ist die Lektion zu binären Suchbäumen im Neuaufbau von Kapitel 9. Sie erklärt Abschnitt 9.3 des Kurstexts, Seiten 237–244, an einem eigenen Beispiel: Die sechs Punktzahlen 18, 25, 9, 30, 22 und 14 kommen nacheinander in einen Suchbaum. Die Werte 17 bis 93 des Kurstexts, das Mobile, die Namen der Funktionen in Listing 9.2 und das Löschen nennt nur der Reiter „Bezug zum Kurstext“.

Die Seite hat elf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 8 und Bezug zum Kurstext als Schritt 9. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Der Typ: `type knoten struct { wert int; links, rechts *knoten }`. Er ist ein rekursiver Verbund-Typ wie `element` in der Lektion „Verkettete Listen“. Die Zeiger-Variable `wurzel` vom Typ `*knoten` zeigt auf den obersten Knoten, bei einem leeren Baum ist sie `nil`. Sie entspricht dem Feld `kopf` der Liste.
- Der Baum der Seite entsteht aus 18, 25, 9, 30, 22, 14 in dieser Reihenfolge: Wurzel 18. Links hängt die 9, sie hat kein linkes Kind und rechts die 14. Rechts hängt die 25 mit dem linken Kind 22 und dem rechten Kind 30. Blätter sind 14, 22 und 30. Der Baum hat drei Ebenen.
- Die Begriffe der Seite: Knoten, Wurzel, Kind und Elternknoten, Blatt (ein Knoten ohne Kind), Teilbaum (ein Knoten mit allen Knoten darunter), Ebene (die Wurzel steht auf Ebene 1), Höhe des Baums (die Zahl seiner Ebenen), binärer Baum (höchstens zwei Kinder je Knoten). Das Wort Ebene steht nicht im Kurstext: Dort hat jeder Knoten eine Höhe, die Wurzel die Höhe 1, und die Höhe des Baums ist die größte Höhe eines Blatts. Beides ergibt die gleiche Zahl.
- Die Regel des Suchbaums: Für jeden Knoten mit dem Wert x stehen im linken Teilbaum nur kleinere, im rechten Teilbaum nur größere Werte. Die Regel gilt für den ganzen Teilbaum, nicht nur für das Kind. Kein Wert kommt doppelt vor.
- Die Funktion `suchen`, mit den Zeilennummern der Seite:
  - 1: `func suchen(k *knoten, wert int) bool {`
  - 2 bis 4: `if k == nil { return false }`
  - 5 bis 7: `if wert == k.wert { return true }`
  - 8 bis 10: `if wert < k.wert { return suchen(k.links, wert) }`
  - 11: `return suchen(k.rechts, wert)`
  - 12: `}`
- Die Funktion `einfuegen`: `func einfuegen(k *knoten, wert int) *knoten { if k == nil { return &knoten{wert: wert} }; if wert < k.wert { k.links = einfuegen(k.links, wert) } else if wert > k.wert { k.rechts = einfuegen(k.rechts, wert) }; return k }`. Sie gibt die Adresse der Wurzel ihres Teilbaums zurück. Nur der Aufruf mit `nil` liefert eine neue Adresse, die Zuweisung im Aufrufer hängt den Knoten ein. Deshalb steht in `main` `wurzel = einfuegen(wurzel, 18)`. Einen Wert, der schon im Baum steht, fügt sie nicht noch einmal ein.
- Die Funktion `ausgeben`, mit den Zeilennummern der Seite: 1 `func ausgeben(k *knoten) {`, 2 bis 4 `if k == nil { return }`, 5 `ausgeben(k.links)`, 6 `fmt.Print(k.wert, " ")`, 7 `ausgeben(k.rechts)`, 8 `}`. Die Ausgabe für den Baum der Seite ist `9 14 18 22 25 30 `, aufsteigend sortiert.
- Die Funktion `summe`: `if k == nil { return 0 }; return k.wert + summe(k.links) + summe(k.rechts)`. Für den Baum der Seite: 14 liefert 14, 9 liefert 23, 22 liefert 22, 30 liefert 30, 25 liefert 77, die Wurzel 18 liefert 118.
- Der Zweig, in dem sich eine rekursive Funktion nicht mehr aufruft, heißt „Zweig ohne Aufruf“, wie in der Lektion „Rekursion“. `suchen` hat zwei solche Zweige, `einfuegen`, `ausgeben` und `summe` haben den Zweig für `nil`.
- Die Suche im Baum der Seite. Angesehene Knoten: 18 einer. 9 und 25 zwei. 14, 22 und 30 drei. Fehlende Werte: 12 sieht 18, 9, 14 an, 27 sieht 18, 25, 30 an, 20 sieht 18, 25, 22 an, danach folgt je ein Aufruf mit `nil`, der `false` liefert. Die Suche sieht höchstens so viele Knoten an, wie der Baum Ebenen hat.
- Die Reihenfolge beim Einfügen bestimmt die Form: 18, 25, 9, 30, 22, 14 ergibt die Höhe 3. Aufsteigend sortiert, 9, 14, 18, 22, 25, 30, ergibt eine Kette nach rechts mit der Höhe 6. Absteigend sortiert ergibt eine Kette nach links mit der Höhe 6. Ein solcher Baum heißt entartet. Ein Baum der Höhe h fasst höchstens 2^h − 1 Knoten.
- Die Zeichnung des Baums ist ein Modell. Oben steht der Kasten der Variablen `wurzel`. Jeder Knoten ist ein Kasten mit drei Zeilen: `wert`, `links` und `rechts`. Ein orangefarbener Punkt steht für eine Adresse, von ihm geht ein Pfeil zum Kind. Steht im Feld `nil`, gibt es keinen Pfeil. Im Feld `links` steht der Wert links vom Feldnamen, im Feld `rechts` rechts davon. Die Wurzel steht oben, die Kinder eine Reihe tiefer. Kästen, Farben und Pfeile sind die gleichen wie bei der Kette in den Lektionen „Rekursive Verbund-Typen“ und „Verkettete Listen“. Wo die Verbünde im Speicher liegen, zeigt das Modell nicht. Adressen als Zahlen und einen Hauptspeicher zeigt die Lektion nicht.
- Die Schritte 1 bis 6 haben drei Teile: zuerst „Ausprobieren“ mit der Demo, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit drei Fragen und aufklappbarer Auflösung. Die Fragen verwenden andere Werte als die Demo.
- Auf der Seite läuft kein Go. Der Browser stellt nach, was das Programm tut. Die Demos lassen `package main`, `import "fmt"` und die Deklaration des Typs `knoten` weg.
- Die Seite verwendet keine Slices. Der Kurs arbeitet mit Arrays.
- Das Löschen eines Knotens behandelt die Lektion nicht. Es wird im Kurstext in Abschnitt 9.3.2 auf den Seiten 243–244 beschrieben, ohne Go-Code, und steht im Reiter „Bezug zum Kurstext“.
- Wie ein Baum beim Einfügen niedrig bleibt, ist Stoff des Moduls „Algorithmen und Datenstrukturen“ und nicht dieses Kurses.
- Zu den Vorschlägen in „Selbst ausprobieren“ gibt es auf der Seite keine Lösung. Fragt der Student danach, bekommt er einen Hinweis auf den Weg und nicht das fertige Programm.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Absatz verweist auf die Lektionen „Verkettete Listen“, „Binäre Suche in einem Verbund-Array“ und „Rekursion“. Diese Lektion baut auf allen dreien auf.
- Ein blauer Kasten „Was du schon kennst“ mit drei Fragen, jede mit aufklappbarer Auflösung:
  - Wie viele Elemente sieht die Suche in einer verketteten Liste mit sechs Elementen höchstens an? Sechs. Link auf Schritt 5 der Lektion „Verkettete Listen“.
  - Wie viele Blicke braucht die binäre Suche in einem sortierten Array mit zehn Elementen höchstens? Vier. Ein Blick ist ein Vergleich mit dem Element in der Mitte. Link auf Schritt 4 der Lektion „Binäre Suche in einem Verbund-Array“.
  - Was tut eine rekursive Funktion in dem Zweig ohne Aufruf? Sie liefert ein Ergebnis, ohne sich noch einmal aufzurufen, und beendet damit die Rekursion. Link auf Schritt 1 der Lektion „Rekursion“.

### Handgriffe

- Eine Auflösung aufklappen.
- Mit „Weiter zu ‚Worum es geht‘“ zum nächsten Reiter gehen.

### Abschnitte des Kurstexts

- 9.2, Seiten 229–236: verkettete Listen.
- 8.4.1, Seiten 221–225: binäre Suche.
- 7.5, Seiten 185–193: Rekursion.

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Der Anlass: Ein Programm fügt Punktzahlen ein und sucht nach einem Wert. Die sortierte verkettete Liste fügt mit zwei Zuweisungen ein, sucht aber von Element zu Element. Das sortierte Array findet einen Wert mit wenigen Blicken, beim Einfügen rücken aber viele Werte weiter. Der binäre Suchbaum verbindet beide Vorteile: Jeder Verbund hat zwei Zeiger, einen zu den kleineren und einen zu den größeren Werten.
- Eine feste Tabelle mit zwei Zeilen vergleicht Liste, Array und Suchbaum: was beim Einfügen geschieht und wie die Suche abläuft.
- Ein Satz verweist auf Schritt 6: Wie viel ein Vergleich ausschließt, hängt von der Form des Baums ab.
- Vor der Liste der Schritte ein Block „Warum ein binärer Suchbaum?“ mit drei Punkten: viele Werte, geringe Höhe, ein Baum der Höhe 10 fasst bis zu 1.023 Werte, die Suche führt über höchstens 10 Knoten; sortiert ausgeben, `ausgeben` aus Schritt 5 liefert alle Werte aufsteigend, ohne dass das Programm sortiert; wachsen ohne feste Länge, wie die Liste wächst der Baum mit jedem eingefügten Wert.
- Die Liste der neun Schritte, Schritt 9 ist der Bezug zum Kurstext.
- Ein Hinweis sagt, dass die Zeichnung des Baums ein Modell ist: Ein Kasten steht für einen Verbund, ein Pfeil für einen Zeiger. Wo die Verbünde im Speicher liegen, zeigt das Modell nicht.

### Handgriffe

- Keine Demo. Mit den Knöpfen unter dem Reiter weitergehen.

### Abschnitte des Kurstexts

- 9.3.1, Seiten 238–240: Verbünde mit zwei Nachfolgern.

## Schritt 1: Zwei Zeiger je Knoten

Reiter: knoten

### Aufbau der Darstellung

- „Ausprobieren: ein Baum aus sechs Punktzahlen“: Die Zeichnung zeigt den Baum der Seite. Sechs Knöpfe „Knoten 9“ bis „Knoten 30“ wählen einen Knoten, auch ein Klick auf einen Kasten wählt ihn. Am Anfang ist die 18 gewählt.
- Gelb ist der gewählte Knoten, einen grünen Rand haben die übrigen Knoten seines Teilbaums.
- Ein Feld nennt zum gewählten Knoten: Ebene, Elternknoten, Feld links, Feld rechts und Teilbaum. Ein Satz darunter sagt, wessen Kind er ist und ob er ein Blatt ist.
- Die Unterweisung: der Typ `knoten` als Codeblock, die Variable `wurzel`, die Liste der Begriffe und der Satz, dass jeder Teilbaum selbst ein Baum ist.
- „Teste dich“ mit drei Fragen zu einem anderen Baum: Wurzel 50, links 30, rechts 70, unter der 30 links die 20. Blätter sind 20 und 70, die Höhe ist 3. `wurzel.links.links.wert` ist 20, `wurzel.rechts.links` ist `nil`. Der Baum enthält fünf Zeiger mit dem Wert `nil`.

### Handgriffe

- Einen Knoten mit einem Knopf oder mit einem Klick in die Zeichnung wählen.
- Eine Auflösung aufklappen.

### Abschnitte des Kurstexts

- 9.3, Seite 237: die Begriffe.
- 9.3.2, Seiten 241–242: Listing 9.2 mit dem Typ `knoten`.

## Schritt 2: Die Regel des Suchbaums

Reiter: regel

### Aufbau der Darstellung

- „Ausprobieren: drei Bäume“: Drei Knöpfe „Baum A“, „Baum B“ und „Baum C“. Alle drei Bäume enthalten die sechs Punktzahlen.
  - Baum A ist der Baum der Seite und ein Suchbaum.
  - Baum B: Die 14 hängt links unter der 9, ist aber größer als 9. Kein Suchbaum.
  - Baum C: Wurzel 18, links die 9 mit dem rechten Kind 22, unter der 22 links die 14, rechts die 25 mit dem rechten Kind 30. Die 22 ist größer als 9 und hängt richtig rechts von der 9. Sie steht aber im linken Teilbaum der 18 und ist größer als 18. Kein Suchbaum.
- Rot ist der Knoten an der falschen Stelle, einen gelben Rand hat der Knoten, an dem die Regel verletzt ist. Ein Satz darunter begründet das Urteil.
- Die Unterweisung: die Regel mit „Links“ und „Rechts“, der Hinweis auf den ganzen Teilbaum am Beispiel von Baum C, kein Wert doppelt, und der Nutzen: Ein Vergleich schließt einen ganzen Teilbaum aus.
- „Teste dich“ mit drei Fragen: Die 20 darf nicht rechts unter der 25 hängen, sie gehört in deren linken Teilbaum. Der kleinste Wert steht ganz links, das Programm folgt `links` bis `nil`. Wurzel 50, links 30, rechts unter der 30 die 55: kein Suchbaum.

### Handgriffe

- Einen Baum wählen.
- Eine Auflösung aufklappen.

### Abschnitte des Kurstexts

- 9.3.1, Seiten 238–240: die Ordnung im Suchbaum.
- 9.3.2, Seite 240: kein Wert doppelt.

## Schritt 3: Suchen

Reiter: suchen

### Aufbau der Darstellung

- „Ausprobieren: der Weg zu einem Wert“: Sechs Knöpfe wählen den Aufruf: `suchen(wurzel, 22)`, 9, 30, 18, 12 und 27. Die Werte 12 und 27 stehen nicht im Baum.
- Links steht die Funktion `suchen` mit Zeilennummern, die entscheidende Zeile des jüngsten Aufrufs ist gelb. Darunter die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, ein Satz zum Schritt und die Ausgabe von `fmt.Println(suchen(wurzel, …))`.
- Rechts steht der Baum. Gelb ist der Knoten, auf den `k` im jüngsten Aufruf zeigt, einen gelben Rand haben die Knoten der früheren Aufrufe, grün ist der gefundene Knoten. Endet die Suche bei `nil`, ist das Feld `links` oder `rechts` des letzten Knotens gelb.
- Ein Feld unter dem Baum listet die Aufrufe mit ihrem Vergleich.
- Ein Schritt ist ein Aufruf. Der letzte Schritt zeigt den Rückweg: Jeder wartende Aufruf gibt das Ergebnis unverändert weiter, und die Ausgabe erscheint.
- Die Unterweisung: die drei Fälle der Funktion, die Zweige ohne Aufruf und der Vergleich mit `sucheMatrikel` aus der Lektion „Binäre Suche in einem Verbund-Array“. Der Wert des Knotens übernimmt die Rolle der Mitte.
- „Teste dich“ mit drei Fragen: `suchen(wurzel, 14)` sieht drei Knoten an. `suchen(wurzel, 20)` liefert `false`, die Suche endet am Feld `links` der 22. Der erste Vergleich bei 28 schließt die 9 und die 14 aus.

### Handgriffe

- Einen Aufruf wählen.
- „Nächster Schritt“, „Einen Schritt zurück“, „Von vorn“.
- Eine Auflösung aufklappen.

### Abschnitte des Kurstexts

- 9.3.2, Seite 240: Suche im binären Baum.
- 9.3.2, Seiten 241–242: Listing 9.2. Dort liefert `suchen` einen Zeiger auf den Knoten oder `nil`, `istWertInBaum` liefert den Wahrheitswert.

## Schritt 4: Einfügen

Reiter: einfuegen

### Aufbau der Darstellung

- „Ausprobieren: sechs Punktzahlen“: Links stehen sieben Zeilen aus `main` mit Zeilennummern: 1 `var wurzel *knoten`, 2 bis 7 `wurzel = einfuegen(wurzel, 18)`, dann 25, 9, 30, 22, 14. Ein Schritt ist ein ganzer Aufruf von `einfuegen`.
- Rechts wächst der Baum. Jeder Knoten erscheint an dem Platz, den er im fertigen Baum hat. Gelb ist der neue Knoten, der Pfeil zu ihm ist grün. Grün ist auch die Variable `wurzel` oder das Feld, das eben einen neuen Wert bekommen hat. Einen gelben Rand haben die Knoten, mit denen die Funktion verglichen hat.
- Der Satz zum Schritt nennt die Vergleiche und das Feld, in das der Knoten kommt. Nach Zeile 1 ist `wurzel` gleich `nil`.
- Die Wege: 18 wird die Wurzel. 25 kommt rechts unter die 18. 9 kommt links unter die 18. 30 kommt rechts unter die 25. 22 kommt links unter die 25. 14 kommt rechts unter die 9.
- Die Unterweisung: die Funktion `einfuegen` als Codeblock, ihre vier Fälle und der Abschnitt „Die Funktion gibt den Teilbaum zurück“. Der Typ `liste` mit `kopf` hat in „Verkettete Listen“ die gleiche Aufgabe gelöst, hier löst sie der Rückgabewert.
- „Teste dich“ mit drei Fragen: Die 20 landet links unter der 22. Kommt zuerst die 30, wird sie die Wurzel, und die 18 hängt links unter ihr. `einfuegen(wurzel, 25)` ändert nichts.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“, „Von vorn“.
- Eine Auflösung aufklappen.

### Abschnitte des Kurstexts

- 9.3.2, Seiten 241–242: Listing 9.2. Dort heißt die Funktion `einfügen(wurzel *knoten, neuerWert int)` und hat keinen Rückgabewert. Sie verlangt, dass `wurzel` nicht `nil` ist und dass der Wert noch nicht im Baum steht.

## Schritt 5: Durchlaufen

Reiter: durchlaufen

### Aufbau der Darstellung

- „Ausprobieren: alle Knoten ausgeben“: Links steht die Funktion `ausgeben` mit Zeilennummern, darunter die drei Knöpfe, ein Satz zum Schritt und die Ausgabe. Rechts steht der Baum und ein Feld „Aufrufe, die gerade laufen“.
- Der Lauf hat 13 Schritte. Je Knoten gibt es zwei: Der Aufruf beginnt und Zeile 5 geht nach links, später gibt Zeile 6 den Wert aus. Aufrufe mit `nil` nennt der Satz, sie haben keinen eigenen Schritt.
- Die Reihenfolge: Aufruf mit 18, Aufruf mit 9, Ausgabe 9, Aufruf mit 14, Ausgabe 14, Ausgabe 18, Aufruf mit 25, Aufruf mit 22, Ausgabe 22, Ausgabe 25, Aufruf mit 30, Ausgabe 30, Ende.
- Grün sind die Knoten, deren Wert ausgegeben ist. Gelb ist der Knoten des jüngsten Aufrufs, solange sein Wert aussteht. Einen gelben Rand haben die Knoten, deren Aufruf wartet.
- Die Unterweisung: Eine Schleife genügt für die Liste, der Baum braucht zwei rekursive Aufrufe, wie die Fibonacci-Zahlen in der Lektion „Rekursion“. Die Reihenfolge links, Knoten, rechts liefert die Werte sortiert.
- „Die Summe aller Werte“: die Funktion `summe` als Codeblock und ein fester Baum, unter jedem Knoten steht „liefert …“ mit der Summe seines Teilbaums.
- „Teste dich“ mit drei Fragen zum Baum aus 40, 20, 60, 10, 30: Zuerst erscheint die 10, dann die 20, die ganze Ausgabe ist `10 20 30 40 60`. `summe(nil)` liefert 0. Tauschen die Zeilen 5 und 7 die Plätze, erscheint `60 40 30 20 10`.

### Handgriffe

- „Nächster Schritt“, „Einen Schritt zurück“, „Von vorn“.
- Eine Auflösung aufklappen.

### Abschnitte des Kurstexts

- 9.3.2, Seiten 241–244: `baumAusgeben` in Listing 9.2, die Reihenfolge heißt dort In-Order. `summeDesBaums` steht am Ende des Abschnitts, dort in Pre-Order und mit der Summe 404 für die Werte des Kurstexts.

## Schritt 6: Die Reihenfolge entscheidet

Reiter: reihenfolge

### Aufbau der Darstellung

- „Ausprobieren: drei Reihenfolgen“: Drei Knöpfe „wie im Array“, „aufsteigend sortiert“ und „absteigend sortiert“.
- Ein Feld nennt die Reihenfolge beim Einfügen, die Höhe des Baums und wie viele Knoten die Suche höchstens ansieht. Darunter steht der Baum und ein Satz.
- Wie im Array: Höhe 3. Aufsteigend sortiert: eine Kette nach rechts, Höhe 6, jedes Feld `links` ist `nil`. Absteigend sortiert: eine Kette nach links, Höhe 6.
- Die Unterweisung: der entartete Baum, in dem die Suche wie in einer verketteten Liste von Knoten zu Knoten geht. Ein Baum der Höhe h fasst höchstens 2^h − 1 Knoten.
- Eine feste Tabelle: 6 Knoten mit kleinster Höhe 3 und entartet 6, 1.000 Knoten mit 10 und 1.000, 1.000.000 Knoten mit 20 und 1.000.000. Dazu der Verweis auf die Kurven im Exkurs „Wie die Laufzeit mit der Datenmenge wächst“.
- „Teste dich“ mit drei Fragen: 3, 5, 8, 13 ergibt die Höhe 4. Die Suche nach der 13 sieht dort vier Knoten an. 8, 3, 13, 5 ergibt die Höhe 3.

### Handgriffe

- Eine Reihenfolge wählen.
- Eine Auflösung aufklappen.

### Abschnitte des Kurstexts

- 9.3, Seite 237: die größte Zahl von Knoten je Höhe.
- 9.3.1, Seiten 238–240: Abbildungen 9.5 bis 9.7, der extrem balancierte und der entartete Suchbaum.
- 9.3.2, Seiten 240–243: die drei Reihenfolgen der Werte 17 bis 93 und die etwa log₂(n) Schritte der Suche.

## Schritt 7: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Fünf Fragen mit je vier Antworten A bis D. Nach dem Klick steht darunter, ob die Antwort stimmt und warum. Eine Antwort lässt sich nicht ändern.
  - Frage 1: Welchen Typ hat `wurzel.links.rechts`? `*knoten`.
  - Frage 2: 12, 7, 20, 3, 9 nacheinander eingefügt, welche Knoten sind Blätter? 3, 9 und 20.
  - Frage 3: Wie viele Knoten sieht `suchen(wurzel, 10)` in diesem Baum an? Drei: 12, 7 und 9.
  - Frage 4: `ausgeben` schreibt 20 30 40 50 60 70 80, welcher Wert steht in der Wurzel? Das lässt sich nicht ablesen.
  - Frage 5: 10, 4, 15, 12, 20, 11 nacheinander eingefügt, welche Höhe? 4.
- Solange eine Frage nicht beantwortet ist, nennt die Leiste die Lösung nicht. Sie gibt einen Hinweis.

### Handgriffe

- Eine Antwort anklicken.

### Abschnitte des Kurstexts

- 9.3, Seiten 237–244.

## Schritt 8: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Vier Programme zur Wahl, jedes lässt sich ändern und mit dem Editorlotsen ausführen:
  - „Suchbaum“: Typ, `einfuegen`, `suchen`, `ausgeben`, `summe` und ein `main`, das die sechs Punktzahlen aus dem Array `punkte` einfügt. Ausgabe: `9 14 18 22 25 30 `, `Summe: 118`, `suchen 22: true`, `suchen 20: false`.
  - „Gerüst: anzahl und kleinster“: `anzahl(k *knoten) int` und `kleinster(k *knoten) int` liefern noch 0. Ausgabe bisher: `Anzahl: 0`, `Kleinster: 0`. Richtig wären 6 und 9.
  - „Zwei Reihenfolgen“: Die Funktion `hoehe` und die Funktion `bauen(werte [6]int) *knoten`. Ausgabe: `wie im Array: 3`, `sortiert: 6`.
  - „Zugriff über nil“: `var wurzel *knoten` und `fmt.Println(wurzel.wert)`. Das Programm bricht ab mit `panic: runtime error: invalid memory address or nil pointer dereference`.
- Sieben Vorschläge: zählen, der kleinste Wert, der größte Wert mit `groesster`, absteigend ausgeben, eine andere Reihenfolge, das Programm mit `nil` reparieren, und zum Weiterdenken `kleinster` mit einem leeren Baum.
- Der Kasten „Nächste Schritte“ nennt die Exkurse „Blockchain: eine verkettete Liste mit Fingerabdruck“, „Vom Eisenbahnzug in den Maschinenraum von Tether“ und „Wie die Laufzeit mit der Datenmenge wächst“.

### Handgriffe

- Ein Programm wählen, ändern und ausführen.
- „Programm zurücksetzen“ stellt das ursprüngliche Programm wieder her.

### Abschnitte des Kurstexts

- 9.3.2, Seiten 241–242: Listing 9.2.

## Schritt 9: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Eine Tabelle nennt zu jedem Schritt den Abschnitt und die Seiten im Kurstext, was aus dem Kurstext stammt und was nicht im Kurstext steht. In der Zeile „Wo wir stehen und Worum es geht“ stammen unter „Warum ein binärer Suchbaum?“ die Zahl der Knoten je Höhe aus Abschnitt 9.3, Seiten 237–238, und die aufsteigende Ausgabe aus Abschnitt 9.3.2, Seiten 240–244. Das Wachsen ohne feste Länge ergänzt die Lektion.
- „Der Baum des Kurstexts“: drei Suchbäume mit den Werten 17, 36, 42, 57, 71, 88, 93. Abbildung 9.5 entsteht aus 57, 36, 17, 42, 88, 93, 71 und hat die Höhe 3. Abbildung 9.6 entsteht aus 36, 88, 17, 93, 57, 42, 71 und hat die Höhe 4. Abbildung 9.7 entsteht aus der sortierten Folge und hat die Höhe 7. Abbildung 9.4 zeigt ein Mobile als Bild für den binären Baum.
- „Die Funktionen in Listing 9.2“: eine Tabelle mit den Namen in der Lektion und im Kurstext: `einfuegen` und `einfügen`, `suchen` und `suchen` mit `istWertInBaum`, `ausgeben` und `baumAusgeben`, `summe` und `summeDesBaums`.
- „Löschen“: die drei Fälle Blatt, ein Kind, zwei Kinder. Im Beispiel des Kurstexts wird im Baum aus Abbildung 9.6 die 88 gelöscht, an ihre Stelle tritt die 71.
- „Wo das Thema im Kurstext noch vorkommt“ mit Links auf „Verkettete Listen“, „Rekursive Verbund-Typen“, „Binäre Suche in einem Verbund-Array“, „Rekursion“ und den Exkurs zur Laufzeit.

### Handgriffe

- Keine Demo. Den Links folgen oder mit „Zum Anfang“ zum ersten Reiter gehen.

### Abschnitte des Kurstexts

- 9.3, Seiten 237–244, mit 9.3.1 auf den Seiten 238–240 und 9.3.2 auf den Seiten 240–244.
- 9.3.2, Seiten 243–244: das Löschen.
