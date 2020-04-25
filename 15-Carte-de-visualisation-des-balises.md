# 1  Description de la carte de visualisation des balises

## 1.1 Présentation

Cette a été conçu afin de visualiser facilement la posistion des balises detectees. 

## 1.2  Cahier des charges
Cette carte doit :
- Permettre de commander 10 leds RGB
- Être fixer sur 4 colonnettes
- Avoir 1 Connecteur type kk pour la liaison I2C Master
- Réglage de l'adresse à travers des ponts de soudure (voir photo)
- Pour l'adressage, A0 est fixe a 0 pour le premier et a 1 pour le second PCA9685
- Les bits d'addressage sont variables pour A1 -> A5

# 2  Schéma fonctionnel

![](https://github.com/f4deb/wiki-img/blob/master/pca9685_color/RGB_PCA9685.png)

# 3  Schéma Structurel

![](https://github.com/f4deb/wiki-img/blob/master/pca9685_color/RGB_PCA9685-1.png)
![](https://github.com/f4deb/wiki-img/blob/master/pca9685_color/RGB_PCA9685-2.png)

# 4  PCB
![](https://github.com/f4deb/wiki-img/blob/master/pca9685_color/PCB.png)
# 5  Vues 3D

![](https://github.com/f4deb/wiki-img/blob/master/pca9685_color/3D1.png)

![](https://github.com/f4deb/wiki-img/blob/master/pca9685_color/3D2.png)


# 6  Nomenclature

LABEL | Valeur |
----- | -------|
C201 | 100n |
C301 | 100n |
D201-D205 | RGB |
D301-D305 | RGB |
J103 | KK254-4-V |
R101,R103,R105,R107,R109 | 0 |
R102,R104,R106,R108,R110 | 47k |
R205,R207,R209 | 10k |
R210 | 47k |
R301 | 0 |
R305 | 10k |
R211-R225 | 330 |
R311-R325 | 330 |
U201 | PCA9685PW |
U301 | PCA9685PW |





# 7 PHOTOS

![](https://github.com/f4deb/wiki-img/blob/master/pca9685_color/photo1.png)
![](https://github.com/f4deb/wiki-img/blob/master/pca9685_color/photo2.png)

# 8  Validation de la carte


# 9  Change Logs :

V0-10 : Version de base
