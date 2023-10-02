Ce tuto explique comment importer un fichier "Palette de couleurs personnalisée" pour CloudCompare.
Ceci sera utile pour avoir facilement deux palettes de couleurs adaptées pour un rendu pseudo-réaliste de la couleur des pentes en haute-montagne. 

Ce sont deux palettes de couleurs que j'ai créé rapidement sous CloudCompare avec l'outil intégré de gestion des palettes de couleurs. Je n'ai fait que sélectionner des couleurs qui me paraissaient réalistes, et les ai attribuées à des inclinaisons de pentes adaptées.

> **Palette "hivernal"** -> les pentes jusqu'à 30° sont saturées en blanc très légèrement bleuté. Jusqu'à 50°, de plus en plus bleuté pour symboliser la glace raide. Ensuite, tout est marron à partir de 62° et de plus en plus foncé jusqu'à 90°.

> **Palette "estival"** -> plus rudimentaire, moins de travail sur la neige. Les pentes jusqu'à 30° sont saturées en blanc très légèrement bleuté, puis au delà deviennent marron de plus en plus foncé.

1. Télécharger les deux fichiers [`ccPalette_Pentes_estival.xml`](https://github.com/Robou/LidarHD/blob/main/ccFiles/ccPalette_Pentes_estival.xml) et [`ccPalette_Pentes_hiver.xml`](https://github.com/Robou/LidarHD/blob/main/ccFiles/ccPalette_Pentes_hiver.xml) présents sur ce dépôt github au dossier [LidarHD/ccFiles](https://github.com/Robou/LidarHD/tree/main/ccFiles)

1. Dans CloudCompare : menu `Éditer` > `Champs scalaires` (ou Scalar Fields suivant la langue de l'interface) > `Gestion des échelles de couleur`

<img src="https://github.com/Robou/LidarHD/assets/6582891/c8fd9a3e-88d0-4915-9c16-783cf59bb972" alt= “test” width="30%" height="30%">

3. Tout en haut à droite de la fenêtre qui s'est ouverte, cliquez sur `Import color scale from file` 
![image](https://github.com/Robou/LidarHD/assets/6582891/be886477-8981-4680-b162-626d9de58965) puis sélectionnez un des deux fichiers que vous venez de télécharger.

1. Validez, puis répétez l'opération pour la seconde palette.

