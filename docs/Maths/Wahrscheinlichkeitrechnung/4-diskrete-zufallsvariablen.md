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
Diskret bedeutet, dass die Zufallsvariablen endlich viele oder abzählbar unendliche viele Werte annhemen kann. Z.B. Ergebnisse beim Würfeln, Anzahl Münzwurfe bis zum ersten Mal Kopf etc.

### Binomialverteilung 
Die Binomialvereteilung der Zufallsvariable $X$ ist die Anzahl Treffer bei der $n$-maligen unabhängigen Durchführung eines Experiments mit 2 Elementarereignisse, Treffer und kein Treffer wobei $p$ die Wahrscheinlichkeit für ein Treffer ist.

- Wir schreiben also $X \sim Bin(n,p)$
- Dichte von $X$: $f(k)=\binom{n}{k}p^k(1-p)^{n-k}$ wobei $k$ die Anzahl benötigter treffer ist.
- $E(X) = n \cdot p$
- $V(X) = n \cdot p \cdot (1-p)$


In Matlab haben wir die Funktionen:

- Dichte: `binopdf(k,n,p)` pdf steht für probability density function
- Verteilungsfunktion `binocdf(k,n,p)` cdf steht für cumalitive distribution function

??? ad-example "Beispiel Binomialverteilung"
	
	Ein Multiple Choice Test besteht aus 12 Fragen mit je 4 möglichen Antworten wovon genau 1 richtig ist. Der Test wird durch Erraten ausgefüllt. Wie gross ist die Wahrscheinlichkeit für mehr als 8 richtige Antworten?
	
	$X \sim Bin(12,1/4)$
	
	Mit $P(X \geq 9) = P(X=9)+...+P(X=12)=1 - P(x \leq 8)$
	
	Und somit dann $1-binocdf(8,12,1/4)$
	
--- admonition

### Bernoulli-Verteilung
Die Bernoulli-Verteilung ist eine spezielle Form der Binomialverteilung mit $n=1$

- Wir schreiben also $X \sim B(p)$
- Dichte von $X$: $f(0)= 1-p, f(1)=p$
- $E(X) = p$
- $V(X) = p \cdot (1-p)$

### Geometrische Verteilung
Die Binomialvereteilung der Zufallsvariable $X$ ist die Anzahl der Versuche bis zum ersten Treffer bei der wiederholten unabhängigen Durchführung eines Experiments mit 2 Elementarereignisse, Treffer und kein Treffer wobei $p$ die Wahrscheinlichkeit für ein Treffer ist.

- Wir schreiben also $X \sim Geo(p)$
- Dichte von $X$: $f(k)=\binom{n}{k}p\cdot (1-p)^{k-1}$ wobei $k$ bedeutet, dass die erste $k-1$ Versuche keine Treffer waren aber der $k$-te Versuch ein Treffer war.
- $E(X) = {1 \over p}$
- $V(X) = {{1-p}\over p^2}$


In Matlab haben wir die Funktionen:

- Dichte: `geopdf(k-1,p)` pdf steht für probability density function
- Verteilungsfunktion `geoocdf(k-1,p)` cdf steht für cumalitive distribution function


??? ad-example "Beispiel Geometrische Verteilung"
	
	Wir würfeln solange bis eine sechs kommt. Wie hoch ist die Wahrscheinlichkeit, dass dies im zehnten Versuch passiert?
	
	$X \sim Geo(1/6)$
	Mit $P(X = 10) = ({5\over 6})^9 \cdot {1\over 6} = geopdf(9,1/6) \approx 3.2$%
	
--- admonition

### Hypergeometrische Verteilung
Die Verteilung der Zufallsvariable $X$, die beim $n$-maligen Ziehen ohne Zurücklegen aus einer Urne mit $N$ Kugeln, von denen $M$ eine bestimmte Eigenschaft haben und wo die Anzahl der gezogenen Kugeln mit dieser Eigenschaft zählt heisst hypergeometrsiche Verteilung.

- Wir schreiben also $X \sim Hyp(N,M,n)$
- Dichte von $X$: $f(k)={{\binom{M}{k} \cdot \binom{N-M}{n-k}}\over \binom{N}{n}}$ wobei $N$ die Gesamtanzahl der Kugeln ist, $M$ die Anzahl mit der Eingschaft $y$, $n$ Umfang der Stichprobe also Anzahl der entnohmen Kugeln und $k$ die Anzahl angestrebte Kugeln mit Eigenschaft $y$
- $E(X) = n \cdot {M \over N}$
- $V(X) = n \cdot {M \over N} \cdot (1 - {M \over N}) \cdot {{N-n}\over{N-1}}$


In Matlab haben wir die Funktionen:

- Dichte: `hygepdf(k,N,M,n)` pdf steht für probability density function
- Verteilungsfunktion `hygecdf(k,N,M,n)` cdf steht für cumalitive distribution function

### Poisson-Verteilung
Die Poisson-Verteilung kommt bei Zufallsvariablen zum Einsatz, welche die Anzahl der Ereignisse einer bestimmten Art in einem Zeit- und/oder Ortsintervall beschreiben die Anzahl entspricht $\lambda$. Diese Ereignisse sind oftmals "seltene" Ereignisse z.B.

- $X$ Anzahl Druckfehler auf einer Seite eines Buchs
- $X$ Anzahl Unfälle an einem Wochenende in einem Skigebiet
- $X$ Anzahl falsch gewählter Telefon-Nummern an einem Tag
- $X$ Anzahl Erdbeben in einem Jahr in einer bestimmten Region.

Wir definieren die Poisson-Verteilung wie gefolgt

- Wir schreiben also $X \sim Poi(\lambda)$
- Dichte von $X$: $f(k)={{\lambda^k}\over{k!}} \cdot e^{-\lambda}$
- $E(X) = \lambda$
- $V(X) =\lambda$

In Matlab haben wir die Funktionen:

- Dichte: poisspdf(k,$\lambda$) pdf steht für probability density function
- Verteilungsfunktion poisscdf(k,$\lambda$) cdf steht für cumalitive distribution function

??? ad-example "Beispiel Poisson-Verteilung"
	
	Der Druchschnitt der Anzahl Druckfehler pro Seite ist 0.4.
	Dann ist $X \sim Poi(0.4)$ ein gutes Modell.
	Damit erhalten wir:
	
	- $P(X=0)=poisspdf(0,0.4)=67.03$%
	- $P(X=2)=poisspdf(2,0.4)=5.36$%
	
--- admonition

## Eigenschaften von Erwartungswerte und Varianz