### AN0->AN15

La command "dPXX-XX" permet d'activer ou désactiver la mesure d'une entrée analogique.
ex : dP05-01 active la lecture sur l'entrée AN5 (portB bit 5)
     dp02-00 désactive la lecture sur l'entrée AN2 (portB bit 2)

Pour lire les entrées, la commande "dr01" permet de lire la première entrée actvée.
ex : après les commandes dp02-01, dP05-01; la commande "dr01" va lire l'entrée AN2; la commande "dr02" va lire l'entrée AN5

### AN10->AN13 non fonctionnel

Afin de pouvoir lire les entrées analogiques : AN10,AN11,AN12,AN13, il faut désactiver le port JTAG

    //Disable JTAG to free the PORTB
    DDPCONbits.JTAGEN=0;



###  OC3 OC4 non fonctionnel

Afin de pouvoir utiliser les sortie OC3 et OC4, il ne faut pas activer UART1.