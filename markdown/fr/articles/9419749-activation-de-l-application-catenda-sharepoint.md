# Activation de l'application Catenda SharePoint

> **Remarque :** Le fichier d'installation du plugin se trouve dans [cet article](https://support.catenda.com/fr/articles/8396532-plugins-et-integrations-catenda).

L'application Catenda SharePoint peut être activée pour un environnement SharePoint par un administrateur système, puis ajoutée à un site par un propriétaire de site. Avec cette application, les utilisateurs SharePoint pourront afficher, gérer et collaborer sur les Documents dans Catenda avec les autres Membres du projet de construction.

Pour activer l'application pour votre environnement, vous trouverez son entrée ici : [Microsoft AppSource](https://appsource.microsoft.com/en-us/marketplace/apps?search=Catenda&page=1), qui peut ressembler à ceci :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/01-intro.png)

Après avoir cliqué sur « Obtenir maintenant », vous devrez vous connecter à votre compte SharePoint si vous n'êtes pas déjà connecté. Vous serez ensuite redirigé vers l'entrée de la boutique SharePoint. La boutique SharePoint se trouve également en cliquant sur votre profil en haut à droite de SharePoint, puis en cliquant sur Ajouter une application

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/02-intro.png)

Dans la boutique SharePoint, vous pouvez également rechercher l'application Catenda SharePoint :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/03-intro.png)

L'entrée de la boutique SharePoint peut ressembler à ceci :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/04-intro.png)

## 1. **Utilisateurs SharePoint ordinaires**

Les utilisateurs SharePoint ordinaires pourront demander l'activation de l'application Catenda SharePoint en cliquant sur le bouton Ajouter à la application site. Vous verrez si votre demande a été approuvée sur la page Mes demandes de la boutique SharePoint. Si vous êtes administrateur, vous pourrez approuver la demande depuis le catalogue d'applications

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/05-regular-sharepoint-users.png)

## 2. **Administrateurs SharePoint**

En tant qu'administrateur d'un environnement SharePoint, vous pourrez activer l'application en cliquant sur Ajouter au site d'applications. Vous serez alors invité à confirmer l'accès aux données. _Accès requis :_ [Administrateur SharePoint](https://support.catenda.com/fr/articles/18706836-utiliser-les-groupes-de-securite-entra-id-avec-catenda#sharepoint-administrator) ou Administrateur général

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/06-sharepoint-administrators.png)

### 2.1 **Confirmer l'accès aux données**

L'application que vous êtes sur le point d'activer accédera aux données en utilisant l'identité de la personne qui l'utilise. Activez cette application uniquement si vous faites confiance au développeur ou à l'éditeur. L'application a besoin de cette autorisation pour savoir quels fichiers de l'utilisateur publier lorsqu'il choisit de les publier. Le point de terminaison est : [https://sharepoint.plugins.catenda.com/1.0.0.0/](https://sharepoint.plugins.catenda.com/1.0.0.0/)

### 2.2 **Accès à l'API**

Si l'accès à l'API n'a pas été activé précédemment, il doit être activé pour que l'application fonctionne.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/07-api-access.png)

Pour approuver l'accès à l'API, accédez à la page **Accès à l'API** dans le centre d'administration SharePoint. L'adresse du centre d'administration est l'adresse SharePoint propre à votre organisation, avec `-admin` ajouté après le nom du locataire.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/08-api-access.png)

L'accès à l'API est nécessaire pour que les administrateurs SharePoint doivent connecter leur compte Catenda pour activer la publication de Documents. Les utilisateurs seront également invités à se connecter avec leur compte Catenda lorsqu'ils essaient de publier quelque chose dans Catenda, car chaque utilisateur peut avoir des autorisations différentes dans Catenda.

Sans accès à l'API, l'application Catenda SharePoint peut être activée, après quoi l'action de liste et la webpart seront visibles mais non utilisables, car aucune donnée ne peut être échangée sans connecter votre compte Catenda. _Accès requis :_ Rôle administrateur global ou rôle administrateur d'application dans Microsoft 365.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/09-api-access.png)

**Approuver l'accès** Sélectionnez Catenda dans la liste des demandes en attente et cliquez sur approuver en haut. Pour que l'application Catenda fonctionne, elle a besoin de l'autorisation : accès

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/10-api-access.png)

**Supprimer l'accès** Sélectionnez Catenda sur la page Accès à l'API et cliquez sur supprimer en haut.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/11-api-access.png)

Dans le menu suivant, cliquez sur Supprimer

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/12-api-access.png)

Bien que l'application Catenda puisse être activée, les utilisateurs ne pourront pas se connecter à Catenda après la suppression de cet accès.

Les personnes de l'organisation autorisées à utiliser l'application sont définies dans Microsoft Entra ID, comme décrit dans [Limiter qui peut utiliser l'application SharePoint Catenda](https://support.catenda.com/fr/articles/18706832-limiter-les-utilisateurs-pouvant-utiliser-l-application-catenda-sharepoint). Un groupe de sécurité assigné à l'application donne à toute une équipe l'accès en une seule fois, comme décrit dans [groupes pour l'application SharePoint Catenda](https://support.catenda.com/fr/articles/18706836-utiliser-les-groupes-de-securite-entra-id-avec-catenda#catenda-sharepoint).

## 3. **Disponibilité de l'application**

### 3.1 **Activer uniquement cette application**

Cette option active l'application pour l'environnement SharePoint, ce qui permet aux propriétaires de sites de votre environnement d'ajouter l'application à leurs sites depuis la page Mes applications. L'application ne fait rien tant qu'elle n'est pas ajoutée à un site. Si cette option est très pratique, si vous souhaitez mieux contrôler les sites à partir desquels les utilisateurs peuvent publier des Documents vers Catenda, elle peut prêter à confusion si certains sites ont la possibilité de publier alors que d'autres ne l'ont pas. Pour un contrôle encore plus poussé, vous pouvez activer le [catalogue d'applications de collection de sites](https://learn.microsoft.com/en-us/sharepoint/dev/general-development/site-collection-app-catalog), qui permet de choisir les applications que les propriétaires de sites peuvent installer. Avec cette option, l'application n'est pas non plus activée par défaut sur les nouveaux sites, ce qui signifie qu'il faut davantage de travail pour configurer un nouveau site lors de sa création.

### 3.2 **Activer cette application et l'ajouter à tous les sites**

Avec cette option, l'application sera automatiquement ajoutée à tous les sites. La seule différence visuelle que l'utilisateur verra lorsque l'application sera ajoutée à son site est qu'il aura la commande de liste dans sa liste et le menu hamburger lors de la sélection d'un Document. Les webparts et les pages complètes devront être ajoutées ultérieurement. Cela peut également être fait à partir de la page gérer les applications ultérieurement.

### 3.3 **Ajouter aux Équipes**

Avec cette option, l'application sera également ajoutée aux Équipes. Cela permettra aux utilisateurs de voir l'onglet Équipes. Cela peut également être fait à partir de la page gérer les applications ultérieurement.

## 4. **Gérer les applications**

Après avoir activé l'application, les administrateurs SharePoint pourront voir votre application dans la zone Gérer les applications.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/13-manage-apps.png)

Après avoir sélectionné l'application, celle-ci peut être ajoutée à différentes parties de SharePoint.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/14-manage-apps.png)

### 4.1 **Ajouter à tous les sites :**

Cela ajoutera l'application à tous les sites et à tous les nouveaux sites créés. Si l'application est activée, les propriétaires de sites pourront également ajouter individuellement l'application à un site. Si vous ne souhaitez pas continuer à ajouter l'application aux nouveaux sites, vous pouvez arrêter en cliquant sur arrêter l'ajout aux nouveaux sites.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/15-add-to-all-sites.png)

La fonctionnalité fournie par l'application continuera à être disponible sur tous les sites où elle a été ajoutée, et le propriétaire du site pourra toujours ajouter cette application à ses sites.

### 4.2 **Ajouter aux Équipes :**

Cela active l'onglet Équipes pour l'application.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/kzzzd495/16-add-to-teams.png)

Pour que l'application soit ajoutée aux Équipes, elle doit d'abord être ajoutée à tous les sites.

## 5. **Lectures complémentaires**

Consultez [ici](https://support.catenda.com/fr/articles/8396496-application-catenda-sharepoint) pour des informations sur le fonctionnement de cette application après son installation. Consultez [ici](https://support.catenda.com/fr/articles/9419678-faq-catenda-sharepoint) pour plus d'informations sur les utilisations possibles de cette application. Consultez [Catenda et Microsoft Entra ID](https://support.catenda.com/fr/articles/18706834-catenda-et-microsoft-entra-id) pour tous les paramètres Catenda dans Microsoft Entra ID. Consultez [Dépannage de l'application SharePoint Catenda](https://support.catenda.com/fr/articles/18706839-depannage-de-l-application-catenda-sharepoint) si **Publier sur Catenda** ne fonctionne pas.
