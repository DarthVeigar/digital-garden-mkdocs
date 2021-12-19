# Unabhängige Zufallsvariablen
## Eigenschaften von Erwartungswerte und Varianz

Es seien $X,Y$ Zufallsvariablen und $a,c \in \mathbb{R}$ dann gilt 

- $E(X+Y) = E(X)+E(Y)$
- $E(aX) = aE(X)$
- $E(X+c) = E(X)+c$
- $E(g(X))= \sum_{x_i \in X}{g(x_i)\cdot P(X=x_i)}$ für all Funktionen $g: \mathbb{R} \mapsto \mathbb{R}$
- $V(X+c) = V(X)$
- $V(aX)=a^2V(X)$

??? ad-example "Beispiel Erwartungswert Summieren"
	
	Wir werfen eine Münze, solange bis zum ersten Mal Kopf, dann würfeln wir Solange, bis eine 6 kommt.
	
	Wie hoch ist die totale erwartete Anzahl würfe?
	
	$$X \sim Geo(1/2), Y \sim Geo(1/6), E(X+Y)=E(X)+E(Y)=8$$
	
--- admonition

## Unabhängigkeit von Zufallsvariablen
## Additionstheorem Normalverteilung