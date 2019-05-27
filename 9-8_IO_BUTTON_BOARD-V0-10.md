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


 
# 2  Schéma fonctionnel
![](http://f4deb.free.fr/wiki/img/USB_TO_4UART/USB_TO_4UART.png)

# 3  Schéma Structurel
![](http://f4deb.free.fr/wiki/img/USB_TO_4UART/USB_TO_4UART_BOARD.svg)

# 4  PCB
![](http://f4deb.free.fr/wiki/img/USB_TO_4UART/USB_TO_4UART_BOARD-F_Cu.svg)
![](http://f4deb.free.fr/wiki/img/USB_TO_4UART/USB_TO_4UART_BOARD-B_SilkS.svg)

# 5  Vues 3D
![](http://f4deb.free.fr/wiki/img/USB_TO_4UART/USB_TO_4UART_1.png)
![](http://f4deb.free.fr/wiki/img/USB_TO_4UART/USB_TO_4UART_3.png)
![](http://f4deb.free.fr/wiki/img/USB_TO_4UART/USB_TO_4UART_2.png)
![](http://f4deb.free.fr/wiki/img/USB_TO_4UART/USB_TO_4UART_4.png)
# 6  Nomenclature

LABEL | Valeur | Fournisseur | Code commande| PUnit | QTY | Prix |
------------ | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
X1 | 12Mhz HC49V | Farnell | | | 1 | |


# 7  Validation de la carte

- Contrôler la présence de court-circuit sur les alimentations 5V.
- Connecter l'I2C et vérifier l'allumage de la led verte D1.
- Contrôler l'appartion de 4 ports série suplémentaires.
- Relier les ports séries 1 et 2.
- A l'aide de deux terminaux, échanger des caractères.
- Relier les ports séries 3 et 4.
- A l'aide de deux terminaux, échanger des caractères.


# 8 Connections :

![Connectique](https://github.com/f4deb/wiki-img/blob/master/USB_TO_4UART/USB_TO_4UART_5.png)

![connection](https://github.com/f4deb/wiki-img/blob/master/USB_TO_4UART/Conncetion.png)

# 9  Change Logs :

V0-10 : Version de base

V1-00 : 
- Empreinte Quartz 12 Mhz à revoir HC49
- Manque self sur patte 4 et 9 de U3 + manque condo
- Manque led 5V
- Manque connexion +5VD
- Broche "DIR" de U6 passe à la masse

V1-10 :
- Rxd1 à 4 pull up à 47k
