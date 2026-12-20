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
R=\frac{\rho\cdot l}{w \cdot t}=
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
\varepsilon_1=\frac{\Delta V_1}{V_{LSB}} = \frac{182\ \mu\mathrm{V}}{76{,}29\ \mu\mathrm{V}} = 2{,}38\ \mathrm{LSB}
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
\varepsilon_2=\frac{\Delta V_2}{V_{LSB}} = \frac{358\ \mu\mathrm{V}}{76{,}29\ \mu\mathrm{V}} = 4{,}69\ \mathrm{LSB}
$$

**Approccio alternativo con impedenza**

Se invece di sommare aritmeticamente $R$ e $X_L$ si usa il modulo dell'impedenza della pista,

$$
|Z|=\sqrt{R^2+X_L^2} = 0{,}253\ \Omega
$$

<img src="es1c.png" width="300">

$V_C = 4{,}9997468\ \mathrm{V}$

$$
\Delta V_3 = V_S - V_C = 5\ \mathrm{V} - 4{,}9997468\ \mathrm{V} = 253\ \mu\mathrm{V}
$$

**Errore di misura**

$$
\varepsilon_3=\frac{\Delta V_3}{V_{LSB}} = \frac{253\ \mu\mathrm{V}}{76{,}29\ \mu\mathrm{V}} = 3{,}32\ \mathrm{LSB}
$$


**Confronto**: l'approccio con la resistenza equivalente sovrastima l'errore ($4{,}69$ LSB contro $3{,}32$ LSB) perché somma aritmeticamente i contributi di $R$ e $X_L$, anziché calcolare correttamente il modulo

### Conclusioni

- **Errori di misura** (con $V_{LSB} = 76{,}29\ \mu\mathrm{V}$): solo $R$ ($0{,}182\ \Omega$) produce $2{,}38\ \mathrm{LSB}$; con $\vert{}Z\vert{}$ ($0{,}253\ \Omega$ a $200\ \mathrm{kHz}$) l'errore sale a $3{,}32\ \mathrm{LSB}$.
- **Somma resistiva vs. modulo**: usare $R + X_L$ come resistenza equivalente sovrastima l'errore ($4{,}69\ \mathrm{LSB}$) per somma aritmetica; una simulazione `.ac` con induttore reale restituisce il caso con $\vert{}Z\vert{}$.
- **Dipendenza dalla frequenza**: a $200\ \mathrm{kHz}$ l'impatto resta contenuto e comparabile tra $R$ e $X_L$ ($0{,}176\ \Omega$), ma al crescere della frequenza il partitore filtrante $R$-$L$ fa dominare l'induttanza (es. $X_L \approx 8{,}8\ \Omega$ a $10\ \mathrm{MHz}$).