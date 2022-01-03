# Komplexe Zahlen
## Motivation
In der Menge der natürlichen Zahlen $\mathbb{N}= \{1, 2, 3, . . .\}$ sind die Operationen subtrahieren wie multiplizieren abgeschlossen. Das heisst zwei natürliche
Zahlen addiert oder multipliziert ergeben wieder eine natürliche Zahl. 

Will man nun auch noch die Operation subtrahieren einführen, so hat man das
Problem, dass für nicht alle zwei natürlichen Zahlen es eine natürliche
Differenz gibt z.B. $2-4 \notin \mathbb{N}$ und mehr generell $a-b \notin \mathbb{N}$ mit $b \geq a$.

Um nun auch uneingeschränkt subtrahieren zu können, brauchen wir eine andere Zahlenmenge für die die Operation subtrahieren abgeschlossen ist. Am besten eine
Zahlenmenge in der die natürlichen Zahlen schon enthalten sind und die alten Operationen weiterhin abgeschlossen sind, eine sogenannte Mengenerweiterung. Diese neue Zahlenmenge sind die ganzen Zahlen $\mathbb{Z} = \{. . . ,−3,−2,−1, 0, 1, 2, 3, . . .\}$.

Nun wollen wir auch noch Multiplikation umkehren also die Operation dividieren ausführen. Für gewisse Zahlenpaare ist dies möglich wie z.B. $4 \div 2=2$ aber schon bei $1 \div 4$ sind wir an unsere Grenzen gestossen. Wir brauchen also wieder eine sinnvolle Mengenerweiterung.
Diese Erweiterung finden wir in der Menge der rationalen Zahlen $\mathbb{Q} = \{x|x=\frac{z}{n}, z \in \mathbb{Z}, n\in \mathbb{N}\}$. 

Nun können wir schon einige Operationen ausführen aber auch hier können wir schnell Defizite bemerken z.B. bei der Nutzung von Pythagoras theorem ($a^2+b^2=c^2$) wenn $a,b=1$ weil $\sqrt{2}$ unendliche viele Kommastellen hat. Auch hier brauchen wir eine sinnvolle Mengenerweiterung zu den reelen Zahlen. Ein grosser Teil der Analysis benutzt die reelen Zahlen aber es gibt immer noch Operationen die nicht abgeschlossen sind für reele Zahlen. Betrachten wir z.B. folgende Gleichung

$$
\begin{align*}
	x^2 &= 0 \\
	x^2 &= -1 \\
	x &= \sqrt{-1} = ?
\end{align*}
$$

## Imaginäre Einheit
Wir definieren die Zahl $i$ als imaginäre Einheit
$$i=\sqrt{-1}$$

### Potenzen der imaginären Einheit
$$
\begin{align*}
	i   &= \sqrt{-1} \\
	i^2 &= (\sqrt{-1})^2 =-1 \\
	i^3 &= i^2i=(-1)i = -i \\
	i^4 &= i^2i^2 = (-1)(-1)=1 \\
	i^5 &= i^4i=i
\end{align*}
$$

Wir sehen also ein wiederholendes Muster und können also mehr allgemein formulieren

$$i^{k+4n}=i^k, \forall k,n \in \mathbb{Z}$$

somit könnn wir z.B für $i^{69}=i^{1+68}=i^{1+4\cdot17}=i$

??? ad-example "Beispiel Gleichungen mit komplexe Zahlen lösen 1"

	$$\begin{align*}
	x^2 + 4 = 0 \\
	x^2 = -4 \\
	x_{1,2}=\pm \sqrt{-4} = \pm \sqrt{4} \sqrt{-1} = \pm 2i \\
	\end{align*}$$

--- admonition

??? ad-example "Beispiel Gleichungen mit komplexe Zahlen lösen 2"

	$$\begin{align*}
	x^2 + x + 1 = 0 \\
	(x+\frac{1}{2})(x+\frac{1}{2}) + \frac{3}{4} = 0 \\
	(x + \frac{1}{2})^2 = -\frac{3}{4} \\
	x + \frac{1}{2} = \pm \sqrt{-\frac{3}{4}} \\
	x = -\frac{1}{2} \pm \sqrt{-\frac{3}{4}} \\
	x = -\frac{1}{2} \pm \sqrt{\frac{3}{4}}\sqrt{-1}
	x_{1,2} = -\frac{1}{2} \pm \frac{\sqrt{3}}{2}i
	\end{align*}$$

--- admonition

## Komplexe Zahlen
Wir definieren die komplexe Zahl $z$ wie gefolgt

$$z=a+bi \text{ mit } a,b \in \mathbb{R}$$

wir bezeichnen $a$ als Realteil und $bi$ als Imaginärteil. Die Menge der komplexen Zahlen wird wie gefolgt definiert

$$\mathbb{C}=\{z|z=a+bi \text{ mit } a,b \in \mathbb{R}\}$$

Die Menge der komplexen Zahlen enthält immernoch die Menge der reelen Zahlen. Dies ist einfach zu sehen, da sich jede reele Zahl $r$ als komplexe Zahl $z = r + 0i$ schreiben lässt somit ist $\mathbb{R} \subset \mathbb{C}$

### Gleichheit von Komplexe Zahlen

### Komplexe Zahlen addieren und subtrahieren

### Komplexe Zahlen multiplizieren

### Komplexe Zahlen potenzieren

### Komplexe Konjugation

### Komplexe Zahlen dividieren

## Gauss'sche Zahlenebene

### Komplexe Zahlen im Kartesischem Koordinatensystem

### Komplexe Zahlen im Polarkoordinatensystem

### Betrag einer komplexen Zahl

### Argument einer komplexen Zahl

## Goniometrische Darstellung