#1  Description de la carte Motor_Board_32 V3-40
##1.1 Présentation

Cette carte a été conçue afin de pouvoir commander la vitesse et le sens de rotation de deux moteurs. De plus, elle pourra permettre d'asservir ces deux moteurs par l'intermédiaire de codeurs incrémentaux.
Elle  aurra aussi  une eeprom afin d'y stocker les paramètres de PID ou autres.
Elle pourra recevoir ses commandes par l'intermédiaure d'un port série ou du bus I2C en tant qu'esclave.

- Les ports séries seront configurés ainsi : 
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/Rs232Config.png)

##1.2  Cahier des charges
Cette carte doit :
- Commander 2 moteurs
- Etre fixer sur 6 colonettes
- Décoder deux codeurs incrémentaux
- Disposer de 2 Bus I2C : 1 master, 1 slave
- Disposer de  3 ports RS232
- Commander 2 ports entrées
- 1 connecteur ICD3
- 1 bouton poussoir RESET
- Disposer d'une EEPROM I2C
- Disposer d'une horloge RTC sauvegardée