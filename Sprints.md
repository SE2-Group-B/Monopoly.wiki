## Ziele für unseren ersten Sprint: 

* App startet und stürtzt nicht ab! 
* Spielfeld Array + Skizze davon (**Vivi**) 
* Startscreen (**Christian**)
* Screen für Host & Player (**Christian**) 
* Grafisches Spielfeld, Spielsteine, Zuglogik beginnen, Würfeln (**Andy**) 
* Sensoren ansteuern, Daten verarbeiten, Menü Meldefunktion, Strafen/Belohnung durchführen, Server senden, SChummler Nachricht schicken, etc. (**Marko**) 
* Client Klasse anlegen > Spieler Verbindung; Spiel beitreten & einladen (**Christian**) 
* Kontostand einrichten & erste Methoden für den Transfer (**Alen**) 
* Ereigniskarten & Gemeinschaftskarten & Design Karte (**Vivi**)  



## Ziele für unseren zweiten Sprint: 
* Schummelfunktion Pasch würfeln, Spieler anzeigen (Vivi) 
* 3D Effekt: Spielfeld 45Grad winkel, Spielfeld verschönern, Rundensystem, Spielablauf: Würfeln, Spielfigur auswählen; Feld mit Logik verbinden (Andy) 
* Kaufen Button, andere Buttons, im Hauptscreen implementieren, Geld von allen Spielern am Hauptscreen anzeigen (Alen) 
* Server zum Laufen bringen, Mainfest Internet permission, Moddle Folie Wrapper für kyronet (Chris)
* Schummelfunktion gyrosensor (Marko)


* Spielablauf, Rundensystem Bewegung, jeder Nacheinander dran, Ordnung bringen (Vivi) 
* Create Gamfield zu lange Methoden ausgliedern: Left Side etc;  (Andy) 
* Kaufen Button, andere Buttons, im Hauptscreen implementieren, Geld von allen Spielern am Hauptscreen anzeigen, Testen, (Alen) 
* Server zum Laufen bringen, Mainfest Internet permission, Moddle Folie Wrapper für kyronet (Chris)
*  (Marko)

Hinweise vom Prof bezüglich unserem Code: 
isCorrectPosition & testPosition in super Klasse, weil sie oft verwenden werden. (Erledigt von Chris) 
Grundstücke & Karten in Methode (Erledigt Vivienne) 
ENGLISCHE NAMEN REFACTOREN (Wird erst erledigt, wenn alle ihre Änderungen gemerged haben) 
Konstruktor testen -> rot im Konstruktor initialisieren. (Erledigt von Vivienne) 



## Sprint Retrospektive am 17.05.2022

### Was kann unsere App bereits? 
* Spielfeld (logisch & grafisch 3D)
* Spielfiguren
* Würfel Funktion
* 2 Schummelfunktionen 
* Geldsystem inkl. Anzeige der Kontostände am Screen
* Ereignis- & Gemeinschaftskarten
* Grundstücke kaufen 



### 1) Was hat bisher gut funktioniert? 
* Jeder hat was gemacht und den jeweiligen Teil zumidest fast oder ganz fertig gemacht.
* Jeder hat sich Mühe gegeben. 
* Die Kommunikation im Team hat super funktioniert, wenn Probleme aufgetreten sind. 
* Schummelfunktion war leichter wie gedacht. 


### 2) Wo gab es Probleme? 
* Beim der Serververbindung gab es Probleme mit Kryonet 
* LibGdx 
* Sonarcloud (trotz Tutorium) 


### 3) Wie planen wir es in Zunkunft besser zu machen?
* Kroynet Problem: Tutor wurde bereits kontaktiert 
* Rückblickend hätten wir uns gegen LibGdx entscheiden sollen, da sich keiner damit auskennt. 
* Beim nächsten Projekt würden wir noch mehr Zeit in die Planung investieren.


## Ziele für unseren dritten Sprint - Woche 1: Ende am 24.05.2022
* Refactoring, (Vivi) 
*  (Andy) 
* Winning Condition inkl. Endscreen u. Anzeige des Siegers, Miete, Kontostände nach jedem Move ändern (Alen) 
* Funktionierenden Server (Chris)
* States, Move methode -> Prüfe ob Haus belegt usw. (Marko)

## Ziele für unseren  dritten Sprint - Woche 2: Ende am 31.05.2022
* Gezogene Karten am Spielfeld anzeigen, karten testen, Coverage verbessern, meine Bugs bearbeiten (Vivi) 
* Refactoring, Spielablauf (Andy) 
* Winning Condition inkl. Endscreen u. Anzeige des Siegers fertig machen, Mieten, Testen, Gefängnis Feature (Alen) 
* anmelden der Spieler, (Chris)
* Spieler abwechselnd dran & können sich bewegen, checkProperty ergänzen Ereigniskarten usw.  (Marko)

## Ziele für unseren  dritten Sprint - Woche 3: Ende am 07.06.2022
* Gezogene Karten am Spielfeld anzeigen, karten testen, Coverage verbessern, meine Bugs bearbeiten (Vivi) 
* Button der Spielzug beendet, mehrere Spieler am Selben Feld visuell trennen, eventuell Design (Andy) 
* Weiter Testen, Image Buttons, Blender Haus, Refactoring, Rundencounter am Sreen anzeigen (Alen) 
* Testen, Clients in den anderen Klassen verwenden (Chris)
* Server einbinden (Marko)

Zu  viele offene Branches! -> Schließen 


## Ziele für unseren  dritten Sprint - Woche 4: Ende am 14.06.2022
* Server einbinden (Vivi)
* Server einbinden, testen (Andy)
* Server einbinden, testen, refactoren, Mini Spiel (Alen)
* Server einbinden, testen (Chris)
* Server einbinden, testen, Move Methode grafisch anpassen (Marko)
