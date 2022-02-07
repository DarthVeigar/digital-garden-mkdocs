# Grenzwertsätze
## Ungleichung von Tschebyscheff
Wenn $X$ eine Zufallsvariable ist mit einem Erwartungswert von $\mu$ und eine Varianz $\sigma^2$ dann kann man die Wahrscheinlichkeit die folgende Wahrscheinlichkeit abschätzen für jede mögliche Verteilung von $X$

$$P(|X-\mu|\geq k) \leq \frac{\sigma^2}{k^2}, \text{ für k > 0}$$

daraus folgt dann auch 

$$P(|X-\mu| < k) \leq 1 - \frac{\sigma^2}{k^2}$$

??? ad-example "Beispiel Ungleichung von Tschebyscheff"
	
	Für die Grösse einer erwachsenen Personen haben wir einen Erwartungswert von 175cm und eine Standardabweichung von 10cm. Was ist die Wahrscheinlichkeit, dass eine Person kleiner als 160cm oder grösser als 190cm ist.

	Abschätzung mit Tschebyscheff:
	
	$$P(|X -175cm| \geq 15) \leq \frac{100}{15^2} \approx 44.4 \%$$

	Tatsächlich mit Normalverteilung:
	
	$$P(|X -175cm| \geq 15) = 1- (normcdf(190,175,10) - normcdf(160,175,10)) \approx 13.4 \%$$
	
--- admonition

Mehr dazu findest du [hier](https://studyflix.de/statistik/tschebyscheff-ungleichung-1546)