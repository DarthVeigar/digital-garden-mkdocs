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
## Folgerungen aus den Wahrscheinlichkeitsaxiome
## Additionssatz
## Bedingte Wahrscheinlichkeit
## Multiplikationssatz
## Stochastische unabhängigkeit
## Mehrstufige Zufallsexperimente
## Totale Wahrscheinlichkeit
## Bayes' theorem
## Geburtstagsparadox