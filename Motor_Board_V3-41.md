#1  Description de la carte Motor_Board_32 V3-41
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

# 2  Schéma fonctionnel
![](http://f4deb.free.fr/wiki/img/motor_board/Motor Board.svg)

# 3  Schéma Structurel
![](http://f4deb.free.fr/wiki/img/motor_board/PIC-PIC32MX.svg)
![](http://f4deb.free.fr/wiki/img/motor_board/MOTOR-MOTOR.svg)
# 4  PCB
![](http://f4deb.free.fr/wiki/img/motor_board/Motor Board-Dessus.svg)
![](http://f4deb.free.fr/wiki/img/motor_board/Motor Board-F_SilkS.svg)
# 5  Vues 3D
![](http://f4deb.free.fr/wiki/img/motor_board/motor_board_3D_1.png)
![](http://f4deb.free.fr/wiki/img/motor_board/motor_board_3D_2.png)

# 6  Nomenclature

LABEL | Valeur | Fournisseur | Code commande| PUnit | QTY | Prix |
------------ | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
C1,C19 | 1500u | Farnell | 2326215 | 1,30 € | 2 | 2,60 € |
C2,C3,C4,C5,C6,C7,C8,C10,C11,C12,C13,C14,C15,C16,C17,C21 | 100n 0603 | Farnell | | | 16 | |
C18 | 47u 1812 | Farnell | | | 1 | |
C20,C22 | 10F | Farnell | | | 2 | |
C23 | 10p | Farnell | | | 1 | |
D3,D4,D7,D8,D9,D10,D11 | LED 0603 Vert | Farnell | | | 7 | |
D2 | LED 0603 Rouge | Farnell | | | 1 | |
D5 | LED 0603 Bleu | Farnell | | | 1 | |
D1 | LED 0603 Orange | Farnell | | | 1 | |
J1,J2,J3,J4,J6,J7 | Colonette |Farnell | | | 6 | |
J5 | RJ12 | Farnell | | | 1 | |
K1,K2,K3,K4,K5,K6,K7 | KK-3 | Farnell | | | 7 | | 
L1 | 15µH 1206 | Farnell | | | 1 | |
P1 | HE10-16-D | Farnell | | | 1 | |
P2,P3,P4,P5,P6,P7 | KK-4 | Farnell | | | 6 | |
P8 | KK-2 | Farnell | | | 1 | |
P9 | KK-5 | Farnell | | | 1 | |
R1,R9,R10,R13,R14 | 1k | Farnell | | | 5 | |
R2,R3,R4,R6 | 330 | Farnell | | | 4 | |
R5,R16,R17,R18,R19,R20,R21, R22,R23,R24,R25,R26,R27,R28,R29 | 10k | Farnell | | | 15 | |
R7,R8,R11,R12,R15 | 2,1k | Farnell | | | 5 | |
R30,R31,R32,R33 | 3,2k | Farnell | | | 4| |
R34,R35, R36,R37K | 1,5k | Farnell | | | 4 | |