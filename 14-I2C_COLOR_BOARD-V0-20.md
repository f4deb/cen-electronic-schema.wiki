# 1  Description de la carte I2C_COLOR_BAORD V0.20

## 1.1 Présentation

Cette a été conçu afin de visualiser facilement la couleur selectionnée pour le match.

## 1.2  Cahier des charges
Cette carte doit :
- Le coeur est un PCA9685
- Être fixer sur 2 colonnettes
- Avoir 1 Connecteur type kk pour la liaison I2C Master
- Réglage de l'adresse à travers des ponts de soudure (voir photo)



# 2  Schéma fonctionnel
![](https://github.com/f4deb/wiki-img/blob/master/I2C_COLOR/V0-10/COLOR0.png)

# 3  Schéma Structurel
![](https://github.com/f4deb/wiki-img/blob/master/I2C_COLOR/V0-10/COLOR1.png)
# 4  PCB

# 5  Vues 3D


![](https://github.com/f4deb/wiki-img/blob/master/I2C_COLOR/V0-10/3D1.png)
![](https://github.com/f4deb/wiki-img/blob/master/I2C_COLOR/V0-10/3D2.png)


# 6  Nomenclature

LABEL | Valeur |
----- | -------|
D601 | RGB | 
D602 | RGB | 
D603 | RGB | 
D604 | RGB |
D605 | RGB |
J601 | KK254-4-V |
R603 | 10k |
R604 | 10k |
R606 | 47k |
R607 | 10k |
R608 | 47k |
R609 | 10k |
R610 | 47k |
R611 | 330 |
R612 | 330 |
R613 | 330 |
R614 | 330 |
R615 | 330 |
R616 | 330 |
R617 | 330 |
R618 | 330 |
R619 | 330 |
R620 | 330 |
R621 | 330 |
R622 | 330 |
R623 | 330 |
R624 | 330 |
R625 | 330 |
R626 | 0 |
R627 | 0 |
R628 | 0 |
U601 | PCA9685PW |
# 7 PHOTOS

* L adresse de la carte en photo est "3". 

Sans la soudure  = 0

Avec la soudure  = 1

![](https://github.com/f4deb/wiki-img/blob/master/I2C_COLOR/V0-10/COLOR_I2C-1.png)
![](https://github.com/f4deb/wiki-img/blob/master/I2C_COLOR/V0-10/COLOR_I2C-2.png)

# 8  Validation de la carte

- Liste des tests : 
  - Test Adresse 2
  - Test Adresse 5

# 9  Change Logs :

V0-10 : Version de base
V0-20 : Correction serigraphie adresse A0 et A2