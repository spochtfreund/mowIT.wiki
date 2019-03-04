# Übersicht

![Fahrwerke](https://upload.wikimedia.org/wikipedia/de/5/55/Fahrwerke.png)
_Quelle: https://de.wikipedia.org/wiki/Fahrerloses_Transportfahrzeug_

\+ [Kettenlaufwerk](https://de.m.wikipedia.org/wiki/Kettenfahrzeug#Kettenlaufwerk)

\+ [Rocker-Boogie](https://de.m.wikipedia.org/wiki/Rocker-Bogie)

## Differentialantrieb

:warning: Die Stützrollen müssen drehbar sein!

### Kinematik

[[images/kinematik_differential.svg]]

Tex  
<img src="https://latex.codecogs.com/svg.latex?v_{L}=\omega\cdot\left(r-\frac{w}{2}\right)" />  
<img src="https://latex.codecogs.com/svg.latex?v_{R}=\omega\cdot\left(r+\frac{w}{2}\right)" />  
<img src="https://latex.codecogs.com/svg.latex?\omega=\frac{v_{R}-v_{L}}{w}" />  

Pseudocode

    vL = omega * (r + w/2)  
    vR = omega * (r + w/2)  
    omega = (vR-vL)/w




