# Kombinatorik

## Fakultät
Die **Fakultät** einer nicht negativen ganzen Zahl $n$, definiert als $n!$, ist das Produkt aller positiven ganzen Zahl kleiner gleich $n$.

$$n! = n \cdot (n-1) \cdot (n-2)\cdot ... \cdot 2 \cdot 1$$

Zum Beispiel ist $5!=5\cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120$
Die einzige Ausnahme ist $0! = 1$.

## Binomialkoeffizient

## Urnenmodel
Das Urnenmodel ist eine verbreite Veranschaulichung um viele Probleme in der Wahrscheinlickeitsrechnung zu lösen. Dafür stellen wir uns vor wir haben eine Urne mit $n$ **verschiedene** Kugeln, die sich z.B. in ihrer Farbe unterscheiden und ziehen dann davon $k$ Kugeln. Oftmals wird auch das zufällige ziehen der Kugeln **Stichprobe** genannt.

Dabei wird noch unterschieden ob wir nach dem Ziehen einer Kugel die Kugel wirder zurücklegen oder nicht. 

## Permutation
Jede mögliche **Anordnung** von $n$ Kugeln heisst eine **Permutation** der $n$ Kugeln. Die Anzahl der Permutationen hängt noch davon ab, ob alle Kugeln verschieden sind, oder ob es gewisse Kugeln mehrmals hat. Der Grund dafür ist, das die Permutationen nicht verschieden sind wenn man die Kugeln die gleich sind vertauscht.

### Alles verschiedene Kugeln
Sind alle Kugeln verschieden, dann ist die Anzahl der verschiedenen Permutationen, und somit Anordnungen

$$Per(n)=n!$$

Das liegt daran, das wir $n$ Kugeln in der Urne haben und auch $n$ Kugeln heraus ziehen, also können wir uns vorstellen wir haben $n$ Plätze die Kugel hinzustellen. Am Anfang haben wir für den ersten Platz $n$ mögliche Kugeln. Danach für den zweiten Platz nurnoch $n-1$ mögliche Kugeln da wir schon eine aus der Urne genommen haben usw. Am Schluss werden die dann multipliziert was dann $n \cdot (n-1) \cdot (n-2)\cdot ... \cdot 2 \cdot 1 = n!$ entspricht.

??? ad-example "Beispiel Permutation mit verschiedenen Kugeln"
	
	Auf einem Regal sollen 3 verschiedene Bücher($b_1,b_2,b_3$) angeordnet werden. 
	
	Es gibt dann $3!=6$ verschiedene Anordnungen.
	$(b_1,b_2,b_3),(b_1,b_3,b_2),(b_2,b_1,b_3),(b_2,b_3,b_1),(b_3,b_1,b_2),(b_3,b_2,b_1)$
	
--- admonition

### Gleiche Kugeln

Wenn sich unter den Kugeln $n_1,n_2,...,n_k$ gleiche Kugeln befinden, so ist die Anzahl der verschiedenen Anordnungsmöglichkeiten

$${Per(n;n_1,n_2,...,n_k)} = {n! \over {n_1!n_2!...n_k!}}$$

??? ad-example "Beispiel Permutation mit gleichen Kugeln"
	
	In einer Urne befinden sich 6 Kugeln, darunter sind 3 weisse, 2 graue und 1 schwarz. Die gleichfarbigen Kugeln sind nicht von einander unterscheidbar. 
	
	Es gibt dann $6! \over {3!2!1!} = 6! \over {3!2!} = 60$ verschieden Anordnungsmöglichkeiten.
	
--- admonition

## Kombination
Bei der **Kombination** werden nacheinander $k$ Kugeln aus der Urne mit $n$ Kugeln gezogen. Dabei schauen wir nicht auf die Reihenfolge in der sie wir ziehen, also wenn wir 2 Kugeln ziehen und wir zuerst eine Schwarze und dann eine Weisse ziehen ist gleiche wie wenn wir zuerst eine Weisse und dann eine Schwarze geziehen hätten.

Hier gibt es auch wieder 2 Fälle, zwar kommt es darauf an ob wir nach dem ziehen die Zahl wieder zurücklegen oder nicht.

### Ohne Zurücklegen
Hier lautet also die genaue Fragestellung "Auf weiviele verschieden Arten können wir $k$ Kugeln aus einer Urne mit $n$ verschiedenen Kugeln, ohne sie nach dem ziehen Zurückzulegen und ohne die Reihenfolge zu beachten."

Dieses Problem lässt sich ziemlich gut zu einer Permutation umzuwandeln. Wir können uns vorstellen das wir jede gezogene Kugel als 1 markieren und die anderen als 0. Somit haben wir dann $k$ mal eine 0 und $n-k$ mal eine 1.
Wir können uns die Frage also stellen, wieviele verschiedene Anordnungens möglichkeiten gibt es für die $n$ Zahlen mit $k$ und $n-k$ gleiche Zahlen.

$${C(n;k)} = {n! \over {k!(n-k)!}} = \binom{n}{k}$$

Was genau dem Binomialkoeffizient entspricht.

??? ad-example "Beispiel Kombination ohne zurücklegen"
	
	Im Lotto gibt es 49 Zahlen, davon werden 6 ohne wiederholung gezogen und die Reihenfolge der Zahlen wird nicht beachtet.
	
	So gibt es $\binom{49}{6}=13'983'816 verschiedene Kombinationen$
	
--- admonition

??? ad-example "Enigma Beispiel Kombination ohne zurücklegen"
	
	Um eine Enigma maschine zu betätigen müssen 3 Rotoren von 5 ausgewählt weden. Das Militär hat sogar 8 Rotoren zur Verfügung.
	
	$\binom{5}{3}=10$ verschiedene Kombinationen
	<br>
	$\binom{8}{3}=56$ verschiedene Kombinationen
	Wie man sieht Steigt die Zahl drastisch wenn man mehr Rotoren zur Auswahl hat.
	
--- admonition

### Mit Zurücklegen
Wenn wir nach dem ziehen die Kugeln wieder zurücklegen dann kann es sein, dass eine Kugel mehrmals verwendet wird. Dabei kommen wir auf

$${C_w(n;k)} = {{(n+k-1)!} \over {k!(n-k)!}} = \binom{n+k-1}{k}$$

??? ad-example "Beispiel Kombination mit zurücklegen"
	
	Beim sogenannten Gummibärchen-Orakel haben wir eine Tüte mit Gummibärchen. Wir wissen nicht die Anzahl der Gummibärchen aber das es sie in 5 verschiedene Farben gibt. Wir nehmen aus der Tüte 5 Gummibärchen. Die Frage ist demnach wieviele Farbkombinationen kann man ziehen.
	
	$\binom{5+5-1}{5}=\binom{9}{5}=126$ verschiedene Kombinationen
	
--- admonition


## Variation
Bei der **Variation** haben wir genau die gleiche Überlegungen wie bei der kombination, nur berücksichtigen wir jetzt die Reihenfolge. 

### Ohne Zurücklegen
Da wir $k$-mal aus einer Urne mit $n$ Kugeln ziehen und sie nicht zurücklegen haben wir eigentlich eine Kombination. Nur berücksichtigen wir jetzt die Reihenfolge. Also kommt die Frage noch auf wieviele Arten können wit $k$ Kugeln anordenen, eine Permutation mit $k!$ Anordnungen. Somit kommen wir auf

$${V(n;k)} = {k! \cdot C(n;k)} = {k! \cdot {n! \over{k!(n-k)!}}} = {n! \over{(n-k)!}}$$

??? ad-example "Beispiel Variation ohne zurücklegen"
	
	Beim Pferdewetten muss in der sogenannten "Dreierwette" die Reihenfolge der ersten 3 Pferde die ins Ziel laufen angegeben werden. Die Frage ist nun wieviele Dreierwetten gibt es wenn das Rennen 10 Pferde hat.
	
	Es gitb also $10! \over {(10-3)!}=10! \over 7!= 8 \cdot 9 \cdot 10=720$ verschiedene Dreierwetten.
	
--- admonition

### Mit Zurücklegen
Da wir $k$-mal ziehen haben wir $k$ Stellen und weil wir nach jeder Ziehung die Kugel wieder in die Urne legen haben wie bei jeder Ziehung $n$ mögliche Kugeln zu ziehen. Daraus lässt sich folgen das

$${V_w(n;k)} = {n \cdot n ... \cdot n = n^k}$$

??? ad-example "Passwort Beispiel Variation mit zurücklegen"
	
	Bei einem Zahlenschloss hat es vier Ringe die je Zehn Ziffern haben. So gibt es $10^4=10000$ verschiedene Variationen. Die Zahlen 0000 bis 9999
	
--- admonition


# Grundbegriffe 
## Zufallsexperiment
Ein **Zufallsexperiment** ist ein Experiment welches beliebig oft wiederholt werden kann und in mehrere Ergebnisse führt welches sich gegenseitig ausschliesen. Beim durchführen eines Zufallsexperiment lässt sich ein Ergebnis nicht voraussagen, sondern ist zufallsbedingt. 

Ein paar einfache Beispiele eines Zufallsexperiment wären eine Münze oder einen Würfel werfen. Genau so ist das ziehen einer Kugel aus einer Urne zufallsbedingt sofern man nicht in die Urne schauen kann und eines auswählt.

## Elementarereignis
die möglichen sich aber gegenseitig ausschlissende Ergebnisse heissen **Elementarereignisse**. Mit gegenseitig ausschlissend heisst, dass 2 nicht gleichzeitig möglich sind z.B. kann eine Münze nicht gleichzeitig auf Kopf und Zahl landen. Elementarereignisse werden beschreiben mit 

$$\omega_1,\omega_2,\omega_3,...$$

## Ergebnismenge
Die **Ergebnismenge** beschreibt alle möglichen Ergebnisse, und ist somit die Menge aller Elementarereignisse und wird geschrieben als $\Omega$. Dabei wird noch zwischen **endlichen** und **abzählbar-unendliche** Ergebnismengen

### Endliche Ergebnismenge
Enthält nur endlich viele Elementarereignisse
$$\Omega = \{\omega_1,\omega_2,\omega_3,...\omega_n\} $$

??? ad-example "Beispiel endliche Ergebnismenge"
	
	Beim Wurf eines Würfels sind 6 Augenzahlen möglich somit ist
	$\omega_i = i$ für $i=(1,2,...,6)$ und
	
	$$\Omega = \{1,2,3,4,5,6\}$$
	
--- admonition

### Abzählbar-unendliche Ergebnismenge
Enthält unendlich viele Elementarereignisse, die wir aber wie die Natürlichen Zahlen durchnummerieren können.

??? ad-example "Beispiel abzählbar-unendliche Ergebnismenge"
	
	Wir werfen einen Würfel so lange bis wir zum ersten Mal eine "6" bekommen. Theoretisch ist kann dies unendliche lange dauern, aber wir können zählen bei welchem Wurf wir zum ersten Mal die "6" sehen.
	Also haben wir $\omega_i = i$ für $i=(1,2,...)$ und
	
	$$\Omega = \{1,2,3,...\}$$
	
--- admonition

## Ereignis
Ein **Ereignis** ist eine Zusammenfassung von Elementarereignisse. Anderst gesagt ist eine Teilmenge $A$ der Ergebnismenge $\Omega$ ein Ereignis.

### Unmögliche Ereignis
Entspricht ein Ereignis der leeren Menge $\emptyset$ so redet man vom sogenannten **unmöglichem Ereignis**, welches nie eintreten wird.

### Sichere Ereignis
Enthählt ein Ereignis alle Elementarereignisse der Ergebnismenge also ist $A=\Omega$ so redet man vom sogenannten **sicherem Ereignis**, welches garantiert immer eintreten wird.

??? ad-example "Beispiel Ereignisse beim würfeln"
	
	Wir haben festgelegt das beim würfeln eines sechseitigen Würfels \Omega = \{1,2,3,...\}$ ist. Wir können nun z.B. foglende Teilmenegen konstruieren.
	
	- Würfeln einer geraden Zahl $A={2,4,6}$
	- Würfeln einer durch "3" teilbare Zahl $B={3,6}$
	- Würfeln einer Zahl grösser als "2" $C={3,4,5,6}$
	
--- admonition

## Verknüpfung von Ereignissen
Wie wir gesehen haben sind Ereignisse nur Mengen, dass heisst wir können also auch Mengenoperationen auf sie durchführen.

### Vereinigung
Bei der Vereinigung von Ereignissen $A \cup B$ kann man aussagen, dass entweder tritt $A$ oder $B$ ein oder $A$ und $B$ treten gleichzeitig ein.

### Durchschnitt
Der Durchschnitt der Ereignisse $A \cap B$ besagt, dass $A$ und $B$ gleichzeitig eintreten.

### Kompliment
Das Kompliment zu $A$ also $A^c$ was aber auch oftmals als $\overline{A}$ geschrieben wird, besagt, dass A nicht eintritt.

??? ad-example "Beispiel verknüpfung von Ereignissen beim würfeln"
	
	Wenn wir beim würfeln sagen, dass wir die Ereignisse "würfeln einer geraden Zahl" und "würfeln einer ungeraden Zahl" haben, also
	$A=\{2,4,6\}, B=\{1,3,5\}.
	
	Wir können nun also sagen $\overline{A}=B$, $\overline{B}=A$, 
	$A \cup B = \Omega$ und $A \cap B = \emptyset$. Was auch alles sin macht wenn man es sich überlegt.
	
--- admonition

## De Morgan's Laws
De Morgan's Laws besagt folgendes

$$\begin{align*}
	\overline{A \cup B} &= \overline{A} \cap \overline{B} \\
	\overline{A \cap B} &= \overline{A} \cup \overline{B}
\end{align*}$$

# Wahrscheinlichkeit
## Laplace-Experimente
## Wahrscheinlichkeitsraum
### Zähldichte
## Wahrscheinlichkeitsaxiome von Kolmogoroff
## Folgerungen aus den Wahrscheinlichkeitsaxiome
## Additionssatz
## Bedingte Wahrscheinlichkeit
## Multiplikationssatz
## Stochastische unabhängigkeit
## Mehrstufige Zufallsexperimente
## Totale Wahrscheinlichkeit
## Bayes' theorem
## Geburtstagsparadox

# Diskrete Zufallsvariablen
## Zufallsvariable
Diskrete und reelwertige
## Verteilungsfunktion
## Erwartungswert
## Varianz
## Standardabweichung
## Diskrete Verteilungen
### Binomialverteilung 
### Bernoulli-Verteilung
### Geometrische Verteilung
### Hypergeometrische Verteilung
### Poisson-Verteilung

# Stetige Zufallsvariablen
## Dichtefunktion
## Erwartungswert
## Varianz
## Standardabweichung
## Verteilungsfunktion
## Stetige Gleichverteilung
## Normalverteilung
## Quantil
Perzentil
## Exponentialverteilung
