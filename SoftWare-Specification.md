#AN10->AN13 non fonctionnel

Afin de pouvoir lire les entrées analogiques : AN10,AN11,AN12,AN13, il faut désactiver le port JTAG

    //Disable JTAG to free the PORTB
    DDPCONbits.JTAGEN=0;



# OC3 OC4 non fonctionnel

Afin de pouvoir utiliser les sortie OC3 et OC4, il ne faut pas activer UART1.