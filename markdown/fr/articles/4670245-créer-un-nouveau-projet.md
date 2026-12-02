# Créer un nouveau projet

Si votre plan actuel et votre accès le permettent, vous pouvez créer un nouveau projet en vous connectant et en cliquant sur le bouton « Nouveau projet » sur la [page projet](https://support.catenda.com/fr/articles/4670260-boutons-de-compte) ou en accédant à la [page nouveau projet](https://hub.catenda.com/new-project).

Sinon, pour créer un nouveau projet, contactez l'assistance Catenda à [support@catenda.com](mailto:support@catenda.com) ou via le bouton de chat. Le bouton de chat noir se trouve en haut à droite dans Catenda Hub ou en bas à droite sur nos pages d'aide/accueil pour mettre à niveau votre plan. Nous vous guiderons dans sa création.

Voici ce que la page d'un nouveau projet peut ressembler :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/bwrskh2q/01-intro.png)

## 1. **Sélectionner un propriétaire**

Les utilisateurs ayant accès aux organisations d'entreprise pourront créer le nombre de projets que leur plan permet.

## 2. **Nom**

Le nom du projet. Voici quelques suggestions sur ce qui peut être ajouté au nom du projet :

### 2.1 **Numéros**

Souvent, le numéro du projet est utilisé au début du nom. Les numéros au début du nom sont recommandés car les projets sont triés alphabétiquement sur la page des projets.

### 2.2 **Localisation**

La localisation est souvent mentionnée dans le nom du projet.

### 2.3 **Type de projet**

Par exemple, un immeuble de bureaux ou une école.

### 2.4 **Phase du projet**

S'il y a plusieurs phases pour ce projet, la phase peut être ajoutée au nom du projet.

## 3. **Titre du téléchargement de document**

Chaque organisation dispose d'un paramètre de téléchargement de document.

### 3.1 **Par défaut**

Le paramètre de téléchargement de document qu'un projet créé reçoit est basé sur le paramètre de téléchargement de document pour les nouveaux projets dans l'organisation dans laquelle il est créé. Les nouvelles organisations ont l'option « Nom de fichier de révision » activée par défaut. Les documents téléchargés dans les projets créés dans les nouvelles organisations obtiennent donc le nom de révision de la révision téléchargée dans le titre du fichier. Cliquez [ici](https://support.catenda.com/fr/articles/8224886-options-d-organisation#h_5564d6602f) pour voir les autres options disponibles pour les organisations.

### 3.2 **Nouveaux projets dans les organisations configurées**

Lorsque l'option de téléchargement de document pour les nouveaux projets dans une organisation est modifiée, ce paramètre ne s'applique qu'aux nouveaux projets créés dans l'organisation et non aux projets existants. Il est donc possible qu'il y ait des projets dans la même organisation avec différents paramètres de téléchargement de document.

### 3.3 **Projets créés à partir d'un projet modèle**

Le paramètre de téléchargement de documents d'un nouveau projet est basé sur l'organisation dans laquelle il est créé, et non sur le projet modèle. Il n'est jamais copié à partir du projet modèle, donc ce n'est pas l'une des options lorsqu'un projet modèle est utilisé.

## 4. **Fonctionnalités à la demande**

Lorsqu'un nouveau projet est créé, les fonctionnalités optionnelles ne sont pas activées par défaut. Il est possible de demander l'activation de la fonctionnalité suivante après la création d'un projet :

[Page Rapports](https://support.catenda.com/fr/articles/12303098-page-rapports)

## 5. **Sélectionner un projet à utiliser comme modèle**

Cochez la case Utiliser un autre projet comme modèle pour hériter les paramètres d'un autre projet lors de la création d'un nouveau projet. _Accès requis :_ Membre du projet

Voici ce que cela peut ressembler lorsqu'un projet modèle est utilisé :

![](https://raw.githubusercontent.com/catenda/help-center/main/images/bwrskh2q/02-select-a-project-to-use-as-template.png)

Les éléments avec une case à cocher vert clair sont toujours copiés et ne peuvent pas être décochés. Les étiquettes, les jalons, les équipes et les listes de sujets sont toujours copiés à partir du projet modèle. Les éléments avec une case à cocher vert foncé sont optionnels et peuvent être décochés.

Certains éléments deviennent obligatoires lorsqu'un autre élément est coché, comme le note ci-dessus l'indique : « Les éléments requis par votre sélection sont inclus automatiquement et ne peuvent pas être décochés. » Actuellement, la seule dépendance concerne les Flux de travail d'approbation. Lorsque Flux de travail d'approbation est coché, Configuration du statut du document et Modèles de sujets sont inclus automatiquement et sont affichés en vert clair. Lorsque Flux de travail d'approbation est décoché, Configuration du statut du document et Modèles de sujets deviennent optionnels et sont affichés en vert foncé.

### 5.1 **Modèles (aucune révision)**

Les modèles du projet modèle sont copiés sans leurs révisions, ils sont donc vides et prêts à recevoir de nouvelles révisions. Les documents sans révision liés à ces modèles sont copiés avec eux. _Sélection :_ Facultatif

### 5.2 **Étiquettes**

Les étiquettes du projet modèle sont copiées, prêtes à être connectées aux sujets, aux modèles et aux Documents. Il est utile d'avoir les mêmes étiquettes dans plusieurs projets pour l'analyse avec des outils comme Power BI. _Sélection :_ Obligatoire

### 5.3 **Jalons (aucune date)**

Les jalons du projet modèle sont copiés sans leurs dates. Ceci est utile lors de la création d'un nouveau projet suite à un changement de phase qui a les mêmes jalons que le précédent. _Sélection :_ Obligatoire

### 5.4 **Équipes (aucun membre)**

Les équipes du projet modèle sont copiées sans leurs membres, prêtes à accepter des membres. L'accès dans la structure du Documents est également distribué par le biais d'équipes. _Sélection :_ Obligatoire

### 5.5 **Listes de sujets (les statuts et types sont inclus, mais pas les sujets eux-mêmes)**

Les listes de sujets du projet modèle sont copiées avec leurs statuts et types, mais sans sujets, ils sont donc configurés et prêts à être utilisés pour la communication. Les listes peuvent rester archivées jusqu'à ce qu'elles soient prêtes à être utilisées. _Sélection :_ Obligatoire

### 5.6 **Structure de dossiers**

Les noms et la structure des dossiers du projet modèle sont copiés sans leurs documents. [Les documents vides](https://support.catenda.com/fr/articles/18666755-actions-sur-les-nouveaux-elements#h_9315fd3ce5) qui ne sont pas liés à un modèle ne sont pas copiés non plus. Les documents vides liés à un modèle ne sont copiés que si **Modèles (sans révisions)** est sélectionné. _Accès requis :_ Accès complet au projet modèle _Sélection :_ Facultatif

### 5.7 **Configuration du statut du document**

Les statuts des Documents du projet modèle sont copiés. Les statuts publics des Documents peuvent être utilisés pour suivre la progression d'un Document. Les statuts de brouillon des Documents peuvent être utilisés pour les approbations. _Sélection :_ Obligatoire lorsque Flux de travail d'approbation est coché, optionnel autrement

### 5.8 **Contrôle d'accès des documents et des tableaux de sujets**

Le contrôle d'accès de la structure du dossier et des listes de sujets est copié, pour ceux des deux qui sont sélectionnés.

Les éléments suivants sont inclus :

- Accès défini pour « Équipes »
- Autres paramètres d'accès, tels que « Tous les utilisateurs » et « Propriétaires »

Les éléments suivants ne sont pas inclus :

- Accès défini pour "Utilisateurs"

Lorsque cette option est décochée, le nouveau projet obtient l'accès par défaut à la place. C'est l'accès par défaut à la racine du Documents, qui se trouve dans les paramètres du Documents, et l'accès par défaut à la liste de sujets par défaut. _Accès requis :_ Administrateur ou propriétaire du projet modèle _Sélection :_ Optionnel

### 5.9 **Champs personnalisés, conventions de nommage et code QR**

La [configuration du dossier](https://support.catenda.com/fr/articles/12302595-configuration-des-dossiers-parametres-des-documents) du projet modèle est copiée : ses champs personnalisés, ses conventions de nommage et ses paramètres de tamponnage du code QR. Les champs personnalisés peuvent être affichés dans les sujets et utilisés dans les conventions de nommage. _Sélection :_ Facultatif

### 5.10 **Gabarits de sujet**

Les modèles de sujets du projet modèle sont copiés, de sorte que les sujets peuvent être créés à partir des mêmes modèles dans le nouveau projet. _Sélection :_ Obligatoire lorsque Flux de travail d'approbation est coché, optionnel autrement

### 5.11 **Circuits de validation**

Les flux de travail d'approbation du projet modèle sont copiés, de sorte que les membres peuvent commencer à soumettre des demandes d'approbation sans qu'un flux de travail ne soit créé au préalable. Les équipes, les statuts des Documents et les modèles de sujets qu'un flux de travail utilise sont copiés avec lui, de sorte que chaque référence dans le flux de travail fonctionne toujours dans le nouveau projet. C'est pourquoi la vérification de Flux de travail d'approbation rend Configuration du statut du document et Modèles de sujets obligatoires. _Sélection :_ Optionnel
