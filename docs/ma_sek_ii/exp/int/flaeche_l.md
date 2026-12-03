# Flächen zwischen Graphen (ohne Hilfsmittel) - Lösung

Gegeben sind $f(x) = e^x - 1$ und $g(x) = e^{-x} - 1$.

---

### Teilaufgabe a)

Zunächst bestimmen wir die Nullstelle von $f$:
$$
\begin{aligned}
e^x - 1 &= 0 \iff e^x = 1 \iff x = 0.
\end{aligned}
$$
Im Intervall $[0; \ln(3)]$ gilt $f(x) \ge 0$. Der Flächeninhalt beträgt somit:
$$
\begin{aligned}
A &= \int_{0}^{\ln(3)} \bigl(e^x - 1\bigr)\,\mathrm{d}x \\\\
&= \Bigl[e^x - x\Bigr]_{0}^{\ln(3)} \\\\
&= \bigl(e^{\ln(3)} - \ln(3)\bigr) - \bigl(e^0 - 0\bigr) \\\\
&= \bigl(3 - \ln(3)\bigr) - 1 \\\\
&= 2 - \ln(3).
\end{aligned}
$$
Der Flächeninhalt beträgt exakt **$2 - \ln(3)\text{ FE}$**.

---

### Teilaufgabe b)

1. **Schnittpunkt bestimmen:**
   $$
   \begin{aligned}
   f(x) &= g(x) \\\\
   e^x - 1 &= e^{-x} - 1 \\\\
   e^x &= e^{-x} \\\\
   x &= -x \iff x = 0.
   \end{aligned}
   $$
   Die Graphen schneiden sich bei $x = 0$.

2. **Lage der Graphen und Symmetrie nutzen:**
    * Für $x \in [-\ln(2); 0]$ gilt $g(x) \ge f(x)$ (z. B. $g(-\ln(2)) = 1$ und $f(-\ln(2)) = -0{,}5$).
    * Für $x \in [0; \ln(2)]$ gilt $f(x) \ge g(x)$.
   Da $g(x) = f(-x)$ gilt, sind die beiden Teilflächen achsensymmetrisch zur $y$-Achse und gleich groß:
   $$
   \begin{aligned}
   A &= 2 \cdot \int_{0}^{\ln(2)} \bigl(f(x) - g(x)\bigr)\,\mathrm{d}x \\\\
   &= 2 \cdot \int_{0}^{\ln(2)} \bigl((e^x - 1) - (e^{-x} - 1)\bigr)\,\mathrm{d}x \\\\
   &= 2 \cdot \int_{0}^{\ln(2)} \bigl(e^x - e^{-x}\bigr)\,\mathrm{d}x \\\\
   &= 2 \cdot \Bigl[e^x + e^{-x}\Bigr]_{0}^{\ln(2)} \\\\
   &= 2 \cdot \Bigl(\bigl(e^{\ln(2)} + e^{-\ln(2)}\bigr) - \bigl(e^0 + e^0\bigr)\Bigr) \\\\
   &= 2 \cdot \bigl((2 + 0{,}5) - (1 + 1)\bigr) \\\\
   &= 2 \cdot (2{,}5 - 2) = 2 \cdot 0{,}5 = 1.
   \end{aligned}
   $$
   Der Flächeninhalt beträgt exakt **$1\text{ FE}$**.

---

### Teilaufgabe c)

Im Intervall $[0; a]$ mit $a > 0$ gilt $f(x) \ge g(x)$. Damit ergibt sich für den Flächeninhalt:
$$
\begin{aligned}
A(a) &= \int_{0}^{a} \bigl(f(x) - g(x)\bigr)\,\mathrm{d}x \\\\
&= \int_{0}^{a} \bigl(e^x - e^{-x}\bigr)\,\mathrm{d}x \\\\
&= \Bigl[e^x + e^{-x}\Bigr]_{0}^{a} \\\\
&= e^a + e^{-a} - 2.
\end{aligned}
$$

Wir setzen $A(a) = 2{,}25$:
$$
\begin{aligned}
e^a + e^{-a} - 2 &= 2{,}25 \\\\
e^a + e^{-a} - 4{,}25 &= 0 \quad | \cdot e^a \\\\
e^{2a} - \frac{17}{4}e^a + 1 &= 0.
\end{aligned}
$$

Mit der Substitution $z = e^a$ ($z > 1$, da $a > 0$) erhalten wir die quadratische Gleichung:
$$
\begin{aligned}
z^2 - \frac{17}{4}z + 1 &= 0 \\\\
z_{1/2} &= \frac{17}{8} \pm \sqrt{\left(\frac{17}{8}\right)^2 - 1} \\\\
&= \frac{17}{8} \pm \sqrt{\frac{289}{64} - \frac{64}{64}} \\\\
&= \frac{17}{8} \pm \sqrt{\frac{225}{64}} \\\\
&= \frac{17}{8} \pm \frac{15}{8}.
\end{aligned}
$$

Daraus ergeben sich die beiden Lösungen:
$$
\begin{aligned}
z_1 &= \frac{32}{8} = 4 \quad \text{und} \quad z_2 = \frac{2}{8} = 0{,}25.
\end{aligned}
$$

Da $a > 0$ gefordert ist, muss $z = e^a > 1$ gelten. Damit entfällt $z_2 = 0{,}25$, und aus $z_1 = 4$ folgt:
$$
\begin{aligned}
e^a &= 4 \iff a = \ln(4).
\end{aligned}
$$

Für **$a = \ln(4)$** besitzt die Fläche zwischen den Graphen im Intervall $[0; a]$ exakt den Inhalt $2{,}25\text{ FE}$.