# Diskrete Zufallsvariablen
## Zufallsvariable
Eine Zufallsvariable $X$ ist eine Funktion welche jedem Elementarereignis $\omega \in \Omega$ genau eine reele Zahl zuordnet. Wir unterscheiden noch dabei ob eine Zufallsvariable **diskret** oder **stetig** ist. 

Diskret heisst, dass sie endlich viele oder abzählbar unendliche viele Werte annhemen kann.

Stetig heisst, wenn sie jeden belibeigen Wert aus einem endlichen oder unendlichen Intervall annehmen kann.
## Verteilungsfunktion
Die Verteilungsfunktion $F(x)$ einer Zufallsvariable $X$ ist die Wahrscheinlichkeit dafür, dass die Zufallsvariable $X$ einen Wert, der kleiner oder gleich $x$ ist annimmt.

$$F(x)=P(X \leq x) = \sum_{x_i \leq x}{f(x_i)}$$

Die Wahrscheinlichkeit bei einer diskreten Zufallsvariable $P(a < X \leq b)$ ist gegeben durch $F(b)-F(a)$

![verteilungsFunktion](verteilungsFunktion.png)

## Wahrscheinlichkeitsfunktion
Bei einer diskreten Zufallsvariable gehört zu jedem Wert $x_i$ eine bestimmte Wahrscheinlichkeit $P(X=x_i)$ Dies lässt sich dann gut mit einer sogenannten Verteilungstabelle oder Stabdiagram (Wahrscheinlichkeitsdiagram) visualisieren, dabei gilt

$$f(x_i)=p_i \geq 0 \text{ und ist normiert} \sum_{x_i \in X}{f(x_i)}=1$$

![verteilungsTabelle](verteilungsTabelle.png)
![stabdiagram](stabdiagram.png)

## Erwartungswert
Der Erwartungwert ist der Wert den wir im Durchschnitt erwarten können und ist definiert als

$$E(X)=\sum_{x_i \in X}{x\cdot f(x_i)}=\sum_{x_i \in X}{x_i \cdot P(X=x_i)}$$

??? ad-example "Beispiel Erwartungswert würfeln"
	
	Beim Wurf eines Würfels mit $X=$Augenzahl ist
	
	$$E(X)=3.5$$
	
--- admonition

## Varianz
Wenn der der Erwartungswert von X $\mu$ ist dann ist die Varianz gegeben durch

$$V(X)=\sum_{x_i \in X}{(x_i - \mu)^2 \cdot f(x_i)}=\sum_{x_i \in X}{(x_i - \mu)^2 \cdot P(X=x_i)}$$

## Standardabweichung
Die Standardabweichung ist gegeben durch

$$\sigma(X)=\sqrt{V(X)}$$

## Diskrete Verteilungen
### Binomialverteilung 
### Bernoulli-Verteilung
### Geometrische Verteilung
### Hypergeometrische Verteilung
### Poisson-Verteilung