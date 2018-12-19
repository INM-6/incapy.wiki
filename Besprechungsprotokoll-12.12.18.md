                   

Protokolle – Projekt
Interactive Neural Correlation Analyzer for PY (INCAPY)

[Protokoll](files/Protokoll_181212.odt "Protokoll")
[Diagramm](files/Model_View_Controller.pdf "Diagramm")

12.12.18. 

9:00-12:00 Uhr
* erstes Treffen mit dem Auftraggeber (Michael Denker und Daniel Zielasko)
* die Hintergründe zur Projektarbeit wurden uns erläutert    
* die bereits implementierte Anwendung wurde uns vorgestellt (force directed graph layout)
* Ziel: Portierung einer bereits vorhandenen Implementierung in C++ zu Python, um die Software leicht nutzbar und   erweiterbar zu machen
* Anforderungen: 
Basisimplementierung, d.h. die Knoten (10x10) sollen dargestellt werden und animiert werden
Änderung der zugrundeliegenden Kantengewichte (neue Gewichtsmatrix für force directed layout)
Architektur sollte leicht erweiterbar sein
die Anwendung sollte möglichst leichtgewichtig sein
zusätzliche Features, falls genügend Zeit vorhanden: 
Zeit veränderbar (1. wie schnell läuft die Animation, 2. wie schnell wird die neue Matrix geladen)
die Anwendung ist als Skript aufrufbar, schreibt Ergebnis-Plot auf Festplatte o.ä.
12:00-16:00 Uhr
* Name fuer die Anwendung wurde festgelegt: Interactive Neural Correlation Analyzer for PY (INCAPY)
* erste Diskussion über die Architektur → Model-View-Controller wird verwendet
Wichtige Erkenntnisse:
Schnittstellenklasse, die sowohl Standalone als auch API bereitstellt
Laderoutine als Top-Level-Funktionen? Oder Klasse, die das Laden regelt und Model übergeben bekommt
Interface definieren (was muss ein Model/View/Controller können?)
implementieren oder dokumentieren (Abstract Base Classes?)
File-Auswahl-Dialog muss von eig. View getrennt, Dialog aufschmeißen erfordert NICHT, dass der Rest auch in Qt o.ä. programmiert ist + getrennt von load file - Routine
PROBLEM: Schnittstelle muss View-Klassen / Controller-Klassen / Modul-Klassen kennen
View braucht interaktive Elemente (im Hinterkopf behalten!!!!)
Anforderungen an Libraries:
Zugriff auf zugrunde liegende Objekte, Interaktion damit
Lightweight (ggf. in Jupyter)
Interaktiv
Einstellungsmöglichkeiten
Matrix ändern, die zugrunde liegt (?) 
Soll einfach dann weiterrechnen mit geändertem Model
sonst Berechnung der Kräfte und Positionen selbst neu schreiben
Gefundene Libraries:
Gephi
Nodebox
HoloViews 
   bokeh:       1.0.2-py36_1000      conda-forge
    cycler:      0.10.0-py_1          conda-forge
    holoviews:   1.10.9-py_1          conda-forge
    kiwisolver:  1.0.1-py36h2d50403_2 conda-forge
    matplotlib:  2.2.3-py36h8e2386c_0 conda-forge
    olefile:     0.46-py_0            conda-forge
    packaging:   18.0-py_0            conda-forge
    param:       1.8.1-py_0           conda-forge
    pillow:      5.3.0-py36hc736899_0 conda-forge
    pyparsing:   2.3.0-py_0           conda-forge
    pytz:        2018.7-py_0          conda-forge
    pyviz_comms: 0.6.0-py_0           conda-forge
    pyyaml:      3.13-py36h470a237_1  conda-forge
    yaml:        0.1.7-h470a237_1     conda-forge
PyGraphViz
FRAGE: Reicht es, im Jupyter Output dann Buttons/Slider zu haben? (https://ipywidgets.readthedocs.io/en/stable/examples/Using%20Interact.html#Flickering-and-jumping-output)



