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
D1,D16,D17,D18 | LED 0603 Vert | Farnell | | | 1 | |
D2,D3,D4,D5,D6,D7,D19,D21 | LED 0603 Jaune | Farnell | | | 8 | |
D8,D9,D10,D11,D12,D13,D14,D15 | LL4148| Farnell | | | 8 | |
D20,D22 | LED 0603 Rouge| Farnell | | | 2 | |
J1 | RJ12 Vertical | Farnell | 3938414 | 1,14 € | 1 | 1,14 € |
K2,K3,P2,P5,P7,P8,P11 | EMBASE MALE KK DROITE 4 VOIES | Farnell | 1360132 | 0,576 € | 7 | 4,032 € |
K4,K5 | EMBASE MALE KK DROITE 3 VOIES | Farnell |  | | 2 | |
K6,K7,K8,K9 | Colonettes | Farnell |  | | 4 | |
K10 | EMBASE MALE KK DROITE 2 VOIES | Farnell |  | | 1 | |
P1,P3,P9,P10 | CAVALIER| Farnell |  | | 4 | |
P6 | EMBASE MALE KK DROITE 5 VOIES | Farnell |  | | 1 | |
Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8 | IRFIZ34NPBF | Farnell | 8649111 | 1,25 € | 8 | 10€ |

