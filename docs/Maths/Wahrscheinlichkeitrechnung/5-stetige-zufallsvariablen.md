# Stetige Zufallsvariablen
Eine stetige Zufallsvariable besteht aus einem Intervall oder einem Wert $e \in \mathbb{R}$.

Die Wahrscheinlichkeit, dass eine stetige Zufallsvariable $X$ einen exakten Wert $x_i$ annimmt ist gleich 0. Z.B. ist die Wahrscheinlichkeit das eine Person 180cm gross ist 0, weil er könnte auch 180.000000000000001cm gross sein. Weshalb es mehr Sin ergibt, dass $X$ einen Wert in einem Interval $[a,b]$ annimt Z.B. $[179.5,180.5]$

## Dichtefunktion
Diese Wahrscheinlichkeiten werden durch die Fläche unter der Dichtefunktion $f(x \geq 0)$ für alle $x$ der Zufallsvariable $X$ beschrieben 

$$P(a \leq X \leq b) = \int_{a}^{b}{f(x) dx}$$

![stetigeDichtefunktion](stetigeDichtefunktion.png)

Die Gesamtfläche unter der Dichtefunktion muss gleich 1 sein

$$P(-\infty < X < \infty)=\int_{-\infty}^{\infty}{f(x) dx}=1$$

Weil die Wahrscheinlichkeit 0 ist bei einem genauen Wert haben abgeschlossene und offene Intervalle dieselben Wahrscheinlichkeiten

$$P(a \leq X \leq b)=P(a < X \leq b)=P(a \leq X < b)=P(a < X < b)$$

## Erwartungswert
$$E(X)=\int_{-\infty}^{\infty}{x \cdot f(x) dx}$$
## Varianz
$$E(X)=\int_{-\infty}^{\infty}{(x-E(X))^2 \cdot f(x) dx}=E(X^2)-E(X)^2$$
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

- Dichte: $unifpdf(x,a,b)$ pdf steht für probability density function
- Verteilungsfunktion $unifcdf(x,a,b)$ cdf steht für cumalitive distribution function

??? ad-example "Beispiel stetige Gleichverteilung"
	
	Eine Person kommt zu einem zufälligen Zeitpunkt zum Bahnhof. Der Zug fährt einmal pro Stunde. Wie hoch ist die Wahrscheinlichkeit, dass man höchstens 10 Minuten warten muss? Was ist die erwartete Wartezeit im Durchschnitt?
	
	$X$: Wartezeit, Dann ist $X \sim U[0,60]$
	
	Wir erhalten also: $f(x)={1 \over b-a}={1 \over 60}$ und somit dann $F(X)={1\over 60}x={x\over 60}$
	
	$$P(X \leq 10)=\int_{0}^{10}{f(x) dx}=\int_{0}^{10}{{1 \over 60} dx}= {x \over 60} \Big|_{0}^{10}={10 \over 60}-{0\over 60}={1 \over 6}$$
	
	Und die erwartete Wartezeit ist $E(X)=30$ Minuten
	
--- admonition

## Normalverteilung
Die Normalverteilung oder auch oft Gauss-verteilung oder Glockenkurve ist eines der wichtigsten stetigen Verteilungen.

Die Normalverteilung besteht aus 2 Parameter, der Erwartungswert $\mu$ und Standardabwecihung $\sigma$. Desto Kleiner $\sigma$ desto enger ist die Glockenkurve.

- Wir schreiben also $X \sim N[\mu,\sigma]$
- Dichte von $X$: $f_{\mu,\sigma}(x)= \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ wobei $a\leq x\leq b$
- $E(X) = \mu$
- $V(X) = \sigma^2$

![normalVerteilungGraph](normalVerteilungGraph.png)

In Matlab haben wir die Funktionen:

- Dichte: $normpdf(x,\mu,\sigma)$ pdf steht für probability density function
- Verteilungsfunktion $normcdf(x,\mu,\sigma)$ cdf steht für cumalitive distribution function

??? ad-example "Beispiel Normalverteilung"
	
	Der Intelligenzquotient (IQ) ist normalverteilt und so festgelegt, dass $\mu=100$ und $\sigma=15$. Wie hoch ist die Wahrscheinlichkeit, dass eine zufällig ausgewählte Person einen IQ zwischen 90 und 110 hat oder grösser als 150.
	
	Es sei X der IQ der Person dann
	
	$X \sim N(100,15)$
	
	$P(90 \leq X \leq 110)=normcdf(110,100,15)-normcdf(90,100,15) \approx 50$%
	
	$P(X \geq 150)= 1 - P(X < 150) = 1 - normcdf(150,100,15) \approx 0.04$%
	
--- admonition

### Standardiserung der Normalverteilung
Mit Standardisierung bezeichnen wir die transformation einer Zufallsvariable $X$, zu einer Zufallsvariable $Z$ welches den Erwartungswert $E(Z)=0$ und die Varianz $V(Z)=1$ besitzt. Dies machen wir damit wir verschiedene Zufallsvariablen besser vergelichen können.

Zuerst zentrieren wir die Zufallsvariable, dies machen wir indem wir von allen ihre Elementarereignisse den Erwartungswert $\mu$ abziehen.
Danach Dividieren die Differenz $X - \mu(X)$ durch die Standardabweichung $\sigma (X)$

$$Z=\frac{X-(\mu(X)}{\sigma(X)}$$

Z.B. können wir nun $X \sim N(\mu,\sigma)$ zu $Z \sim N(0,1)$ umwandelen mit $Z = \frac{X-\mu(X)}{\sigma(X)}$

### Quantile
Oftmals haben wir einen Wert $\alpha \in (0,1)$ gegeben. Und wir suchen nun den Wert $z_\alpha$ wofür $P(X \leq z_\alpha)=\alpha$.

- Wenn $\alpha = 0.5$ dann reden wir vom Median, auch Zentralwert, **Erwartungswert** und der Modus. Eine Kennzahl dafür, wo sich die "Mitte" einer Wahrscheinlichkeitsverteilung befindet.
- Wenn $\alpha = 0.25 \text{oder} 0.75$ reden wir von einem Qurtil
- Mit dem Perzentil schneiden wir denn $(0,1)$ in 100 Teile was equivalent ist zu Prozentanzahle.

In Matlab haben wir die Funktionen:

- $norminv(\alpha,\mu,\sigma)$

![quantileGraph](quantileGraph.png)

??? ad-example "Beispiel Quantile"
	
	Der Intelligenzquotient (IQ) ist normalverteilt und so festgelegt, dass $\mu=100$ und $\sigma=15$. Eine gewisse Schulform ist für die tiefsten 5% gedacht. Ab welchem IQ sollte man an diese Schule gehen?
	
	$X \sim N(100,16)$
	
	Wir suchen also $z_\alpha$ mit $P(X \leq z_\alpha) = 0.05$
	
	Dies bekommen wir mit der Matlab funktion $norminv(0.05,100,15)=75.33$
	
--- admonition

### Sigma-Regeln
Für $X \sim N(\mu,\sigma)$ gilt

1. $P(|X-\mu| \leq \sigma) \approx 68.3$%
2. $P(|X-\mu| \leq 2\sigma) \approx 95.5$%
3. $P(|X-\mu| \leq 3\sigma) \approx 99.7$%

Was bedeutet, dass ein Wert einer normalverteilten Zufallsvariable mit der Wahrscheinlichkeit 68% maximal um $\pm \sigma$ vom Erwartungswert $\mu$ abweicht.

![sigmaRegelnGraph](sigmaRegelnGraph.png)

## Exponentialverteilung
Die Exponentialverteilung beschreibt zufällige Lebensdauern von Geräten oder Wartezeiten auf zufällige Ereignisse.
- Lebensdauer einer Glühbirne
- Wartezeit auf nächstes Erdbeben

Die Exponentialverteilung und Poisson-Verteilung haben eine enge Beziehung mit einander. 

$$Anzahl \sim Poi(\lambda) \leftrightarrow Zwischenankunftszeit Exp(\lambda)$$

- Wir schreiben also $X \sim Exp[\lambda]$
- Dichte von $X$: $F'(x))= \lambda e^{-\lambda x}$
- Verteilung von $X$: $F(x)= 1 - e^{-\lambda x}$
- $E(X) = \frac{1}{\lambda}$
- $V(X) = \frac{1}{\lambda^2}$

In Matlab haben wir die Funktionen:

- Dichte: $exppdf(x,1/\lambda)$ pdf steht für probability density function
- Verteilungsfunktion $expcdf(x,1/\lambda)$ cdf steht für cumalitive distribution function

??? ad-example "Beispiel Exponential-Verteilung"
	
	In einem Geschäft kommen im Schnitt 20 Kunden pro Stunde.
	
	1. Wie hoch ist die Wahrscheinlichkeit, dass mehr als 30 Kunden in einer Stunde kommen? $X \sim Poi(20),\,P(X > 30)=1-poisscdf(30,20)$
	
	2. Wie hoch ist die Wahrscheinlichkeit, dass man weniger als 5 Minuten auf den ersten Kunden warten muss? $T \sim Exp(20),\,P(T \leq \frac{1}{12})=expcdf(1/12,1/20)$
	
--- admonition

### Gedächtnislosigkeit
Die Exponential-Verteilung hat die spezielle Eigenschaft, dass sie kein Gedächtnis hat.

Was so viel heisst, wie wenn ein Gerät mit einer exponential verteilten Lebensdauer $X$ während $t$ Stunden gelaufen ist, so ist die Wahrscheinlichkeit, dass es weitere $h$ Stunden läuft gleich gross, wie wenn ein neues Gerät $h$ Stunden läuft.

$$P(X \geq t + h | X \geq t) = \frac{P(X \geq t + h \cup X \geq t)}{X \geq t} = \frac{P(X \geq t + h)}{X \geq t}$$
$$=P(X \geq h)=\frac{e^{-\lambda (t+h)}}{e^{-\lambda t}}=e^{-\lambda h}=P(X \geq h)$$