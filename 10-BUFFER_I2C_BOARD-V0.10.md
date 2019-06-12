 # 1  Description de la carte Electronical Main Board V1-50
## 1.1 Présentation

Cette carte a été conçue dans le but de pouvoir contrôler un système électronique. Il est indispensable que cette carte puisse contrôler différents périphériques avec des temps de réactions très cours et maîtrisables.

## 1.2  Cahier des charges
Cette carte doit :
- Définir une config sur 14 bits
- Être fixer sur 6 colonnettes
- Commander un afficheur à texte avec un contrôleur de type T6963, SPLC780D, ST7066 ou compatible. 
- Pouvoir allumer ou éteindre le retro-éclairage de l'afficheur pour limiter la consommation de l'afficheur.
- Disposer de 2 Bus I2C
- Disposer de  4 ports RS232
- Disposer d'un capteur à effet Hall
- Commander 3 ports PWM
- Commander 4 ports entrées convertisseur ANA/NUM
- Commander 2 LEDs
- 1 connecteur ICD3
- 1 bouton poussoir RESET
- Disposer d'une EEPROM
- Disposer d'un capteur de température L75A
- Disposer d'une horloge RTC sauvegardée PCF8563
- Disposer d'une entrée de mesure de fréquence

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/mainboard1.png)

# 2  Schéma fonctionnel
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-50/SCH1.png)


# 3  Schéma Structurel
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-50/SCH2.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-50/SCH3.png)
# 4  PCB
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/PCB1.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/PCB2.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/PCB3.png)
# 5  Vues 3D
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/3D1.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/PHOTO1.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/3D2.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/PHOTO2.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/3D4.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/PHOTO3.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/3D3.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/PHOTO4.png)

# 6  Nomenclature

LABEL | Valeur | QTY |
------------ | ------------- | --------------|
C1,C2,C3,C4,C5,C6,C7,C8,C10,C11 | 100n 0603 | 10 |
C9,C13 | 10F | 2 |
C12 | 10p 0603 | 1 |
D3,D4,D7,D8,D9,D10,D11,D12 | LED 0603 Vert | 8 |
D2 | LED 0603 Rouge | 1 |
D5 | LED 0603 Bleu | 1 |
D1 | LED 0603 Orange | 1 |
D13 | B140 | 1 |
J1,J2,J3,J4,J6,J7 | Colonette | 6 |
J5 | RJ12 | 1 |
K1,K2,K3,K4,K5,K6,K7 | KK-3 | 7 |
P1 | HE10-16-D | 1 |
P2,P3,P4,P5,P6,P7 | KK-4 | 6 |
P8 | Barrette secable | 1 |
P9 | KK-5 | GOTRONIC | 1 |
K8,P10,P11 | KK-2 | 3 |
Q1,Q2,Q3,Q4,Q6 | BSS123 | 5 |
Q5 | IRFL9120 | 1 |
R1,R9,R10,R13,R14 | 1k | 5 |
R2,R3,R4,R6 | 330 | 4 |
R5,R16,R17,R18,R19,R20,R21, R22,R23,R24,R25,R26,R27,R28,R29,R48,R49,R50,R51 | 10k 0603 | 15 |
R7,R8,R11,R12 | 2.1k 0603| 4 |
R15 | 10k 0603 | 1 |
R30,R31,R32,R33,R44,R45 | 3.3k 0603| 6 |
R34,R35, R36,R37K | 1.5k 0603 | 4 |
R38,R39 | 200k 0603 | 2 |
R40,R41,R42,R43 | 4.7k 0603 | 4 |
R46 | 150 0603 | 1 |
R47 | 100k 0603 | 1 |
RVAR1 | R-ADJ 4.7k | 1 |
SW1 | switch piano 6 | 1 |
SW2 | switch | 1 |
SW3 | switch piano 8 | 1 |
U2,U3,U6 | 74LVCC3245 | 3 |
U4,U5 | PCA9306 | 2 |
U7 | 24C512 | 1 |
U8 | 75LMADP | 1 |
U9 | PCF8563 | 1 |
X1 | 32.768khz | 1 |

# 7 Afficheur LCD

## Définition :
* Fabriquant : Powertip
* Ref Fabriquant : PC2004LRU-AWB-H-Q 
* Ref Farnell : 1671508
* PC2004LRU-AWB-H-Q - LCD alphanumérique, 20 x 4, Noir sur jaune / vert, 5V, Parallèle, Anglais / Japonais, Transflectif

## Fabrication du câble de connexion

* Nappe 16 conducteurs 28AWG
* Longueur de la nappe : 16cm
* gaine thermo 1.6mm 
* Connecteur carte-à-carte, 2.54 mm 16 contacts
* Connecteur HE10 femelle 16 contacts

1.  Souder le Connecteur carte-à-carte sur l'afficheur.
2.  Souder la nappe sur le Connecteur carte-à-carte en isolant chaque contact avec de la gaine.
3.  Sertir le connecteur HE10 femelle 16 contacts

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/LCD3.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/LCD4.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/LCD5.png)

# 8  Validation de la carte

Liste des tests : 
- Alimentations
- ICD3
- Afficheur
- RESET
- UART-1 UART-2 UART-5 UART-6
- Led1 et Led2

NE PAS CONNECTER LES ALIMENTATIONS
NE PAS METTRE LE CIE PIC32_64
INSÉRER LE CAVALIER DU GO

### Alimentations

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/ALIM.png)

Contrôle visuel.
- Test de continuité, vérifier qu'il n'y ai pas de cour-circuit.
- Test de la connexion +3,3V et GND.
- Test de la connexion +5V et GND
- Test de la connexion +5VA et GND
- Brancher P9 

[](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/t_power-2.jpg)

Vérifier l'allumage des LEDs +12V, 5V et 3,3V
La Led bleu du GO doit être allumée
Déconnecter P9 

### ICD3 PIC

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/ICD.png)

- Insérer la carte PIC32_64
- Connecter le module ICD3 sur J5 
- Connecter P9

### AFFICHEUR

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/LCD.png)
- Connecter la nappe de l'afficheur sur P1
- Programmer le Pic32 avec le fichier : [ELECTRONICAL_MAIN_BOARD_TEST-140.HEX](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/ELECTRONICAL_MAIN_BOARD_TEST-140.HEX)
- Contrôler la cohérence de l'affichage.

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_LCD_RETRO.png)

Connection de l'afficheur : 
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/lcd1.png)
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/lcd2.png)




### RESET 

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/RESET.png)

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/RESET1.png)

- Connecter le port série sur UART-2
- Effectuer un RESET et contrôler l'affichage dans la console
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_RESET.png)

### UART

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/UART.png)


- Sur le port UART-2
Entrer la commande **SN** dans le terminal.

- Connecter le port série UART-6
Entrer la commande **JA** dans le terminal.

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_UART2_UART6.png)

### TEST DES LEDS

- Entrer la commande **Ht** dans le terminal, les deux leds vont clignoter simultanément. Puis elles vont rester allumées toutes les deux.
- Entrer la commande **Hw0100** dans le terminal, la led rouge va s’éteindre.
- Entrer la commande **Hw0101** dans le terminal, la led rouge va s'allumer.
- Entrer la commande **Hw0200** dans le terminal, la led jaune va s’éteindre.
- Entrer la commande **Hw0201** dans le terminal, la led jaune va s'allumer.

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_LED1_LED2.png)


### Test des SWITCHs

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/SWITCH.png)

- A chaque fois que la commande **cr** sera entrée dans le terminal, la valeur des switch sera retournée sur le teminal. Changer chaque switch un par un et vérifier la lecture du résultat.
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_SWITCH_CONFIG.png)

### Test du GO

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/GO.png)

- Positionner le cavalier sur **GO** et effectuer un reset. Attendre le message **Waiting start**. La led bleu est allumée.

- Retirer le cavalier.
- La led bleu s'éteind et le message **OK** s'affiche

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_GO.png)

### PWM

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/PWM.png)

Entrer la commande "sw01-FF-400" puis "sw01-FF-900" le servo connecté sur l'entrée PWM1 doit pivoter.
Entrer la commande "sw02-FF-400" puis "sw02-FF-900" le servo connecté sur l'entrée PWM2 doit pivoter.
Entrer la commande "sw05-FF-400" puis "sw05-FF-900" le servo connecté sur l'entrée PWM5 doit pivoter.
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_SERVOS.png)

### INPUT CAN 1-2-3-4

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/CAN.png)

- Entrer la commande **dr01**, le Pic répond **ar0000**. Tension lue -> 0V
- Insérer le cavalier sur CAN1 comme sur le croquis.
- La led verte CAN1 s'allume lorsque le cavalier est en place.
- Entrer la commande **dr01**, le Pic répond **ar03F0** +/-10. Tension lue -> 12V

- Entrer la commande **dr02**, le Pic répond **ar0000**. Tension lue -> 0V
- Insérer le cavalier sur CAN2 comme sur le croquis
- La led verte CAN2 s'allume lorsque le cavalier est en place.
- Entrer la commande **dr02**, le Pic répond **ar03F0** +/-10. Tension lue -> 12V

- Entrer la commande **dr03**, le Pic répond **ar0000**. Tension lue -> 0V
- Insérer le cavalier sur CAN3 comme sur le croquis
- La led verte CAN3 s'allume lorsque le cavalier est en place.
- Entrer la commande **dr03**, le Pic répond **ar03F0** +/-10. Tension lue -> 12V

- Entrer la commande **dr04**, le Pic répond **ar0000**. Tension lue -> 0V
- Insérer le cavalier sur CAN4 comme sur le croquis
- La led verte CAN4 s'allume lorsque le cavalier est en place.
- Entrer la commande **dr04**, le Pic répond **ar03F0** +/-10. Tension lue -> 12V

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_ADC.png)


### I2C

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/I2C.png)

TEMPERATURE SENSOR
- Entrer la commande **Tr**, le Pic répond **aTrXX**, il renvoie la température en °C.

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_I2C_TEMP.png)


RTC Real Time Clock
- Entrer la commande **Kr**, le Pic retourne l'heure et la date **aCrXX:XX:XX XX/XX/XX**.
Effectuer plusieurs fois cette opération et contrôler l'évolution des secondes.

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_I2C_CLOCK.png)


EEPROM
- Entrer la commande **Er0000** le Pic retourne la valeur contenue à l'adresse 0x0000.
- Changer la valeur à a l'adresse 0x0000 avec la commande : **Ew000055** le pic renvoie **aEw**
- Entrer la commande **Er0000** le Pic retourne la valeur **55** contenue à l'adresse 0x0000.

![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/TEST_I2C_EEPROM.png)

### RESULTAT DES TESTS

SN |  |  |
-- | ---- | ---- |
DATE |  | |
LOCATION |  |  |
Alims |  |  |
ICD3 |  |  |
LCD |  |  |
RESET |  |  |
RS232-1 |  |  |
RS232-2 |  |  |
RS232-3 |  |  |
RS232-4 |  |  |
LEDS |  |  |
SWITCH |  |  |
GO |  |  |
PWM 1|  |  |
PWM 2|  |  |
PWM 5|  |  |
CAN 1 |  |  |
CAN 2 |  |  |
CAN 3 |  |  |
CAN 4 |  |  |
I2C TEMP |  |  | 
I2C RTC |  |  |
I2C E2P |  |  |


# 8 Connectique
## Alimentations
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/ALIM.png)
## I2C
![](https://github.com/f4deb/wiki-img/blob/master/electroniccal_main_board_32/1-40/I2C.png)

# 9  Change Logs :

V1-00 =  V0-10 : Version de base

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

V1-40
- Ajout commande rétroéclairage sur RD11
- Ajout connecteur pour INPUT TCK1
- Commande LED1 sur RB0
- Commande LED2 sur RB1
- Séparation +5VA/+5VD
- Ajout R48, R49, R50, R51 pull up pour stabiliser les ports série lors de l'initialisation du PIC32

V1-41
- Supression des strapps + rajout du text sur le pcb pour les leds

V1-50
- Modification du GO par un capteur à effet hall.