## Errori dovuti alla R e L dei collegamenti

Dato lo schema, assumendo una pista PCB di rame di:
- larghezza $w = 250\ \mu\mathrm{m}$
- spessore $t = 38\ \mu\mathrm{m}$
- lunghezza $l = 10\ \mathrm{cm}$
- resistività $\rho = 17{,}241 \cdot 10^{-9}\ \Omega\,\mathrm{m}$

calcolare l'errore di misura in termini di LSB equivalenti, nei casi:
1. introdotto dalla resistenza $R$ della pista
2. introdotto dalla serie R-L, con $L = 140\ \mathrm{nH}$

Dati ADC:
- Risoluzione $N = 16\ \mathrm{bit}$
- Range dinamico $V_{FS} = 5\ \mathrm{V}$
- $R_{in} = 5\ \mathrm{k}\Omega$
- Sampling rate $f_s = 200\ \mathrm{kHz}$

**Calcolo LSB**

$$
V_{LSB}=\frac{V_{FS}}{2^N}=\frac{5\ \mathrm{V}}{2^{16}}=76{,}29\ \mu\mathrm{V}
$$

### Caso 1 – Solo la resistenza della pista

**Resistenza della pista**
La sezione è $s = w \cdot t = 250\ \mu\mathrm{m} \cdot 38\ \mu\mathrm{m} = 9{,}5 \cdot 10^{-9}\ \mathrm{m^2}$, quindi:

$$
R=\frac{\rho\, l}{w \cdot t}=
\frac{17{,}241 \cdot 10^{-9}\ \Omega\,\mathrm{m} \cdot 0{,}1\ \mathrm{m}}{9{,}5 \cdot 10^{-9}\ \mathrm{m^2}}
= 0{,}182\ \Omega
$$

La resistenza della pista forma un partitore con la resistenza interna dell'ADC. Simulo su LTspice:

<img src="es1a.png" width="300">

$V_A = 4{,}999818\ \mathrm{V}$

$$
\Delta V_1 = V_S - V_A = 5\ \mathrm{V} - 4{,}999818\ \mathrm{V} = 182\ \mu\mathrm{V}
$$

**Errore di misura**

$$
\varepsilon_1=\frac{\Delta V_1}{V_{LSB}} = \frac{182\ \mu\mathrm{V}}{76{,}29\ \mu\mathrm{V}} \approx 2{,}38\ \mathrm{LSB}
$$

### Caso 2 – Serie R-L ($L = 140\ \mathrm{nH}$)

Valuto l'impedenza della pista alla frequenza di campionamento:

$$
X_L=2\pi f_s L=2\pi \cdot 200\ \mathrm{kHz} \cdot 140\ \mathrm{nH} = 0{,}176\ \Omega
$$

Aggiungo la reattanza equivalente al circuito come resistenza e simulo:

<img src="es1b.png" width="300">

$V_B = 4{,}9996419\ \mathrm{V}$

$$
\Delta V_2 = V_S - V_B = 5\ \mathrm{V} - 4{,}9996419\ \mathrm{V} = 358\ \mu\mathrm{V}
$$

**Errore di misura**

$$
\varepsilon_2=\frac{\Delta V_2}{V_{LSB}} = \frac{358\ \mu\mathrm{V}}{76{,}29\ \mu\mathrm{V}} \approx 4{,}69\ \mathrm{LSB}
$$

**Approccio alternativo con impedenza**

Se invece di sommare aritmeticamente $R$ e $X_L$ si usa il modulo dell'impedenza della pista,

$$
|Z|=\sqrt{R^2+X_L^2} = 0{,}253\ \Omega
$$

si ottiene, con lo stesso partitore su $R_{in}$:

$$
\Delta V_2 = V_s \frac{|Z|}{|Z + R_{in}|} = 5\ \mathrm{V} \cdot \frac{0{,}253}{5000{,}25} = 252{,}8\ \mu\mathrm{V}
$$

$$
\varepsilon_2=\frac{\Delta V_2}{V_{LSB}} = \frac{252{,}8\ \mu\mathrm{V}}{76{,}29\ \mu\mathrm{V}} = 3{,}31\ \mathrm{LSB}
$$

**Confronto**: l'approccio con la resistenza equivalente sovrastima l'errore ($4{,}69$ LSB contro $3{,}31$ LSB) perché somma aritmeticamente i contributi di $R$ e $X_L$, che in realtà si combinano in quadratura. È una stima conservativa (worst case): va bene come misura di sicurezza, ma il valore fisicamente corretto è quello con $|Z|$.

### Osservazioni

- **L'effetto è dominato da $R$, non da $L$**: $X_L \approx 0{,}176\ \Omega$ è dello stesso ordine di $R = 0{,}182\ \Omega$, ma l'errore resta pochi LSB in entrambi i casi.
- **Il valore dipende fortemente da $f_s$**: $X_L$ scala linearmente con la frequenza. A $10\ \mathrm{MHz}$ si avrebbe $X_L \approx 8{,}8\ \Omega$ e l'induttanza diverrebbe l'effetto dominante.
- **Assunzione implicita**: l'errore è valutato alla frequenza di campionamento. Il partitore $R$-$L$ è filtrante, quindi per segnali con contenuto a frequenze diverse l'errore andrebbe valutato in funzione di $f$.
- **Nota sulla simulazione**: sostituire l'induttore con una resistenza equivale a valutare il caso a $200\ \mathrm{kHz}$; con un'analisi `.ac` in LTspice e l'induttore reale si ritroverebbe il valore con $|Z|$.