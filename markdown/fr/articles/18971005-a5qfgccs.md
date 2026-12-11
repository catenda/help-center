# Résoudre les problèmes de connexion SSO

> Ce qu'il faut vérifier lorsque la connexion avec l'authentification unique (SSO) de l'entreprise échoue avec une erreur, comme une erreur 500 ou AADSTS700016, ainsi qu'un texte à envoyer à l'équipe informatique.

Ces problèmes n'apparaissent que pour les personnes qui se connectent avec l'authentification unique (SSO) de leur entreprise. La plupart d'entre eux sont résolus chez le fournisseur d'identité de l'entreprise, par son équipe informatique. Les problèmes liés aux mots de passe Catenda sont décrits dans [Connexion et mots de passe](https://support.catenda.com/fr/articles/10798891-connexion-et-mots-de-passe).

## 1. **Problèmes**

### 1.1 **Erreur 500 après la connexion**

Catenda Hub affiche **Error [500]** juste après qu'une personne s'est connectée avec SSO. Le fournisseur d'identité a envoyé une adresse e-mail différente de celle du compte Catenda de la personne. Catenda ne trouve alors aucun compte avec cette adresse, et la connexion s'arrête. L'administrateur informatique de l'entreprise vérifie quelle adresse e-mail le fournisseur d'identité envoie pour la personne.

![La page Error « 500 » avec Back to previous page, affichée après la connexion avec SSO](https://raw.githubusercontent.com/catenda/help-center/main/images/a5qfgccs/01-500-error-after-signing-in.png)

### 1.2 **AADSTS700016**

Après avoir cliqué sur le bouton de l'entreprise sur la [page de connexion des modules complémentaires](https://github.com/catenda/help-center-ops/blob/content/content/202-account-management/106-add-on-sign-in-page/EN_add-on-sign-in-page-svy454s3.md), Microsoft affiche l'erreur `AADSTS700016` avec le message `Application with identifier 'https://auth.catenda.com/realms/hub' was not found in the directory`. Le Microsoft Entra ID de l'entreprise ne contient aucune application d'entreprise avec cet identifiant dans le locataire avec lequel la personne se connecte. L'erreur apparaît avant que la connexion n'atteigne Catenda ; elle est donc identique pour tous les modules complémentaires qui utilisent cette page.

La page de connexion des modules complémentaires utilise sa propre application d'entreprise, distincte de celle de Catenda Hub, comme décrit dans [Authentification unique (SSO)](https://support.catenda.com/fr/articles/18706830-authentification-unique-sso#setting-up-sso). L'administrateur de l'entreprise vérifie cette application dans Microsoft Entra ID :

- L'identifiant (Entity ID) est `https://auth.catenda.com/realms/hub`.
- L'URL de réponse (ACS) est celle fournie par le support Catenda.
- Elle se trouve dans le locataire avec lequel les personnes se connectent, ce qui peut varier au sein d'un groupe de sociétés.
- Les personnes qui se connectent sont assignées à cette application.

En attendant, les personnes qui ont un mot de passe Catenda se connectent avec leur nom d'utilisateur et leur mot de passe.

## 2. **Texte à envoyer à l'équipe informatique**

Un utilisateur peut copier ce texte, le compléter et l'envoyer à l'équipe informatique de son entreprise.

```
Objet : Demande : connexion à Catenda avec notre compte d'entreprise

Bonjour,

La connexion à Catenda avec notre compte d'entreprise se termine par une erreur. Le message affiché : [error message]

Selon l'erreur, les éléments suivants doivent être vérifiés dans notre fournisseur d'identité :

[ ] Erreur [500] dans Catenda Hub : l'adresse e-mail envoyée pour mon compte est l'adresse e-mail de mon compte Catenda : [email address]
[ ] AADSTS700016 : une application d'entreprise (SAML) pour la page de connexion des modules complémentaires existe, distincte de celle de Catenda Hub
[ ] AADSTS700016 : son identifiant (Entity ID) est https://auth.catenda.com/realms/hub, et son URL de réponse (ACS) est l'URL fournie par le support Catenda
[ ] AADSTS700016 : l'application se trouve dans le locataire avec lequel nous nous connectons, et mon compte, ou un groupe dont je fais partie, est assigné à l'application

Instructions pour configurer le SSO :
https://support.catenda.com/fr/articles/18706830-authentification-unique-sso

Merci,
[Your name]
```
