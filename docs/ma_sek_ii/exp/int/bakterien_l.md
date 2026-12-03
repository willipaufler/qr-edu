# Wachstum einer Bakterienkultur - Lösung

Gegeben sind der Anfangsbestand $B(0) = 120$ (in Tausend) und die Wachstumsrate $w(t) = 40 \cdot e^{-0{,}2t}$ (in Tausend pro Stunde) für $t \ge 0$.

---

### Teilaufgabe a)

Zunächst stellen wir die Bestandsfunktion $B(t)$ für $t \ge 0$ auf. Eine Stammfunktion von $w(t)$ lautet $W(t) = -200 \cdot e^{-0{,}2t}$. Damit ergibt sich:
$$
\begin{aligned}
B(t) &= B(0) + \int_{0}^{t} 40 \cdot e^{-0{,}2x}\,\mathrm{d}x \\\\
&= 120 + \Bigl[-200 \cdot e^{-0{,}2x}\Bigr]_{0}^{t} \\\\
&= 120 + \bigl(-200 \cdot e^{-0{,}2t} - (-200 \cdot e^{0})\bigr) \\\\
&= 120 - 200 \cdot e^{-0{,}2t} + 200 \\\\
&= 320 - 200 \cdot e^{-0{,}2t}.
\end{aligned}
$$

Für $t = 5$ erhalten wir:
$$
\begin{aligned}
B(5) &= 320 - 200 \cdot e^{-0{,}2 \cdot 5} \\\\
&= 320 - 200 \cdot e^{-1} \approx 320 - 73{,}58 = 246{,}42.
\end{aligned}
$$

Nach $5\text{ Stunden}$ beträgt der Bestand etwa **$246{,}4\text{ Tausend}$** Bakterien.

---

### Teilaufgabe b)

Der Anfangsbestand beträgt $120\text{ Tausend}$; eine Verdopplung entspricht also einem Bestand von **$240\text{ Tausend}$** Bakterien. Wir setzen $B(t) = 240$:
$$
\begin{aligned}
320 - 200 \cdot e^{-0{,}2t} &= 240 \\\\
-200 \cdot e^{-0{,}2t} &= -80 \\\\
e^{-0{,}2t} &= 0{,}4 \\\\
-0{,}2t &= \ln(0{,}4) \\\\
t &= \frac{\ln(0{,}4)}{-0{,}2} = -5 \cdot \ln(0{,}4) \approx 4{,}58.
\end{aligned}
$$

Der Anfangsbestand hat sich nach etwa **$4{,}58\text{ Stunden}$** (ca. $4\text{ Stunden}$ und $35\text{ Minuten}$) verdoppelt.

---

### Teilaufgabe c)

Der Zuwachs der Bakterienkultur vom Beginn bis zu einem beliebigen Zeitpunkt $t \ge 0$ wird durch das bestimmte Integral beschrieben:
$$
\begin{aligned}
\int_{0}^{t} 40 \cdot e^{-0{,}2x}\,\mathrm{d}x &= \Bigl[-200 \cdot e^{-0{,}2x}\Bigr]_{0}^{t} \\\\
&= -200 \cdot e^{-0{,}2t} + 200 \\\\
&= 200 - 200 \cdot e^{-0{,}2t}.
\end{aligned}
$$

Da die natürliche Exponentialfunktion stets positiv ist, gilt $e^{-0{,}2t} > 0$ und damit auch $200 \cdot e^{-0{,}2t} > 0$ für alle $t \ge 0$. Somit wird von $200$ immer eine positive Zahl abgezogen, sodass der Zuwachs zu jedem Zeitpunkt $t$ echt kleiner als $200\text{ Tausend}$ bleibt:
$$
\begin{aligned}
\int_{0}^{t} 40 \cdot e^{-0{,}2x}\,\mathrm{d}x &= 200 - 200 \cdot e^{-0{,}2t} < 200.
\end{aligned}
$$

Zusammen mit dem Anfangsbestand von $120\text{ Tausend}$ gilt für den Gesamtbestand $B(t)$ zu jedem Zeitpunkt $t \ge 0$:
$$
\begin{aligned}
B(t) &= 120 + \int_{0}^{t} 40 \cdot e^{-0{,}2x}\,\mathrm{d}x = 320 - 200 \cdot e^{-0{,}2t} < 320.
\end{aligned}
$$

Der Bestand der Bakterienkultur bleibt daher zu jedem Zeitpunkt unter **$320\text{ Tausend}$** (bzw. $320\,000$) Bakterien und kann diesen Wert weder erreichen noch überschreiten.