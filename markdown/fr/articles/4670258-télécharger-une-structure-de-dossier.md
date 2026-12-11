# Télécharger des documents et des dossiers

> Exporter les documents et les dossiers depuis Catenda. Un téléchargement contient la dernière révision de chaque document, sous forme de fichier unique ou dans un seul fichier zip qui conserve la structure des dossiers.

L'action **Télécharger** fait partie des [actions sur les éléments sélectionnés](https://support.catenda.com/fr/articles/4670288-actions-sur-les-elements-selectionnes#download) de la page Documents. Elle télécharge la dernière révision de chaque document sélectionné, sous forme de fichier ou dans un seul fichier zip. Un fichier zip conserve la structure des dossiers, avec chaque sous-dossier et chaque document à sa place.

1. Ouvrez **Documents**.
1. Sélectionnez les lignes à télécharger à l'aide des cases à cocher situées à gauche du tableau. En savoir plus sur [la sélection de lignes](https://support.catenda.com/fr/articles/11748020-tableaux-sur-catenda#selected-item-actions).
1. Cliquez sur l'icône de téléchargement au-dessus du tableau, ou sur **Télécharger** dans le menu d'actions.

_Accès requis :_ accès en lecture aux documents et dossiers sélectionnés

![Page Documents ouverte, un dossier sélectionné avec sa case à cocher, et Télécharger dans le menu d'actions au-dessus du tableau](https://raw.githubusercontent.com/catenda/help-center/main/images/zsgb2cbh/01-intro.png)

Le contenu du téléchargement dépend de la sélection.

**Un seul document** Le fichier de sa dernière révision, sans fichier zip.

**Plusieurs documents** Un fichier zip contenant la dernière révision de chaque document.

**Un ou plusieurs dossiers** Un fichier zip contenant les dossiers et tous leurs sous-dossiers, avec la dernière révision de chaque document.

## 1. **Noms des fichiers dans le téléchargement**

Un fichier téléchargé conserve le nom de sa révision, ce qui est la valeur par défaut. Il prend à la place le nom du document dans Catenda lorsque l'organisation propriétaire du projet a activé [l'option titre de téléchargement du document](https://support.catenda.com/fr/articles/8224886-options-d-organisation#document-download-title-option).

## 2. **Préparation du téléchargement**

Catenda prépare un fichier zip avant de le télécharger. Une boîte de dialogue en bas à gauche de la page indique la progression.

![La boîte de dialogue Préparation du téléchargement pendant que Catenda recherche les fichiers](https://raw.githubusercontent.com/catenda/help-center/main/images/zsgb2cbh/02-preparing-the-download.png)

Pendant la préparation du téléchargement, vous pouvez accéder à une autre page dans Catenda. Vous pouvez même éteindre l'ordinateur et revenir plus tard. Les téléchargements lancés en même temps sont ajoutés à la même boîte de dialogue.

### 2.1 **Compression des fichiers**

Une fois tous les fichiers trouvés, la boîte de dialogue indique le nombre de fichiers contenus dans le téléchargement. Les révisions à l'état brouillon et retirées ne sont pas comptées dans ce nombre. Catenda regroupe ensuite les fichiers dans un seul fichier zip.

![La boîte de dialogue Préparation du téléchargement pendant la compression des fichiers](https://raw.githubusercontent.com/catenda/help-center/main/images/zsgb2cbh/03-zipping-files.png)

### 2.2 **Disponible pour téléchargement**

Lorsque le fichier zip est prêt, la boîte de dialogue d'enregistrement de l'ordinateur s'ouvre pour l'enregistrer.

![La boîte de dialogue Préparation du téléchargement une fois les fichiers compressés](https://raw.githubusercontent.com/catenda/help-center/main/images/zsgb2cbh/04-ready-for-download.png)

Catenda envoie aussi une notification lorsque le fichier zip est prêt. Cliquez sur **Cliquer pour télécharger** dans la notification pour télécharger le fichier zip à tout moment plus tard.

![La notification indiquant que le téléchargement du fichier zip est prêt, avec Cliquer pour télécharger](https://raw.githubusercontent.com/catenda/help-center/main/images/zsgb2cbh/05-ready-for-download.png)

## 3. **Copie d'un dossier avec ses sous-dossiers**

Pour avoir la même structure de dossiers dans un autre dossier ou un autre projet, téléchargez d'abord le dossier. Ouvrez ensuite la destination et importez-y le fichier zip avec [Upload zip](https://support.catenda.com/fr/articles/7945410-telecharger-un-fichier-zip-structure-de-fichiers#copying-a-folder-structure). Catenda recrée les dossiers, sous-dossiers et documents au nouvel emplacement.

## 4. **Modification des noms de fichiers**

L'option titre de téléchargement du document fait partie des valeurs par défaut des nouveaux projets dans les [options de l'organisation](https://support.catenda.com/fr/articles/8224886-options-d-organisation#document-download-title-option). Le support Catenda la définit à la demande de l'organisation propriétaire du projet. Le contact de l'organisation auprès de Catenda décide de cette demande pour l'ensemble de l'organisation.

Un membre du projet qui souhaite un paramètre différent, y compris un membre invité depuis une autre organisation, doit s'adresser à un administrateur de projet. L'administrateur de projet transmet la demande au contact de l'organisation auprès de Catenda.

Le support Catenda modifie généralement l'option pour tous les projets de l'organisation, les projets existants comme les nouveaux. Les téléchargements sont ainsi nommés de la même façon partout. Le changement peut aussi ne s'appliquer qu'aux projets existants, ou uniquement aux projets créés ensuite.
