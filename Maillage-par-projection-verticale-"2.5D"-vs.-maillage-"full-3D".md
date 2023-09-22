# Comparaison des algorithmes de génération de modèle d'altitude dans le contexte de la haute-montagne
Comparaison visuelle pour la face sud du massif de la Meije, connu pour son Doigt de Dieu caractéristique en surplomb.

### Nuage de points brut
Les dévers importants sont figurés "en trous", par l'absence de points dans le nuage, du fait que l'avion avec le Lidar embarqué est majoritairement à la quasi verticale du sol scanné.
![](https://github.com/Robou/LidarHD/blob/main/wikidata/exFaceSud_brut.jpg)

### Maillage surfacique par projection verticale 2.5D
Pour générer la surface 3D liant tous ces points du nuage, différentes méthodes existent, mises en application par différents algorithmes implémentés par différents projets, différents logiciels. Ici, QGIS génère à la volée un maillage brut en faisant une simple projection verticale, c'est-à-dire que pour chaque coordonnées horizontale X-Y sur la carte, il n'est retenu que le point le plus haut en coordonnée Z, et le logiciel trace des triangeles entre eux. Méthode très rapide et simple, à tel point que c'est fait en temps réel. Mais on voit directement que pour les dévers, sur une même verticale de coordonnée XY, les points situés sous le plus haut des points Z sont ignorés, "cachés". Visuellement, cela génère des piliers verticaux. C'est une perte d'information.
![](https://github.com/Robou/LidarHD/blob/main/wikidata/exFAce-sud_QGIS2-5D.jpg)

### Modèle "full 3D" généré par CloudCompare 
L'algorithme que j'ai choisi (celui que j'ai réussi à faire fonctionner et qui m'a plu) génère une surface 3D pour toute sorte de nuages de points, et donc permet éventuellement de représenter plus correctement les dévers et surplombs. C'est le plugin [`PoissonRecon`](https://www.cloudcompare.org/doc/wiki/index.php/Poisson_Surface_Reconstruction_(plugin)). Malheureusement, comme nous l'avons vu plus haut, les dévers contiennent souvent aucun points ou très peu : la reconstruction sera donc forcément peu précise, voire générera des erreurs topologiques ne correspondant plus à la réalité. Ici, on n'a pas de perte d'information mais plutôt une génération d'information fausse : une donnée supplémentaire de la réalité. Mais suivant les réglages et les zones alpines, on peut s'en accomoder je trouve mieux que le type d'algorythme précédent 2.5D.
![](https://github.com/Robou/LidarHD/blob/main/wikidata/exFaceSud_Poisson.jpg)