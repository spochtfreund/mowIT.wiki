# Sensoren

## Laser

-- Sehr teuer

Marktübersicht:

[[https://www.dronezon.com/learn-about-drones-quadcopters/best-lidar-sensors-for-drones-great-uses-for-lidar-sensors/]]

[[https://autonomoustuff.com/product-category/lidar/page/3/]]

## Kamera

\+ preiswert

# Algorithmen
## Absolute Verfahren

### Triangulation
* Mindestens drei Landmarken sichtbar
* Positionierung der Landmarken untereinander muss bekannt sein
* Bestimmung von Ego-Pose und -Orientierung über Winkel zu  den Landmarken

Laser: +  
Kamera: +

### Trilateration
* Mindestens drei Landmarken sichtbar
* Positionierung der Landmarken untereinander muss bekannt sein
* Bestimmung von Ego-Pose und -Orientierung über Abstände zu den Landmarken

Laser: ++  
Kamera: -

## Relative Verfahren

### Odometrie

### Scan Matching

## Fusion

### Kalman-Filter

Standard. Funktioniert.