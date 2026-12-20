# Vom Eisenbahnzug in den Maschinenraum von Tether

Die Seite ist der Exkurs zum Abschluss des Kurses, für Studenten im ersten Semester. Sie führt vom Exkurs „Blockchain: eine verkettete Liste mit Fingerabdruck“ zu Bitcoin, Ethereum und dem digitalen Dollar USDT von Tether. Der Student liest fünf Zeilen aus dem Programm von USDT neben ihrem Gegenstück in Go und erkennt darin Begriffe aus dem Kurs wieder, bis zur Sperrliste. Am Ende steht die Frage, wer die Kontrolle über digitales Geld hat, mit dem digitalen Euro als Vergleich.

Die Seite hat sechs Reiter. Sichtbar ist immer nur ein Schritt.

Für alle Schritte gilt:

- Nichts auf dieser Seite steht im Kurstext. Die Seite ist ein Exkurs des Mentors. Sie verwendet Begriffe aus dem Kurs: vorzeichenlose Typen aus Kapitel 4, `if` aus Kapitel 5, Funktionen aus Kapitel 7, Verbünde und Zeiger auf Verbünde aus Kapitel 8 und verkettete Listen aus Kapitel 9.
- Die Seite erklärt jedes Fachwort einfach. Ein Smart Contract ist ein Programm, das in einer Blockchain liegt und von jedem Rechner im Netz gleich ausgeführt wird. Die Seite sagt dafür „Programm“. Ein Stablecoin ist ein digitaler Dollar, der immer einen US-Dollar wert sein soll.
- Das Programm von USDT auf Ethereum ist in Solidity geschrieben. Es liegt unter der Adresse `0xdAC17F958D2ee523a2206206994597C13D831ec7`. Das ist die Adresse des Programms, nicht die seines Eigentümers.
- Eigentümer des Programms ist Tether. Im Programm steht er in der Variable `owner`. Etherscan zeigt ihren Wert unter dem Reiter „Read Contract“. Am 14.10.2026 stand dort die Adresse `0xc6cde7c39eb2f0f0095f41570af89efc2c1ea828`. Das ist ein weiteres Programm, das einen Aufruf erst ausführt, wenn drei von sechs Schlüsselinhabern zugestimmt haben. Wer die sechs sind, steht nicht in der Blockchain. Die Seite selbst nennt diese Einzelheiten nicht.
- Die Seite beschreibt Technik und Regeln. Sie gibt keinen Rat, Kryptowährungen zu kaufen oder zu verkaufen.
- Die Zahlen und Tatsachen zu Markt, Sperren und digitalem Euro haben den Stand 20.12.2026. Die Zeilen aus dem Programm von USDT wurden am 20.12.2026 abgerufen. Die Quellen stehen in Schritt 4 unter „Was über den Kurstext hinausgeht“, mit Links.
- Die Zahlen zu den Sperren sind eigene Angaben von Tether. Eine unabhängige Prüfung ist nicht bekannt. So steht es auch auf der Seite.
- Hinter Schritt 1 und Schritt 2 steht ein blauer Kasten „Teste dich“ mit Fragen und je einer aufklappbaren „Auflösung“. Schritt 3 hat keine Auflösung.
- Auf der Seite läuft kein Solidity und kein Go.
- Welche Aufgaben die Klausur stellt, ist nicht bekannt. Verbindlich sind der Kurstext und Moodle der FernUniversität. Der Inhalt dieser Seite gehört nicht zum Stoff des Kurstexts.

## Wo wir stehen

Reiter: stand

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit einem blauen Kasten „Was du schon kennst“. Er stellt drei Fragen zum Exkurs zur Blockchain, jede mit einer aufklappbaren „Auflösung“. Jede Auflösung nennt den Schritt im Exkurs zur Blockchain, der die Antwort zeigt.
- Frage 1: Jemand ändert den Eintrag in einem alten Block. Woran fällt das auf? Antwort: am Block danach. Jeder Block trägt in `vorgängerHash` den Fingerabdruck seines Vorgängers. Nach der Änderung hat der alte Block einen anderen Fingerabdruck, und die zwei Zahlen passen nicht mehr zusammen.
- Frage 2: Was prüft die Funktion `überweisen`, bevor sie bucht? Antwort: ob der Absender gesperrt ist, `if von.gesperrt`, und ob sein Guthaben für den Betrag reicht, `if betrag > von.guthaben`. Erst danach bucht sie und hängt einen Block an.
- Frage 3: Wer darf im Modell ein Konto sperren, und wo steht die Sperre? Antwort: nur der Herausgeber, also die Stelle, die die Coins ausgegeben hat. Die Sperre steht als eigener Block in der Kette, jeder kann sie sehen.

### Handgriffe

- Eine „Auflösung“ aufklappen.
- Mit den Reitern oben oder mit „Weiter zu ‚Worum es geht‘“ zu einem anderen Schritt wechseln.

### Abschnitte des Kurstexts

Die Fragen beziehen sich auf den Exkurs zur Blockchain, der über den Kurstext hinausgeht.

## Worum es geht

Reiter: worum

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Der Text spannt den Bogen: Güterzug aus Abschnitt 9.2 des Kurstexts, verkettete Liste, Blockchain als Kassenbuch auf vielen Rechnern, und jetzt ein echtes Programm, das so ein Kassenbuch führt. Das ist der Maschinenraum im Titel.
- Eine Liste nennt, was der Student aus dem Kurs braucht: Typen, Bedingungen, Funktionen, Verbünde und Zeiger auf Verbünde, verkettete Listen.
- Unter „Die Schritte“ steht je ein Satz zu den drei Schritten, dazu Schritt 4, Bezug zum Kurstext. Darunter steht, dass hinter Schritt 1 und 2 „Teste dich“ steht und Schritt 3 mit zwei Fragen zum Diskutieren ohne Auflösung endet.
- Ein gelber Kasten sagt, dass nichts davon im Kurstext steht und dass die Seite keinen Rat zum Kaufen gibt.

### Handgriffe

- Mit den Reitern oben oder mit „Weiter zu Schritt 1“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 9.2

## Schritt 1: Bitcoin, Ethereum und Tether

Reiter: netze

### Aufbau der Darstellung

- Zu sehen ist Text mit drei Überschriften, zwei Zahlenkacheln und am Ende der Kasten „Teste dich“. Eine Demo gibt es hier nicht.
- Bitcoin: digitales Geld ohne Bank, seit 2009, das Kassenbuch ist eine Blockchain wie im Exkurs zur Blockchain.
- Ethereum: eine zweite Blockchain, seit 2015. In ihren Blöcken stehen auch Programme. Jeder Rechner führt sie aus und kommt zum gleichen Ergebnis. Ein solches Programm heißt Smart Contract, wörtlich „kluger Vertrag“. Es legt Regeln fest wie ein Vertrag und setzt sie selbst durch.
- Tether und USDT: Tether gibt den digitalen Dollar USDT heraus. Er hat keine eigene Blockchain, er ist ein Programm auf Ethereum und anderen Blockchains. Das Programm führt das Kassenbuch, wer wie viele USDT hat. Es ist das Gegenstück zu den Konten und zur Funktion `überweisen` aus dem Exkurs zur Blockchain.
- Zwei Zahlen, Stand 20.12.2026, laut DefiLlama: Wert aller USDT 170 Mrd. US-Dollar, rund 61 Prozent aller Stablecoins, die zusammen rund 278 Mrd. US-Dollar wert sind.
- In der EU hat Tether für USDT keine Zulassung nach den Regeln für Kryptowerte, kurz MiCA. Große Börsen haben den Handel damit für Kunden in der EU eingestellt oder eingeschränkt. In Deutschland wacht die BaFin über solche Geschäfte.
- „Teste dich“ stellt drei Fragen:
  - Was steht in den Blöcken von Ethereum, das in den Blöcken von Bitcoin nicht steht? Antwort: Programme, die jeder Rechner im Netz ausführt.
  - Warum führt jeder Rechner im Netz von Ethereum eine Überweisung von USDT aus und nicht Tether? Antwort: USDT ist ein Programm auf Ethereum; jeder Rechner führt die Programme aus den Blöcken aus und kommt zum gleichen Ergebnis.
  - USDT wächst um 30 Milliarden US-Dollar, die anderen Stablecoins bleiben gleich: Wie groß ist der Anteil? Antwort: 108 Milliarden für die anderen, 200 : 308 ≈ 0,65, also rund 65 Prozent.

### Handgriffe

- Eine „Auflösung“ aufklappen.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

Der Schritt geht über den Kurstext hinaus.

## Schritt 2: Das Programm von USDT lesen

Reiter: lesen

### Aufbau der Darstellung

- Der Schritt beginnt mit „Ausprobieren: Solidity neben Go“. Der Text: Der Programmtext von USDT ist öffentlich, in der Sprache Solidity. Solidity sieht anders aus als Go, kennt aber die gleichen Begriffe. Der Student wählt eine Zeile, liest zuerst die linke Seite und sagt voraus, was die Zeile tut.
- Die Demo: fünf Knöpfe, „Guthaben“, „Sperrliste“, „Konto sperren“, „Absender prüfen“ und „Nur der Eigentümer“. Links steht die Zeile aus dem Programm in Solidity, wörtlich. Rechts steht ungefähr das Gleiche in Go. Darunter steht klein, dass die Zeilen ein wörtlicher Auszug aus dem Programmtext von USDT auf Etherscan sind, abgerufen am 14.10.2026. Dort nennt sie auch die Zeilen im Programmtext: Guthaben 103, Sperrliste 275, Konto sperren 277 bis 280, Absender prüfen 337, Nur der Eigentümer 55 bis 58. Darunter erklärt ein Kasten die Zeile.
- `mapping` ordnet jedem Konto, in Solidity `address`, einen Wert zu. In Go gibt es dafür `map`, das im Kurs nicht vorkommt. Die Seite zeigt in Go ein Feld im Verbund `konto`.
- `uint` in Solidity ist eine vorzeichenlose Ganzzahl mit 256 Bit.
- `require` heißt „verlange“: Ist die Bedingung falsch, bricht der Aufruf ab, und nichts wird geändert. `msg.sender` ist das Konto, das die Funktion aufruft. `onlyOwner` heißt: Nur der Eigentümer, Tether, darf die Funktion aufrufen. `_;` steht für den Rumpf der Funktion.
- Unter „Was du gefunden hast“ stehen vier Punkte: Sperrliste, Eigentümer, Prüfung beim Überweisen, und die Funktion `destroyBlackFunds`, die das Guthaben eines gesperrten Kontos auf 0 setzt. Das sind die gleichen Regeln wie im Exkurs zur Blockchain, Schritt 4.
- Das Programm von USDT prüft beim Überweisen nur, ob der Absender gesperrt ist. Ein gesperrtes Konto kann weiter USDT empfangen.
- Unter „So findest du den Programmtext selbst“ stehen drei Schritte: die Seite von USDT bei Etherscan öffnen, den Reiter „Contract“ lesen, mit Strg+F nach `isBlackListed` suchen. Etherscan ist eine Website, die anzeigt, was in der Blockchain Ethereum steht. „Source Code Verified“ heißt: Etherscan hat den Text selbst übersetzt und mit dem Programm in der Blockchain verglichen, es ist wirklich der Text des laufenden Programms.
- „Teste dich“ stellt drei Fragen:
  - Der größte Wert eines Guthabens im Typ `uint` mit 256 Bit. Antwort: 2^256 − 1. Ein vorzeichenloser Typ mit n Bit reicht von 0 bis 2^n − 1, Abschnitt 4.3.4.
  - Jemand schreibt den Parameter von `sperren` ohne Stern, `betroffen konto`. Ist `alice` nach `sperren(alice)` gesperrt? Antwort: nein, `alice.gesperrt` bleibt `false`. Die Funktion bekommt eine Kopie des Verbunds und setzt das Feld nur in ihrer Kopie. Mit dem Zeiger und dem Aufruf `sperren(&alice)` ändert sie das Konto selbst.
  - Wer kann nach den fünf Zeilen eine Zahlung in USDT verhindern? Antwort: Tether, als Eigentümer des Programms. Die Blockchain Ethereum gehört niemandem allein, das Programm von USDT schon.

### Handgriffe

- Eine der fünf Zeilen wählen.
- Den Link zu Etherscan öffnen.
- Eine „Auflösung“ aufklappen.

### Abschnitte des Kurstexts

- 4.3.4
- 4.3.6
- 4.5.2
- 5.5.1
- 7.1
- 7.4.1
- 8.2.7

## Schritt 3: Wer hat die Kontrolle?

Reiter: kontrolle

### Aufbau der Darstellung

- Der Schritt nennt, was über die Sperrliste bekannt ist, und stellt am Ende zwei Fragen zum Diskutieren.
- Unter „Die Sperrliste wird benutzt“: Tether hat am 14.12.2026 eigene Zahlen veröffentlicht, eine unabhängige Prüfung ist nicht bekannt. Tether gibt an, USDT im Wert von mehr als 7,2 Milliarden US-Dollar gesperrt zu haben. Tether arbeitet nach eigenen Angaben mit mehr als 375 Behörden in 76 Ländern zusammen. Tether nennt mehr als 10.100 gesperrte Konten, davon mehr als 3.800 in den zwölf Monaten davor. Rund 1,2 Milliarden US-Dollar gingen nach Angaben von Tether an die Eigentümer und an Behörden zurück.
- Unter „Der Staat greift über Tether zu“: Ein Staat kann das Programm nicht ändern, aber Tether verpflichten. Die USA haben im Juli 2025 den GENIUS Act beschlossen. Ab dem 18. Januar 2027 muss, wer dort digitale Dollar herausgibt, technisch in der Lage sein, sie auf rechtmäßige Anordnung zu sperren oder zu vernichten. Auch ein Herausgeber im Ausland wie Tether muss das können, wenn Börsen in den USA seine Coins anbieten sollen. Zwei Seiten: Schutz vor gestohlenem Geld, Macht einer einzigen Stelle.
- Unter „Und der digitale Euro?“ fünf Punkte, Stand Dezember 2026: Das Europäische Parlament und der Rat der EU haben sich im Dezember 2026 politisch auf die Verordnung geeinigt, die förmlichen Abstimmungen stehen aus. Einen Termin gibt es nicht, der EZB-Rat entscheidet erst, wenn die Verordnung in Kraft ist. Der digitale Euro soll nicht auf einer Blockchain laufen, die Zentralbanken des Euroraums wickeln die Zahlungen auf einer zentralen Plattform ab. Er soll kein programmiertes Geld sein. Die Banken würden ihre Kunden prüfen wie bei einem Girokonto heute, zum Beispiel wegen der Regeln gegen Geldwäsche. Die Zentralbanken sollen eine Zahlung keiner Person zuordnen können.
- Unter „Zum Diskutieren“ stehen zwei offene Fragen ohne Auflösung: Wer entscheidet beim digitalen Euro über eine Sperre? Regeln im Programmtext oder im Gesetz, was ist dir lieber? Die Seite bezieht keine Stellung, auf beide Fragen gibt es Argumente in beide Richtungen. Wer danach fragt, bekommt Argumente für beide Seiten und keine Entscheidung.
- Unter „Was du jetzt kannst“: Wer imperative Programme lesen kann, kann nachprüfen, welche Regeln in digitalem Geld stecken und wer sie ändern darf.
- Am Ende des Schritts steht „Nächste Schritte“:
  - Zurück zum Programm: Sperren und Überweisen baust du in der Lektion „Vertiefung: Blockchain in Go“ selbst in Go nach.

### Handgriffe

- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

Der Schritt geht über den Kurstext hinaus.

## Schritt 4: Bezug zum Kurstext

Reiter: kurstext

### Aufbau der Darstellung

- Zu sehen ist eine Karte mit Text. Eine Demo gibt es hier nicht.
- Eine Tabelle hat je Schritt eine Zeile. Die Spalten: Schritt, Abschnitt im Kurstext mit gedruckten Seiten, was aus dem Kurstext stammt, was nicht im Kurstext steht.
  - Worum es geht, 9.2, Seite 229: Der Güterzug und die verkettete Liste stammen aus dem Kurstext. Unter „Was du dafür aus dem Kurs brauchst“ stehen Begriffe aus den Kapiteln 4, 5, 7, 8 und 9. Die Blockchain als Kassenbuch auf vielen Rechnern steht nicht im Kurstext. Sie stammt aus dem Exkurs „Blockchain: eine verkettete Liste mit Fingerabdruck“.
  - 1 Bitcoin, Ethereum und Tether, kein Abschnitt: Aus dem Kurstext stammt nichts. Bitcoin, Ethereum, Smart Contracts, Stablecoins und USDT stehen nicht im Kurstext, ebenso die Zahlen und die Regeln der EU. Die Quellen stehen unter „Was über den Kurstext hinausgeht“.
  - 2 Das Programm von USDT lesen, 4.3.4, Seite 63; 4.5, Seite 93; 4.5.2, Seiten 96–98; 5.5.1, Seiten 129–132; 7.1, Seiten 163–165; 8.2, Seiten 199–200; 8.2.4, Seiten 205–206: Hinweis 8.2; 8.2.7, Seiten 210–211: Aus dem Kurstext stammen alle Bausteine der Zeilen in Go und ihrer Erklärung: der Verbund-Typ konto, die Typen uint64 und bool, if mit return, das logische NICHT !, der Vergleich != und eine Funktion mit einem Zeiger auf einen Verbund als Parameter. In Abschnitt 4.3.4 steht auch der Wertebereich eines vorzeichenlosen Typs mit n Bit: 0 bis 2^n − 1. Für uint in Solidity ist n = 256. Solidity, Etherscan und das Programm von USDT stehen nicht im Kurstext. Die Zeilen in Go sind ein eigenes Gegenstück im Stil des Exkurses zur Blockchain. mapping ordnet in Solidity jedem Konto einen Wert zu. Go kennt dafür map, das im Kurs nicht vorkommt.
  - 3 Wer hat die Kontrolle?, kein Abschnitt: Aus dem Kurstext stammt nichts. Die Zahlen zu den Sperren, der GENIUS Act und der digitale Euro stehen nicht im Kurstext. Die Quellen stehen unter „Was über den Kurstext hinausgeht“.
- Unter der Tabelle steht: Die Fragen in „Wo wir stehen“ und „Teste dich“ sind eigene Beispiele.
- Unter „Wo das Thema im Kurstext noch vorkommt“ stehen diese Abschnitte:
  - Abschnitt 2.1, Seiten 5–8, bedingte Anweisung: Ohne Go wird gezeigt, wie IF eine Anweisung nur unter einer Bedingung ausführt. Genauso prüft das Programm von USDT mit require, ob ein Konto gesperrt ist. Lektion: Imperative Programmierung, Schritt 3.
  - Abschnitt 2.2, Seiten 8–10, Datenverbund: Ohne Go wird das Beispiel einer Person mit Vorname, Nachname, Adresse und Telefonnummer gezeigt. Ein Konto mit Name, Guthaben und Sperre ist ein solcher Verbund. Lektion: Variablen, Typen und Speicher, Schritt 3.
  - Abschnitt 2.6, Seiten 15–17, Unterprogramme und Funktionen: Aufruf, Parameter und Rückgabe ohne Go. Lektion: Unterprogramme und Funktionen, Schritt 3.
  - Abschnitt 3.4, Seiten 37–41, Funktionen in einem Go-Programm: Parameter, Rückgabewert und return an Listing 3.3. Eine Lektion zu diesem Abschnitt gibt es nicht. Die Lektion Fehlersuche: drei Go-Programme mit mehreren Fehlern übt sie in Schritt 1.
  - Abschnitt 4.3.6, Seiten 66–68, Hinweis 4.7: Im Hinweis wird davor gewarnt, einen vorzeichenlosen Typ für Werte zu nehmen, die nur positiv sein sollen. Ergibt eine Rechnung doch eine negative Zahl, springt der Wert unbemerkt an das obere Ende des Wertebereichs. Das Programm von USDT nimmt für Guthaben trotzdem uint. Lektionen: Blockchain: eine verkettete Liste mit Fingerabdruck, Schritt 3, und Zahlenkreis, Schritt 3.
  - Abschnitt 4.3.8, Seiten 78–84, Überlauf: Ein Programm, das Geld verwaltet, muss vor jeder Rechnung prüfen, ob das Ergebnis in den Typ passt. Lektion: Überlauf bei Ganzzahlen in Go, Schritt 5.
  - Kapitel 6, Seiten 151–154, Arrays: In der Lektion Vertiefung: Blockchain in Go, Schritt 5, stehen die Konten in einem Array [3]konto. Das Programm von USDT ordnet jedem Konto mit mapping ein Guthaben zu. Lektion zu Arrays: Arrays in Go.
  - Abschnitte 7.3 und 7.4.1, Seiten 171–172 und 178–180, Zeiger als Parameter: Die Funktion sperren bekommt einen Zeiger auf das Konto. So ändert sie das Konto selbst und keine Kopie. Lektionen: Zeiger in Go, Schritt 3, und Zeiger auf Verbünde, Schritt 2.
  - Abschnitt 9.2, Seiten 229–236, verkettete Listen: Aus der Liste wird in zwei Lektionen eine Blockchain: Blockchain: eine verkettete Liste mit Fingerabdruck und Vertiefung: Blockchain in Go. Wer ein Konto sperren darf, steht in der Vertiefung in Schritt 6. Die Liste selbst wird in der Lektion Verkettete Listen in Go gezeigt.
- Unter „Was über den Kurstext hinausgeht“ steht:
  - Bitcoin, Ethereum und Smart Contracts, Schritt 1: Blockchains und Programme auf einer Blockchain kommen im Kurs nicht vor.
  - USDT und Stablecoins, Schritt 1: Die Zahlen haben den Stand vom 20.12.2026. Sie stammen von DefiLlama: USDT 170,0 Milliarden US-Dollar, alle Stablecoins zusammen 277,5 Milliarden.
  - Regeln in der EU, Schritt 1: Quellen sind die ESMA zu den Regeln für Kryptowerte (MiCA) und § 3 Kryptomärkteaufsichtsgesetz.
  - Solidity und Etherscan, Schritt 2: Die Sprache Solidity und die Website Etherscan kommen im Kurs nicht vor. Die Zeilen aus dem Programm von USDT sind wörtlich übernommen, abgerufen am 20.12.2026.
  - Die Sperrliste in Gebrauch, Schritt 3: Die Zahlen stammen von Tether selbst, 14.12.2026.
  - GENIUS Act, Schritt 3: Das Gesetz der USA wurde im Juli 2025 beschlossen und gilt nach Sec. 20 ab dem 18. Januar 2027. Wortlaut: GENIUS Act.
  - Digitaler Euro, Schritt 3: Die Verordnung wurde im Dezember 2026 politisch vereinbart, ist aber noch nicht förmlich beschlossen. Quelle: EZB: Fragen zum digitalen Euro, Stand 10.12.2026.

### Handgriffe

- Mit den Reitern oben oder mit „Zurück zu Schritt 3“ zu einem anderen Schritt wechseln.
- In diesem Schritt lässt sich nichts ausprobieren.

### Abschnitte des Kurstexts

- 2.1
- 2.2
- 2.6
- 3.4
- 4.3.4
- 4.3.6
- 4.3.8
- 4.5
- 4.5.2
- 5.5.1
- 7.1
- 7.3
- 7.4.1
- 8.2
- 8.2.4
- 8.2.7
- 9.2
