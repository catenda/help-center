# Bibliothèque Sharepoint

> Cet article décrit comment configurer une connexion à Sharepoint

Pour créer une bibliothèque SharePoint, cliquez sur le [bouton nouvelle bibliothèque](https://support.catenda.com/fr/articles/8065645-page-bibliotheques#h_c6d56f227c) en haut à droite de la [page des bibliothèques](https://support.catenda.com/fr/articles/8065645-page-bibliotheques). Cette bibliothèque peut être utilisée pour partager des Documents provenant du SharePoint d'un utilisateur avec les autres Membres du projet Catenda. Lorsque la bibliothèque SharePoint est activée, elle peut ressembler à ceci :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/01-intro.png)

Cliquez [ici](https://support.catenda.com/fr/articles/9800091-bibliotheque-sharepoint-courte-video) pour voir une courte vidéo sur la configuration de la bibliothèque SharePoint.

Après avoir donné un nom à la bibliothèque, un nouvel onglet s'ouvrira dans votre navigateur où vous serez invité à vous connecter avec votre compte SharePoint. Après vous être connecté, vous serez redirigé vers la page des paramètres de la bibliothèque de votre bibliothèque SharePoint où vous pouvez configurer le dossier SharePoint que vous souhaitez afficher sur Catenda.

## 1. **En-tête -** Nom de la bibliothèque

Sur le côté gauche de l'en-tête, vous verrez le nom de la bibliothèque actuelle. Si la bibliothèque est synchronisée, vous verrez une coche à côté du nom. Lorsque vous synchronisez la bibliothèque, elle restera synchronisée pendant 3 mois. Après cela, vous pourriez voir un point d'exclamation ici avec une info-bulle indiquant « échec de la synchronisation ». Si cela se produit, veuillez aller aux paramètres de la bibliothèque et accorder l'accès une fois de plus.

## 2. **En-tête** - Paramètres de la bibliothèque

Sur le côté droit de l'en-tête, vous pourrez voir un menu d'action qui peut ressembler à ceci :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/02-header-library-settings.png)

Dans les paramètres de la bibliothèque, vous pourrez configurer votre bibliothèque SharePoint. _Accès requis :_ Créateur de bibliothèque

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/03-header-library-settings.png)

### 2.1 **Connexion**

Si vous avez connecté votre compte, vous pouvez cliquer sur Révoquer l'accès pour révoquer l'accès que vous avez accordé à Catenda à votre compte SharePoint. Si vous n'avez pas accordé l'accès, vous pourrez cliquer sur Accorder l'accès ici pour suivre le processus d'accès afin de donner à Catenda l'accès à votre compte.

### 2.2 **Détails**

Cliquez sur l'icône crayon pour modifier le nom de cette bibliothèque.

### 2.3 **Dossier partagé**

Ouvrez ce menu et cliquez sur modifier pour choisir un dossier partagé à partir de l'un de vos sites SharePoint que vous souhaitez afficher dans cette bibliothèque SharePoint.

> **Remarque :** Pour qu'un dossier apparaisse dans cette liste, il doit être défini comme public dans SharePoint

Avec [accès SharePoint restreint](#restricted-sharepoint-access), le créateur de la bibliothèque colle l'URL du site SharePoint au lieu de le choisir dans une liste.

### 2.4 **Contrôle d'accès**

Ici, vous pouvez déterminer qui est autorisé à accéder à cette bibliothèque dans votre projet.

### 2.5 **Supprimer**

Ouvrez ce menu et cliquez sur supprimer pour supprimer cette bibliothèque SharePoint de votre projet Catenda

## 3. **En-tête - Paramètres de la bibliothèque -** Nouvelle bibliothèque

Cliquez sur le bouton Nouvelle bibliothèque pour créer une nouvelle bibliothèque

## 4. **Menu Filtres**

### 4.1 **Filtres sauvegardés**

Cliquez [ici](https://support.catenda.com/fr/articles/8551755-limitation-des-resultats-de-filtrage) pour en savoir plus sur l'enregistrement d'un ensemble de filtres

### 4.2 **Non lié -** `link=unlinked`

Avec ce Filtre, vous pourrez filtrer tous les Documents qui ne sont pas liés à des objets.

### 4.3 **Lié aux objets sélectionnés -** `link=backlink`

Si vous avez sélectionné des objets dans la Visionneuse 3D qui sont connectés à des Documents SharePoint, vous pourrez les filtrer ici.

## 5. **Liste des Documents SharePoint**

Ici, vous pourrez parcourir tous les Documents et dossiers du dossier partagé qui est configuré pour cette bibliothèque.

### 5.1 **Actions**

Après avoir sélectionné un ou plusieurs Document(s) ou dossier(s), vous pourrez voir le menu d'action suivant apparaître vers le haut de la liste des Documents. Le menu Actions des éléments existants peut ressembler à ceci :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/04-actions.png)

**Lier/Delier** Si vous sélectionnez un objet à partir d'un modèle en 3D, vous pourrez le lier/délier à vos éléments sélectionnés.

**Aperçu** Ouvrir un aperçu du Document sans avoir à charger la page des Documents. Cela peut être particulièrement utile dans un dossier contenant de nombreuses images. Visible uniquement lorsqu'un seul Document est sélectionné

**Télécharger** Cliquez sur télécharger pour télécharger votre Document sélectionné. Visible uniquement lorsqu'un seul Document est sélectionné

### 5.2 **Nom**

Cliquez sur le nom d'un dossier pour voir son contenu Cliquez sur le nom d'un Document pour afficher son contenu

### 5.3 **URL**

Cliquez sur le bouton de téléchargement dans cette colonne pour télécharger le Document.

### 5.4 **Liens**

Si des objets ont été liés à vos Documents, vous pourrez voir le nombre d'objets liés ici. En cliquant sur ce nombre, vous pourrez :

**Sélectionner des objets**

**Isoler les objets**

**Charger comme requête de sélection**

## 6. **Menu d'informations à droite**

Lorsque vous ouvrez pour la première fois un document dans la liste des documents, son menu de droite peut être fermé. Vous pouvez cliquer sur le bouton d'information en bas à droite de la [bannière du document](https://support.catenda.com/fr/articles/8461918-banniere-de-documents-navigation) pour développer ce menu.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/05-right-information-menu.png)

### 6.1 **Objets liés**

Ici, vous pourrez lier des objets à vos Documents SharePoint.

### 6.2 **Sujets**

Après avoir ouvert un Document, vous pourrez voir le menu des Sujets. Ici, vous pourrez joindre vos Documents SharePoint aux Sujets.

### 6.3 **Documents**

Les documents et dossiers SharePoint peuvent également être liés à des documents et des dossiers sur la page Documents. Cela se fait à partir du menu de droite sur la page Documents. Pour en savoir plus, consultez l'article [Lier des documents, des dossiers et des URL](https://support.catenda.com/fr/articles/18957197-lier-des-documents-des-dossiers-et-des-url).

## 7. **Autorisations**

Lorsque des documents sont importés d'une bibliothèque de documents SharePoint vers Catenda, l'API REST de SharePoint est utilisée (via la bibliothèque [pnpjs](https://pnp.github.io/pnpjs/)). Comme ces autorisations sont accordées par défaut à spfx-solutions, aucune autorisation supplémentaire n'est nécessaire. Les autorisations suivantes sont nécessaires pour que l'application accède au backend Catenda. Seules les autorisations déléguées sont utilisées, avec les étendues suivantes : _[User.Read](https://graphpermissions.merill.net/permission/User.Read) [offline\_access](https://graphpermissions.merill.net/permission/offline_access) [Files.Read](https://graphpermissions.merill.net/permission/Files.Read)_ _[Sites.Read.All](https://graphpermissions.merill.net/permission/Sites.Read.All)_ L'accès ci-dessus est uniquement utilisé pour approuver le partage de documents avec le projet Catenda des utilisateurs. Avec [l'accès SharePoint restreint](#restricted-sharepoint-access), _[Sites.Selected](https://graphpermissions.merill.net/permission/Sites.Selected)_ est utilisé à la place de _Sites.Read.All_.

Lorsqu'un utilisateur connecte une bibliothèque, Microsoft lui demande d'accepter ces autorisations.

![La boîte de dialogue Autorisations demandées de Bimsync Sharepoint Library](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/06-permissions.png)

Une fois qu'un administrateur a approuvé l'application, **Bimsync Sharepoint Library**, pour l'organisation, elle apparaît dans le Centre d'administration Microsoft Entra, sous **Applications d'entreprise**. Sa page **Autorisations**, sous **Sécurité**, affiche les autorisations qu'un administrateur a approuvées dans l'onglet **Consentement de l'administrateur**, chacune avec **Consentement de l'administrateur** sous **Accordé via**. Une approbation pour l'ensemble de l'organisation mentionne également _Files.Read.All_. Lorsqu'un utilisateur se connecte, l'application demande uniquement _Files.Read_, affiché comme **Lire vos fichiers**. Pour retirer ultérieurement l'approbation, cliquez sur les trois points à la fin d'une ligne, puis cliquez sur **Révoquer l'autorisation**. _Accès requis :_ Administrateur global ou Administrateur d'applications cloud

![L'onglet Consentement de l'administrateur de Bimsync Sharepoint Library](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/07-permissions.png)

## 8. **Accès SharePoint restreint**

L'accès SharePoint restreint est disponible pour les clients entreprises. Une organisation Catenda peut demander que les bibliothèques SharePoint de ses projets utilisent un accès restreint. Catenda ne lit alors que les sites SharePoint que l'administrateur Microsoft 365 de l'entreprise lui a accordés. Sans cette option, Catenda peut lire tous les sites que le créateur connecté de la bibliothèque peut lire. L'accès restreint convient à un service informatique qui n'accorde aux applications que les accès dont elles ont besoin.

L'option est définie par organisation Catenda, pour chaque projet que cette organisation possède, en tant que [option d'organisation](https://support.catenda.com/fr/articles/8224886-options-d-organisation#restricted-sharepoint-access). Une entreprise disposant de plusieurs organisations Catenda la définit sur chaque organisation qui possède des projets avec des bibliothèques SharePoint.

### 8.1 **Attribution d'un site**

Avant qu'un site puisse être partagé, l'administrateur Microsoft 365 accorde à l'application restreinte, **Bimsync Sharepoint Library (Restricted access)**, l'accès à ce site, avec l'autorisation _Sites.Selected_. Lorsque le créateur de la bibliothèque accorde l'accès, Microsoft affiche cette application restreinte. Sa liste diffère sur une ligne : **Accéder aux sites sélectionnés, au nom de l'utilisateur connecté** à la place de **Lire les éléments de toutes les collections de sites**.

![La boîte de dialogue Autorisations demandées de Bimsync Sharepoint Library (Restricted access)](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/08-granting-a-site.png)

### 8.2 **Vérification de la validation**

L'approbation de l'application restreinte est vérifiée [de la même manière](#permissions), sur sa propre page **Autorisations**. Son onglet **Consentement administrateur** affiche _Sites.Selected_ à la place de _Sites.Read.All_.

![L'onglet Consentement de l'administrateur de Bimsync Sharepoint Library (Restricted access)](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/09-checking-the-approval.png)

### 8.3 **Choix du site**

Sous **Dossier partagé** dans les paramètres de la bibliothèque, le créateur de la bibliothèque colle l'adresse du site SharePoint, copiée depuis le navigateur avec le site ouvert. La page des paramètres rappelle que l'administrateur doit d'abord accorder l'accès à ce site. Une fois le site trouvé, la bibliothèque de documents et le dossier sont choisis comme d'habitude.

### 8.4 **Bibliothèques existantes**

Une bibliothèque SharePoint connectée avant la définition de l'accès restreint doit être reconnectée. Le créateur de la bibliothèque accorde à nouveau l'accès dans les paramètres de la bibliothèque et colle l'URL du site. Il en va de même lorsque l'accès restreint est de nouveau désactivé.
