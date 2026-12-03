# Options d'organisation

Les organisations sont configurées par Catenda, et leurs options sont modifiées par le support Catenda. Il est possible de demander la définition des options suivantes pour votre organisation. Ces options s'appliqueront à tous les projets appartenant à l'organisation.

## 1. **Profil**

Veuillez contacter le support via le bouton de chat noir à côté de votre photo de profil, en haut à droite, ou à [support@catenda.com](mailto:support@catenda.com) si vous souhaitez modifier le nom de votre organisation.

## 2. **Plan**

Veuillez contacter [sales@catenda.com](mailto:sales@catenda.com) pour toute question concernant votre forfait. Votre forfait détermine le nombre de projets que vous pouvez avoir à un moment donné dans une organisation. Votre forfait détermine également la date d'expiration des nouveaux projets.

## 3. **Paramètres par défaut pour les nouveaux projets**

### 3.1 Option de titre de téléchargement de document

L'option de titre de téléchargement du document détermine le nom de fichier attribué à un fichier téléchargé. Vous pouvez laisser le fichier conserver son [nom de révision](https://support.catenda.com/fr/articles/8466850-colonnes-sur-la-page-des-documents#h_01e7f2d654), ou utiliser le nom du document dans Catenda. Cela peut être utile en combinaison avec la convention de nommage, et pour écraser des documents portant le même nom au lieu d'avoir un numéro de révision différent à chaque fois.

L'option est l'une des valeurs par défaut pour les nouveaux projets. Lorsque l'organisation la modifie, la modification s'applique uniquement aux projets créés ultérieurement. Les projets existants conservent le paramètre qu'ils ont déjà.

**Exemple :** Le nom du projet est _testproject._ Deux fichiers sont téléchargés avec deux révisions chacun : _test01.pdf_ et _test02.pdf_ Les noms des documents sont ensuite modifiés en : _changed01.pdf_ et _changed02.pdf_

**Options :** Les options ci-dessous décident comment ces deux fichiers sont appelés lorsque vous les téléchargez.

**Nom de fichier de révision** \<Nom de révision>.\<Extension> _test01.pdf_ et _test02.pdf_

**Titre du document** \<Nom du document>.\<Extension> _changed01.pdf_ et _changed02.pdf_

**Titre du document avec numéro de révision** \<Nom du document>\<Numéro de révision>.\<Extension> _changed01.pdf #2_ et _changed02.pdf #2_

**Titre du projet avec titre du document et numéro de révision** \<Nom du projet>\<Nom du document>\<Numéro de révision>.\<Extension> _testproject changed01.pdf #2_ et _testproject changed02.pdf #2_

### 3.2 Où s'applique l'option

L'option s'applique lorsque vous téléchargez un seul fichier et lorsque vous téléchargez plusieurs fichiers à la fois. Elle s'applique aux documents téléchargés à partir de la section des documents et aux modèles téléchargés à partir de la section des modèles. Elle s'applique également lorsque vous cliquez sur **Télécharger la collection** sur la page des collections.

### 3.3 Exceptions à l'option

Quelques téléchargements ignorent l'option.

**Liens publics** Si vous partagez une collection avec un lien public, la personne qui ouvre le lien télécharge à partir de la page Catenda Transfer. Les fichiers qu'elle télécharge conservent toujours leur nom de révision.

**Barre d'outils d'annotation** Lorsque vous téléchargez à partir du menu d'action dans la barre d'outils d'annotation de l'aperçu du document, le fichier reçoit toujours le nom de révision, quel que soit le paramètre de l'option. Si vous choisissez **Enregistrer sous** dans le même menu, vous pouvez entrer le nom de fichier que vous souhaitez.

### 3.4 Défis liés à l'option

Deux projets dans la même organisation peuvent nommer le même fichier différemment. L'option n'est qu'une valeur par défaut pour les nouveaux projets, donc un projet créé avant la modification de l'option conserve son ancien paramètre.

Le même document peut également recevoir des noms différents selon le lieu de téléchargement. La barre d'outils d'annotation et les liens publics utilisent toujours le nom de révision, tandis que les autres téléchargements suivent l'option.

Si vous choisissez une option qui utilise le nom du document, le nom de fichier dépend du nom du document dans Catenda. Lorsqu'une nouvelle révision est téléchargée et que le nom du document n'est pas mis à jour, le fichier téléchargé peut manquer d'informations qui se trouvaient dans le nom de révision. C'est pourquoi certaines organisations conservent l'option **Nom de fichier de révision**.

Avec l'option **Nom de fichier de révision**, un fichier qui a été téléchargé avec un nom peu clair conserve ce nom lorsqu'il est téléchargé.

### 3.5 **Téléchargement de documents infectés**

Gestion de la mise en quarantaine des fichiers infectés dans les projets possédés. Si un document est trouvé infecté, par défaut, il peut être téléchargé. L'utilisateur recevra un avertissement indiquant que ce document contient un virus. Une option peut être définie par organisation pour que personne, pas même les administrateurs, ne puisse télécharger les documents infectés.

**Options :** Avertir lors du téléchargement - par défaut Bloquer le téléchargement

## 4. **Membres**

Les utilisateurs peuvent être ajoutés en tant que Membres ou propriétaires d'une organisation.

### 4.1 **Propriétaires**

Les propriétaires d'organisations peuvent consulter une vue d'ensemble de l'organisation dans l'[outil d'organisation](http://hub.catenda.com/orgs). Dans cet outil, ils pourront : déplacer des projets vers d'autres organisations qu'ils possèdent (les archives sont souvent des organisations distinctes) ; créer de nouveaux projets au sein de l'organisation si leur forfait le permet ; supprimer les projets appartenant à l'organisation ; ajouter des Membres de l'organisation aux projets sans les inviter ; inviter des utilisateurs dans les projets de l'organisation sans qu'ils fassent partie du projet. Il est recommandé de limiter le nombre de propriétaires de l'organisation, car les projets n'ont pas besoin d'être déplacés souvent.

### 4.2 **Membres**

Les Membres des organisations peuvent être facilement ajoutés aux projets de l'organisation par les propriétaires de l'organisation.

## 5. **Règles du propriétaire du projet**

### 5.1 **Exiger que tous les utilisateurs utilisent MFA**

Les clients entreprises peuvent demander l'application du MFA pour les utilisateurs participant à leurs projets. Avec cette option, tous les utilisateurs doivent avoir configuré le MFA pour rejoindre les projets appartenant à votre organisation. Une entreprise disposant de plusieurs organisations a intérêt à appliquer le MFA à chacune d'elles, car un ensemble de projets n'est aussi sûr que son maillon le plus faible.

### 5.2 **Les utilisateurs SSO internes ne sont pas tenus d'utiliser MFA**

Cette option est définie en même temps que **Imposer que tous les utilisateurs aient le MFA**. Les personnes qui se connectent via [l'authentification unique (SSO)](https://support.catenda.com/fr/articles/18706830-authentification-unique-sso) sur les domaines propres à l'organisation ignorent alors le MFA de Catenda et se connectent avec la procédure de connexion propre à l'organisation. Le fait que cette connexion exige le MFA est défini dans le fournisseur d'identité propre à l'organisation. Tous les autres utilisateurs utilisent toujours le MFA de Catenda dans les projets de l'organisation.

### 5.3 **Exiger le MFA pour les utilisateurs non SSO**

Toute personne qui se connecte avec un mot de passe Catenda utilise le MFA de Catenda dans les projets de l'organisation. Toute personne qui se connecte via SSO ignore le MFA de Catenda et se connecte avec la procédure de connexion de sa propre entreprise, qu'elle appartienne aux domaines de l'organisation ou à une autre entreprise. Cette option convient à une organisation dont les projets comprennent des personnes d'autres entreprises qui se connectent via le SSO de leur propre entreprise, comme des consultants ou des revendeurs. En la choisissant, l'organisation fait confiance à chaque entreprise dont les personnes sont invitées dans ses projets pour avoir correctement configuré le MFA dans son propre fournisseur d'identité. Le fait que ces entreprises exigent le MFA, et de quelle manière, relève de leur propre décision.

Pour en savoir plus sur [quelle option MFA convient à quelle situation](https://support.catenda.com/fr/articles/18706830-authentification-unique-sso#sso-and-mfa).

### 5.4 **Désactiver la fonctionnalité de partage public**

Cette option vous permet de désactiver la fonctionnalité de partage public pour tous les projets de votre organisation. Si cette option est activée, il ne sera plus possible de :

- [Activer les URL publiques pour les Signets](https://support.catenda.com/fr/articles/6423215-signets-publics-courte-video).
- [Activer les URL publiques pour les collections de documents](https://support.catenda.com/fr/articles/6344318-page-collections#h_c1e1a2a402).
- [Partager les collections de documents par e-mail](https://support.catenda.com/fr/articles/6344318-page-collections#h_c1e1a2a402).

### 5.5 **Accès SharePoint restreint**

Cette option permet aux [Bibliothèques SharePoint](https://support.catenda.com/fr/articles/5744548-bibliotheque-sharepoint#restricted-sharepoint-access) des projets de l'organisation de se connecter avec un accès restreint. Elle est disponible pour les clients entreprises. Catenda ne lit alors que les sites SharePoint que l'administrateur Microsoft 365 de l'entreprise lui a accordés, au lieu de tous les sites que le créateur de la bibliothèque peut lire. Le créateur de la bibliothèque colle l'URL du site SharePoint au lieu de le choisir dans une liste. Les bibliothèques SharePoint connectées avant la définition de cette option doivent être reconnectées par leur créateur.

## 6. **Fonctionnalités par projet**

Certaines fonctionnalités sont activées pour un seul projet au lieu de l'ensemble de l'organisation. Le support Catenda les active.

### 6.1 **Page Rapports**

La [page Rapports](https://support.catenda.com/fr/articles/12303098-page-rapports) est une fonctionnalité à la demande. Elle est activée à la demande de l'organisation propriétaire du projet, pour tout projet, y compris les projets de construction.

### 6.2 **Gestion de site**

La gestion de site ajoute au projet les pages de structures de localisation et de formulaires. Elle est destinée aux partenaires de co-création, qui contribuent à son développement, ainsi qu'aux personnes à qui un accès a été accordé pour l'essayer dans un projet de démonstration.

## 7. **Domaines**

Vous pouvez demander qu'un domaine soit ajouté à votre organisation. Si un domaine a été enregistré auprès de votre organisation, l'option "ajouter à partir du domaine" apparaîtra sur la page des utilisateurs de votre organisation dans l'[outil d'organisation](http://hub.catenda.com/orgs). Cela vous permettra d'ajouter des utilisateurs de votre organisation à vos projets sans avoir à les inviter via des [invitations par email](https://support.catenda.com/fr/articles/4670319-comment-puis-je-inviter-un-membre). Si vous ne trouvez pas un utilisateur de votre organisation, c'est très probablement parce qu'il n'a pas encore créé de compte Catenda et nous ne l'avons pas dans notre système. Les utilisateurs de votre domaine qui n'ont pas encore de compte devront être [invités](https://support.catenda.com/fr/articles/4670319-comment-puis-je-inviter-un-membre) de la manière habituelle afin qu'ils puissent rejoindre le projet et créer un compte. Les utilisateurs des domaines qui n'ont pas été ajoutés devront toujours être invités avec l'[invitation par email](https://support.catenda.com/fr/articles/4670319-comment-puis-je-inviter-un-membre) habituelle.
