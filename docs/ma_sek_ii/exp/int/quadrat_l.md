# Zerlegtes Quadrat - Lösung

Gegeben ist das Einheitsquadrat mit den Eckpunkten $A(-0{,}5 \mid -0{,}5)$, $B(0{,}5 \mid -0{,}5)$, $C(0{,}5 \mid 0{,}5)$ und $D(-0{,}5 \mid 0{,}5)$ (Flächeninhalt $A_{\text{Quadrat}} = 1 \cdot 1 = 1\text{ FE}$) sowie $f(x) = e^x - 1$.

---

### Teilaufgabe a)

Zunächst bestimmen wir die Schnittstelle $x_0$ des Graphen von $f$ mit der oberen Quadratkante $y = 0{,}5$:
$$
\begin{aligned}
f(x) &= 0{,}5 \\\\
e^x - 1 &= 0{,}5 \\\\
e^x &= 1{,}5 \\\\
x &= \ln(1{,}5) \approx 0{,}4055
\end{aligned}
$$

Da $-0{,}5 < \ln(1{,}5) < 0{,}5$ gilt, schneidet der Graph die obere Seite des Quadrats bei $x_0 = \ln(1{,}5)$. Die Fläche oberhalb von $f$ innerhalb des Quadrats ergibt sich über das Integral der Differenzfunktion $0{,}5 - f(x)$ von $-0{,}5$ bis $\ln(1{,}5)$:
$$
\begin{aligned}
A_{\text{oben}} &= \int_{-0{,}5}^{\ln(1{,}5)} \bigl(0{,}5 - f(x)\bigr)\,\mathrm{d}x \\\\
&= \int_{-0{,}5}^{\ln(1{,}5)} \bigl(1{,}5 - e^x\bigr)\,\mathrm{d}x \\\\
&= \Bigl[1{,}5x - e^x\Bigr]_{-0{,}5}^{\ln(1{,}5)} \\\\
&= \bigl(1{,}5\ln(1{,}5) - 1{,}5\bigr) - \bigl(-0{,}75 - e^{-0{,}5}\bigr) \\\\
&= 1{,}5\ln(1{,}5) + e^{-0{,}5} - 0{,}75 \approx 0{,}4647
\end{aligned}
$$

Bei einem Gesamtflächeninhalt von $1\text{ FE}$ liegen somit etwa **$46{,}47\,\%$** der Quadratfläche oberhalb von $f$.

---

### Teilaufgabe b)

Der Term $0{,}5^2 = 0{,}25$ entspricht dem Teilquadrat im **2. Quadranten**. Der gegebene Ansatz suggeriert somit, dass das Flächenstück zwischen der $x$-Achse und $f$ im **3. Quadranten** und das Flächenstück zwischen der $y$-Achse, der oberen Kante $y = 0{,}5$ und $f$ im **1. Quadranten** gleich groß sind.

Das lässt sich rechnerisch direkt widerlegen:
$$
\begin{aligned}
\int_{0}^{\ln(1{,}5)} \bigl(0{,}5 - f(x)\bigr)\,\mathrm{d}x &\approx 0{,}1082 \quad \text{und} \quad -\int_{-0{,}5}^{0} f(x)\,\mathrm{d}x \approx 0{,}1065
\end{aligned}
$$
Die beiden Teilflächen sind offensichtlich nicht gleich groß.

Für „kleine Quadrate“ um den Ursprung liegen die Werte noch nah beieinander, bei größeren Quadraten weichen die Ergebnisse jedoch immer stärker voneinander ab: $f$ besitzt für $x \to -\infty$ eine waagerechte Asymptote bei $y = -1$, aber keine senkrechte Asymptote im Positiven. Der Graph ist also **nicht symmetrisch zur Winkelhalbierenden $y = -x$**, weshalb dieser Ansatz nicht verwendet werden kann.

---

### Teilaufgabe c)

Das verschobene Quadrat besitzt weiterhin die Seitenlänge $1$ (Flächeninhalt $1\text{ FE}$) und liegt mit der unteren linken Ecke bei $A(a \mid f(a))$ im ersten Quadranten.

* **Erläuterung von I) $f(x_0) = f(a) + 1$:**
  $f(a)$ ist die $y$-Koordinate der unteren Quadratseite. Da die Seitenlänge $1$ beträgt, liegt die obere Quadratseite auf der Höhe $y = f(a) + 1$. Mit der Gleichung $f(x_0) = f(a) + 1$ wird die Schnittstelle $x_0$ des Graphen von $f$ mit der oberen Seite des Quadrats bestimmt.

* **Erläuterung von II) $\int_{a}^{x_0} \bigl(f(a) + 1 - f(x)\bigr)\,\mathrm{d}x = 0{,}2$:**
  Die obere Seite $y = f(a) + 1$ wird als obere Begrenzungsfunktion aufgefasst. Das bestimmte Integral der Differenzfunktion $\bigl(f(a) + 1\bigr) - f(x)$ im Intervall von $a$ (der $x$-Koordinate von $A$) bis zur Schnittstelle $x_0$ berechnet das Flächenstück oberhalb von $f$ innerhalb des Quadrats. Ein Teilungsverhältnis von $1 : 4$ besagt, dass dieses gesuchte Flächenstück ein Fünftel der Gesamtfläche ($1\text{ FE}$) einnimmt, also exakt **$0{,}2\text{ FE}$** beträgt.