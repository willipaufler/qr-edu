# Zerlegtes Quadrat - Tipp

### Teilaufgabe a) Anteil oberhalb von $f$
- Das Quadrat hat die Seitenlänge $1$ und damit den Flächeninhalt $1\text{ FE}$. Der Anteil der Fläche entspricht daher zahlenmäßig direkt dem Flächeninhalt in $\text{FE}$ (bzw. multipliziert mit $100\,\%$ in Prozent).
- Skizziere dir das Quadrat und den Graphen von $f(x) = e^x - 1$ im Intervall $[-0{,}5; 0{,}5]$. Beachte, dass $f$ bei $x = 0$ eine Nullstelle hat und ab einer bestimmten Stelle $x_0 \in [0; 0{,}5]$ über die obere Quadratkante $y = 0{,}5$ hinauswächst.
- Zerlege den Bereich oberhalb von $f$ innerhalb des Quadrats sinnvoll in Teilflächen (z. B. ein Rechteck bis $x = 0$, ein Flächenstück über $[0; x_0]$ bis zur Kante $y = 0{,}5$ und gegebenenfalls eine Restfläche rechts von $x_0$ bis $0{,}5$).

---

### Teilaufgabe b) Fehler im Ansatz erkennen
- Prüfe zunächst, wo $f(x) = e^x - 1$ im Quadrat verläuft: Für $x < 0$ liegt der Graph *unterhalb* der $x$-Achse (daher ist $\int_{-0{,}5}^{0} f(x)\,\mathrm{d}x < 0$).
- Vergleiche die tatsächliche Teilfläche im Quadrat zwischen der oberen Kante $y = 0{,}5$ und dem Graphen über $[0; x_0]$ mit dem Betrag von $\int_{-0{,}5}^{0} f(x)\,\mathrm{d}x$: Sind beide Flächen wirklich gleich groß? Und was passiert mit dem Bereich rechts von $x_0$ bis $x = 0{,}5$?

---

### Teilaufgabe c) Ansatz I) und II) erläutern
- **Zu I):** Welche $y$-Koordinate hat die obere Quadratseite, wenn die untere Kante bei $y = f(a)$ beginnt und die Seitenlänge $1$ beträgt? Was bedeutet es, diesen $y$-Wert mit $f(x_0)$ gleichzusetzen?
- **Zu II):** Warum wird von $a$ bis $x_0$ integriert? Was gibt der Integrand $f(a) + 1 - f(x)$ geometrisch an, und wie hängt der Wert $0{,}2$ mit dem Flächenverhältnis $1 : 4$ zusammen?