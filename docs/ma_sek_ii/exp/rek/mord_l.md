# Mord in Expoville - Lösung

### 1. Modell des beschränkten Zerfalls aufstellen

Da die Körpertemperatur höchstens auf die Umgebungstemperatur abfallen kann, bildet $y = 20$ eine waagerechte Asymptote (Schranke $S = 20$).

Der allgemeine Ansatz für den beschränkten Zerfall lautet:
$$
\begin{aligned}
f(t) &= 20 + a \cdot e^{-k \cdot t}
\end{aligned}
$$

Es bietet sich an, im Modell $t = 0$ auf Mitternacht ($24{:}00\text{ Uhr}$) zu legen und die Zeit $t$ in Stunden anzugeben. Aus den beiden Messwerten folgen die Bedingungen:
$$
\begin{aligned}
f(0) &= 30{,}5 \quad \text{und} \quad f(2) = 24{,}5
\end{aligned}
$$

Aus $f(0) = 30{,}5$ ergibt sich direkt $20 + a \cdot e^0 = 30{,}5 \implies a = 10{,}5$. Durch Einsetzen von $f(2) = 24{,}5$ (bzw. mittels CAS) erhält man:
$$
\begin{aligned}
20 + 10{,}5 \cdot e^{-2k} &= 24{,}5 \\\\
e^{-2k} &= \frac{4{,}5}{10{,}5} = \frac{3}{7} \\\\
k &= -\frac{1}{2} \cdot \ln\left(\frac{3}{7}\right) \approx 0{,}42365
\end{aligned}
$$

Die Funktionsgleichung lautet somit:
$$
\begin{aligned}
f(t) &= 20 + 10{,}5 \cdot e^{-0{,}42365 \cdot t}
\end{aligned}
$$

---

### 2. Alibi überprüfen

Um $23{:}15\text{ Uhr}$ ($45\text{ Minuten} = 0{,}75\text{ Stunden}$ vor Mitternacht, also $t = -0{,}75$) betrug die Temperatur der Leiche:
$$
\begin{aligned}
f(-0{,}75) &= 20 + 10{,}5 \cdot e^{-0{,}42365 \cdot (-0{,}75)} \approx 34{,}2\,^\circ\text{C}
\end{aligned}
$$

Da die normale Körpertemperatur eines lebenden Menschen deutlich höher liegt (ca. $36{,}5\,^\circ\text{C}$ bis $37{,}4\,^\circ\text{C}$), war **Wallet-Walter** um $23{:}15\text{ Uhr}$ bereits tot. Weil **Mining-Mike** bis $23{:}15\text{ Uhr}$ ein Alibi in der *AlgeBAR* hat, kommt er **nicht** als Tatverdächtiger infrage.

---

### 3. Nicht gefragt, aber „rechnenswert“: Todeszeitpunkt eingrenzen

Je nach angenommener normaler Körpertemperatur eines gesunden Menschen zwischen $36{,}5\,^\circ\text{C}$ und $37{,}4\,^\circ\text{C}$ lässt sich der genaue Todeszeitpunkt eingrenzen:

* **Für $36{,}5\,^\circ\text{C}$:**
  $$
  \begin{aligned}
  f(t) &= 36{,}5 \iff t \approx -1{,}067\text{ h} \quad (\text{ca. } 1\text{ h } 4\text{ min vor Mitternacht} \rightarrow \mathbf{22{:}56\text{ Uhr}})
  \end{aligned}
  $$

* **Für $37{,}4\,^\circ\text{C}$:**
  $$
  \begin{aligned}
  f(t) &= 37{,}4 \iff t \approx -1{,}192\text{ h} \quad (\text{ca. } 1\text{ h } 12\text{ min vor Mitternacht} \rightarrow \mathbf{22{:}48\text{ Uhr}})
  \end{aligned}
  $$

Der Todeszeitpunkt lag demnach zwischen **$22{:}48\text{ Uhr}$ und $22{:}56\text{ Uhr}$**.