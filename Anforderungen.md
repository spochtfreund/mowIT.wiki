

# Anforderungen
## System

Brainstorming aus WhatsApp-Gruppe

⚠️ Alles noch abzustimmen, zu vervollständigen, zu sortieren, ...  ⚠️ 

[3.2. Hendrik]:
eine Anforderung ist eine einfache Modularität. Die Antriebseinheiten und Sensorik Module sollten sich einfach an jeden beliebigen Rasenmäher stecken lassen.

:information_source: [2.2., Stefan]: Das mit dem Datum und Namen in eckigen Klammern war einfach nur Copy&Paste aus WhatsApp. Wollen wir das beibehalten (ohne Uhrzeit)?

[1.2., ...] Hendrik Jörns:
- ca. 8km/h Höchstgeschwindigkeit 
- auto- und remote Modus
- höhenverstellbar 
- Mulchfähig
- Die Kontur der Rasenfläche und die Bahn sollte aus einem üblichen cad. dateiformat einlesbar und editierbar sein (z.b. dxf).

[27.1., 16:44] Stefan Buhrs:
- Muss 1500 m^2 packen
- Darf sich nicht durch Laub, kleine Äste und Eicheln beeinträchtigen lassen
- Muss sicher sein (v.a. gegen Kinder)
- ~~Soll geplante Bahnen abfahren (nicht zufällig).~~ [#5](../../issues/5)

[27.1., 16:52] Christian Heep: 
- das System muss dem Nutzer die Möglichkeit bieten, Informationen abzurufen.  

[27.1., 16:53] Christian Heep: 
- das System muss dem Nutzer die Möglichkeit bieten, über eine App den Mähvorgang zu starten und zu stoppen.  
[27.1., 16:54] Christian Heep: 
- Das System darf nicht auf eine Technologie für die App beschränkt sein. Android muss, Apple darf nicht. 😉. 
[27.1., 16:55] Christian Heep: 
- das System muss den aktuellen Energiespeicher auslesen können und auf dieser Basis eine Reichweite berechnen können.  
[27.1., 16:56] Christian Heep: 
- wird der Arbeitsvorgang unterbrochen muss bei Wiederaufnahme an der Stelle fortgesetzt werden, an der gestoppt wurde.  
[27.1., 16:57] Stefan Buhrs: 
- Das System muss immer zur Basis zurückkehren, bevor der Energiespeicher leer ist. 

[27.1., 18:10] Christian Heep:  
~~Wie is n das mit Flächen auf denen viele Bäume oder Büsche stehen. Oder wenn die Fläche um das Haus herum geht? Soll so was auch unterstütz werden? Das soll doch optisch funktionieren, oder?~~  

- Das System muss statische (Baum) und dynamische (Mensch) Hindernisse auf der Rasenfläche tolerieren.
- Das System muss mit Rasenflächen zurechtkommen, die durch Hindernisse unterbrochen sind (Baum, Haus, ...).

[28.1., 18:56] Hendrik Jörns:  
- Ach ja bei den Anforderungen ist natürlich der Autostart Mechanismus nicht zu vergessen.

[2.2. Stefan]
- Das System muss mit unebenem (in welchen Grenzen?] Gelände zurechtkommen

## Hardware

## Software

# Features

## System

## Software

Stefan:
Strategien Bahnplanung
* Zeitoptimal
* Energieeffizient (geht da was?)
* Wegpunkte
* Fussballrasen (Streifen), wie geht das überhaupt?
* Teach-In (manuell abfahren, danach automatische Wiederholung)