# Télécharger un fichier zip / structure de fichiers

> Importez une structure de dossiers complète en une seule fois en téléchargeant un fichier zip. Une structure préparée une fois, sur un ordinateur ou téléchargée depuis Catenda, peut être recréée dans chaque nouveau projet.

Upload zip crée en une seule fois une structure de dossiers complète à partir d'un fichier zip. Une structure préparée une fois peut être recréée dans chaque nouveau projet ou dossier. Upload zip se trouve dans le menu d'actions, à droite du bouton vert + sur la [page documents](https://support.catenda.com/fr/articles/8204673-page-documents).

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/01-intro.png)

Catenda décompresse le fichier zip et recrée ses dossiers, sous-dossiers et documents dans le dossier ouvert.

## 1. **Préparation d'un fichier zip**

Un fichier zip destiné à Upload zip peut être créé sur un ordinateur en compressant les dossiers, avec tous les sous-dossiers et documents en place. Une structure déjà configurée dans Catenda peut également être téléchargée sous forme de fichier zip, comme décrit dans [Copie d'une structure de dossiers](#copying-a-folder-structure). Le même fichier zip peut être importé autant de fois que nécessaire, afin que chaque nouveau projet commence avec la même structure de dossiers.

## 2. **Sélection d'un fichier zip**

Après avoir cliqué sur l'élément de menu Télécharger un fichier zip, la boîte de dialogue suivante s'ouvrira :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/02-selecting-a-zip-file.png)

Le navigateur de fichiers de votre système devrait s'ouvrir automatiquement. Si le navigateur de fichiers ne s'est pas ouvert ou s'il a été fermé sans sélectionner de fichier zip, vous pouvez le rouvrir en cliquant sur le bouton Sélectionner un fichier zip.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/03-selecting-a-zip-file.png)

Après avoir sélectionné avec succès un fichier zip sur votre système local, vous devriez voir le nom du fichier zip ci-dessous et le bouton Télécharger un fichier zip sera mis en évidence en vert foncé.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/04-selecting-a-zip-file.png)

Si vous n'avez pas entré de dossier dans la section document, il indiquera que le contenu sera extrait vers le dossier racine. Cela signifie que vous verrez le contenu dès que vous entrerez dans la section Documents. Il est également possible de naviguer vers un dossier dans Catenda et d'y télécharger votre fichier zip si vous souhaitez que la structure de fichiers y apparaisse.

## 3. **Configuration du téléchargement**

Les paramètres peuvent être configurés pour les éléments dont les noms du fichier zip existent déjà à l'emplacement où l'extraction du fichier zip tente de les placer dans le projet Catenda.

### 3.1 **Dossiers**

Les nouveaux dossiers ne seront créés que si un dossier portant ce nom n'existe pas déjà à l'emplacement où le fichier zip tente d'extraire un dossier. Tous les éléments d'un dossier où un dossier portant le même nom existe déjà seront placés dans le dossier existant portant le même nom dans le projet Catenda.

### 3.2 **Documents**

Différents comportements peuvent être configurés pour la façon dont l'extraction du fichier zip se comporte lorsqu'un document portant le même nom que le fichier du fichier zip existe déjà au même emplacement où le fichier zip tente de l'extraire dans le projet Catenda.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/05-documents.png)

**Créer une nouvelle révision - Par défaut** Si un document portant le même nom existe au même emplacement où le fichier zip tente d'extraire un fichier, une nouvelle révision sera créée dans ce document.

**Ignorer et continuer** Si un document portant le même nom existe au même emplacement où le fichier zip tente d'extraire un fichier, le fichier sera ignoré et aucune nouvelle révision ne sera créée dans le document.

### 3.3 **Appliquer le statut**

Si le flux de travail de statut a été activé dans votre projet, vous pourrez configurer le statut des nouveaux documents. Si vous avez choisi l'option de création d'une nouvelle révision, le statut des documents qui reçoivent une nouvelle révision sera automatiquement modifié.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/06-apply-status.png)

Il est uniquement possible de choisir entre les statuts de révision partagée. Après le téléchargement, les révisions partagées peuvent être trouvées dans l'onglet espace de travail et peuvent être publiées ultérieurement.

## 4. **Téléchargement**

Après avoir cliqué sur le bouton Télécharger un fichier zip, votre fichier zip commence à se télécharger

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/07-uploading.png)

Vous pouvez continuer à travailler avec Catenda dans un autre onglet pendant que vous attendez la fin du téléchargement.

**Accès requis :** Accès en écriture à chacun des emplacements où les dossiers et documents seront créés Accès en écriture aux révisions de documents qui seront ajoutées.

## 5. **Extraction**

Après le téléchargement de votre fichier zip, Catenda commencera à extraire votre fichier zip. Pendant l'extraction, vous verrez le menu suivant en bas à gauche :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/08-extracting.png)

Vous pouvez garder ce menu ouvert lors de la navigation dans Catenda, ou le fermer si vous le souhaitez. Vous pourriez même fermer complètement le navigateur pendant le processus d'extraction. Le fichier zip continuera à s'extraire en arrière-plan. Si vous avez utilisé Catenda dans un onglet différent pendant que le fichier zip est en cours d'extraction, vous verrez les dossiers, documents et révisions commencer à apparaître à l'emplacement où vous avez extrait en actualisant la page.

### 5.1 **Extraction terminée**

Lorsque le fichier zip a terminé l'extraction, il indiquera "terminé" dans la boîte de dialogue.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/09-extraction-completed.png)

Cliquez sur afficher les détails pour voir quels fichiers ont été extraits. Vous pourrez trouver ces détails ultérieurement dans "Mes téléchargements zip" comme expliqué ci-dessous. Actualisez la page pour voir tous les fichiers qui ont été téléchargés.

### 5.2 **Notification d'importation zip terminée**

Si vous avez fermé la boîte de dialogue, le navigateur ou actualisé la page, vous ne verrez plus la boîte de dialogue. Vous recevrez également une notification indiquant que votre extraction de fichier zip est terminée. De cette façon, vous saurez quand votre téléchargement de fichier zip est terminé, même si vous ne voyez plus la boîte de dialogue d'extraction.

## 6. **Copie d'une arborescence de dossiers**

Upload zip copie également une arborescence de dossiers déjà présente dans Catenda vers un autre dossier ou un autre projet. Commencez par [télécharger le dossier](https://support.catenda.com/fr/articles/4670258-telecharger-des-documents-et-des-dossiers) : il est livré sous forme de fichier zip contenant tous ses sous-dossiers et documents. Ouvrez ensuite le dossier de destination et importez ce fichier zip avec Upload zip. Catenda recrée les dossiers et les documents dans le nouvel emplacement. Si un dossier ou un document portant le même nom existe déjà, la [configuration de l'import](#upload-configuration) détermine la suite.

Chaque document copié démarre son propre historique de révisions au nouvel emplacement.

## 7. **Contourner la limite de taille de fichier**

Le téléchargement d'un fichier zip vous permettra de télécharger des fichiers plus volumineux que 7 Go car le fichier zip compresse le fichier.

## 8. **Mes téléchargements zip**

L'option sous le téléchargement de fichier zip dans le menu d'action vous permettra de voir un aperçu de vos téléchargements de fichiers zip précédents. Voici à quoi peuvent ressembler les importations de fichiers zip avec les différents statuts possibles :

### 8.1 **Extraction**

Pendant que le fichier zip est en cours d'extraction, les fichiers extraits commencent à apparaître sous forme de lignes dans le tableau Documents.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/10-extracting.png)

**Terminé** Lorsque l'importation du fichier zip est terminée, tous les fichiers sont extraits.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/11-extracting.png)

### 8.2 **Page d'importation zip**

Cliquez sur une importation de fichier zip pour voir plus d'informations sur le processus d'importation. Voici à quoi peut ressembler la page d'importation de fichier zip d'une importation de fichier zip terminée :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/12-zip-import-page.png)

Voici à quoi peut ressembler le menu droit de la page d'importation de fichier zip d'une importation de fichier zip terminée :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/13-zip-import-page.png)

## 9. **Connecteur de bureau**

Avec le [Catenda Desktop Connector](https://support.catenda.com/fr/articles/8358861-connecteur-catenda-desktop), vous pouvez importer automatiquement et périodiquement les dernières versions des documents depuis votre système local vers Catenda Hub. Le Desktop Connector est à la fois plus rapide que le processus d'import classique et réduit le risque d'échec, car il importe les documents fichier par fichier au lieu d'un seul lot par glisser-déposer ou par zip.
