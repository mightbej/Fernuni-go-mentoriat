# Die if-Anweisung in Go

Die Seite ist die neue Lektion 4 zu Kapitel 5. Sie zeigt die if-Anweisung: wie sie geschrieben wird, was der Rechner bei ihr Zeile für Zeile tut, den else-Zweig, die Kette mit `else if` und die einfache Anweisung vor der Bedingung. Schritt 1 zeigt die Form, Schritt 2 den Ablauf im Einzelschritt, Schritt 3 `else`, Schritt 4 `else if`, Schritt 5 die Anweisung vor der Bedingung, Schritt 6 fünf Fallstricke, Schritt 7 Faustregeln aus der Praxis, Schritt 8 ein Quiz mit vier Fragen, Schritt 9 vier kleine Programme zum Ausführen. Vor „Worum es geht“ steht der Reiter „Wo wir stehen“ mit dem Schaltjahr-Programm aus der Lektion „Wahrheitswerte“ und vier Fragen zum Vorwissen. Die Seite gehört zu Abschnitt 5.5.1 des Kurstexts.

Die Seite hat zwölf Reiter: Wo wir stehen, Worum es geht, die Schritte 1 bis 9 und Bezug zum Kurstext als Schritt 10. Sichtbar ist immer nur ein Reiter.

Für alle Schritte gilt:

- Eine if-Anweisung besteht aus dem Schlüsselwort `if`, einer Bedingung vom Typ `bool` und einem Block in geschweiften Klammern, dem if-Zweig. Der Block ist Pflicht, auch für eine einzige Anweisung. Die Klammer `{` steht in der Zeile der Bedingung. Runde Klammern um die Bedingung sind erlaubt, aber überflüssig.
- Go wertet die Bedingung aus, wenn das Programm die if-Anweisung erreicht. Ergibt sie `true`, läuft der if-Zweig, sonst überspringt das Programm ihn. Danach geht es hinter der schließenden Klammer weiter.
- Mit `else` führt das Programm genau einen von zwei Zweigen aus, ohne `else` höchstens einen. In einer Kette mit `else if` wertet Go die Bedingungen von oben nach unten aus. Es führt den Zweig der ersten Bedingung aus, die `true` ergibt, und wertet die übrigen Bedingungen nicht mehr aus.
- Vor der Bedingung darf eine einfache Anweisung stehen, getrennt durch ein Semikolon, zum Beispiel `if rest := zahl % 5; rest == 0 {`. Eine Variable aus dieser Anweisung gilt in der ganzen if-Anweisung, auch im else-Zweig, aber nicht dahinter. Eine Deklaration mit `var` ist dort nicht erlaubt. Der Kurstext behandelt diese Form in Abschnitt 5.5.1 nicht, er nennt nur in 5.4 die einfachen Anweisungen und zeigt in 5.5.3.2 die Init-Anweisung der for-Klausel.
- Jeder Schritt 1 bis 5 und 7 hat drei Teile: seit dem Umbau vom 2026-12-09 zuerst „Ausprobieren“ mit der Demo und einer kurzen Einleitung, dann die Unterweisung, zuletzt der blaue Kasten „Teste dich“ mit zwei Fragen und aufklappbarer Auflösung. Die Fragen nehmen andere Werte als Unterweisung und Demo. Schritt 6 Fallstricke besteht aus fünf Programmen mit Auflösung und hat keinen eigenen Kasten.
- Die Programme der Lektion verwenden keine Schleife und lesen keine Eingabe. Die Werte stehen fest im Programm.
- Auf der Seite läuft kein Go. Der Browser rechnet. Die Demos zeigen Meldungen des Compilers ohne Zeilen- und Spaltennummer.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion auf drei früheren Lektionen aufbaut. Der Student soll zuerst sein Programm aus der Lektion „Wahrheitswerte“ lesen und dann die vier Fragen beantworten.
- Unter „Dein Programm aus der Lektion „Wahrheitswerte““ ein Link auf den Reiter „Selbst ausprobieren“ dieser Lektion und das Programm im Rumpf von `main`: `jahr := 2024`, `schaltjahr := jahr%4 == 0 && jahr%100 != 0 || jahr%400 == 0`, `fmt.Println(jahr, schaltjahr)`. Es gibt `2024 true` aus.
- Ein blauer Kasten „Was du schon kennst“ mit vier Fragen, jede mit aufklappbarer Auflösung:
  - Warum kann das Programm nicht „2024 ist ein Schaltjahr.“ oder „2023 ist kein Schaltjahr.“ ausgeben? Es müsste zwischen zwei Anweisungen wählen, bisher läuft jede Anweisung der Reihe nach. Das leistet die if-Anweisung, Schritt 9 holt es nach.
  - `punkte` ist 47, welchen Wert und Typ hat `punkte >= 50`? `false` vom Typ `bool`. Link auf Schritt 2 der Lektion „Wahrheitswerte“.
  - Übersetzt Go ein Programm, das `zuschlag` in einem inneren Block deklariert und dahinter ausgibt? Nein, Meldung `undefined: zuschlag`. Link auf Schritt 3 der Lektion „Variablen“.
  - Ist `rest := zahl % 5` eine einfache Anweisung? Ja, eine kurze Variablendeklaration. Link auf Schritt 5 der Lektion „Zuweisungen in Go“.

### Handgriffe

- Die Auflösungen aufklappen und den Links folgen.
- Mit den Reitern oben oder mit „Weiter zu „Worum es geht““ zu einem anderen Reiter wechseln.
- In diesem Reiter lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 4.5.2
- 3.4
- 5.4

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text sagt: Bisher führt ein Programm jede Anweisung der Reihe nach aus. Viele Aufgaben verlangen eine Entscheidung, etwa eine Meldung nur bei einem Kontostand im Minus. Die bedingte Anweisung, in Go die if-Anweisung, führt einen Teil des Programms nur aus, wenn eine Bedingung erfüllt ist. Ob sie erfüllt ist, entscheidet sich erst zur Laufzeit. Die if-Anweisung ist eine Kontrollfluss-Anweisung.
- Vor „Wie die Lektion vorgeht“ ein Block „Warum eine if-Anweisung?“ mit zwei Punkten: mehrere Fälle unterscheiden, aus einer Punktzahl wird eine Note; Fehler vermeiden, etwa vor einer Division durch 0 den Teiler prüfen.
- Unter „Wie die Lektion vorgeht“ sagt ein Satz, dass in jedem Schritt mit Demo zuerst ausprobiert wird, danach erklärt der Text, was der Student gesehen hat, und „Teste dich“ fragt es ab. Darunter nennt eine Liste die zehn Schritte der Lektion, Schritt 10 ist der Bezug zum Kurstext, darunter Schritt 8 „Quiz“.

### Handgriffe

- Mit den Reitern oben, mit „Zurück zu „Wo wir stehen““ oder mit „Weiter zu Schritt 1“ zu einem anderen Reiter wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 5.5.1

## Schritt 1: Form

Reiter: form

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: was Go bei der Schreibweise verlangt“ mit einer kurzen Einleitung. Darin fünf Knöpfe: „wie üblich“, „ohne Block“, „{ in der nächsten Zeile“, „mit runden Klammern“, „Zahl als Bedingung“. Jedes Programm beginnt mit `alter := 16`. Darunter steht die Ausgabe `Du bist minderjährig.` oder die Meldung des Compilers: zweimal `syntax error: unexpected newline, expected { after if clause`, bei der Zahl `non-boolean condition in if statement`. Ein Kasten erklärt das Ergebnis.
- Nach der Demo unter „Die drei Teile“: Eine Liste nennt die drei Teile: Schlüsselwort `if`, Bedingung vom Typ `bool` (boolescher Ausdruck), Block als if-Zweig. Ein Codeblock zeigt `if alter < 18 {` mit `fmt.Println("Du bist minderjährig.")`.
- Eine Liste nennt drei Vorgaben: Der Block ist Pflicht. Die Klammer `{` steht in der Zeile der Bedingung, weil Go am Zeilenende ein Semikolon setzt, wie bei `func main() {`. Die Bedingung hat den Typ `bool`, eine Zahl gilt nicht als wahr oder falsch. Dazu: Runde Klammern braucht Go nicht, in Java sind sie Pflicht.
- Der Teil „Warum Go den Block verlangt“ beschreibt den Fehler aus Java und Pascal: Eine zweite eingerückte Anweisung ohne Klammern gehört nicht zum if-Zweig und läuft immer.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Übersetzt Go `if temperatur > 30 { fmt.Println("heiß") }` in einer Zeile? Ja, üblich sind aber drei Zeilen, so ordnet `gofmt` sie an. Übersetzt Go `if alter < 14 fmt.Println("Kind")`? Nein, Meldung `syntax error: unexpected name fmt, expected {`.

### Handgriffe

- Einen der fünf Knöpfe wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.1
- 3.3.2

## Schritt 2: Ablauf

Reiter: ablauf

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: Zeile für Zeile“ mit einer kurzen Einleitung. Darin drei Knöpfe für drei Programme: „alter := 16“ (Bedingung `alter < 18` ergibt `true`, Ausgabe `Du bist minderjährig.` und `Fertig.`), „alter := 18“ (Bedingung ergibt `false`, Zeile 3 übersprungen, Ausgabe `Fertig.`) und „zwei if-Anweisungen“ mit `temperatur := 25`, `if temperatur > 20` und `if temperatur > 30` (Ausgabe `warm` und `Ende`).
- Darunter das Programm mit Zeilennummern, die Knöpfe „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“, die Variablen als blaue Kästen, ein Kasten mit dem Text zum Schritt und die Ausgabe. Bei einer Bedingung zeigt ein gestrichelter Kasten „Bedingung“ ihren Wert, und hinter der Zeile steht `true` oder `false`. Die laufende Zeile ist gelb markiert, gelaufene Zeilen haben links einen grünen Strich, übersprungene Zeilen sind blass.
- Nach der Demo unter „Erst prüfen, dann ausführen“: Eine Liste nennt die zwei Schritte: erst die Bedingung mit den aktuellen Werten auswerten, dann den if-Zweig ausführen oder überspringen. In beiden Fällen geht es hinter `}` weiter. Bei zwei if-Anweisungen hintereinander wertet Go jede Bedingung für sich aus.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `konto := -20` mit `if konto < 0`, Ausgabe? `im Minus` und `Stand: -20`. `n := 12` mit zwei gleichen if-Anweisungen, die `n` halbieren, wenn `n` gerade ist? `3`, denn die zweite Bedingung rechnet mit dem neuen Wert 6.

### Handgriffe

- Ein Programm wählen: Der Lauf beginnt bei Zeile 1.
- „Nächster Schritt“, „Einen Schritt zurück“ und „Von vorn“ klicken.

### Abschnitte des Kurstexts

- 5.5.1

## Schritt 3: else

Reiter: else

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: mit und ohne else“ mit einer kurzen Einleitung. Darin die Knöpfe „mit else“ und „ohne else“, dazu − und + für `alter` von 0 bis 120 und die Knöpfe 17 und 18. Am Anfang ist `alter` 17. Darunter das Programm mit dem Wert der Bedingung hinter Zeile 2, ein Feld mit Bedingung, ausgeführten Zweigen und Ausgabe sowie ein Kasten mit der Erklärung.
- Nach der Demo unter „Der else-Zweig“: Der Text erklärt den else-Zweig mit einem Codeblock `if alter >= 18 {` … `} else {` … `}`: Bei `true` läuft der if-Zweig, bei `false` der else-Zweig. Das Programm verzweigt sich. `else` steht in der Zeile der schließenden Klammer, der Grund steht in Schritt 6.
- Der Teil „Genau ein Zweig oder höchstens ein Zweig“: mit `else` genau einer, ohne `else` höchstens einer.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `punkte := 50` mit `if punkte > 50`, Ausgabe? `nicht bestanden`. `temperatur := 12` mit `if temperatur > 20` und else, danach `fmt.Println("Ende")`? `kühl` und `Ende`.

### Handgriffe

- Mit oder ohne else wählen, `alter` mit den Knöpfen einstellen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.1

## Schritt 4: else if

Reiter: elseif

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: aus Punkten wird eine Note“ mit einer kurzen Einleitung. Darin die Knöpfe −10, −1, +1 und +10 für `punkte` von 0 bis 100, am Anfang 85. Zwei Knöpfe wählen die Reihenfolge der Bedingungen: „von oben 90, 75, 60, 50“ und „von oben 50, 60, 75, 90“. Die Noten: ab 90 Sehr gut, ab 75 Gut, ab 60 Befriedigend, ab 50 Ausreichend, sonst Nicht bestanden.
- Das Programm hat zwölf Zeilen: Zeile 1 `punkte := …`, die Bedingungen in den Zeilen 2, 4, 6 und 8, ihre Zweige in 3, 5, 7 und 9, der else-Zweig in Zeile 11. Hinter jeder Bedingung steht `true`, `false` oder „nicht geprüft“. Darunter die Ausgabe und ein Kasten mit Sätzen zur Kette.
- Nach der Demo unter „Die Kette“: Der Text erklärt den else-if-Zweig und die Kette mit drei Regeln: Reihenfolge von oben nach unten, erster Treffer, kein Treffer. Eine Kette führt höchstens einen Zweig aus, mit else-Zweig am Ende genau einen.
- Am Ende der Unterweisung: Ein Absatz sagt: In der umgekehrten Reihenfolge gibt das Programm für jede Punktzahl ab 50 „Note: Ausreichend“ aus. Die engere Bedingung muss vor der weiteren stehen. Ein weiterer Absatz nennt die switch-Anweisung der nächsten Lektion.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Welche Note gibt die Demo in der richtigen Reihenfolge für genau 75 Punkte? `Note: Gut`. `temperatur := 28` mit einer Kette `> 30`, `> 20`, `> 10`, else: Ausgabe und Zahl der ausgewerteten Bedingungen? `warm`, zwei Bedingungen.

### Handgriffe

- `punkte` mit den Knöpfen einstellen, die Reihenfolge wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.5.1

## Schritt 5: Anweisung vor der Bedingung

Reiter: init

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: wo rest gilt“ mit einer kurzen Einleitung. Darin fünf Knöpfe: „zahl := 17“ (Ausgabe `17 lässt den Rest 2`), „zahl := 20“ (Ausgabe `20 ist durch 5 teilbar`), „rest nach der if-Anweisung“ (Meldung `undefined: rest`), „var statt :=“ (Meldung `syntax error: var declaration not allowed in if initializer`), „rest vor der if-Anweisung“ (eigene Zeile `rest := zahl % 5` vor `if rest == 0 {`, Ausgabe `17 lässt den Rest 2` und `2`). Darunter das Programm mit gelb markierten Zeilen, die Ausgabe oder Meldung und ein Kasten mit der Erklärung.
- Nach der Demo unter „Eine Variable für die Bedingung“: Ein Codeblock zeigt `if rest := zahl % 5; rest == 0 {` mit if-Zweig `fmt.Println(zahl, "ist durch 5 teilbar")` und else-Zweig `fmt.Println(zahl, "lässt den Rest", rest)`.
- Der Text sagt: Go führt zuerst die einfache Anweisung aus, dann wertet es die Bedingung aus. Erlaubt ist nur eine einfache Anweisung, `var` nicht. Link auf Schritt 5 der Lektion „Zuweisungen in Go“.
- Der Teil „Wo die Variable gilt“: in der Bedingung, im if-Zweig und in allen else-if- und else-Zweigen, aber nicht hinter der letzten schließenden Klammer.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: `if d := 30 - 12; d > 15 {` mit else, Ausgabe? `weit 18`. `x := 3`, `if x++; x > 3 {` mit `fmt.Println("größer", x)`, danach `fmt.Println(x)`? `größer 4` und `4`.

### Handgriffe

- Einen der fünf Knöpfe wählen. Ein Eingabefeld gibt es nicht.

### Abschnitte des Kurstexts

- 5.4
- 5.5.3.2

## Schritt 6: Fallstricke

Reiter: fallstricke

### Aufbau der Darstellung

- Fünf Kästen mit je einem kurzen Programm. Die Zeilen stehen im Rumpf von `main`. Unter jedem Programm steht eine aufklappbare „Auflösung“.
- „else in einer neuen Zeile“: `}` allein in Zeile 4, `else {` in Zeile 5. Meldung `syntax error: unexpected keyword else, expected }`. Go setzt hinter `}` am Zeilenende ein Semikolon, die if-Anweisung ist damit zu Ende. Link auf Schritt 2 der Lektion „Das erste eigene Programm“.
- „Zuweisen statt vergleichen“: `if stunde = 12 {`. Meldung `syntax error: cannot use assignment stunde = 12 as value`. Richtig ist `==`.
- „Ein Vergleich mit zwei Grenzen“: `if alter >= 18 && < 65 {`. Erste von drei Meldungen `syntax error: unexpected <, expected expression`. Richtig ist `alter >= 18 && alter < 65`.
- „Eine zweite Variable mit gleichem Namen“: `preis := 100`, im if-Zweig `preis := preis - 10`. Go übersetzt, Ausgabe `im if: 90` und `danach: 100`. Die innere Variable verdeckt die äußere. Mit `=` statt `:=` gibt das Programm zweimal 90 aus.
- „Eine Variable aus dem if-Zweig“: `ergebnis := "bestanden"` im if-Zweig, `fmt.Println(ergebnis)` dahinter. Meldungen `declared and not used: ergebnis` und `undefined: ergebnis`. Abhilfe: vor der if-Anweisung deklarieren, im if-Zweig zuweisen.

### Handgriffe

- Die Auflösungen aufklappen. In diesem Schritt lässt sich nichts einstellen.
- Fragt der Student nach einem Programm, dessen Auflösung er noch nicht aufgeklappt hat, bekommt er einen Hinweis auf den Weg und nicht gleich die Ausgabe.

### Abschnitte des Kurstexts

- 5.5.1
- 3.3.2
- 3.4
- 5.1.5

## Schritt 7: Aus der Praxis

Reiter: praxis

### Aufbau der Darstellung

- Zuerst, gleich unter der Überschrift des Schritts, „Ausprobieren: welche Schreibweise?“ mit einer kurzen Einleitung. Darin fünf Knöpfe für Aufgaben und darunter Knöpfe für die Möglichkeiten. Die Möglichkeiten zeigen nur den Anfang der if-Anweisung:
  - „Einen Wahrheitswert prüfen“: `if schaltjahr == true {` (möglich, aber umständlich), `if schaltjahr {` (empfohlen), `if !schaltjahr {` (empfohlen für das Gegenteil).
  - „Eine lange Bedingung“: die Schaltjahr-Bedingung direkt hinter `if` (möglich), mit der Variable `schaltjahr` davor (empfohlen).
  - „Zwei Bedingungen zugleich“: verschachteltes `if alter >= 18 {` und `if hatAusweis {` (möglich, aber verschachtelt), `if alter >= 18 && hatAusweis {` (empfohlen).
  - „Noten vergeben“: erst `punkte >= 50`, dann `punkte >= 90` (falsch, der Zweig für 90 läuft nie), umgekehrt (empfohlen).
  - „Ein Wert nur für die Entscheidung“: `rest := zahl % 3` vor `if rest == 0 {` (möglich), `if rest := zahl % 3; rest == 0 {` (empfohlen, wenn ein Zweig rest braucht), `if zahl%3 == 0 {` (auch gut).
- Darunter stehen „Übersetzt Go: ja“, die Einschätzung und eine Erklärung. Go übersetzt alle Möglichkeiten, wenn ein Block folgt. Die Einschätzung ist eine Faustregel der Seite, keine Meldung von Go.
- Nach der Demo unter „Faustregeln“: Eine Liste nennt fünf Faustregeln: Die Ausnahme steht vor der Regel; eine boolesche Variable braucht keinen Vergleich, für das Gegenteil `!`; eine lange Bedingung bekommt einen Namen; kein if im if, wenn `&&` genügt; ein Wert nur für die Entscheidung gehört vor die Bedingung, wird er danach gebraucht, vor die if-Anweisung.
- Am Ende des Schritts steht der blaue Kasten „Teste dich“ mit zwei Fragen: Wie schreibt man `if fertig == false {`? `if !fertig {`. Welche Bedingung steht oben, wenn ab 38 Grad „Fieber“ und ab 39 Grad „hohes Fieber“ ausgegeben werden soll? `temperatur >= 39`.

### Handgriffe

- Eine Aufgabe wählen, dann eine Möglichkeit.

### Abschnitte des Kurstexts

- 5.5.1
- 4.5

## Schritt 8: Quiz

Reiter: quiz

### Aufbau der Darstellung

- Ein Satz sagt: Nach dem Klick auf eine Antwort steht darunter, ob sie stimmt und warum.
- Vier Fragen mit je vier Antworten als Knöpfe A bis D:
  - Frage 1: `x := 7`, Kette `if x > 5` → A, `else if x > 3` → B, else → C. A) A, richtig, B) A und B, C) B, D) C.
  - Frage 2: `x` ist ein `int` mit dem Wert 3. Welche Zeile übersetzt Go? A) `if x {`, B) `if x > 0 {`, richtig, C) `if x = 0 {`, D) `if x > 0 fmt.Println(x)`.
  - Frage 3: `n := 1`, im if-Zweig `n := n * 5` und `fmt.Println(n)`, dahinter `fmt.Println(n)`. A) 5 und dann 1, richtig, B) 5 und dann 5, C) 1 und dann 1, D) Go übersetzt das Programm nicht.
  - Frage 4: Wo gilt `r` in `if r := 10 % 4; r > 2 {` mit else-Zweig? A) nur in der Bedingung, B) nur im if-Zweig, C) in der Bedingung, im if-Zweig und im else-Zweig, richtig, D) bis zum Ende von main.
- Nach dem Klick wird die richtige Antwort grün, eine falsch gewählte rot. Darunter steht die Begründung. Eine Antwort lässt sich nicht ändern, bis die Seite neu geladen wird.

### Handgriffe

- Eine Antwort anklicken.
- Fragt der Student nach einer Frage, die er noch nicht beantwortet hat, bekommt er einen Hinweis auf den Weg und nicht die Lösung.

### Abschnitte des Kurstexts

- 5.5.1

## Schritt 9: Selbst ausprobieren

Reiter: ausprobieren

### Aufbau der Darstellung

- Der Teil „Das Schaltjahr in Worten“ sagt: Das Programm „Schaltjahr in Worten“ greift das Programm aus der Lektion „Wahrheitswerte“ auf und wählt mit einer if-Anweisung den passenden Satz. Die Regel: durch 4 teilbar, aber nicht durch 100; durch 400 teilbar trotzdem. Die drei übrigen Programme werden kurz beschrieben.
- Vier Vorschläge: in „Schaltjahr in Worten“ 1900, 2000 und 2023 einsetzen; „Falsche Reihenfolge“ mit 2023, 2024, 1900 und 2000 ausführen (nur 1900 ergibt eine falsche Antwort, weil `jahr%4 == 0` oben steht); „Antwort in einer Variable“ reparieren, indem `text` vor der if-Anweisung deklariert wird, etwa `text := "kein Schaltjahr"` und im if-Zweig `text = "ein Schaltjahr"`; in „Schaltjahr in Worten“ die Deklaration in die if-Anweisung ziehen: `if schaltjahr := …; schaltjahr {`.
- Ein Kasten mit vier Programmen zur Auswahl:
  - „Schaltjahr in Worten“: `jahr := 2024`, die Variable `schaltjahr` wie in der Lektion „Wahrheitswerte“, `if schaltjahr {` mit `fmt.Println(jahr, "ist ein Schaltjahr.")`, sonst `fmt.Println(jahr, "ist kein Schaltjahr.")`. Ausgabe `2024 ist ein Schaltjahr.`
  - „Schaltjahr als Kette“: `jahr := 1900`, Kette mit `jahr%400 == 0`, `jahr%100 == 0`, `jahr%4 == 0` und else, jeder Zweig gibt den Satz aus. Ausgabe `1900 ist kein Schaltjahr.`
  - „Falsche Reihenfolge“: dieselbe Kette mit 4, 100, 400. Ausgabe `1900 ist ein Schaltjahr.`, das ist falsch.
  - „Antwort in einer Variable“: `jahr := 2023`, in beiden Zweigen `text := …`, dahinter `fmt.Println(jahr, "ist", text)`. Go übersetzt das Programm nicht: `declared and not used: text` in Zeile 8 und Zeile 10, `undefined: text` in Zeile 12.
- Im Editorlotsen lässt sich das Programm ändern und ausführen. Auf GitHub Pages zeigt der Kasten das Programm und die festgehaltene Ausgabe, dazu die Knöpfe „Diese Lektion im Editorlotsen öffnen“ und „Dieses Programm kopieren“.
- Unter „Nächste Schritte“ stehen: die nächste Lektion „Die switch-Anweisung“ und das Quiz „if-Anweisungen“.

### Handgriffe

- Ein Programm wählen, im Editorlotsen ändern und ausführen.
- Den Links unter „Nächste Schritte“ folgen.

### Abschnitte des Kurstexts

- 5.5.1

## Schritt 10: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Ein Satz sagt, dass die Lektion Abschnitt 5.5.1 folgt und den Ablauf im Einzelschritt, die Anweisung vor der Bedingung, Fallstricke und Faustregeln ergänzt.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Wo wir stehen und Worum es geht: 4.5.2, Seiten 96–98; 3.4, Seite 39; 5.4, Seite 129; 5.5.1, Seite 129. Die Gründe unter „Warum eine if-Anweisung?“ ergänzt die Lektion.
  - 1 Form: 5.5.1, Seite 131, Aufbau; Seite 132, Sprachvergleiche 5.9 und 5.10; 3.3.2, Seiten 27–29, Semikolon am Zeilenende; Fußnote 10 auf Seite 28 nennt `gofmt`. Neu ist nur, dass `gofmt` die einzeilige if-Anweisung auf drei Zeilen verteilt.
  - 2 Ablauf: 5.5.1, Seiten 129 und 131.
  - 3 else: 5.5.1, Seiten 131–132.
  - 4 else if: 5.5.1, Seiten 131–132; Listing 5.2 auf Seite 130 mit dem Jahr 1700.
  - 5 Anweisung vor der Bedingung: 5.4, Seite 129; 5.5.3.2, Seiten 142–146. Die Form selbst steht nicht im Kurstext.
  - 6 Fallstricke: 5.5.1, Seite 131; 3.3.2, Seiten 27–29; 3.4, Seite 39; 5.1.5, Seiten 122–123. Das Verdecken einer Variable ergänzt die Lektion.
  - 7 Aus der Praxis: 4.5, Seiten 93–98. Die Faustregeln und die Demo ergänzt die Lektion.
  - 8 Quiz: eigene Beispiele. 9 Selbst ausprobieren: Schaltjahrregel und Reihenfolge aus Listing 5.2, Seite 130, ohne Eingabe.
- Unter „Wo das Thema im Kurstext noch vorkommt“: 2.1, Seiten 5–8, `IF b THEN`; 2.5, Seiten 13–14, Flussdiagramm und Struktogramm; 5.5.1, Seiten 130–131, Listing 5.2 mit `fmt.Scan` und Exkurs 5.8; 5.5.2, Seiten 133–137, switch; 5.5.3.2, Seiten 142–146, for-Klausel.

### Handgriffe

- Den Links folgen. In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.1
- 2.5
- 3.3.2
- 3.4
- 4.5
- 4.5.2
- 5.1.5
- 5.4
- 5.5.1
- 5.5.2
- 5.5.3.2
