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

## Wiki
Ablauf des Games:
Beim starten muss ein Spieler als Host fungieren und die anderen anderen Spieler in das Spiele lassen. Nach dem erfolgreichen zugreifen auf das Spiel startet das Spiel wo alle Spieler auf das Feld platziert werden anhand dessen Zugriff auf den Server(Host = Spieler 1, Erster Join = Spieler 2, ...). Von dort an beginnt dann der Spieler 1 mit dem Knopf Roll Dice welcher ihn dann auf die Position der zwei Würfel bewegt, am Feld angekommen kann der Spieler dann entscheiden ob das Gebäude gekauft werden soll(falls möglich) oder es kann ein Schummelversuch unternommen werden bei welchem man nochmal würfeln kann. Falls der Schummelversuch aufgedeckt wird kann dieser reported werden, wenn dieser Report richtig ist dann bekommt der Spieler der reported hat ein Belohnungsgeld falls dieser falsch ist dann passiert das Gegenteil und es wird ihm abgezogen. Wenn ein Spieler sich dazu entscheidet ein Objekt zu kaufen dann wird auf diesem Gebäude ein Haus platziert welches die Miete auf dem Gebäude erhöht. Bei 2 Häusern wird als 3. Upgrade ein Hotel, welches die Miete nochmal gut erhöht, platziert. Ein Spieler kann auch auf fremden Felder stehen, bei diesen Feldern muss dann an den Spieler die Miete gezahlt werden welcher das Gebäude gekauft hat. Es gibt auch spezielle Felder wie Ereigniskarten-/Gemeinschaftskartenfelder bei diesen bekommt man dann eine von 30 Karten welche verschiedenste Funktionen erfüllt z.B. zahle X-Summe, Bewege X-Felder voraus/rückwärts oder auch gehe in Gefängnis, zum  Gefängnis kann man auch über ein Feld kommen. Im Gefängnis angekommen muss man entweder 3 Runden warten oder beim nächsten Zug einen Push(beide Würfel gleich) würfeln um wieder freizukommen wobei man an der Position vom Gefängnis startet. Es gibt auch ein Pot-Feld welches die Summe von zahle Karten sammelt und an den ersten Spieler auszahlt welcher auf das Feld steigt. Wenn das Spielfeld einmal umgangen wurde bekommt der Spieler 200 auf sein Konto damit es auch einen stetigen Fluss an Geld gibt.
Das Spiel läuft dann so lange wie Spieler Geld haben. Aus zeitlichen Gründen, weil sonst das Spiel sehr lange dauern kann, ist eine Spieldauer auf 10 Runden begrenzt. Nach dem Ablauf der Zeit werden dann die Spieler angezeigt auf einem Scoreboard.

Probleme bei der Entwicklung:
Kryonet wurde verwendet um die Serververbindung zu erstellen bei diesem sind aber viel mehr Probleme aufgetreten als erwartet waren dies hat den gesamten Entwicklungsprozess teils zum stocken gebracht. Besonders zum Ende hin.
Ähnliche Probleme kamen auch auf mit der Verwendung von libGdx welches als Game-Engine genommen wurde als erhoffte Erleichterung zum rendering von 3D-Objekten. Nach etwas intensiverer Arbeit hat sich herausgestellt das dies nicht so der Fall ist und Sachen nur unötig verkompliziert hat. Und aus Zeitgründen wurden dann die 3D-Objekte auch nicht allzu stark verwendet. 


