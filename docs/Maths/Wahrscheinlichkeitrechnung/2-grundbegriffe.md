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