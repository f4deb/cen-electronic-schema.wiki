#1  Description de la carte Mechanical Main Board V0-10
##1.1 Présentation

Afin de ne pas avoir une grande carte, donc longue et difficile à produire, il a été décidé de diviser la Mechanical Main Board en plusieurs petites cartes.
La deuxième de ces cartes est la Mechanical Main Board, elle est chargée de commander tout les membres méchaniques du Robot. Il est prévu de pouvoir connecter deux Mechanical Main Board sur la Mechanical Power Board.

##1.2  Cahier des charges
Cette carte doit avoir :
- Une dimension de 88.9mm x 88.9mm.
- 4 colonettes pour la fixation de la carte.
- 1 Connecteur pour les alimentations de type HE10 10 contacts à 90° orienté vers le bas.
- 1 Connecteur pour les alimentations de type HE10 10 contacts à 90° orienté vers le haut.
- 1 Connecteur pour les liaisons séries de type HE10 16 contacts à 90° orienté vers le bas.
- Une connexion vers un PIC32_64.
- 1 Connecteur RJ12 90° pour la connexion ICD3.
- 1 bouton reset local avec une commande externe pour le reset.
- 4 IO avec alimentation 12V
- 1 Connecteur HE10 16 contacts 90° vers le haut avec 20 IO + bus I2C
- 3 Connecteurs KK 4 contacts pour UART
- 2 Connecteurs KK 4 contacts pour I2C maitre et esclave.
- 1 EEPROM I2C 64 Koctets
- 5 Connecteurs KK 3 contacts pour PWM



# 2  Schéma fonctionnel
![](http://f4deb.free.fr/wiki/img/mechanical_main_board_32/FONC1.png)

# 3  Schéma Structurel
![](http://f4deb.free.fr/wiki/img/mechanical_main_board_32/SCH1.svg)

# 4  PCB
![](http://f4deb.free.fr/wiki/img/mechanical_main_board_32/PCB1.svg)
![](http://f4deb.free.fr/wiki/img/mechanical_main_board_32/CU1.svg)

# 5  Vues 3D
![](http://f4deb.free.fr/wiki/img/mechanical_main_board_32/3D1.png)
![](http://f4deb.free.fr/wiki/img/mechanical_main_board_32/3D2.png)
![](http://f4deb.free.fr/wiki/img/mechanical_main_board_32/3D3.png)

# 6  Nomenclature

LABEL | Valeur | Fournisseur | Code commande| PUnit | QTY | Prix |
------------ | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
C1,C2,C3,C4,C5,C6,C7,C8,C10,C11 | 100n 0603 | Farnell | | | 10 | |



# 7  Validation de la carte

# 8  Change Logs :

V0-10 : Version de base

#9 PHOTOS
