# Stochastische Prozesse
Ein stochastischer Prozess beschreibt die Zustände eines Systems zu einem bestimmten Zeitpunkt welche vom Zufall beeinflusst sind.

Für jeden Zeitpunkt $t \in T \subset \mathbb{R}$ beschreibt die Zufallsvariable $X_t: \Omega \mapsto I$ den Zustand eines Systems zum Zeitpunkt $t$. Dann heisst $(X_t, t\in T)$ oder kurz $(X_t)$ **stochastischer Prozess mit Zustandsraum** $I$. Wir beschränken uns hier auf Prozesse mit diskreter Zeit und diskretem Zustandsraum, also sind beide endlich abzählbar ($\mathbb{N}, \mathbb{Z}$).

## Markow-Kette
Bei vielen Systemen hängt der Folgezustand nur vom aktuellen Zustand ab, und nicht noch von allen Zuständen davor. Solche Prozesse nennt man Markow-Ketten. Mathematische ausgedrückt sieht das dann so aus für $(X_n,n\in\mathbb{N})$

$$P(X_n=i_n | X_{n-1}=i_{n-1},...,X_0=i_o)=P(X_n=i_n | X_{n-1}=i_{n-1})$$

hierbei sind alle $i_0,...,i_n \in I$. Ein Beispiel hier wäre, dass wenn ein Server ohne Probleme läuft, dann hat er mit 0.9 Wahrscheinlichkeit am nächsten Tag auch kein Problem. Hat er jedoch ein Problem dann hat er mit 0.5 Wahrscheinlichkeit am nächsten Tag immer noch ein Problem.

Wenn nicht nur die ganze Historie sondern auch der Tag keine Rolle spielt dann ist es eine homogene **Markow-Kette** (HMK). Dies wäre nicht der Fall wenn die Wahrscheinlichkeit, dass am Sonntag der Server noch Probleme hat, wenn er am Samstag schon ein Problem hat anders ist also alle andere Tage (Obwohl dies sehr wahrscheinlich der Fall ist weil niemand am Sonntag arbeitet um den Server zu reparieren). Eine Markow-Kette ist also homogen, wenn die Übergangswahrscheinlichkeiten für alle $n$ gleich sind.

$$P(X_n=j|X_{n-1}=i), (i,j\in I)$$

### Übergangs-Matrix / Graph

In diesem Fall heisst die Matrix $P=(p_{ij})$ eine Übergangsmatrix wobei $P_{ij}=P(X_n=j|X_{n-1}=i)$ (Zeile=$i$ und Spalte=$j$). Wichtig hierbei ist, dass die Summe der Reihen 1 ergeben weil die Wahrscheinlichkeiten normalisiert sind.

![markowKetteUebergangsmatrix](markowKetteUebergangsmatrix.png)

Oftmals werden Markow-Ketten auch mit Hilfe von einem Übergangsgraph dargestellt.

![markowKetteUebergangsgraph](markowKetteUebergangsgraph.png)

### Zustände in der Zukunft
Mit der Übergangsmatrix können wir Zustände des Systems in der Zukunft berechnen solange wir den Startwert kennen in dem wir folgendes machen

$$P(X_{n+m}=j|X-n=i) \text{ ist der ij-te Eintrag der Matrix } P^m$$

Jedoch ist der Startwert nicht immer bekannt dieser kann auch zufällig sein. Zum Beispiel kann ein Server mit 1% Wahrscheinlichkeit beim liefern schon kaputt gehen. Man hat also eine Startverteilung $P(X_0=i)$ für alle $i \in I$. Einen nicht zufälligen also festen Startwert $X_0=s$ kann man auch so modellieren $P(X_0=s)=1$ für all andere $i\neq s,$ $P(X_0=i)=0$.

Der Vektor mit den Einträgen $P(X_0=i)$ für alle $i \in I$ bezeichnet man meistens mit $\pi_0$. Mit $\pi_n$ bezeichnet man den Vektor mit den Einträgen für $P(X_n=i)$ für alle $i \in I$. Daraus folgt dann

$$\pi_n=\pi_0 \cdot P^n$$

