# Modellazione dello sgabello ikea "ODDVAR" 
## Parte 1: moderazione della struttura principale
### Creazione delle gambe e delle traverse
Creare un box di forma rettangolare con 2 loop orizzontali e 9 verticali in modo da dividere il rettangolo in 9 "cubi"
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929%20box1.PNG)
A questo punto eliminare i loop inutili lasciando solo il primo e il secondo e il quarto e il quinto
Ora tramite la selezione "facce" selezionare la faccia rettangolare che si crea nel lato della struttura e tramite "Extrude" creare due ulteriori rettangoli che poi andranno a formare le traverse dello sgabello. Fare lo stesso con l'altro rettangolo (creare solo metà gamba)
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929%20box2.PNG)
### Creazione dei fori di incastro
Tramite il comando "Swift Loop" aggiungere due loop che dividano a metà i rettangoli della faccia superiore. 
Selezionare una delle 4 facce che si sono create, selezionare "tesselate" per dividere la faccia in 4
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929%20box3.PNG)
Seleziono i vertici di una delle due diagonali, clicco su Connect poi ripeto il procedimento con i vertici dell'altra diagonale
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929%20box4.PNG)
Ora seleziono il vetrice centrale e clicco su Chamfer per allargare il suo raggio
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929%20box5.PNG)
Clicco su edges e seleziono a due a due gli edge appena creati e poi tramite "Connect" (aumento a 4 il numero di segmenti) creo degli altri edges per rendere il centro rotondo. 
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929%20box6.PNG)
Selezioni tutti i vertici che ora compongono il centro della faccia e applico il modificatore "Spherify"per renderlo un cerchio perfetto. 
A questo punto Seleziono la faccia e tramite estrude creo il buco della profondità che mi serve. Ripeto lo stesso passaggio per tutti e 4 le faccio superiori e per la traversa.
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929%20box7.PNG) 
### Creazione degli ultimi dettagli 
Seleziono la faccia delle gambe che appoggia per terra dopo aver rimosso i loop presenti, clicco il tasto destro e faccio "inset", creo un rettangolo poco più piccolo della faccia 
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929%20box8.PNG)
Seleziono la faccia più piccola appena creata e tramite "move" la sposto poco in avanti per creare dei piedini sporgenti. 
![](https://github.com/chiaraboffa/labmod17_ex2/blob/master/img/tutorial/872929%20box9.PNG)
Seleziono tutta la figura appena creata, premo shift+move e creo una copia della stessa. 
La specchio rispetto alla figura primitiva in modo che le traverse combacino. Seleziono una figura e tramite il comando "Attach" le rendo una sola struttura. 
Elimino le 4 facce che devono essere unite (quelle delle traverse) e tramite "Edges" seleziono gli edge corrispondenti su ogni figura. Poi faccio "Bridge" per collegarli. 
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929%20box10.PNG)
Ripeto questa procedura per ogni edge da collegare, in questo modo avrò una figura unica. 
![](https://raw.githubusercontent.com/chiaraboffa/labmod17_ex2/master/img/tutorial/872929_07.png)