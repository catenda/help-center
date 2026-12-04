# Recommandation réseau

La configuration du réseau auquel le système est connecté peut affecter les performances que vous expérimentez sur Catenda.

## 1. **Vitesse réseau**

Contrôlez la qualité de votre réseau, de sorte que le rapport entre le téléchargement et le chargement soit environ 1:10 ou supérieur.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/4f22q5zf/01-network-speed.png)

(ce test réseau est un exemple, pas une exigence réelle)

## 2. **Proxies et pare-feu :**

Les utilisateurs accédant à Catenda Hub derrière un pare-feu, un proxy ou un autre intermédiaire ont besoin d'accès aux domaines et ports suivants pour que l'application fonctionne correctement.

### 2.1 **Domaines :**

(`*` signifie wildcard DNS et `.` est un séparateur de niveau de domaine, ne traitez pas le contenu ci-dessous comme des expressions régulières).

- Domaines Catenda :
  - `catenda.com`
  - `*.catenda.com`
    - `webviewer.catenda.com`<br>Ce sous-domaine doit être autorisé dans le pare-feu pour afficher l'aperçu des documents sur la page d'aperçu des documents.
    - `apps.catenda.com`<br>Ce sous-domaine doit être autorisé dans le pare-feu pour utiliser la [plateforme d'applications Catenda](https://github.com/catenda/help-center-ops/blob/article/catenda-app-platform/content/203-product-features/214-catenda-plugins-and-integrations/207-catenda-app-platform-applications/101-catenda-app-platform/EN_DRAFT_catenda-app-platform-4hx8vfem.md), qui héberge des applications fonctionnant avec Catenda Hub.
  - `*.*.catenda.com`

Nous vous encourageons à utiliser ce nouveau nom de domaine. Vous ne devriez pas rencontrer de problèmes avec des sous-domaines supplémentaires comme `*.*.*.catenda.com`, mais si c'est le cas, il pourrait être plus facile d'autoriser tout depuis `catenda.com`

**Domaines maintenus** Les domaines suivants seront maintenus dans un avenir prévisible mais ne seront pas référencés dans la littérature technique.

- `bimsync.com`
- `*.bimsync.com`
- `*.*.bimsync.com`

**Services** Catenda Hub utilise les services suivants :

- `*.google-analytics.com`
- `*.googletagmanager.com`
- `*.intercom.io`
- `*.intercomcdn.com`
- `*.sentry.io`
- `*.cloudfront.net`

**Office 365 editing** La modification de fichiers Word, Excel et PowerPoint dans Catenda Hub nécessite également les domaines Microsoft suivants.

- `login.microsoftonline.com`<br>Connexion avec le compte de travail Microsoft 365.
- `*.officeapps.live.com`<br>Les éditeurs Word, Excel et PowerPoint.
- `*.office.com`
- `*.office.net`

**Plugins** Si vous n'envisagez d'utiliser Catenda Hub que par l'intermédiaire de l'un de nos plugins, ce sont les seuls domaines que vous devez autoriser à travers votre pare-feu.

- Pour l'authentification des plugins et des intégrations
  - `hub.catenda.com`
  - `api.catenda.com`
  - `bimsync.com`
  - `api.bimsync.com`
- Pour l'utilisation du plugin
  - Plugin Revit
    - [`https://revit.plugins.catenda.com`](https://revit.plugins.catenda.com)
    - [`https://revit.plugins.bimsync.com`](https://revit.plugins.bimsync.com)
  - Plugin Archicad
    - [`https://archicad.plugins.catenda.com`](https://archicad.plugins.catenda.com)
    - [`https://archicad.plugins.bimsync.com`](https://archicad.plugins.bimsync.com)
  - Plugin Navisworks
    - [`https://navisworks.plugins.catenda.com`](https://navisworks.plugins.catenda.com)
    - [`https://navisworks.plugins.bimsync.com`](https://navisworks.plugins.bimsync.com)
  - Plugin Tekla
    - [`https://tekla.plugins.catenda.com`](https://tekla.plugins.catenda.com)
    - [`https://tekla.plugins.bimsync.com`](https://tekla.plugins.bimsync.com)
- Pour Solibri, qui synchronise les sujets et les Documents<br>D'autres [plugins et intégrations qui synchronisent des sujets ou des Documents](https://support.catenda.com/fr/articles/8396532-plugins-et-integrations-catenda) peuvent également nécessiter ces domaines.
  - [`https://api.catenda.com/`](https://api.catenda.com/)<br>Sujets via BCF, et Documents via OpenCDE.
  - [`https://hub.catenda.com/`](https://hub.catenda.com/)<br>Choix des Documents, ce qui ouvre Catenda Hub dans le navigateur.
  - [`https://bcf.bimsync.com/`](https://bcf.bimsync.com/)<br>Sujets, pour les connexions configurées avec l'ancienne adresse.
  - [`https://opencde.bimsync.com/`](https://opencde.bimsync.com/)<br>Documents, pour les connexions configurées avec l'ancienne adresse.

## 3. **Configuration des ports**

### 3.1 **Port 80**

Ce port est facultatif mais recommandé pour une meilleure expérience utilisateur dans le navigateur. Protocole : TCP (pour hub.catenda.com et [www.hub.catenda.com](http://www.hub.catenda.com) uniquement) Les clients qui tentent d'effectuer une requête sur le port 80 sont redirigés pour effectuer l'appel chiffré équivalent sur le port 443.

### 3.2 **Port 443**

Protocole : TCP + UDP Tout le trafic Catenda Hub est chiffré en TLS sur ce port. UDP est facultatif mais recommandé pour une meilleure expérience utilisateur car il permet aux navigateurs compatibles et aux autres clients de tirer parti des avancées du protocole HTTP, telles que HTTP/3 (anciennement QUIC) que nous déployons sur l'ensemble de la plateforme.
