# 1  Description de la carte 8_IO_BUTTON_BOARD V0-10

## 1.1 Présentation

Cette carte va permettre d'ajouter 8 Entrées / SWITCH ou 8 Sorties


## 1.2  Cahier des charges

Cette carte sera composé: 

- Un PCF8574 
- 2 connecteurs type nsk254 de chez Gotronic pour l'I2C
- 8 connecteurs type nsk254 de chez Gotronic pour les Entrées/Sorties
- 8 leds témoins rouges pour les sorties
- 8 leds témoins vertes pour les entrées
- 8 switchs
- 1 led temoin pour l'activation des sorties
- 1 led témoin pour la polarisation des entrées
- 1 led temoin verte pour confirmer l'alimentation de la carte
- 1 switch 5 positions pour choir l'adresse du PCF8574 , le reverse et l'activation du mode sortie

La connection entre cette carte et les autres s'effectue avec un cable KK droit.

Configuration du SWITCH :
1,2,3 -> Adresse du PCF8574
4 -> Reverse
5 -> Output

Reverse OFF -> entrée type NPN
Reverse ON -> entrée type PNP

Adressage : ON = 0
            OFF = 1
A0 = SW1
A1 = SW2
A2 = SW3

Ex : adresse 3 ->SW1 = OFF / A1 = OFF / A2 = ON
 
# 2  Schéma fonctionnel


# 3  Schéma Structurel
![](https://github.com/f4deb/wiki-img/blob/master/8_io_button_board/v0-10/IO_BUTTON_BOARD.svg)


# 4  PCB


# 5  Vues 3D

# 6  Nomenclature

LABEL | Valeur | Fournisseur | Code commande| PUnit | QTY | Prix |
------------ | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
X1 | 12Mhz HC49V | Farnell | | | 1 | |


# 7  Validation de la carte

- Contrôler la présence de court-circuit sur les alimentations 5V.
- Connecter l'I2C et vérifier l'allumage de la led verte D1.
- Appuyer sur chaque switch. La led verte associée doit s'allumer en meme temps


# 8 Connections :
![](https://github.com/f4deb/wiki-img/blob/master/8_io_button_board/v0-10/photo1.jpg)

# 9  Change Logs :

V0-10 : Version de base

