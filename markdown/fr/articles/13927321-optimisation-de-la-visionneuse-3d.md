# Optimisation de la Visionneuse 3D

Catenda Hub est optimisé pour afficher la plupart des modèles en douceur dans la visionneuse 3D. Les grands projets, les modèles très détaillés et les nuages de points peuvent toujours imposer une charge importante à l'ordinateur. Les stratégies décrites dans cet article permettent à la visionneuse 3D de rester rapide et réactive dans ces cas-là.

## 1. **Nombreux objets**

Charger moins de modèles réduit bien sûr le nombre d'objets et améliore donc les performances. Activer le [rendu incrémental](https://intercom.help/bimsync-arena/fr/articles/5784718-parametres-de-la-visionneuse-3d#:~:text=Incremental%20rendering%3A) accélère la rotation autour des modèles comportant beaucoup de géométrie, car tous les objets n'ont pas à être chargés pendant la rotation. Enfin, vous pouvez créer une [requête](https://intercom.help/bimsync-arena/fr/articles/4854514-requetes) sur la section sur laquelle vous travaillez. Lorsque vous isolez une partie du modèle par une coupe, les objets restent généralement en mémoire et sont simplement masqués. Avec une requête, ces objets sont complètement supprimés, ce qui facilite le travail sur le modèle. Gardez à l'esprit que vous ne pourrez pas utiliser les bibliothèques de propriétés avec les requêtes, car tous les objets ne sont pas chargés.

## 2. **Objets lourds**

Chaque surface d'un modèle 3D est dessinée sous forme de triangles. Un objet détaillé, tel qu'une rampe d'escalier ou un panneau de façade courbe, peut en comporter des centaines de milliers. Quelques objets de ce type peuvent ralentir la navigation dans l'ensemble du modèle.

Deux scripts pour la console du navigateur indiquent où se trouvent les triangles. Les deux lisent les modèles chargés dans la visionneuse 3D à ce moment-là.

### 2.1 **Ouvrir la console du navigateur**

1. Ouvrez les modèles dans la visionneuse 3D.
1. Appuyez sur **F12** (**Cmd+Option+I** sur Mac) pour ouvrir les outils de développement du navigateur, puis sélectionnez l'onglet **Console**.
1. Collez le script et appuyez sur **Entrée**.

> **Remarque :** la console peut refuser un script collé tant qu'elle n'est pas déverrouillée. Pour la déverrouiller, saisissez `allow pasting` dans la console à la main, appuyez sur **Entrée**, puis collez de nouveau le script.

### 2.2 **Compter les triangles**

Ce script additionne les triangles de chaque objet chargé et affiche le total dans la console. Il compte tous les modèles chargés ensemble ; pour comparer des modèles, chargez-les un par un et exécutez le script pour chacun.

```
triangles = 0
$('#viewer').viewer("each", function(id) {
$(this).viewer("objectInfo", id, function(info) {
  triangles += info[0].triangleCount
});
})
console.log("Nombre total de triangles =  "  + triangles);
```

### 2.3 **Trouver les objets les plus lourds**

Ce script trouve les objets comptant plus de 80 000 triangles et indique précisément quels sont ces objets. Il affiche dans la console l'identifiant et le nombre de triangles de chacun. Il masque également tous les autres objets et déplace la caméra vers ceux qu'il a trouvés, de sorte que seuls les objets lourds restent visibles. Pour utiliser une autre limite, modifiez le nombre de la première ligne, `big = 80000`.

```
big = 80000;
biggies = [];
$('#viewer').viewer("each", function(id) {
$(this).viewer("objectInfo", id, function(info) {
  if (info[0].triangleCount >big) {
    console.log("id " + info[0].id + " nombre de triangles = " + info[0].triangleCount);
    biggies.push(info[0].id);
  } 
});
})
$('#viewer').viewer('hideAll').viewer('show', biggies);
$('#viewer').viewer('lookAt', biggies);
$('#viewer').viewer('select', bimsync.selection);
```

### 2.4 **Réduire le nombre de triangles**

Un modèle IFC est généralement un modèle d'échange. Il montre aux autres parties du projet de construction ce qui doit être construit. Il n'a pas besoin de la précision au micromètre d'un modèle d'ingénierie. Un modèle dans lequel chaque vis est représentée jusqu'à son filetage est très détaillé, et ce niveau de détail ralentit la Visionneuse 3D pour tous ceux qui l'ouvrent.

Ce niveau de détail peut rester dans l'outil de création. De nombreux outils de création peuvent exporter un objet avec un niveau de détail inférieur, par exemple sous la forme d'une simple boîte dans le fichier IFC. Dans Revit, un niveau de détail inférieur dans l'export IFC réduit considérablement le nombre de triangles tout en conservant un aspect quasiment identique au model. En savoir plus sur [le paramètre de niveau de détail de l'export IFC de Revit](https://support.catenda.com/fr/articles/4670341-manuel-d-exportation-ifc-revit#level-of-detail).

Jusqu'à ce qu'une révision plus légère soit téléversée, les stratégies décrites sous [Nombreux objets](#many-objects) aident à maintenir la réactivité de la Visionneuse 3D.

## 3. **Nuée de points**

Si vous utilisez [une taille de point fixe](https://intercom.help/bimsync-arena/fr/articles/5606625-nuages-de-points-dans-catenda-hub#:~:text=Adaptive%20(default)%2C%20or-,Fixed%20size,-.%20The%20slider%20below), vous risquez de rencontrer une fréquence d'images faible (fps) lorsqu'un grand nombre de points ont été chargés. Vous pouvez aussi constater que le chargement des points prend plus de temps lorsque la limite de mémoire de votre système est atteinte. Les points les plus proches de la caméra sont chargés en premier ; si vous souhaitez charger des points à un endroit précis, il est préférable de vous rendre à cette position, puis d'activer le nuage de points afin qu'il commence à charger les points à cet endroit en premier. Pour éviter d'atteindre la limite de mémoire et d'obtenir un fps plus faible, vous pouvez réduire le [budget de points](https://intercom.help/bimsync-arena/fr/articles/5606625-nuages-de-points-dans-catenda-hub#:~:text=with%20your%20PC.-,Point%20Budget%3A,-Using%20the%20viewer) afin de charger moins de points.

## 4. **Échelle de zoom du navigateur**

Assurez-vous que l'échelle de zoom de votre navigateur est définie correctement, car une grande échelle de zoom peut rendre certains menus si grands que d'autres sont masqués. Alors que les graphiques définis par la largeur et la hauteur peuvent s'adapter à l'échelle du navigateur, les graphiques définis par des pixels peuvent devenir plus pixelisés lorsque l'échelle de zoom augmente. Une petite échelle de zoom peut faire en sorte que les graphiques deviennent si petits qu'ils sont invisibles et l'affichage précis des ressources réduites peut être plus exigeant pour l'appareil.
