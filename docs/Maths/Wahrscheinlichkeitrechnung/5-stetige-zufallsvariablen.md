# Stetige Zufallsvariablen
Eine stetige Zufallsvariable besteht aus einem Intervall oder einem Wert $e \in \mathbb{R}$.

Die Wahrscheinlichkeit, dass eine stetige Zufallsvariable $X$ einen exakten Wert $x_i$ annimmt ist gleich 0. Z.B. ist die Wahrscheinlichkeit das eine Person 180cm gross ist 0, weil er könnte auch 180.000000000000001cm gross sein. Weshalb es mehr Sin ergibt, dass $X$ einen Wert in einem Interval $[a,b]$ annimt Z.B. $[179.5,180.5]$

## Dichtefunktion
Diese Wahrscheinlichkeiten werden durch die Fläche unter der Dichtefunktion $f(x \geq 0)$ für alle $x$ der Zufallsvariable $X$ beschrieben 

$$P(a \leq X \leq b) = \int_{a}^{b}{f(x) dx}$$

![stetigeDichte](stetigeDichte.png)

Die Gesamtfläche unter der Dichtefunktion muss gleich 1 sein

$$P(-\infty < X < \infty)=\int_{-\infty}^{\infty}{f(x) dx}=1$$

Weil die Wahrscheinlichkeit 0 ist bei einem genauen Wert haben abgeschlossene und offene Intervalle dieselben Wahrscheinlichkeiten

$$P(a \leq X \leq b)=P(a < X \leq b)=P(a \leq X < b)=P(a < X < b)$$

## Erwartungswert
$$E(X)=\int_{-\infty}^{\infty}{x cdot f(x) dx}$$
## Varianz
$$E(X)=\int_{-\infty}^{\infty}{(x-E(X))^2 cdot f(x) dx}=E(X^2)-E(X)^2$$
## Standardabweichung
Genau gleich wie bei diskreten Zufallsvariablen

$$\sigma(X)=\sqrt{V(X)}$$

## Verteilungsfunktion
Die Verteilungsfunktion ist

$$F(x)=P(X \leq x)=\int_{-\infty}^{x}{f(y) dy}$$

Und hat die follgende Eigneschaften

- $P(a \leq X leq b)=F(b)-F(a)$
- $F'(x)=f(x)$ wenn $f$ stetig ist.
- $\lim_{x\to\infty} F(x)=1$
- $\lim_{x\to - \infty} F(x)=0$

## Stetige Gleichverteilung
Die **Stetige Gleichverteilung** wird auch oft **Uniformverteilung** genannt. Sie hat auf dem Intervall $[a,b]$ eine konstante Wahrscheinlichkeitsichte, dass heisst das alle Teilintervalle gleicher Länge dieselbe Wahrscheinlichkeit besitzen.

- Wir schreiben also $X \sim U[a,b]$
- Dichte von $X$: $f(x)={1 \over b-a}$ wobei $a\leq x\leq b$
- $E(X) = {a+b \over 2}$
- $V(X) = {1\over 12}(b-a)^2$

![Stetige_Gleichverteilung_Dichte](Stetige_Gleichverteilung_Dichte.png)

In Matlab haben wir die Funktionen:

- Dichte: `unifpdf(x,a,b)` pdf steht für probability density function
- Verteilungsfunktion `unifcdf(x,a,b)` cdf steht für cumalitive distribution function

??? ad-example "Beispiel stetige Gleichverteilung"
	
	Eine Person kommt zu einem zufälligen Zeitpunkt zum Bahnhof. Der Zug fährt einmal pro Stunde. Wie hoch ist die Wahrscheinlichkeit, dass man höchstens 10 Minuten warten muss? Was ist die erwartete Wartezeit im Durchschnitt?
	
	$X$: Wartezeit, Dann ist $X \sim U[0,60]$
	
	Wir erhalten also: $f(x)={1 \over b-a}={1 \over 60}$ und somit dann $F(X)={1\over 60}x={x\over 60}$
	
	$$P(X \leq 10)=\int_{0}^{10}{f(x) dx}=\int_{0}^{10}{{1 \over 60} dx}= {x \over 60} \Big|_0^10={10 \over 60}-{0\over 60}={1 \over 6}$$
	
	Und die erwartete Wartezeit ist $E(X)=30$ Minuten
	
--- admonition

## Normalverteilung
## Quantil
Perzentil
## Exponentialverteilung