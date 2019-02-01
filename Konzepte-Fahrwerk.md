# Kinematik

![Fahrwerke](https://upload.wikimedia.org/wikipedia/de/5/55/Fahrwerke.png)
_Quelle: https://de.wikipedia.org/wiki/Fahrerloses_Transportfahrzeug_

## Differentialantrieb

Tex  
<img src="https://latex.codecogs.com/svg.latex?v_{L}=\omega\cdot\left(r_M-\frac{w}{2}\right)" />  
<img src="https://latex.codecogs.com/svg.latex?v_{R}=\omega\cdot\left(r_M+\frac{w}{2}\right)" />  
<img src="https://latex.codecogs.com/svg.latex?\omega=\frac{v_{R,R}-v_{R,L}}{w}" />  

Pseudocode

    vL = omega * (r + w/2)  
    vR = omega * (r + w/2)  
    omega = (vR-vL)/w




