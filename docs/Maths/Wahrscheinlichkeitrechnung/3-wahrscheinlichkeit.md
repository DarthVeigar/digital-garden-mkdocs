# Wahrscheinlichkeit
## Laplace-Experimente
Wenn bei einem Zufallsexperiment alle Elementarereignisse die gleiche Wahrscheinlichkeit haben einzutreten, also das alle **gleichmöglich** sind reden wir von einem Laplace-Experiment. Man redet hier auch oft von einer Gleichverteilung. 

Bei einer Ergebnismenge $|\Omega|=m$ also mit $m$ gleichmöglichen Elementarereignisse redet man auch oft von einem **Laplace-Raum**. Dabei haben alle Elementarereignisse $\omega_i$ die gleiche Wahrscheinlichkeit (sogenannte **Zähldichte**).

$$P(\{\omega_i\}) = p(\omega_i)= {1 \over m} \text{ mit }i=1,2,...,m$$



Das heisst die Wahrscheinlickeit für ein Ereignis $A$ ist dann durch die Gleichung

$$P(A) = \sum_{i}{p(\omega_i)} = |A| \cdot {1 \over m} = {|A| \over m}$$

definiert auch definiert als

$$P(A) = {|A| \over |\Omega| } = {\text{Anzahl Ergebnisse wo A eintritt} \over \text{Anzal aller möglichen Ergebnisse}}$$


??? ad-example "Beispiel Laplace-Experiment würfeln"
	
	Beim Wurf eines Würfels haben alle 6 Augenzahlen die gleiche Wahrscheinlichkeit somit handelt es sich um ein Laplace-Experiment. 
	
	Für jedes Elementarereignis gilt also $p(\omega_i)= 1 \over 6$
	
	Für das Ereignis "gerade Augenzahl" also $A = \{2,4,6\}$ ist die Wahrscheinlichkeit somit 
	$$P(A)=3\over 6 = 1 \over 2 = 50%$$
	
--- admonition

## Wahrscheinlichkeitsaxiome von Kolmogoroff
Wir definieren nun den Begriff Wahrscheinlichkeit ein wenig deutlicher dazu verwenden wir Axiome (Grundsätze). Die Wahrscheinlichkeit ist eine Funktion $P$ welches jedem Ereignis $E \subseteq \Omega$ eine Zahl $P(E) \in [0,1]$ zuorndet.

$$P: 2^{\Omega} \mapsto [0,1]$$

### Axiom 1
$P(E)$ ist eine nicht-negative Zahl, die höchstens gleich 1 ist

$$0 \leq P(E) \leq 1$$

### Axiom 2
Für das sichere Ereignis, $\Omega$ gilt

$$P(\Omega)=1$$

### Axiom 3
Für paarweise sich gegenseitig ausschliessende Ereignisse $A_1,A_2,A_3,...$ z.B. die Elementarereignisse gilt

$$P(A_1\cup A_2 \cup A_3, ...) = P(A_1)+P(A_2)+P(A_3)+ ...$$

auch der sogenannte Additionsatz für sich gegenseitig ausschliessende Ereignisse.

## Folgerungen aus den Wahrscheinlichkeitsaxiome

Für das unmögliche Ereignis, $\emptyset$ gilt

$$P(\emptyset)=0$$

Für das zu $A$ komplementäre Ereignis $\overline{A}$ gilt

$$P(\overline{A})= 1-P(A)$$

Für sich 2 gegenseitig ausschliessende Ereignisse $A$ und $B$ gilt

$$P(A \cup B)= P(A) + P(B)$$

## Additionssatz
Für sich 2 gegenseitig ausschliessende Ereignisse $A$ und $B$ gilt gilt anhand des 3. Axiom 

$$P(A \cup B)= P(A) + P(B)$$

Somit haben wir die Wahrscheinlichkeit für wenn $A$ oder $B$ eintritt, da sie nicht gleichzeitig eintreten können weil sie sich gegenseitig ausschliessen.

Sind aber $A \cup B \neq \emptyset$ dann gilt der folgende allgemeine Additionssatz

$$P(A \cup B)= P(A) + P(B) - P(A \cap B)$$

Dieser kann auch für sich gegenseitig ausschliessende Ereignisse verwendet werden da dann $P(A \cap B) = P(\emptyset)= 0$ und wir somit 0 subtrahieren.

## Bedingte Wahrscheinlichkeit
Oftmals intressiert und sie die Wahrscheinlichkeit für das eintreten des Ereignisses $B$ unter der **Voraussetzung** oder **Bedingung**, dass $A$ bereits eingetreten ist.

Wir nennen diese Wahrscheinlichkeit die **bedingte Wahrscheinlichkeit von B unter (Der Bedingung) A** und definieren sie als 

$$P(B | A)= {P(A \cap B) \over P(A)}$$

wobei $P(A) \neq 0$

??? ad-example "Beispiel bedingte Wahrscheinlichkeit würfeln"
	
	Wir würfeln mit 2 Würfeln und intressieren uns für die Würfe wo die Augensumme 8 ist. Die Frage die wir uns nun stellen ist was die Wahrscheinlichkeit, bei so einem Wurf ist, dass beide Augenzahlen gerade sind.
	- $A = \text{Die Augensumme ist 8}$
	- $B = \text{Die Augenzahlen beider Würfel sind gerade}$
	
	**1. Lösungsweg ohne Formel**
	Das Ereignis $A$ wird durch die 5 Elementarereignisse $(2,6),(3,5),(4,4),(5,3),(6,2)$ gegeben.
	Daraus sehen wir, dass bei 3 beide Zahlen gerade sind. Also haben wir 
	
	$$P(B | A) = {3 \over 5}$$
	
	
	**2. Lösungsweg mit Formel**
	Wir wissen das es 36 gleichmögliche Elementarereignisse gibt. Daraus können wir zählen, dass $P(A)= {5 \over 36}$ und $P(A \cap B)={3 \over 36}$.
	
	$$P(B | A) ={{3 \over 36} \over {5 \over 36}} = {3 \over 5}$$
	
	
--- admonition

## Multiplikationssatz
Wenn wir die Definitionsgleichung der bedingten Wahrscheinlichkeit nach $P(A \cap B)$ auflösen erhalten wir den folgenden Multiplikationssatz

$$P(A \cap B)=P(A) \cdot P(B|A)$$

weil $A \cap B = B \cap A$ gilt daher auch 

$$P(A) \cdot P(B|A) = P(B) \cdot P(A|B)$$

??? ad-example "Beispiel Multiplikationssatz"
	
	In einer Urne sind 6 Kugeln, 4 weiss, 2 schwarz. Wir entnehmen der Urne 2 Kugeln nach einander Ohne zurückzulegen. Mit welcher wahrscheinlichkeit sind beide weiss?
	
	- $A=$ erste Kugel ist weiss
	- $B=$ zweite Kugel ist weiss
	
	$P(A)= {4\over 6} = {2 \over 3} , P(B|A)= {3\over 5}$
	
	Uns intressiert nun die Wahrscheinlickeit, dass $A$ und $B$ gleichzeitig eintreten also $P(A \cap B)$ welches wir mit dem Multiplikationssatz berechnen können
	
	$$P(A \cap B) = {{2\over 3} \cdot {3 \over 5}} = {2 \over 5}$$
	
--- admonition


## Stochastische unabhängigkeit
Es kann sein, dass die Wahrscheinlichkeit eines Ereignisses $B$ vom eintreten eines anderen Ereignis $A$ abhängen kann. Dies führte uns zu der bedingten Wahrscheinlichkeit.

Wenn dies jedoch nicht der Fall ist dann bezeichnen wir solche Ereignisse als **stochastisch unabhängig** und somit gelten

$$P(A | B) = P(A) \text{und} P(B | A) = P(B)$$

Aus dem Multiplikationssatz wird dann

$$P(A \cap B)=P(A) \cdot P(B|A)=P(A) \cdot P(B)$$

Wir können also definieren das zwei Ereignisse stochastisch unabhängig sind wenn 

$$P(A \cap B)= P(A) \cdot P(B)$$

??? ad-example "Beispiel stochastische unabhängige Münzenwurfe"
	
	Eine Münze wird 3x geworfen und wir betrachten die folgende Ereignisse:
	- $A=$ Zahl beim 1. Wurf
	- $B=$ Zahl beim 2. Wurf
	- $C=$ Kopf beim 3. Wurf
	Sie sind alle stochastisch unabhängig, den sie sind völlig unabhängig von einander.
	
--- admonition


## Mehrstufige Zufallsexperimente
## Totale Wahrscheinlichkeit
## Bayes' theorem
## Geburtstagsparadox