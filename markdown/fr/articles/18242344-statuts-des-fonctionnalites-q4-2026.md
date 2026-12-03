# Statuts des fonctionnalités Q4 2026

Pour éviter le spam de notifications et assurer un lancement en douceur, les nouveaux comportements ou les modifications des comportements existants peuvent être déployés progressivement et sans avertissement. Ceux qui remarquent des modifications dans le comportement d'une partie de la page qu'ils utilisent fréquemment ou ceux qui se demandent ce qui est nouveau peuvent consulter ces articles pour obtenir des mises à jour sur les modifications récentes du comportement pour tous les utilisateurs.

## 1. **Nouvelles fonctionnalités**

Chaque utilisateur utilise la plateforme différemment. Même si une nouvelle fonctionnalité est publiée ou des modifications sont apportées à une fonctionnalité, il se peut que les utilisateurs n'utilisent pas cette partie de la fonctionnalité. Pour ceux qui sont curieux de savoir ce qu'est « ce nouveau bouton » ou « cette nouvelle page » sur la plateforme, cet article contient une introduction sur ce que le changement concerne. Pour ces fonctionnalités, souvent seul du matériel d'assistance de base ou légèrement obsolète est disponible car cela est mis à jour au fur et à mesure. Parallèlement à l'aide apportée aux personnes dans le support, les articles sont souvent mis à jour et si les questions qui ont été posées peuvent être trouvées rapidement expliquées dans un article la semaine suivante.

### 1.1 **Dessins en 3D**

Les dessins PDF peuvent désormais être affichés dans la [visionneuse 3D](https://support.catenda.com/fr/articles/8227211-visionneuse-3d), en place avec les modèles. Un dessin est aligné une seule fois, puis il peut être ouvert en 3D autant de fois que nécessaire.

![Un dessin PDF affiché sous le modèle dans la visionneuse 3D, avec le bouton 3D dans la colonne visionneuse du tableau des documents](https://raw.githubusercontent.com/catenda/help-center/main/images/0j3jpvac/01-drawings-in-3d.png)

**Alignement d'un dessin** Sélectionnez un seul PDF dans le tableau des documents de la [page Documents](https://support.catenda.com/fr/articles/8204673-page-documents) et choisissez Créer un dessin dans le menu d'actions en haut du tableau. Donnez au dessin une élévation, puis placez les marqueurs A et B pour définir sa position et sa rotation. Cela fonctionne de la même manière que dans le [configurateur d'étages](https://support.catenda.com/fr/articles/6921756-page-configurateur-d-etage). Il aligne le dessin avec un étage du configurateur d'étages ou d'un modèle IFC.

**Ouverture de dessins en 3D** Sélectionnez un ou plusieurs dessins alignés et choisissez 3D dans le menu d'actions en haut du tableau des documents. La vue 3D d'un seul dessin aligné peut aussi être activée ou désactivée avec le bouton 3D dans la [colonne Visionneuse](https://support.catenda.com/fr/articles/8204673-page-documents#h_0e624a1a13). Si la colonne Visionneuse n'est pas visible, affichez-la d'abord, comme décrit dans [Colonnes sur la page Documents](https://support.catenda.com/fr/articles/8466850-colonnes-sur-la-page-des-documents). Les dessins chargés dans la visionneuse 3D sont listés dans le menu déroulant des modèles en haut, de la même manière que les nuages de points et les fichiers GML. Les dessins en 3D fonctionnent avec les fichiers PDF. 📽️ **[Vidéo tutoriel](https://eu.guidde.com/playbooks/devAaKxijzjkFmKW8xcgLq?mode=videoAndDoc)**

### 1.2 **Accessibilité**

**Clavier et lecteur d'écran** Catenda Hub peut désormais être utilisé uniquement au clavier et avec un lecteur d'écran. Un lien Aller au contenu principal et la touche F6 permettent de passer d'une zone principale de l'écran à une autre, et un contour visible indique l'emplacement du focus. Sujets, documents, approbations et modèles fonctionnent tous au clavier et avec un lecteur d'écran, y compris les tableaux, les formulaires, les fenêtres contextuelles, la visionneuse 3D et la visionneuse PDF. Les boutons qui n'affichent qu'une icône ont désormais des noms que le lecteur d'écran lit, dans la [langue de l'interface](https://support.catenda.com/fr/articles/4670248-modification-de-la-langue-preferee) de l'utilisateur. Les messages d'erreur et de réussite sont également lus.

**Modes daltoniens** Trois modes pour daltoniens peuvent être choisis sous Vision des couleurs sur la [page Compte](https://support.catenda.com/fr/articles/6880968-page-du-compte) : protanopie, deutéranopie et tritanopie. Chaque mode utilise une palette de couleurs plus faciles à distinguer, et Standard conserve les couleurs par défaut.

![Le paramètre Vision des couleurs avec les palettes Standard, Protanopie, Deutéranopie et Tritanopie](https://raw.githubusercontent.com/catenda/help-center/main/images/0j3jpvac/02-accessibility.png)

### 1.3 **Créer un document vide**

Le nouveau menu d'éléments de la [page Documents](https://support.catenda.com/fr/articles/8204673-page-documents) comporte une nouvelle action : **Créer un document vide**. Elle crée un document avec un nom et un type de fichier, mais sans révisions. Le nom peut être défini à l'avance, puis quelqu'un d'autre peut être invité à téléverser la première révision. Les documents vides liés à un modèle sont copiés dans les nouveaux projets lorsque **Modèles (sans révisions)** est sélectionné dans un projet gabarit. En savoir plus sur la [création de documents vides](https://support.catenda.com/fr/articles/18666755-actions-sur-les-nouveaux-elements#h_708d59beec).

### 1.4 **Modification Office 365**

Les fichiers Word, Excel et PowerPoint de Catenda Hub peuvent désormais être modifiés dans le navigateur, avec les applications Office sur le web. Le fichier reste dans Catenda Hub, il n'a donc plus besoin d'être téléchargé, modifié puis téléversé à nouveau. Chaque utilisateur se connecte avec son propre compte professionnel Microsoft 365 la première fois qu'il modifie un fichier. La modification nécessite une licence Microsoft 365 incluant les applications Office sur le web. Certaines organisations approuvent d'abord l'application dans Microsoft Entra ID, comme décrit dans [Autoriser la modification Office 365 dans Catenda](https://support.catenda.com/fr/articles/18706833-autoriser-la-modification-office-365-dans-catenda).

## 2. **Fonctionnalités mises à jour**

### 2.1 **Améliorations des approbations**

**Étapes d'approbation cliquables** Les étapes de la [barre d'étapes](https://support.catenda.com/fr/articles/12495212-ruban-d-etapes-dans-une-demande-de-validation) en haut d'une approbation peuvent désormais être cliquées. Un clic sur une étape affiche son statut, ses équipes de revue et ses dates. L'étape en cours conserve son contour vert, afin de bien indiquer où en est réellement la revue.

**Approbations héritées fermées après le changement** Les projets qui sont passés des anciennes approbations au nouveau workflow d'approbation peuvent désormais voir leurs approbations héritées fermées sur la [page Approbations](https://support.catenda.com/fr/articles/12495047-page-des-approbations). La documentation et la piste d'audit de ces approbations restent intactes après le changement.

### 2.2 **Révisions partagées dans les collections**

Les [Collections](https://support.catenda.com/fr/articles/6344318-page-collections) prennent désormais en charge les révisions partagées. C'était une demande de longue date des utilisateurs, et cela élargit les usages possibles des collections.

### 2.3 **Catenda AI Connect**

Catenda AI Connect a été mis à jour, et les modifications sont répertoriées dans le [journal des modifications de Catenda AI Connect](https://support.catenda.com/fr/articles/17778717-journal-des-modifications-de-catenda-ai-connect) _(pour les clients AI Connect)_.

### 2.4 **Visionneuse 3D**

**Performance** Une nouvelle version de la visionneuse 3D charge les modèles plus rapidement et utilise moins de mémoire, surtout pendant le chargement. Il est ainsi possible d'ouvrir des projets plus volumineux qu'auparavant. Les outils de mesure réagissent plus vite et se bloquent moins sur les grands projets. Les modèles restent nets quel que soit le niveau de zoom du navigateur. Les paramètres de qualité d'affichage dans les [paramètres de la visionneuse 3D](https://support.catenda.com/fr/articles/5784718-parametres-de-la-visionneuse-3d) ont été renommés et fonctionnent différemment. La valeur par défaut est désormais Qualité adaptative.

**Alignements** Depuis le tableau des alignements, le [plan de coupe](https://support.catenda.com/fr/articles/4670253-plans-de-coupe) peut désormais être envoyé directement à un point sur un [alignement](https://support.catenda.com/fr/articles/4670327-menu-deroulant-du-plan-glissant). Il n'est plus nécessaire de créer un plan et de le faire glisser manuellement en place. La distance exacte le long de l'alignement où se situe la coupe transversale est également affichée. Saisir une distance déplace la coupe transversale directement à cet endroit.

**Signets publics** L'outil de mesure et le [plan de coupe](https://support.catenda.com/fr/articles/4670253-plans-de-coupe) peuvent désormais être utilisés dans les [signets publics](https://support.catenda.com/fr/articles/8471481-page-de-contenu-des-signets).

### 2.5 **Langues de la visionneuse de documents**

La [visionneuse de documents](https://support.catenda.com/fr/articles/5001165-apercu-des-documents-et-annotations) suit désormais la [langue de l'interface](https://support.catenda.com/fr/articles/4670248-modification-de-la-langue-preferee) définie dans le compte de l'utilisateur, dans toutes les langues prises en charge.

### 2.6 **Notifications**

La [page des notifications du compte](https://support.catenda.com/fr/articles/7439223-page-des-notifications-de-compte), la [page des notifications du projet](https://support.catenda.com/fr/articles/4670295-page-de-notifications-de-projet) et la fenêtre contextuelle qui s'ouvre depuis la cloche en haut à droite ont été reconstruites.

### 2.7 **Erreurs d'importation IFC**

Lorsqu'un fichier IFC ne peut pas être importé, Catenda Hub indique désormais ce qui ne va pas, et pas seulement qu'il est invalide. Sur la [page des modèles](https://support.catenda.com/fr/articles/4670286-page-modeles), un survol de la révision en erreur affiche le message d'erreur. Le message indique quelle règle du format IFC est enfreinte. Dessous figure la ligne du fichier IFC où se trouve le problème, et la partie de cette ligne que l'importation n'accepte pas est soulignée.

![Le message d'erreur d'une révision IFC invalide sur la page des modèles, avec la ligne du fichier IFC](https://raw.githubusercontent.com/catenda/help-center/main/images/0j3jpvac/03-ifc-error-message.png)

Le message affiche le premier problème détecté par l'importation. Un fichier IFC peut en contenir plusieurs, donc un fichier corrigé peut afficher le problème suivant lors de son prochain téléversement. Le processus d'importation corrige déjà de nombreuses parties invalides des fichiers IFC de lui-même. Signaler un fichier qui échoue encore reste utile, car cela aide l'importation à apprendre à corriger aussi ce problème.

Pendant le traitement d'une révision, le même survol affiche son statut et l'avancement du traitement. Le délai avant le démarrage du traitement dépend de la charge du système. Une fois commencé, sa durée dépend de la complexité du fichier IFC.

![Le statut et l'avancement d'une révision en cours de traitement](https://raw.githubusercontent.com/catenda/help-center/main/images/0j3jpvac/04-revision-processing.png)

## 3. **Activation des fonctionnalités à la demande**

Chaque fonctionnalité à la demande est de qualité production et prête pour une utilisation réelle dans les projets. Bien que ces fonctionnalités aient été testées pour fonctionner comme prévu, le nombre de projets qui ont commencé à utiliser ces fonctionnalités peut varier, de sorte que des cas limites inconnus pourraient être trouvés. Bien que des modifications puissent être apportées au fur et à mesure que nous travaillons à la mise à disposition de ces fonctionnalités à tous les utilisateurs, les données soumises dans ces fonctionnalités ne seront pas supprimées.

### 3.1 **Demande d'activation des fonctionnalités à la demande**

Certaines fonctionnalités peuvent être demandées à être activées pour les projets existants par la personne contact de votre licence Catenda, tandis que d'autres peuvent être activées avec un paramètre dans le projet. Lorsqu'une fonctionnalité à la demande est demandée à être activée, une réunion sera organisée avec un représentant du support pour discuter du statut actuel de la fonctionnalité. Si un projet n'est pas déjà disponible où la fonctionnalité à la demande peut être testée, un projet fictif peut être créé pour une durée limitée où la fonctionnalité à la demande peut être testée pour déterminer si la fonctionnalité est prête à être utilisée.

### 3.2 **Éditeur de rapports**

Créez des gabarits de rapport pour les sujets et les documents afin que les membres du projet puissent sélectionner des sujets ou des documents dans le tableau et utiliser l'action de rapport pour générer un rapport. La page des rapports est une fonctionnalité à la demande qui peut être demandée pour être activée sur les projets en cours. Les nouveaux projets créés à partir d'un projet gabarit où cette fonctionnalité est activée ne l'ont pas activée. Des gabarits distincts peuvent être créés pour les sujets et pour les documents. Des rapports peuvent aussi être créés à partir des approbations avec l'[action Créer un rapport](https://support.catenda.com/fr/articles/13973721-action-creer-un-rapport) _(pour les clients de l'éditeur de rapports)_. Lorsqu'un gabarit est disponible dans un projet, l'action de rapport peut être utilisée avec les sujets et documents sélectionnés pour générer un rapport basé sur le gabarit choisi. Catenda propose une aide sur la manière dont différentes valeurs peuvent être affichées sur la page. Si vous souhaitez un rapport personnalisé adapté à votre entreprise, nous pouvons vous mettre en contact avec un consultant qui peut vous aider. Des exemples de rapports pour les sujets, les documents et les approbations sont désormais disponibles dans les [Modèles de rapport prêts à l'emploi](https://support.catenda.com/fr/articles/17778911-modeles-de-rapport-prets-a-l-emploi) _(pour les clients de l'éditeur de rapports)_. Le fonctionnement de l'éditeur de rapports est décrit dans [Éditeur de rapports](https://support.catenda.com/fr/articles/17778656-editeur-de-rapport) _(pour les clients de l'éditeur de rapports)_.

### 3.3 **Catenda pour Power BI (À la demande)**

Une version à la demande de Catenda for Power BI est désormais disponible. Elle peut être demandée de la même manière que les autres fonctionnalités à la demande. Sa finalité est décrite dans [Présentation de Catenda for Power BI (à la demande)](https://support.catenda.com/fr/articles/17778865-introduction-a-catenda-pour-power-bi-a-la-demande) _(pour les clients connectés qui découvrent Power BI à la demande)_. Sa configuration est décrite dans [Catenda for Power BI (à la demande)](https://support.catenda.com/fr/articles/17778868-catenda-pour-power-bi-a-la-demande) _(pour les entreprises Power BI à la demande)_.

### 3.4 **Connecteur de bureau Catenda pour images système (À la demande)**

Une version à la demande de Catenda Desktop Connector for System Images est désormais disponible. Elle peut être demandée de la même manière que les autres fonctionnalités à la demande. Sa finalité est décrite dans [Présentation de Catenda Desktop Connector for System Images](https://support.catenda.com/fr/articles/17778688-introduction-au-connecteur-bureau-catenda-pour-images-systeme) _(pour les clients connectés qui découvrent le package d'images système)_. Sa configuration est décrite dans [Catenda Desktop Connector for System Images (à la demande)](https://support.catenda.com/fr/articles/17778690-catenda-desktop-connector-pour-les-images-systeme-a-la-demande) _(pour les personnes ayant reçu le package d'images système)_.

## 4. **Programme de co-création**

Certaines fonctionnalités sont construites en collaboration avec un petit groupe de clients tandis qu'elles sont encore en développement. Ces clients participent au programme de co-création : ils utilisent la fonctionnalité dans leurs propres projets et leurs commentaires façonnent ce qu'elle devient.

Une fonctionnalité de co-création est différente d'une fonctionnalité à la demande. Une fonctionnalité à la demande est de qualité production et n'attend que d'être mise à disposition de tous les utilisateurs, tandis qu'une fonctionnalité de co-création n'est pas encore finalisée. Les pages et les boutons peuvent être déplacés, renommés ou remplacés d'une version à l'autre, et les articles qui les décrivent sont mis à jour au fur et à mesure que la fonctionnalité change. Une fonctionnalité de co-création deviendra une fonctionnalité payante une fois qu'elle sera entièrement disponible.

### 4.1 **Rejoindre le programme de co-création**

La personne contact de votre licence Catenda peut demander à rejoindre le programme de co-création. Une réunion sera organisée avec un représentant Catenda pour discuter du statut actuel de la fonctionnalité et de ce que cela implique de participer au programme.

### 4.2 **Catenda Mobile**

[Catenda Mobile](https://support.catenda.com/fr/articles/17601630-telechargez-votre-application-mobile-catenda) est une nouvelle application mobile pour téléphones et tablettes, disponible en accès anticipé pour iPhone et iPad via TestFlight et pour Android sur Google Play. Elle couvre les sujets, les emplacements, les formulaires et les documents, et avec le temps elle recevra toutes les fonctionnalités de [Catenda Site](https://support.catenda.com/fr/articles/6530821-telechargez-votre-application-mobile-catenda-site), et plus encore. Les sujets et les documents fonctionnent dans chaque projet dont l'utilisateur est membre. Les formulaires et les emplacements ne peuvent être utilisés que dans les projets où ils ont été activés, et pour l'instant il s'agit uniquement des projets des clients du programme de co-création.

L'application n'est pas définitive et peut encore changer considérablement. Catenda Site peut toujours être utilisée aux côtés de celle-ci, et reste l'application à utiliser lorsqu'une fonctionnalité est nécessaire qui ne figure pas encore dans Catenda Mobile.
