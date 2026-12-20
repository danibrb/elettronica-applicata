## Errori dovuti alla R e L dei collegamenti.

Dato lo schema, assumendo una pista PCB di rame di:
• larghezza $w= 250\mu m$
• spessore $t= 38\mu m$
• lunghezza $l= 10cm$
• resistività ρ = $17.241*10^{-9}\ \Omega m$

calcolare l’errore di misura in termini di LSB equivalenti, nei
casi:
1. introdotto dalla resistenza R della pista
2. introdotto dalla serie R-L, con L = 140nH
Dati ADC:
• Risoluzione $N= 16 bit$
• Range dinamico $V_{FS}= 5V$
• $Rin = 5k\Omega$
• Sampling rate = 200kHz.

L'errore è la differenza tra la tensione ideale ($V_s$) e quella vista dall'ADC, espressa in LSB:

$$V_{LSB}=\frac{V_{FS}}{2^N}=\frac{5}{2^{16}}=76.29\ \mu V$$

### Caso 1 – Solo la resistenza della pista

**Resistenza della pista.** 
La sezione è $s = w\cdot t = 250 \mu m \cdot 38 \mu m = 9.5·10^{-9} m^2$, quindi:

$$R=\frac{\rho\,\ell}{w\,t}=\frac{17.241\cdot10^{-9}\cdot 0.1}{9.5\cdot10^{-9}}= 0.1815\ \Omega$$

La resistenza della pista forma un partitore con la resistenza interna dell'ADC

**Errore di misura.**

$$  
\Delta V=V_s\frac{R}{R+R_{in}}\approx 181.5\ \mu V  
\quad\Rightarrow\quad  
\boxed{\varepsilon_1=\frac{\Delta V}{V_{LSB}}\approx 2.38\ \text{LSB}}  
$$
