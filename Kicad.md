# Installation de Kicad

http://kicad-pcb.org/download/windows/

Installer Kidad, ainsi que Wing3D (à la fin de l'installation, celui-ci le propose et indiquez que vous souhaitez le faire)

## Installation des librairies : 
Charger le repos :
https://github.com/f4deb/git-f4deb-cen-electronic-library.git

Charger le contenu du répertoire "wings" dans :

Si c'est une version 32 bits:
C:\Program Files (x86)\KiCad\share\kicad\modules\packages3d.

Si c'est une version 64 bits:
C:\Program Files\KiCad\share\kicad\modules\packages3d

## Visu 3D
### Chargement du projet
Lancer Kicad ->Fichier ->Ouvrir Projet      (Selectionner le projet *.pro)

### Chargement du PCB
Ouvrir le fichier *.kicad_pcb (disponible dans la partie gauche)

### 3D
Une fois le module de PCB ouvert, Menu ->Affichage ->3D Visualisateur

# CREATION DES GERBERS POUR FABRICATION

## 1 Choix du projet
Lancer kicad

→Fichier
→ouvrir projet
→ sélectionner le projet PIC32_64.pro
→Sélectionner PIC32_64.kicad_pcb

## 2 Ouvrir le PCB
→Sélectionner PIC32_64.kicad_pcb

## 3 Créer les fichiers de fabrication
→Fichiers
→Tracer

## 4 Paramètres
Selectionner : 

* TOP
* BOTTOM
* B.SILKS
* F.SILKS
* B.MASK
* F.MASK
* EDGE.CUTS

* →Tracer
* →Créer Fichier de perçage

## Paramètre de perçage

Selectionner :

* Millimètre
* Format décimal
* Gerber
* Absolu

→Fichier de perçage
→Plan de perçage 

## 5 Liste des fichiers créés

* PIC32_64-B.Mask.gbs
* PIC32_64-B.SilkS.gbo
* PIC32_64-Dessous.gbl
* PIC32_64-Dessus.gtl
* PIC32_64-F.Mask.gts
* PIC32_64-F.SilkS.gto
* PIC32_64-Edge.Cuts.gm1
* PIC32_64.drl
* PIC32_64-drl_map.gbr

Créer un fichier zip avec les 9 fichiers pour envoie au fabricant