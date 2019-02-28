# Konzepte

## Nur Lidar
Lidar für Lokalisierung und Hinderniserkennung

\+ Nur 1 Sensor

\+ Ausgereift

\- Teuer

## "Theodolit" + IR/US

\- Zeitaufwand

\+ Kostengünstig


## Nur omnidirektionale Kamera

\+ Nur 1 Sensor

\- Algorithmischer Aufwand/Robustheit

## GPS/dGPS + IR/US

# Optische Sensoren

## Lidar

-- (Sehr) teuer

Messgrößen:

* Entfernung 
* Reflektivität

über Winkel

Unterstützt:

* Künstliche Landmarken (Reflektoren)
* Scan Matching
* Direkte Hinderniserkennung

### Produkte

#### 360 Grad

[[https://www.robotshop.com/en/rotational.html]]

[[https://www.dronezon.com/learn-about-drones-quadcopters/best-lidar-sensors-for-drones-great-uses-for-lidar-sensors/]]

[[https://autonomoustuff.com/product-category/lidar/page/3/]]

#### Einzelstrahl

[[https://www.micro-epsilon.de/displacement-position-sensors/laser-distance-sensor/optoNCDT_ILR_1030_1031/]]

#### Auswahl

|Hersteller|Modell|360°|nominelle Reichweite|Preis|Reflektionssignal|Outdoor|
|---|---|---|---|---|---|---|
|Slamtec|RPLIDAR A3|Ja|25 m|[499/599 EUR](https://www.robotshop.com/eu/en/slamtec-rplidar-a3-360-laser-scanner-25-m.html)|Ja ("Quality")|Ja|
|YLIDAR|G4    |Ja|16 m| |
|YLIDAR|F4 Pro|Ja|12 m|[157/186 EUR](https://www.robotshop.com/de/de/ydlidar-f4-pro-360-laserscanner.html)|
|YLIDAR|F4    |Ja|12 m| |
|LeddarTech|LeddarOne|Nein|40 m  |115 USD|   |   |
|Garmin|LIDAR-Lite v3|   |   |   |   ||
|Hokoyu|   |Ja||>1000 EUR|||  
|Sick/IBEO|LD|Ja||>3000 EUR|||  
|Velodyne|Puck|Ja||>4000 EUR|||
|Sparkfun|TF03|Nein|180 m|229 USD|||

## Kamera

\+ preiswert

Messgrößen

* Farbwert
* Sättigung
* Helligkeit

über Rasterbild

Unterstützt

* Künstliche Landmarken (Shapes, 2D-Codes)
* Singuläre Punkte / Features (SIFT, SURF, ...) / Visuelle Odometrie

#### Produkte

https://pixycam.com/pixy2/ "Color Codes"

OpenMV

## Omnidirektionale Kamera

### Catadioptric

[Vision-Based Localization and Mapping for an Autonomous Mower](https://www.google.com/url?sa=t&source=web&rct=j&url=http://vigir.missouri.edu/~gdesouza/Research/Conference_CDs/IEEE_IROS_2013/media/files/0814.pdf&ved=2ahUKEwia1Iy-ktrgAhVG06YKHa1ZBp0QFjAIegQICBAB&usg=AOvVaw3UgHW0Zrt4241eJGd9E644)

### Multilens

#### Produkte

https://www.ptgrey.com/ladybug5-360-degree-usb3-spherical-camera-systems

https://shop.360rize.com/product/360rize-pro6l-tcs-360-plug-n-play-rig-for-gopro-hero4/

# Funk/RTLS

## GPS/dGPS/RTK

\+ Ausgereift

\- Verschattung durch Bäume

\+ Keine eigene Infrastruktur erforderlich (außer ggf. Basis)

\+ Kann nicht verschmutzen

\+ Unempfindlich gegen Störlicht

https://hackaday.com/2017/03/01/where-are-the-autonomous-lawnmowers/

http://grauonline.de/wordpress/?page_id=1468

### Produkte

[Reach M+](https://emlid.com/reach/)

[SparkFun GPS-RTK2](https://www.sparkfun.com/products/15136)

[ArduSimple simpleRTK2B](https://www.ardusimple.com/store/)

Oxford/OxTS (zu teuer/zu groß)

## LPS

https://www.robotshop.com/en/indoor-navigation-positioning-system-starter-set-case-433mhz.html

[An Outdoor High-Accuracy Local Positioning System for an Autonomous Robotic Golf Greens Mower](https://www.google.com/url?sa=t&source=web&rct=j&url=https://pdfs.semanticscholar.org/9d68/297327ab83f62e4c3ffefc0b72391139fa06.pdf&ved=2ahUKEwia1Iy-ktrgAhVG06YKHa1ZBp0QFjACegQIAhAB&usg=AOvVaw2Q0XXfprQrd2YLZTMcJtQ6)

OpenRTLS

[Pozyx](https://www.pozyx.io/shop/product/developer-s-kit-65)

https://www.elektroniknet.de/design-elektronik/halbleiter/radino32-radio-modul-als-rtls-baustein-146524.html

# Landmarken/Features

||Natürlich|Künstlich/Passiv|Künstlich/Aktiv|Codiert|Andere|
|---|---|---|---|---|---|
|Lidar||||1D-Barcodes|
|Kamera||||2D-Barcodes [AprilTag](https://april.eecs.umich.edu/software/apriltag) ArUco||

### Künstliche Landmarken

#### Uncodiert

#### Codiert

Z.B. ähnlich Barcode

#### Produkte

* [[3M 3000X|http://multimedia.3m.com/mws/media/590245O/3m-prismatic-remote-sensing-target-3000x-flyer.pdf]]
* [[Sick REF_PLUS|https://www.sick.com/de/de/ref-plus-r50/p/p243738]]

![](https://cdn.sick.com/media/150/0/20/020/IM0037020.png)

#### Aktive Landmarken

IR LED

Reichweite?

# Algorithmen
## Absolute Verfahren

### Triangulation
* Mindestens drei Landmarken sichtbar
* Positionierung der Landmarken untereinander muss bekannt sein
* Bestimmung der Ego-Pose über Winkel zu den Landmarken

Laser: +  
Kamera: +

### Trilateration
* Mindestens drei Landmarken sichtbar
* Positionierung der Landmarken untereinander muss bekannt sein
* Bestimmung der Ego-Pose über Abstände zu den Landmarken

Laser: ++  
Kamera: -

## Relative Verfahren

### Odometrie

### IMU

## Fusion

### Kalman-Filter

Standard