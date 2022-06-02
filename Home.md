Welcome to our software engineering project - **Monopoly App**.

## Rollen 
* Ui: 1) Andy 2) Alen
* Architekt: 1) Chris 2) Marko
* Tester: 1) Marko 2) Vivi
* Doku: 1) Alen 2) Chris
* Motivation: 1) Vivi 2) Andy


## User Stories
Als User möchte ich ...
* die App starten können (ohne Absturz) [2 Story Points]
* gewinnen können [4 Story Points]
* Rundenanzahl eingeben können [2 Story Points]
* Würfel können [2 Story Points]
* Karten ziehen können [8 Story Points]
* Schummeln & aufdecken können [8 Story Points]
* mir eine Figur aussuchen können [6 Story Points]
* den Kontostand von allen sehen können [3 Story Points]
* Häuser kaufen können [7 Story Points]
* mich mit den anderen verbinden können [9 Story Points]

## Wie funktioniert der Server? 
* Bei Spiel Hosten startet der User einen Server im lokalen Netzwerk, ein Code erscheint am Bildschirm, welchen andere Mitspieler eingeben müssen.
* Bei Spiel Beitreten tritt der User dem Host im lokalen Netzwerk durch Eingabe des Codes bei.
* Sind genügend Spieler dem Netzwerk beigetreten, kann der Host das Spiel starten. 
* Der Server schickt eine Nachricht an alle Teilnehmer, damit das Spiel auf allen Geräten ladet. 
* Der Server startet das Spiel und wartet auf die Nachrichten der Spieler und arbeitet diese ab. 
* Der Server beendet das Spiel nachdem die Win Condition erfüllt wurde. 
