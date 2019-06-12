 # 1  Description de la carte BUFFER_I2C_BOARD V0.10

## 1.1 Présentation

Cette a été conçu afin de renforcer le bus I2C. Elle permet de supprimer les parasites sur les câbles de liaison I2C.

## 1.2  Cahier des charges
Cette carte doit :
- Être fixer sur 2 colonnettes
- Avoir 1 Connecteur type kk pour la liaison I2C
- Avoir 1 Connecteur type kk pour la liaison I2C
- Avoir une led verte comme témoin d'alimentation



# 2  Schéma fonctionnel



# 3  Schéma Structurel

# 4  PCB

# 5  Vues 3D


# 6  Nomenclature

LABEL | Valeur | QTY |
------------ | ------------- | --------------|


# 7 PHOTOS

# 8  Validation de la carte

Liste des tests : 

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