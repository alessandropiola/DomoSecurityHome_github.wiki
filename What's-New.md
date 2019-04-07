# Version 1.0 20190407
Aggiunta Tenda Nice
Tramite telecomando NICE è stato integrato l'utilizzo della tenda da sole.
Tramite i pin 
BCM26-BMC16-BCM12 è ora possibile aprire-chiudere-fermare la tenda da sole sempre dal dispositivo Android Things 
![](https://github.com/alessandropiola/DomoSecurityHome_github/blob/master/IMG/IMG_20190407_115024.jpg)

# Version 1.0 20190325
Inizio progetto stabile.

Gestione di 2 piani ed una lampada esterna.
Al piano 1 abbiamo 3 tapparelle ed una luce
Al piano 2 abbiamo 4 frangisole elettrici.

I comandi possibili sono come da foto
* PEDRO (Animale domestico): permette di chiudere tutto lasciando un po di luce in casa
* LUCE2P: Essendo frangisole, lascia giù ma girando le palette in modo da far passare il sole.
* APRI - CHIUDI: Permette di aprire e chiudere il dispositivo selezionato. Per selezionarlo basta fare click nelle finestre azzurre o sulla lampada esterna.
* PIANO: passa da un piano all'altro

Tutte le tapparelle e i frangisole hanno mantenuto i comandi con il pulsante apri chiudi presenti nella classica pulsantiera a muro.
Al piano superiore con i frangisole è stato programmato il tasto del sonoff (tasto fisico presente sul dispositiv0) in questo modo:
* click apri tutti
* doppio click chiudi tutto

![](https://github.com/alessandropiola/DomoSecurityHome_github/blob/master/IMG/gate1p.jpg)
![](https://github.com/alessandropiola/DomoSecurityHome_github/blob/master/IMG/gate2p.jpg)