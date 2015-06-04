#1  Description de la carte Electronical Main Board V1-30
##1.1 Présentation

Cette carte a été conçue dans le but de pouvoir contrôler un système mobile en mode autonome 
ou radio-commandé. Il est indispensable que cette carte puisse contrôler différents périphériques avec 
des temps de réactions très cours et maîtrisables.
- Cette carte doit permettre de selectionner facilement le mode de fonctionnement du robot à l'aide de 14 switchs.
- Elle aura une interface visuelle permettant d'afficher des informations sur un afficheur  LCD 4*16. 
- Le Pic de cette carte sera le maitre des Bus I2C.
- Les ports séries seront configurés ainsi : 
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/Rs232Config.png)

##1.2  Cahier des charges
Cette carte doit :
- Définir une config sur 14 bits
- Etre fixer sur 6 colonettes
- Commander un afficheur à texte de 4*20 caractère avec le réglage du contraste sur la carte par potentiomètre
- Disposer de 2 Bus I2C
- Disposer de  4 ports RS232
- Disposer d'un cavalier pour le «GO »
- Commander 3 ports PWM
- Commander 4 ports entrées
- 1 connecteur ICD3
- 1 bouton poussoir RESET
- Disposer d'une EEPROM
- Disposer d'un capteur de température
- Disposer d'une horloge RTC sauvegardée

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/mainboard1.png)

# 2  Schéma fonctionnel
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/ELECTRONICAL_MAIN_BOARD_32.svg)

# 3  Schéma Structurel
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/PIC32-PIC32.svg)
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/5vto3v3-5vto3v3.svg)
# 4  PCB
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/ELECTRONICAL_MAIN_BOARD_32-Dessus.svg)
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/ELECTRONICAL_MAIN_BOARD_32-F_SilkS.svg)
# 5  Vues 3D
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/3D.png)
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/3D1.png)

# 6  Nomenclature

LABEL | Valeur | Fournisseur | Code commande| PUnit | QTY | Prix |
------------ | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
C1,C2,C3,C4,C5,C6,C7,C8,C10,C11 | 100n 0603 | Farnell | | | 10 | |
C9,C13 | 10F | Farnell | | | 2 | |
C12 | 10p 0603 | Farnell | | | 1 | |
D3,D4,D7,D8,D9,D10,D11,D12 | LED 0603 Vert | Farnell | | | 8 | |
D2 | LED 0603 Rouge | Farnell | | | 1 | |
D5 | LED 0603 Bleu | Farnell | | | 1 | |
D1 | LED 0603 Orange | Farnell | | | 1 | |
D13 | B140 | Farnell | | | 1 | |
J1,J2,J3,J4,J6,J7 | Colonette |Farnell | | | 6 | |
J5 | RJ12 | Farnell | | | 1 | |
K1,K2,K3,K4,K5,K6,K7 | KK-3 | GOTRONIC | | | 7 | | 
L1 | FERRITE 120Ohms 1206 | Farnell | | | 1 | |
P1 | HE10-16-D | Farnell | | | 1 | |
P2,P3,P4,P5,P6,P7 | KK-4 | GOTRONIC | | | 6 | |
P8 | Barrette secable | Farnell | | | 1 | |
P9 | KK-5 | GOTRONIC | | | 1 | |
P10,P11 | KK-2 | GOTRONIC | | | 2 | |
Q1,Q2,Q3,Q4 | BSS123 | Farnell | | | 4 | |
R1,R9,R10,R13,R14 | 1k | Farnell | | | 5 | |
R2,R3,R4,R6 | 330 | Farnell | | | 4 | |
R5,R16,R17,R18,R19,R20,R21, R22,R23,R24,R25,R26,R27,R28,R29 | 10k 0603 | Farnell | | | 15 | |
R7,R8,R11,R12 | 2.1k 0603| Farnell | | | 4 | |
R30,R31,R32,R33,R44,R45 | 3.3k 0603| Farnell | | | 6 | |
R34,R35, R36,R37K | 1.5k 0603 | Farnell | | | 4 | |
R38,R39 | 200k 0603 | Farnell | | | 2 | |
R40,R41,R42,R43 | 4.7k 0603 | Farnell | | | 4 | |
R46 | 150 0603 | Farnell | | | 4 | |
RVAR1 | R-ADJ 4.7k | Farnell | | | 1 | |
SW1 | switch piano 6 | Farnell | | | 1 | |
SW2 | switch | Farnell | | | 1 | |
SW3 | switch piano 8 | Farnell | | | 1 | |
U2,U3,U6 | 74LVCC3245 | Farnell | | | 3 | |
U4,U5 | PCA9306 | Farnell | | | 2 | |
U7 | 24C512 | Farnell | | | 1 | |
U8 | 75LMADP | Farnell | | | 1 | |
U9 | PCF8563 | Farnell | | | 1 | |
X1 | 32.768khz | Farnell | | | 1 | |

# 7  Validation de la carte
NE PAS CONNECTER LES ALIMENTATIONS
NE PAS METTRE LE CIE PIC32_64
INSERER LE CAVALIER DU GO

### Alimentations

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_power-1.jpg)

Contrôle visuel.
- Test de continuité, vérifier qu'il n'y ai pas de cour-circuit.
- Test de la connexion +3,3V et GND.
- Test de la connexion +5VD et GND
- Brancher P9 

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_power-2.jpg)

Verifier l'allumage des LEDs +12V, 5V et 3,3V
La Led bleu du GO doit être allumée
Déconnecter P9 

### ICD3 PIC
- Insérer la carte PIC32_64
- Inserer le module ICD3 sur J5 
- Connecter P9 

- On voit par transparence les leds +12V +5V et +3v3 de la carte ELECTRONICAL_MAIN_BOARD
et la led 3v3 de la carte PIC32_64
- Le message suivant s'affiche dans la page MPLAB

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/mplab.png)

### AFFICHEUR

- Programmer le Pic32 avec le fichier : **TEST_ELECTRONICAL_MAIN_BOARD_V1-30.HEX**
- Connecter la nappe de l'afficheur sur P1

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_lcd.jpg)

- Controler la coherence de l'affichage.

### TEST DU GO
- Retirer le cavalier du **GO**
Le message **Go !** doit apparaitre sur l'afficheur

### RESET + RS232
- Connecter le port série sur UART-2
- Effectuer un RESET et controler l'affichage dans la console

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/RS232-debug1.png)

- Entrer la commande **Su** dans le terminal, le message suivant doit être retourné et finir par **aSu**

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/RS232-debug2.png)

- Connecter le port série UART-1 et effectuer un Reset.
Le message **T1** doit apparaitre.
Entrer la commande **Su** dans le terminal, le message retourné doit finir par **aSu**

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/RS232-T1.png)

- Connecter le port série UART-5 et effectuer un Reset.
Le message **T2** doit apparaitre.
Entrer la commande **Su** dans le terminal, le message retourné doit finir par **aSu**

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/RS232-T2.png)

- Connecter le port série UART-6 et effectuer un Reset.
Le message **PC** doit apparaitre.
Entrer la commande **Su** dans le terminal, le message retourné doit finir par **aSu**

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/RS232-PC.png)


### TEST DES LEDS

- A chaque fois que la commande **DS0000** est entrée dans le terminal, le message retourné sera **aDS**. 
Les Leds oranges 1 et 2 s'allumeront alternativement à chaque saisie de la commande.


### Test des SWITCHs

- A chaque fois que la commande *cr* sera entrée dans le terminal, la valeure des switch sera retounée sur le teminal. Changer chaque switch un par un et verifier la lecture du résultat.

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_switchs.jpg)

### Test du GO
- Positionner le cavalier sur **GO** et effectuer un reset. Attender le message **Waiting start**. La led bleu est allumée.

[](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_wait.png)
[](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_go.jpg)
- Retirer le cavalier.
- La led bleu s'éteind et le message **Go !** s'affiche

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_go2.png)

### PWM

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_servo.png)

- Connecter un servo sur chaque sortie et verifier le changement de position de droite à gauche sur chaque servo.

### INPUT CAN 1-2-3-4
- Entrer la commande **dr01**, le Pic répond **ar0000**. Tension lue -> 0V
- Insérer le cavalier sur CAN1 comme sur le croquis.
- La led verte CAN1 s'allume lorsque le cavalier est en place.
- Entrer la commande **dr01**, le Pic répond **ar03F0** +/-10. Tension lue -> 12V

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_adc1-.jpg)

- Entrer la commande **dr02**, le Pic répond **ar0000**. Tension lue -> 0V
- Insérer le cavalier sur CAN2 comme sur le croquis
- La led verte CAN2 s'allume lorsque le cavalier est en place.
- Entrer la commande **dr02**, le Pic répond **ar03F0** +/-10. Tension lue -> 12V

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_adc2.jpg)

- Entrer la commande **dr03**, le Pic répond **ar0000**. Tension lue -> 0V
- Insérer le cavalier sur CAN3 comme sur le croquis
- La led verte CAN3 s'allume lorsque le cavalier est en place.
- Entrer la commande **dr03**, le Pic répond **ar03F0** +/-10. Tension lue -> 12V

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_adc3.jpg)

- Entrer la commande **dr04**, le Pic répond **ar0000**. Tension lue -> 0V
- Insérer le cavalier sur CAN4 comme sur le croquis
- La led verte CAN4 s'allume lorsque le cavalier est en place.
- Entrer la commande **dr04**, le Pic répond **ar03F0** +/-10. Tension lue -> 12V

![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/t_adc4.jpg)


### I2C
TEMPERATURE SENSOR
- Entrer la commande **Tr**, le Pic répond **aTrXX**, il renvoie la température en °C.

RTC Real Time Clock
- Entrer la commande **Cr**, le Pic retourne l'heure et la date **aCrXX:XX:XX XX/XX/XX**.
Effectuer plusieurs fois cette opération et contrôler l'évolution des secondes.

EEPROM
- Entrer la commande **Er0000** le Pic retourne la valeur contenue à l'adresse 0x0000.
- Changer la valeur à a l'adresse 0x0000 avec la commande : **Ew000055** le pic renvoie **aEw**
- Entrer la commande **Er0000** le Pic retourne la valeur **55** contenue à l'adresse 0x0000.

# 8  Change Logs :

V1-00 =  V0-10 : Version de base

V1-10 
- Empreinte RJ12:épaissir les pastilles
- Empreinte HE10 pastille carrée trou de 1mm
- Empreinte KK-4 et -3 trou de 1 mm
- NET switch blindage GND
- NET RJ12 fixation GND
- Connecteur 3,3V et 12V a rajouter
- I2C rajout de résistance de 200k sur EN et Vref2 sur PCA9306
- Déplacer via sous potar LCD
- Changer empreinte potar LCD
- Ajout led  + diviseur de tension pour le port entrée en 12V
- LED1 devient RC14
- LED2 devient RD11
- GO devient RG3
- SW13 devient RG2

V1-20
- Espacer les connecteurs KK
- Ajout Eeprom
- Ajout capteur de température
- Ajout horloge RTC sauvegardée
- Passer résistance de tirage à 5V pour les OC
- Ajout LED 12V

#9 PHOTOS
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/m1.jpg)
![](http://f4deb.free.fr/wiki/img/electroniccal_main_board_32/m2.jpg)