# Wachstum einer Bakterienkultur - Tipp

### Teilaufgabe a) Bestand nach $5\text{ Stunden}$
- Beachte, dass $w(t)$ die **Wachstumsrate** (Ableitung des Bestands) angibt und nicht den Bestand selbst.
- Stelle zunächst die Bestandsfunktion $B(t)$ auf: Der Bestand zu einem Zeitpunkt $t$ ergibt sich aus dem Anfangsbestand $B(0) = 120$ plus dem Zuwachs $\int_{0}^{t} w(x)\,\mathrm{d}x$.
- Setze anschließend $t = 5$ ein.

---

### Teilaufgabe b) Zeitpunkt der Verdopplung
- Wie groß ist der Bestand nach einer Verdopplung des Anfangsbestands ($120\text{ Tausend}$)?
- Setze den Term für $B(t)$ gleich diesem Zielwert und löse nach $t$ auf (nutze den natürlichen Logarithmus $\ln$).

---

### Teilaufgabe c) Schranke begründen
- Betrachte den allgemeinen Term für den Zuwachs $\int_{0}^{t} 40 \cdot e^{-0{,}2x}\,\mathrm{d}x$ beziehungsweise die Bestandsfunktion $B(t) = 120 + \int_{0}^{t} 40 \cdot e^{-0{,}2x}\,\mathrm{d}x$ aus Teilaufgabe a).
- Untersuche das Vorzeichen des Exponentialterms $200 \cdot e^{-0{,}2t}$: Welchen Wert kann dieser Term für beliebige Zeiten $t \ge 0$ annehmen, und was bedeutet das für die Differenz $320 - 200 \cdot e^{-0{,}2t}$?