# La Triade

La Triade est une application web autonome pour suivre une bibliothèque, une cave et des projets personnels. L'interface est dans [`index.html`](./index.html). Les données de l'application sont principalement conservées dans le navigateur ; Firebase Auth et Firestore apportent une connexion et une sauvegarde distante limitée aux livres et aux fiches de cave.

## Sommaire

- [Démarrer](#démarrer)
- [Connexion et comptes](#connexion-et-comptes)
- [Fonctionnalités](#fonctionnalités)
- [Où sont enregistrées les données ?](#où-sont-enregistrées-les-données)
- [Configuration Firebase](#configuration-firebase)
- [Limites et points importants](#limites-et-points-importants)

## Démarrer

La page ne nécessite ni compilation ni installation de dépendances locales. Elle importe le SDK Firebase depuis un CDN.

1. Ouvrir le site depuis une adresse `http://` ou `https://` (par exemple avec un serveur web local). Ne pas lancer `index.html` directement avec une adresse `file://`.
2. Pour utiliser Firebase, configurer le projet selon la section [Configuration Firebase](#configuration-firebase).
3. Ouvrir le site. Les sections et les données locales sont utilisables sans se connecter.
4. Pour synchroniser un livre ou une fiche de cave, choisir **Se connecter** dans le menu, puis se connecter ou créer un compte.

La mise en page s'adapte aux écrans mobiles. Sur petit écran, ouvrir le menu avec **Menu** pour accéder à la connexion et aux autres actions de la barre latérale.

Pour démarrer un serveur local avec Python, ouvrir un terminal dans le dossier du site et lancer :

```bash
python3 -m http.server 8000
```

Puis ouvrir `http://localhost:8000`.

## Connexion et comptes

### Créer un compte

Le formulaire propose **Créer un compte**. Il demande une adresse e-mail et un mot de passe d'au moins six caractères. Cette action utilise Firebase Authentication avec le fournisseur e-mail/mot de passe.

Toute personne qui a accès au site peut tenter de créer un compte si ce fournisseur est activé dans le projet Firebase. Il n'y a actuellement :

- ni invitation ni approbation par un administrateur ;
- ni rôle administrateur ou membre ;
- ni connexion Google ou autre fournisseur ;
- ni vérification d'adresse e-mail déclenchée par l'application ;
- ni récupération de mot de passe ;
- ni suppression de compte depuis l'interface (la suppression doit être gérée séparément dans Firebase).

La création et la connexion ne fonctionneront que si le fournisseur est activé dans Firebase Authentication et si le domaine du site est autorisé par le projet. Les erreurs Firebase sont affichées dans le formulaire.

### Se connecter et se déconnecter

- **Se connecter** ouvre le formulaire e-mail/mot de passe.
- Le bouton **Créer un compte** bascule le formulaire en mode inscription ; **J'ai déjà un compte** revient au mode connexion.
- Une fois connecté, le bouton de la barre latérale devient **Se déconnecter**.
- La session de connexion est gérée par Firebase Authentication.
- Se déconnecter ne supprime pas les données stockées dans le navigateur.

Le prénom/pseudo **Membre** dans la barre latérale est un profil local utilisé pour signer les éléments partagés. Ce n'est pas l'identité Firebase et le modifier ne change pas l'adresse e-mail du compte.

## Fonctionnalités

### Vue d'ensemble

Le tableau de bord présente des compteurs pour la bibliothèque, la cave, le vestiaire et le garage, ainsi qu'une liste des ajouts récents de la bibliothèque et de la cave. Les raccourcis permettent d'ajouter un livre ou une fiche de cave.

### Cave, Cigares & Table

Créer, modifier et supprimer des fiches de ces catégories :

- Cigare
- Bière
- Vin & Spiritueux
- Table & Produit

Une fiche peut contenir un nom, une origine ou un lieu d'achat, un prix, un avis et des notes. Pour un cigare, des champs supplémentaires sont disponibles : vitole, puissance, arômes et accords.

La liste peut être recherchée et filtrée par catégorie, avis et membre. Les avis peuvent être marqués « aimé » ou « pas aimé ».

### Bibliothèque & Notes

Créer, modifier et supprimer des livres avec leur titre, auteur, ISBN, thème, statut, avis et notes. Le statut peut être **À lire**, **En cours** ou **Lu**. L'ISBN peut être copié.

La bibliothèque permet de rechercher par titre, auteur, ISBN, thème ou notes, et de filtrer par statut, avis et membre. Le statut et l'avis peuvent aussi être modifiés directement depuis une fiche.

### Banquets & Dîners

Créer et gérer des événements comprenant :

- un titre, une date, un lieu, un nombre de convives et un menu ;
- des postes de dépense, avec un total et un coût par personne calculés ;
- une liste logistique à cocher, avec une progression affichée.

Les événements, dépenses et éléments de checklist peuvent être ajoutés ou supprimés. Les champs d'un événement peuvent être modifiés directement.

### Vestiaire & Mesures

Cette section, marquée privée parce qu'elle est exclue du partage `TRIADE_SYNC`, permet d'enregistrer des mensurations (taille, poids, tours, tailles de veste et pantalon, pointure) et une liste de pièces à rechercher. Chaque pièce peut avoir des critères, un budget maximal et un statut **À chiner** ou **Trouvé**. Elle n'est toutefois pas protégée par une connexion : ses données restent dans le stockage local du navigateur.

### Cap & Garage

Suivre un projet automobile avec le modèle visé, une cagnotte, un objectif financier et des tâches de remise en état. Une progression est calculée à partir de la cagnotte et de l'objectif.

La section comprend aussi trois paliers financiers personnalisables, chacun avec un titre, un montant actuel et un objectif.

Comme le vestiaire, cette section est exclue du partage `TRIADE_SYNC`, mais elle n'est pas protégée par la connexion Firebase et reste enregistrée localement.

### Profil, partage et sauvegardes

- **Membre** : modifier le prénom ou pseudo local affiché sur les éléments partagés.
- **Partager mes trouvailles** : copier un bloc `TRIADE_SYNC` ou télécharger un fichier JSON contenant les livres, les fiches de cave et les banquets.
- **Fusionner un partage** : coller un bloc `TRIADE_SYNC` ou charger un JSON. Un aperçu est présenté avant confirmation. Les éléments dont l'identifiant existe déjà ne sont pas ajoutés ; les éléments locaux existants ne sont pas remplacés.
- **Sauvegarde .json** : exporter toutes les données locales ou restaurer une sauvegarde complète, y compris les sections privées.

Le partage `TRIADE_SYNC` exclut volontairement le vestiaire et Cap & Garage. La sauvegarde complète, elle, inclut ces données privées.

## Où sont enregistrées les données ?

### Stockage local du navigateur

L'état de l'application est conservé dans le `localStorage` du navigateur sous la clé `la_triade_v1`. Il comprend les livres, la cave, les banquets, le vestiaire, le garage, les objectifs et le pseudo. Les données restent propres à ce navigateur et à cette origine web ; elles ne sont pas automatiquement transférées sur un autre appareil. Utiliser **Sauvegarde .json** pour les exporter ou les déplacer.

### Firebase Firestore

Quand un utilisateur est connecté, soumettre le formulaire d'ajout ou de modification d'un livre ou d'une fiche de cave tente aussi d'enregistrer cette fiche dans :

```text
users/{uid}/items/{itemId}
```

Le document contient les champs de la fiche, son type (`book` ou `cave`) et un horodatage `updatedAt`. Une soumission réussie affiche un message de synchronisation. Si l'utilisateur n'est pas connecté, la fiche est tout de même enregistrée localement et le site indique qu'elle n'a pas été synchronisée. En cas d'échec Firestore, la copie locale est conservée et l'erreur est signalée.

## Configuration Firebase

Le SDK et la configuration du projet web sont dans [`index.html`](./index.html). Pour utiliser Firebase avec votre projet :

1. Dans Firebase Console, créer ou sélectionner le projet et enregistrer une application Web.
2. Vérifier que l'objet `firebaseConfig` dans `index.html` contient la configuration de cette application.
3. Dans **Authentication > Sign-in method**, activer le fournisseur **E-mail/Mot de passe**.
4. Dans **Authentication > Settings > Authorized domains**, autoriser le domaine utilisé pour le site (et `localhost` pour le développement local, si nécessaire).
5. Créer une base de données Firestore.
6. Publier des règles adaptées. Pour le fonctionnement actuel — écriture de ses propres éléments, sans lecture distante ni suppression — les règles minimales sont :

```text
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/items/{itemId} {
      allow create, update: if request.auth != null
                            && request.auth.uid == uid;
    }
  }
}
```

Ces règles empêchent un compte d'écrire dans le chemin d'un autre utilisateur. Elles n'autorisent ni lecture ni suppression. Ne pas remplacer cette vérification par des règles ouvertes à tous.

## Limites et points importants

- **Connexion facultative** : toutes les fonctions locales restent utilisables sans compte. La connexion sert uniquement à l'écriture Firebase décrite ci-dessus.
- **Pas de chargement depuis Firestore** : le site n'interroge pas Firestore au démarrage. Les documents déjà présents dans le cloud ne sont donc pas téléchargés ni affichés automatiquement.
- **Pas d'import initial automatique** : les données de démonstration et les données déjà présentes dans le navigateur ne sont pas envoyées en bloc à Firebase. Pour écrire une fiche existante dans Firestore, l'ouvrir et la soumettre à nouveau pendant une session connectée.
- **Synchronisation partielle** : les changements d'avis ou de statut faits directement dans les listes, les suppressions, le pseudo, les banquets, le vestiaire et Cap & Garage ne déclenchent pas d'écriture Firestore. Pour synchroniser un livre ou une fiche de cave après l'une de ces modifications, ouvrir sa fiche et la soumettre à nouveau.
- **Pas de suppression distante** : supprimer une fiche dans l'interface ne supprime pas son document Firestore.
- **Données locales partagées sur un même navigateur** : le `localStorage` n'est pas séparé par compte Firebase. Se déconnecter ou se connecter avec un autre compte ne masque ni n'efface les données locales déjà présentes dans ce navigateur. Éviter les appareils partagés ou exporter/supprimer les données avec précaution.
- **Accès au réseau requis pour Firebase** : le SDK est chargé depuis le CDN Firebase. Si le réseau ou le CDN est inaccessible, la page peut encore servir de carnet local, mais la connexion et les écritures distantes ne fonctionneront pas.
- **La configuration Web n'est pas un secret** : la configuration Firebase est visible dans le navigateur. La protection des données repose notamment sur les règles Firestore et les paramètres Authentication, pas sur la dissimulation de cette configuration.
