# Table des matières
## Général
* [Authentification](#authentification)
* [Pagination](#pagination)
* [Statistiques d'écoutes](#statistiques-découtes-1)
* [Déploiements](#déploiements)

## Endpoints
### Users
* [Créer un nouvel utilisateur via le formulaire d'inscription](#créer-un-utilisateur-via-le-formulaire-dinscription)
* [Créer un utilisateur ou connecter un utilisateur existant via Oauth](#créer-un-utilisateur-ou-connecter-un-utilisateur-existant-via-oauth)

### Sessions
* [Créer une session](#créer-une-session)
* [Détruire une session](#détruire-une-session)

### Registration Ids
* [Ajouter un registration id firebase](#ajouter-un-registration-id-firebase)

### Passwords
* [Demander la réinitialisation de son mot de passe](#demander-la-réinitialisation-de-son-mot-de-passe)
* [Reinitialiser son mot de passe](#reinitialiser-son-mot-de-passe)

### Me
* [Voir mon profil](#voir-mon-profil)
* [Mettre à jour mon profil](#mettre-à-jour-mon-profil)
* [Supprimer mon profil](#supprimer-mon-profil)

### My settings 
* [Voir mes paramètres](#voir-mes-paramètres)
* [Mettre à jour mes paramètres](#mettre-à-jour-mes-paramètres)

### Home
* [Récupérer le contenu de la home](#récupérer-le-contenu-de-la-home)

### Capsules
* [Liste des capsules](#liste-des-capsules)
* [Détail d'une capsule](#détail-dune-capsule)

### Notifications
* [Liste des notifications](#liste-des-notifications)
* [Marquer une notification comme lue](#marquer-une-notification-comme-lue)
* [Marquer une notification comme non lue](#marquer-une-notification-comme-non-lue)

### Evénements
* [Liste des événements](#liste-des-événements)
* [Détail d'un événement](#détail-dun-événement)

### Parcours
* [Liste des capsules appartenant à un parcours](#liste-des-capsules-appartenant-à-un-parcours)
* [Détail d'un parcours](#détail-dun-parcours)

### Likes
* [Créer un like](#créer-un-like)
* [Supprimer un like](#supprimer-un-like)

### Favoris
* [Liste des favoris](#liste-des-favoris)
* [Créer un favori](#ajouter-aux-favoris)
* [Supprimer un favori](#supprimer-des-favoris)

### Favoris 1D touch
* [Liste des favoris 1D touch](#liste-des-favoris-1d-touch)
* [Liste des tracks d'un favoris 1D touch](##liste-des-tracks-dun-favoris-1d-touch)

### Recherche
* [Chercher une capsule](#rechercher-une-capsule)

### Radios
* [Récupérer les chansons d'une radio](#récupérer-les-chansons-dune-radio)
* [Récupérer de nouvelles chansons pour une radio existante](#récupérer-de-nouvelles-chansons-pour-une-radio-existante)
* [Notifier d'une chanson passée](#notifier-dune-chanson-passée)
* [Notifier d'un like sur une chanson](#notifier-dun-like-sur-une-chanson)
* [Notifier d'un dislike sur une chanson](#notifier-dun-dislike-sur-une-chanson)
* [Notifier d'un ban sur une chanson](#notifier-dun-ban-sur-une-chanson)
* [Notifier de la mise en favori d'une chanson](#notifier-de-la-mise-en-favori-dune-chanson)

### Statistiques d'écoutes
* [Nouvelle statistique d'écoute](#nouvelle-statistique-découte)
* [Mise à jour d'une statistique d'écoute](#mise-à-jour-dune-statistique-découte)

### Statistiques de visites
* [Nouvelle statistique de visite](#nouvelle-statistique-de-visite)

### Mode hors ligne
* [Ajouter au mode hors ligne](#ajouter-au-mode-hors-ligne)
* [Supprimer du monde hors ligne](#supprimer-du-mode-hors-ligne)

### Feedbacks
* [Créer un feedback](#créer-un-feedback)

### Question (profiling)
* [Récupérer les questions non posées](#liste-des-questions-non-posées)
* [Répondre à une question](#répondre-à-une-question)
* [Passer une question](#passer-une-question)
* [Notifier qu'une question a été posée](#notifier-quune-question-est-posée)

### Activités
* [Récupérer la liste des activités](#liste-des-activités)
* [Récupérer la liste des capsules par activité](#liste-des-capsules-par-activité)

# Général
## Authentification
Pour chaque utilisateur, 2 éléments sont attribués : un token d'authentification `authenticate_token` et un identifiant `uuid`.

Ces tokens doivent être présent dans les headers de **chaque requête** pour qu'on authentifie l'utilisateur de notre côté, et qu'on retourne du contenu le concernant.

Les headers à ajouter sont :
```
  X-Auth-Token: {token d'authentification}
  X-User-Uuid: {uuid de l'utilisateur}
```

S'ils ne sont pas présents, vous obtiendrez la réponse :
```
401 Unauthorized

{
  'error': "You're not authorized to access this content"
}
```

Le token d'authentification & l'identifiant uuid sont retournés lors de la création du compte de l'utilisateur. Vous devez stocker ces éléments sur le téléphone afin de nous les renvoyer à chaque requête.

## Pagination

Les resources paginées renvoient 15 résultats par page. On spécifie la page souhaité via le paramètre d'url `page`. On peut surcharger le nombre d'éléments renvoyés par défaut en utilisant le paramètre `per_page`

```
GET /capsules?lat={latitude}&long={longitude}&page={page}&per_page={per_page}
```

La réponse d'une resource paginée contient un élement `Link` dans les headers spécifique à la pagination : 
```
Link: "<http://1dtouch.com/divercities/capsules?lat=45.439695&long=4.3871779&page=4>; rel=\"next\",
<http://1dtouch.com/divercities/capsules?lat=45.439695&long=4.3871779&page=2>; rel=\"prev\",
<http://1dtouch.com/divercities/capsules?lat=45.439695&long=4.3871779&page=1>; rel=\"first\",
<http://1dtouch.com/divercities/capsules?lat=45.439695&long=4.3871779&page=5>; rel=\"last\""
```

## Statistiques d'écoutes

Lorsqu'une chanson est jouée via la player (seulement pour du contenu 1D touch), vous devez nous en informer pour des raisons de droits d'auteurs.
La marche à suivre est la suivante :
* Une chanson est jouée dans le player
* Au bout de 3 secondes d'écoute cumulée, vous devez créer une statistique d'écoute en utilisant l'endpoint [Nouvelle statistique d'écoute](#nouvelle-statistique-découte). Cet endpoint vous retournera la statistique d'écoute créée. **Vous devez en stocker l'identifiant afin d'être capable de la mettre à jour**
* Lorsque l'écoute cumulée de la chanson atteint certains paliers, vous devez mettre à jour cette statistique d'écoute en utilisant l'endpoint [Mise à jour d'une statistique d'écoute](#mise-à-jour-dune-statistique-découte). Les paliers sont : 
  * 3 secondes cumulées (c'est le 1er palier, c'est à ce moment la que vous devez créer l'écoute)
  * 30 secondes cumulées (Vous devez mettre à jour l'écoute créée au bout de 3 sec)
  * 50 % de la durée totale (Vous devez mettre à jour l'écoute)
  * 95 % de la durée totale (Vous devez mettre à jour l'écoute)

Note : Ecoute cumulée signifie que si l'utilisateur écoute 10sec, puis avance jusqu'à la 20ème sec, l'écoute cumulée est toujours de 10 sec. Donc la métrique écoute de 30 secondes cumulée sera envoyée qu'à la 40eme seconde de la chanson. 

## Déploiements
Une version staging est déployé sur http://api-1dtouch-divercities.herokuapp.com/divercities

Vous pouvez ajouter / modifier des données sans problème. Nous reseterons la base de donnée si nécessaire.

L'identifiant de la marque (`brand[uuid]` dont vous avez besoin pour créer des nouveaux utilisateurs) est : `73e18ae7-1e23-40fa-be80-c8ce7e1e54c0`

Un utilisateur est créé dans les seeds par defaut avec les credentials suivants :
```
  X-Auth-Token: LpPGBPjHGoQ3g9ufUdxh
  X-User-Uuid: 2201e00f-6bb9-434c-a82e-0d50e2718966
```

Je vous invite à utiliser celui là, cela vous évitera d'en créer un nouveau à chaque reset de la db.

# Endpoints

## Users

### Créer un utilisateur via le formulaire d'inscription
Retourne le nouvel utilisateur créé, ou la liste des erreurs le cas échéant

```
POST /users
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  user[email]  |  string  |  Email de l'utisateur  |
|  user[password]  |  string  |  Mot de passe de l'utilisateur (min 6 caractères)  |
|  user[name]  |  string  |  Nom / Pseudo de l'utilisateur  |
|  brand[uuid]  |  string  |  Identifiant de la marque (Dans notre cas, l'identifiant de Divercities - vous sera transmit plus tard - ) |

#### Réponse
Dans le cas où les paramètres sont valides
```
201 Created

{
  "name":"{nom utilisateur}",
  "email":"{email utilisateur}",
  "authentication_token":"{token d'authentification}",
  "uuid":"{uuid utilisateur}"
}
```

**Le token d'authentification et l'uuid de l'utilisateur sont à garder en local storage de l'app mobile, ils doivent être renvoyés dans les headers de chaque requête pour authentifier l'utilisateur**. Plus de détails dans la section [Authentification](https://gist.github.com/kevcha/a8985c88df0307f4e9c6c51d027b77d8#authentification)

Dans le cas ou un / plusieurs champs ne sont pas valides ou pas disponibles (email déjà utilisé par exemple), l'api renvoie un json contenant des erreurs pour chacune des règles de validation erronées :

```
400 Bad request

{
  "errors": {
    "name": "doit être repli(e) | n'est pas disponible",
    "brand": "doit être rempli(e)",
    "email": "n'est pas valide | doit être rempli(e) | n'est pas disponible",
    "password": "doit être rempli(e) | est trop court (au moins 6 caractères)"
  }
}
```

L'équivalent anglais est renvoyé dans le cas d'une locale `en`.

#### Exemple
* Sans erreur

Requête
```
curl --data "user[name]=kevcha&user[password]=passhash&user[email]=kevin.chavanne@gmail.com&brand[uuid]=a024cf45-da6a-4a64-9384-dbe4c60f5def" http://localhost:3000/divercities/users
```

Réponse
```
201 Created

{
  "name":"kevcha",
  "email":"kevin.chavanne@gmail.com",
  "authentication_token":"DhThhGCafohvsKJWsN7Z",
  "uuid":"73e18ae7-1e23-40fa-be80-c8ce7e1e54c0"
}
```

* Avec erreur

Requête (le mail n'est pas valide)
```
curl --data "user[name]=kevcha&user[password]=passhash&user[email]=kevin.chavanne&brand[uuid]=a024cf45-da6a-4a64-9384-dbe4c60f5def" http://localhost:3000/divercities/users
```

Réponse
```
400 Bad request

{
  "errors": {
    "email":"n'est pas valide"
   }
}
```

### Créer un utilisateur ou connecter un utilisateur existant via Oauth

L'oauth est faite par le frontend. Il fournit alors dans la requête (décrit ci-dessous) les tokens oauth.
Les requêtes n'ont pas besoin des query parameter `divercities_user_token` et `divercities_user_uuid`. L'utilisateur
est identifié par son email.

Si l'utilisateur existe déjà (vérifié via l'email), son compte est connecté avec le service concerné. Sinon
un compte user connecté est créé. 

#### Facebook


```
POST /v1/oauth/facebook

{
    "brand": {
        "uuid": "73e18ae7-1e23-40fa-be80-c8ce7e1e54c0"
    },
    "user": {
        "email": "kevin.chavanne@gmail.com",
        "pseudo": "kevcha",
        "access_token": "Foo", 
        "authorization_token": "Bar"
    }
}
```

####  Deezer


```
POST /v1/oauth/deezer

{
    "brand": {
        "uuid": "73e18ae7-1e23-40fa-be80-c8ce7e1e54c0"
    },
    "user": {
        "email": "kevin.chavanne@gmail.com",
        "pseudo": "kevcha",
        "access_token": "Foo", 
        "authorization_token": "Bar"
    }
}
```

#### Spotify

```
POST /v1/oauth/spotify

{
    "brand": {
        "uuid": "73e18ae7-1e23-40fa-be80-c8ce7e1e54c0"
    },
    "user": {
        "email": "kevin.chavanne@gmail.com",
        "pseudo": "kevcha",
        "access_token": "Foo", 
        "authorization_token": "Bar"
    }
}
```

#### Soundcloud

```
POST /v1/oauth/soundcloud

{
  "brand": {
    "uuid": "73e18ae7-1e23-40fa-be80-c8ce7e1e54c0"
  },
  "user": {
    "email": "kevin.chavanne@gmail.com",
    "pseudo": "kevcha",
    "access_token": "Foo", 
    "authorization_token": "Bar"
  }
}
```

#### 1D touch

```
POST /v1/oauth/onedtouch

{
  "brand": {
    "uuid": "73e18ae7-1e23-40fa-be80-c8ce7e1e54c0"
  },
  "user": {
    "email": "kevin.chavanne@gmail.com",
    "pseudo": "kevcha",
    "access_token": "Foo", 
    "authorization_token": "Bar"
  }
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  user[email]  |  string  |  Email de l'utisateur  |
|  user[pseudo]  |  string  |  Nom / Pseudo de l'utilisateur  |
|  user[access_token]  |  string  |  Facebook access token  |
|  user[authorization_token]  |  string  |  Facebook authorization token  |
|  brand[uuid]  |  string  |  Identifiant de la marque  |

#### Réponse
Dans le cas où les paramètres sont valides
```
200 Ok

{
  "name":"{nom utilisateur}",
  "email":"{email utilisateur}",
  "authentication_token":"{token d'authentification}",
  "uuid":"{uuid utilisateur}"
}
```

ou

```
400 Bad Request
```

## Créer un utilisateur via OAuth 1D touch
A venir

## Sessions

### Créer une session

Retourne l'object utilisateur loggé si ses login / pass sont corrects, qui contient
entre autres les tokens d'identification. 
Le token uuid est re généré lors de la création d'une nouvelle session.

```
POST /v1/session

{
    "email": "john@doe.fr",
    "password": "secret"
}
```

Note : Les headers d'authentification ne sont évidemment pas nécessaire pour cette requte.

#### Réponse
* Dans le cas ou les credentials fournit sont valides

```
201 Created

{
        "id": 12,
        "name": "John Doe",
        "email": "john@doe.fr",
        "authentication_token": "token",
        "uuid": "uuid",
        "primary_level": "admin"
}
```

* Dans le cas ou ils ne sont pas valides
```
401 Unauthorized
```

### Détruire une session

```
DELETE /session
```

#### Réponse
Génère un nouvel uuid pour l'utilisateur authentifié

```
200 Ok
```
## Registration Ids

### Ajouter un registration id firebase

Retourne la liste des registration_id firebase stockés pour l'utilisateur courant.

```
POST /v1/my/registration_ids/firebase

{
  "registration_id": "token",
}
```

#### Réponse
* Dans le cas ou le registration_id n'existe pas encore pour l'utilisateur

```
201 Created

{
    "firebase_registration_ids": ['token']
}
```

* Dans le cas ou le registration_id existe déjà pour l'utilisateur

```
304 Not Modified

{
    "firebase_registration_ids": ['token']
}
```


## Passwords

### Demander la réinitialisation de son mot de passe
Envoie un email à l'utilisateur lui fournissant un code qu'il devra saisir pour réinitialiser son mot de passe (fonctionnalité mot de passe oublié)

```
GET /passwords/new?email=kevin.chavanne@gmail.com
```

Note : Ce code est un chiffre à 6 digits, ex: 234567, côté interface vous pouvez donc utiliser le clavier numérique seulement pour ce champ.

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  email  |  string  | Email de l'utilisateur ayant oublié son mot de passe  |

#### Réponse

* Si l'email existe

```
200 Ok
```

* Si l'email n'existe pas

```
400 Bad Request

{
  "error": "Nous ne connaissons pas cet email"
}
```

### Reinitialiser son mot de passe
Met à jour le mot de passe pour utilisateur donné

```
POST /passwords

{
  "user": {
    "reset_password_token": "123456",
    "email": "kevin.chavanne@gmail.com",
    "password": "secret",
    "password_confirmation": "secret"
  }
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  user[reset_password_token]  |  string  | Code reçu par email  |
|  user[email]  |  string  | Email de l'utilisateur ayant oublié son mot de passe  |
|  user[password]  |  string  | Nouveau mot de passe  |
|  user[password_confirmation]  |  string  | Confirmation du nouveau mot de passe  |

#### Réponse

* Si les données sont valides

```
201 Created

{
  "name": "John Doe",
  "email": "john@doe.fr",
  "authentication_token": "LpPGBPjHGoQ3g9ufUdxh",
  "uuid": "2201e00f-6bb9-434c-a82e-0d50e2718966"
}
```

* Si les données ne sont pas valides

```
400 Bad Request

{
  "error": "Le code saisit a expiré, veuillez renouveller votre demande de réinitialisation de mot de passe"
}
```

```
400 Bad Request

{
  "error": "L'email et / ou le code fournit ne correspondent pas"
}
```

etc.

## Me

### Voir mon profil
Retourne les informations du profil de l'utilisateur authentifié
```
GET /me
```

```
200 Ok

{
  "name":"John Doe",
  "email":"john@doe.com",
  "authentication_token":"token d'authentification",
  "uuid":"uuid utilisateur",
  "last_capsules_visited": [
    <capsule_object>,
    <capsule_object>
  ],
  "picture": {
    "small_url": "http//foo.bar/small",
    "medium_url": "http//foo.bar/medium",
    "large_url": "http//foo.bar/large"
  }
}
```

#### Réponse



### Mettre à jour mon profil
Met à jour les données de l'utilisateur authentifié

```
PUT|PATCH /me

{
  me: {
    name: 'John Doe',
    email: 'john@doe.com',
    picture: <file_object>
  }
}
```

Note: `file_object` correspond à un fichier à uploader

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  me[email]  |  string  | [FACULTATIF] Nouvel email de l'utisateur  |
|  me[name]  |  string  | [FACULTATIF] Nouveau nom de l'utilisateur |
|  me[picture]  |  file  | [FACULTATIF] Photo / Avatar de l'utilisateur |

### Réponse

* Dans le cas où les paramètres sont valides

```
200 Ok

{
  "name":"John Doe",
  "email":"john@doe.com",
  "authentication_token":"token d'authentification",
  "uuid":"uuid utilisateur",
  "last_capsules_visited": [
    <capsule_object>,
    <capsule_object>
  ],
  "picture": {
    "small_url": "http//foo.bar/small",
    "medium_url": "http//foo.bar/medium",
    "large_url": "http//foo.bar/large"
  }
}
```

* Dans le cas ou un / plusieurs champs ne sont pas valides ou pas disponibles :

```
400 Bad request

{
  "errors": {
    "name": ["doit être repli(e)", "n'est pas disponible"],
    "email": ["n'est pas valide", "doit être rempli(e)", "n'est pas disponible"]
  }
}
```

### Supprimer mon profil
Supprime mon profil

```
DELETE /me
```

#### Réponse
```
200 Ok
```

ou 

```
400 Bad Request
```

## My Settings

### Voir mes paramètres

```
GET /v1/my/settings
```

#### Réponse

```
{
  "notification_push_enabled": true,
  "update_push_enabled": false,
  "profile_questions_enabled": true,
  "events_notification_push_enabled": true,
  "firebase_registration_ids": ["4", "8", "11"],
  "connections": [{
    "service": "facebook",
    "authorization_token": "Ym91bGljaGUK",
    "access_token": "WW05MWJHbGphR1VLCg=="
  }]
}
```

### Mettre à jour mes paramètres

```
PUT /v1/my/settings

{
  "settings": {
    "notification_push_enabled": false,
    "firebase_registration_ids": ["4", "8"]
  }
}
```

Note: le tableau `firebase_registration_ids` est optionnel, mais le cas échéant doit être fourni en entier. Le tableau fourni remplacera le tableau existant.

#### Réponse

```
{
  "notification_push_enabled": false,
  "update_push_enabled": false,
  "profile_questions_enabled": true,
  "events_notification_push_enabled": true,
  "firebase_registration_ids": ["4", "8"],
  "connections": [{
    "service": "facebook",
    "authorization_token": "Ym91bGljaGUK",
    "access_token": "WW05MWJHbGphR1VLCg=="
  }]
}
```


## Home

### Récupérer le contenu de la home
Retourne le contenu de la page d'accueil (pour un utilisateur authentifié)

```
GET /home?lat={latitude}&long={longitude}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  lat  |  float  |  Latitude de l'utisateur  |
|  long  |  float  |  Longitude de l'utisateur  |

#### Réponse

Un objet contenant 3 sous objets :
* recommended (qui correspond à la catégorie "Pour vous")
* highlighted (pour "A la une")
* liked (pour "Nos coups de coeur")

Chacun de ces objets contient un tableau capsules

```
Status: 200 OK

{
  "recommended": [{
    "id": 1,
    "title": "Capsule 1",
    "summary": "Lorem ipsum",
    "description": "Lorem ipsum dolor sin amet",
    "address": "Saint-Etienne",
    "distance": "3.097438927",
    "latitude": 45.439695,
    "longitude": 4.3871779,
    "tags": ["Rock", "Pop"],
    "cover": {
      "small_url": "http://placehold.it/100",
      "medium_url": "http://placehold.it/300",
      "large_url": "http://placehold.it/600"
    }
  }, {
    "id": 2,
    "title": "Capsule 2",
    "summary": "Lorem ipsum",
    "description": "Lorem ipsum dolor sin amet",
    "address": "Paris",
    "distance": "409.243476290",
    "latitude": 48.856614,
    "longitude": 2.3522219,
    "tags": ["Reggae", "Ragga", "Ska"],
    "cover": {
      "small_url": "http://placehold.it/100",
      "medium_url": "http://placehold.it/300",
      "large_url": "http://placehold.it/600"
    }
  }],
  "highlighted": [
    {...},
    {...}
  ],
  "liked": [
    {...},
    {...}
  ]
}
```

## Capsules

### Liste des capsules

Retourne la liste des capsules par ordre de proximité
Cette resource est paginée

```
GET /v1/capsules?lat={latitude}&long={longitude}&radius={radius}&activity={activity_slug}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  lat  |  float  |  Latitude de l'utisateur |
|  long  |  float  |  Longitude de l'utilisateur |
|  radius  |  integer  | [FACULTATIF] Rayon dans lequel on veut les capsules |
|  activity  |  string | [FACULTATIF] Filtre la liste renvoyée par activité (choix possibles : `spectacle` (spectacle), `concert` (concert), `expo` (expo), `festival` (festival), `cinema` (cinéma), `mediatheque` (bibliothèque, médiathèque), `librairie` (librairie), `disquaire` (disquaire), `cafe-bar-resto` (lieu ou manger / boire un verre) |

#### Réponse

Note : La variable rayon servira à faire les requêtes pour afficher les capsules sur la carte quand l'utilisateur la bouge.

Note 2 : Les paramètres sont tous cumulables entre eux

Note 3 : Le format de réponse ne change pas selon les paramètres. En revanche, le contenu attendu est différent selon deux cas de figure :
  - **Lorsque le paramètre `radius` est fourni dans la requête :** si la densité de capsule dans une zone est trop dense,
    on renvoit à la place un cluster indiquant seulement le nombre de capsule dans la zone (propriété `clusters` du JSON retourné). 
    Les capsules isolées, sont bien renvoyées dans la propriété `capsules`). Le résultat n'est alors pas paginé.
  - **Lorsque le paramètre `radius` n'est pas fourni :** la propriété `clusters` contient toujours un tableau vide, et on renvoit 
    toutes les capsules dans la propriété `capsules`. Le résultat est paginé.


```
Status: 200 OK

{
 "capsules": [
    {
      "id": 3,
      "title": "Capsule 1",
      "summary": "Lorem ipsum",
      "address": "Saint-Etienne",
      "distance": 1.5253045619377814,
      "latitude": 45.439695,
      "longitude": 4.3871779,
      "customer": {
        "name": "Le Fil",
        "id": 4
      },
      "categories": [
        "Cinéma"
      ],
      "tags": [
        "Rock",
        "Pop"
      ],
      "cover": {
        "small_url": "http://placehold.it/100",
        "medium_url": "http://placehold.it/300",
        "large_url": "http://placehold.it/600"
      }
    }, {
      "id": 4,
      "title": "Capsule 2",
      "summary": "Lorem ipsum",
      "address": "Paris",
      "distance": 408.4604936240818,
      "latitude": 48.856614,
      "longitude": 2.3522219,
      "customer": {
        "name": "Le Fil",
        "id": 4
      },
      "tags": [
        "Reggae",
        "Ragga",
        "Ska"
      ],
      "cover": {
        "small_url": "http://placehold.it/100",
        "medium_url": "http://placehold.it/300",
        "large_url": "http://placehold.it/600"
      }
    }
  ],
  "clusters": [
    {
      "latitude": 48.856614,
      "longitude": 2.3522219,
      "radius": 15.4,
      "nb_items": 12
    }, {
      "latitude": 48.8632114,
      "longitude": 2.31122219,
      "radius": 21.6,
      "nb_items": 4
    }
  ]
}

```

### Détail d'une capsule

Retourne une capsule en particulier

```
GET /capsules/:id?lat={latitude}&long={longitude}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  lat  |  float  |  Latitude de l'utisateur |
|  long  |  float  |  Longitude de l'utilisateur |
|  id  |  int  |  Identifiant de la capsule  |

Note : La latitude et la longitude de l'utilisateur sont obligatoire, pour calculer la distance entre la capsule et l'utilisateur

#### Réponse

Détail de la capsule

```
Status: 200 OK

{
  "id": 1,
  "title": "Capsule 1",
  "summary": "Lorem ispum",
  "description": "Lorem ipsum dolor sin amet",
  "address": "Saint-Etienne",
  "distace": "3.0988493",
  "latitude": 45.439695,
  "longitude": 4.3871779,
  "categories": ["Cinéma", "Exploration urbaine"],
  "tags": ["Rock", "Pop"],
  "cover": {
    "small_url": "http://placehold.it/100",
    "medium_url": "http://placehold.it/300",
    "large_url": "http://placehold.it/600"
  },
  "capsule_items": [
    {
      "id": 1,
      "position": 1,
      "description": "Lorem ipsum dolor sin amet",
      "resource": <resource-object>
    }, {
      "id": 2,
      "position": 2,
      "description": "Lorem ipsum dolor sin amet",
      "resource": <resource-object>
    }
  ],
  "favorited": false,
  "liked": false,
  "customer": {
    "id": 1,
    "name": "Customer 1",
    "email": "customer1@example.com",
    "phone": "0477329562",
    "website": "http://example.com",
    "address": "Saint-Etienne",
    "latitude": 45.439695,
    "longitude": 4.3871779,
    "opening_time": {
      "wed_1_open": "08:00",
      "wed_1_close": "12:00",
      "wed_2_open": "15:00",
      "wed_2_close": "18:00",
      "thu_1_open": "08:00",
      "thu_1_close": "12:00",
      "thu_2_open": "14:00",
      "thu_2_close": "18:00",
      "fri_1_open": "12:00",
      "fri_1_close": "14:00",
      "sat_1_open": "15:00",
      "sat_1_close": "18:00"
    }
  },
  "editorialist": {
    "name": "Kévin Chavanne",
    "email": "kevin.chavanne@gmail.com"
  },
  "seven_days_events": [{
    "id": 112, 
    "name": "Mon concert",
    "description": "Un concert organisé dans mon lieu",
    "category": "",
    "address":  "Paris",
    "start_time": "2016-10-18T12:26:31+02:00",
    "end_time": "2016-10-21T10:26:28+02:00",
    "distance": 1.5253045619377814,
    "latitude": 45.439695,
    "longitude": 4.3871779,
    "cover": {
      "small_url": "http://placehold.it/100",
      "medium_url": "http://placehold.it/300",
      "large_url": "http://placehold.it/600"
    },
    "url": "https://www.facebook.com/events/1122"
  },
  ...
  ]
}
```

Où `<resource-object>` peut représenter plusieurs types de resources.
* Soit un contenu provenant d'1D touch. Pour le moment, ca ne peut être qu'une playlist. Dans ce cas là, le champ `provider` vaudra `1D touch`, et le champ `resource_type` vaudra `playlist`. Exemple : 

```
{
  "id": 5,
  "position": 5,
  "description": "Lorem ipsum dolor sin amet",
  "resource":
  {
    "id": 10444,
    "resource_type": "playlist",
    "provider": "1D touch",
    "title": "Playlist 1",
    "cover":
    {
      "small_url": "http://placehold.it/100",
      "medium_url": "http://placehold.it/300",
      "large_url": "http://placehold.it/600"
    },
    "track_count": 1,
    "tracks": [
    {
      "id": 709377,
      "title": "La chanson de Prévert (Orch. Alain Goraguer)",
      "duration":
      {
        "iso_8601": "PT00H03M02S",
        "seconds": 182,
        "human": "3:02"
      },
      "track_number": 8,
      "explicit": false,
      "high_bitrate_url": "/divercities/tracks/709377/high",
      "low_bitrate_url": "/divercities/tracks/709377/low",
      "liked": false,
      "artists": [
        "Nilco"
      ],
      "cover":
      {
        "small_url": "http://play-assets-production.1dtouch.com/cargo/small_3220017796247.jpg",
        "medium_url": "http://play-assets-production.1dtouch.com/cargo/medium_3220017796247.jpg",
        "large_url": "http://play-assets-production.1dtouch.com/cargo/large_3220017796247.jpg"
      }
    }]
  }
}
```

* Soit un contenu provenant de l'exterieur. Dans ce cas là, le champ `provider` vaudra `Other`, et le champ `resource_type` prendra une valeur parmis : `article`, `book`, `comic`, `music`, `photography`, `podcast`, `video`, `video_game`. Voila à quoi ressemblent ces resources : 
  
  * Un article :
  ```
    {
      "id": 5,
      "position": 5,
      "description": "Lorem ipsum dolor sin amet",
      "resource":
      {
        "id": 390,
        "resource_type": "article",
        "provider": "Other",
        "url": "http://localhost:3000/divercities/external_resources/139?token=LpPGBPjHGoQ3g9ufUdxh",
        "cover": {
          "small_url": "https://unsplash.it/170/65?random",
          "medium_url": "https://unsplash.it/340/130?random",
          "large_url": "https://unsplash.it/580/260?random"
        },
        "title": "Les Grands Voisins, un village utopique en plein Paris",
        "host": "www.streetpress.com",
        "author": "Denis Meyer"
      }
    }
  ```
  
  * Un livre
  ```
    {
      "id": 5,
      "position": 5,
      "description": "Lorem ipsum dolor sin amet",
      "resource":
      {
        "id": 391,
        "resource_type": "book",
        "provider": "Other",
        "url": "http://localhost:3000/divercities/external_resources/139?token=LpPGBPjHGoQ3g9ufUdxh",
        "cover": {
          "small_url": "https://unsplash.it/170/65?random",
          "medium_url": "https://unsplash.it/340/130?random",
          "large_url": "https://unsplash.it/580/260?random"
        },
        "title": "Le Détour de France – Une école buissonnière",
        "host": "editions.hyperville.fr",
        "author": "Collectif Etc"
      }
    }
  ```
  
  * Une BD / Un Manga
  ```
    {
      "id": 5,
      "position": 5,
      "description": "Lorem ipsum dolor sin amet",
      "resource":
      {
        "id": 391,
        "resource_type": "comic",
        "provider": "Other",
        "url": "http://localhost:3000/divercities/external_resources/139?token=LpPGBPjHGoQ3g9ufUdxh",
        "cover": {
          "small_url": "https://unsplash.it/170/65?random",
          "medium_url": "https://unsplash.it/340/130?random",
          "large_url": "https://unsplash.it/580/260?random"
        },
        "title": "Lorem ispum",
        "host": "foo.bar",
        "author": "John Doe"
      }
    }
  ```
  
  * Une Musique
  ```
    {
      "id": 5,
      "position": 5,
      "description": "Lorem ipsum dolor sin amet",
      "resource":
      {
        "id": 401,
        "resource_type": "music",
        "provider": "Other",
        "url": "http://localhost:3000/divercities/external_resources/139?token=LpPGBPjHGoQ3g9ufUdxh",
        "cover": {
          "small_url": "https://unsplash.it/170/65?random",
          "medium_url": "https://unsplash.it/340/130?random",
          "large_url": "https://unsplash.it/580/260?random"
        },
        "title": "Чадах (Chadakh)",
        "host": "soundcloud.com",
        "duration": {
          "iso_8601": "PT4M4S",
          "seconds": 244,
          "human": "4:04"
        },
        "author": "KHNG KHAN"
      }
    }
  ```
  
  * Une Photographie
  ```
    {
      "id": 5,
      "position": 5,
      "description": "Lorem ipsum dolor sin amet",
      "resource":
      {
        "id": 391,
        "resource_type": "photography",
        "provider": "Other",
        "url": "http://localhost:3000/divercities/external_resources/139?token=LpPGBPjHGoQ3g9ufUdxh",
        "cover": {
          "small_url": "https://unsplash.it/170/65?random",
          "medium_url": "https://unsplash.it/340/130?random",
          "large_url": "https://unsplash.it/580/260?random"
        },
        "title": "Lorem ispum",
        "host": "foo.bar",
        "author": "John Doe"
      }
    }
  ```
  
  * Un Podcast
  ```
    {
      "id": 5,
      "position": 5,
      "description": "Lorem ipsum dolor sin amet",
      "resource":
      {
        "id": 392,
        "resource_type": "podcast",
        "provider": "Other",
        "url": "http://localhost:3000/divercities/external_resources/139?token=LpPGBPjHGoQ3g9ufUdxh",
        "cover": {
          "small_url": "https://unsplash.it/170/65?random",
          "medium_url": "https://unsplash.it/340/130?random",
          "large_url": "https://unsplash.it/580/260?random"
        },
        "title": "Les Grands Voisins invités de Trottoir d'à côté",
        "host": "trottoir-dacote.fr",
        "duration": {
          "iso_8601": "PT1H6M15S",
          "seconds": 3975,
          "human": "6:15"
        },
        "podcast_name": "Trottoir d'à côté",
        "author": ""
      }
    }
  ```
  
  * Une vidéo
  ```
    {
      "id": 5,
      "position": 5,
      "description": "Lorem ipsum dolor sin amet",
      "resource":
      {
        "id": 387,
        "resource_type": "video",
        "provider": "Other",
        "url": "http://localhost:3000/divercities/external_resources/139?token=LpPGBPjHGoQ3g9ufUdxh",
        "cover": {
          "small_url": "https://unsplash.it/170/65?random",
          "medium_url": "https://unsplash.it/340/130?random",
          "large_url": "https://unsplash.it/580/260?random"
        },
        "title": "Les Grands Voisins",
        "host": "www.youtube.com",
        "duration": {
          "iso_8601": "PT3M50S",
          "seconds": 230,
          "human": "3:50"
        },
        "author": "urbaparis"
      }
    }
  ```
  
  * Un Jeux vidéo
  ```
    {
      "id": 5,
      "position": 5,
      "description": "Lorem ipsum dolor sin amet",
      "resource":
      {
        "id": 391,
        "resource_type": "video_game",
        "provider": "Other",
        "url": "http://localhost:3000/divercities/external_resources/139?token=LpPGBPjHGoQ3g9ufUdxh",
        "cover": {
          "small_url": "https://unsplash.it/170/65?random",
          "medium_url": "https://unsplash.it/340/130?random",
          "large_url": "https://unsplash.it/580/260?random"
        },
        "title": "Lorem ispum",
        "host": "foo.bar",
        "author": "John Doe"
      }
   }
  ```

Seul les champs `resource_type` et `url` changeront.

Notes : 
* Lorsque le contenu provient d'1D touch (`provder='1D touch'` -> une playlist donc), vous devez lire le contenu dans le player côté mobile
* Lorsque le contenu ne provient pas d'1D touch (`provider='Other'`), vous devez ouvrir l'url correspondant dans une webview
* Vous devez utiliser le champ `resource_type` pour spécifier l'icône à afficher sur l'illustration

## Notifications

### Liste des notifications
Retourne la listes des notifications pour un utilisateur donné
Cette resource est paginée

```
GET /notifications
```

#### Réponse

```
200 Ok

[
  {
    "id":"{id de la notification}",
    "body":"{texte à afficher pour cette notification}",
    "created_at":"{date de creation au format ISO}",
    "updated_at":"{date du dernier update au format ISO}",
    "read": "booléen indiquant si cette notification à été lue ou pas"
  },
  {...}
]
```

#### Exemple

Requête
```
curl -H "X-Auth-Token: AZryf_6az2Vmr9antGsF" -H "X-User-Uuid: ef996930-19b0-4b27-835d-1abeb6d4d343" http://localhost:3000/divercities/notifications
```

Réponse
```
200 Ok

[
   {
      "id":1,
      "body":"Lorem ipsum dolor sin amet",
      "created_at":"2016-10-11T17:14:33+02:00",
      "updated_at":"2016-10-11T17:14:33+02:00",
      "read":false,
      "resource":{
         "id":2,
         "title":"Capsule 2",
         "description":"Lorem ipsum dolor sin amet",
         "address":"Paris",
         "latitude":48.856614,
         "longitude":2.3522219,
         "tags":[
            "Reggae",
            "Ragga",
            "Ska"
         ],
         "cover":{
            "small_url":"http://placehold.it/100",
            "medium_url":"http://placehold.it/300",
            "large_url":"http://placehold.it/600"
         }
      }
   },
   {
      "id":2,
      "body":"Opéra Bastille a posté une nouvelle capsule",
      "created_at":"2016-10-11T17:14:33+02:00",
      "updated_at":"2016-10-11T17:14:33+02:00",
      "read":false,
      "resource":{
         "id":1,
         "title":"Capsule 1",
         "description":"Lorem ipsum dolor sin amet",
         "address":"Saint-Etienne",
         "latitude":45.439695,
         "longitude":4.3871779,
         "tags":[
            "Rock",
            "Pop"
         ],
         "cover":{
            "small_url":"http://placehold.it/100",
            "medium_url":"http://placehold.it/300",
            "large_url":"http://placehold.it/600"
         }
      }
   }
]
```

### Marquer une notification comme lue

```
POST /notifications/:id/read
```

#### Réponse

```
201 Created
```

### Marquer une notification comme non lue

```
DELETE /notifications/:id/read
```

#### Réponse

```
200 Ok
```

## Evènements

### Liste des événements
Retourne la listes des événements à venir ou en cours triés par ordre de proximité
Cette resource est paginée

```
GET /events?lat={latitude}&long={longitude}&category={categorie}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  lat  |  float  |  Latitude de l'utisateur |
|  long  |  float  |  Longitude de l'utilisateur |
|  category  |  int  | [FACULTATIF] Catégorie de l'événement parmis (concert, show, exposition, festival, eat_or_drink)  |

#### Réponse

```
200 Ok

[
  {
    "id": 1,
    "name": "Event 1",
    "description": "Lorem ipsum dolor sin amet",
    "category": "concert",
    "address": "Saint-Etienne",
    "start_time": "2016-10-18T12:26:31+02:00",
    "end_time": "2016-10-21T10:26:28+02:00",
    "distance": 1.5253045619377814,
    "latitude": 45.439695,
    "longitude": 4.3871779,
    "cover": {
      "small_url": "http://placehold.it/100",
      "medium_url": "http://placehold.it/300",
      "large_url": "http://placehold.it/600"
    },
    "url": "https://www.facebook.com/events/1122"
  },
  {...}
]
```

### Détail d'un événement

Retourne un événement en particulier

```
GET /events/:id?lat={latitude}&long={longitude}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  lat  |  float  |  Latitude de l'utisateur |
|  long  |  float  |  Longitude de l'utilisateur |
|  id  |  int  |  Identifiant de la capsule  |

Note : La latitude et la longitude de l'utilisateur sont obligatoire, pour calculer la distance entre l'événement et l'utilisateur

#### Réponse

Détail de l'événement

```
200 OK

{
  "id": 1,
  "name": "Event 1",
  "description": "Lorem ipsum dolor sin amet",
  "category": "concert",
  "address": "Saint-Etienne",
  "start_time": "2016-10-18T12:26:31+02:00",
  "end_time": "2016-10-21T10:26:28+02:00",
  "distance": 1.5253045619377814,
  "latitude": 45.439695,
  "longitude": 4.3871779,
  "cover": {
    "small_url": "http://placehold.it/100",
    "medium_url": "http://placehold.it/300",
    "large_url": "http://placehold.it/600"
  },
  "url": "https://www.facebook.com/events/1122"
}
```

## Parcours

### Liste des capsules appartenant à un parcours
Retourne une liste de capsules faisant partie d'un parcours, triées par ordre de proximité

```
GET /journeys?lat={latitude}&long={longitude}&radius={radius}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  lat  |  float  |  Latitude de l'utisateur |
|  long  |  float  |  Longitude de l'utilisateur |
|  radius  |  int  | [FACULTATIF] Rayon dans lequel on veut les capsules |

#### Réponse

```
200 Ok

[
  {
    "id": 1,
    "title": "Capsule 1",
    "summary": "Lorem ipsum",
    "address": "Saint-Etienne",
    "distance": 1.5253045619377814,
    "latitude": 45.439695,
    "longitude": 4.3871779,
    "tags": [
      "Rock",
      "Pop"
    ],
    "cover":
    {
      "small_url": "http://placehold.it/100",
      "medium_url": "http://placehold.it/300",
      "large_url": "http://placehold.it/600"
    },
    "resource_types": [
      "video",
      "playlist",
      "article",
      "book",
      "music",
      "podcast"
    ],
    "customer":
    {
      "id": 1,
      "name": "Customer 1",
      "email": "customer1@example.com",
      "address": "Saint-Etienne",
      "latitude": 45.439695,
      "longitude": 4.3871779
    },
    "journey":
    {
      "id": 1,
      "title": "Journey 1",
      "summary": "Lorem ispum dolor",
      "created_at": "2016-10-18T12:22:30+02:00",
      "updated_at": "2016-10-18T12:22:30+02:00",
      "center": [
        48.89275270021741,
        2.3425621466299567
      ],
      "radius": 5.041604629722108,
      "capsule_ids": [
        1,
        2
      ],
      "cover":
      {
        "small_url": "http://placehold.it/100",
        "medium_url": "http://placehold.it/300",
        "large_url": "http://placehold.it/600"
      }
    }
  },
  { ... }
]
```

### Détail d'un parcours

Retourne un parcours en particulier

```
GET /journeys/:id?lat={latitude}&long={longitude}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  lat  |  float  |  Latitude de l'utisateur |
|  long  |  float  |  Longitude de l'utilisateur |
|  id  |  int  |  Identifiant du parcours  |

Note : La latitude et la longitude de l'utilisateur sont obligatoire, pour calculer la distance entre les capsules et l'utilisateur

#### Réponse

Détail du parcours

```
200 OK

{
  "id": 1,
  "title": "Journey 1",
  "summary": "Lorem ispum dolor",
  "description": "Lorem ipsum dolor sin amet",
  "center": [
    48.84741270000001,
    2.3423381
  ],
  "radius": 7.073230889886872e-13,
  "cover": {
    "small_url": "http://placehold.it/100",
    "medium_url": "http://placehold.it/300",
    "large_url": "http://placehold.it/600"
  },
  "created_at": "2016-10-18T12:22:30+02:00",
  "updated_at": "2016-10-18T12:22:30+02:00",
  "customer":
  {
    "id": 4,
    "name": "Customer 4",
    "email": "customer4@example.com",
    "address": "Saint-Etienne",
    "latitude": 45.439695,
    "longitude": 4.3871779
  },
  "capsules": [
    {
      "id": 4,
      "title": "Capsule 1",
      "summary": "Lorem ipsum",
      "description": "Lorem ipsum dolor sin amet",
      "address": "Saint-Etienne",
      "distance": 1.5253045619377814,
      "latitude": 45.439695,
      "longitude": 4.3871779,
      "tags": [
        "Rock",
        "Pop"
      ],
      "cover":
      {
        "small_url": "http://placehold.it/100",
        "medium_url": "http://placehold.it/300",
        "large_url": "http://placehold.it/600"
      },
      "capsule_items": [
      {
        "id": 8,
        "position": 1,
        "description": "Lorem ipsum dolor sin amet",
        "resource":
        {
          "id": 87984,
          "resource_type": "Album",
          "provider": "1D touch",
          "title": "Une trace de vie",
          "cover":
          {
            "small_url": null,
            "medium_url": null,
            "large_url": null
          },
          "artists": [
            "Delphine Girard"
          ],
          "tracks": [
            {
              "id": 956142,
              "title": "Une trace de vie",
              "duration":
              {
                "iso_8601": "PT0H6M37S",
                "seconds": 397,
                "human": "6:37"
              },
              "track_number": 1,
              "explicit": false,
              "high_bitrate_url": "/divercities/tracks/956142/high",
              "low_bitrate_url": "/divercities/tracks/956142/low"
            },
            {...}
          ]
        }
      },
      {
        "id": 9,
        "position": 2,
        "description": "Lorem ipsum dolor sin amet",
        "resource":
        {
          "id": 15057,
          "resource_type": "Label",
          "provider": "1D touch",
          "name": "Guitare Vibration",
          "cover":
          {
            "small_url": null,
            "medium_url": null,
            "large_url": null
          },
          "description":
          {
            "en": "Lorem ipsum dolor sin amet",
            "fr": "Lorem ipsum dolor sin amet"
          }
        }
      }],
      "favorited": false,
      "liked": false,
      "customer":
      {
        "id": 5,
        "name": "Customer 1",
        "email": "customer1@example.com",
        "phone": "0477329562",
        "website": "http://example.com",
        "address": "Saint-Etienne",
        "latitude": 45.439695,
        "longitude": 4.3871779,
        "opening_time":
        {
          "wed_1_open": "08:00",
          "wed_1_close": "12:00",
          "wed_2_open": "15:00",
          "wed_2_close": "18:00",
          "thu_1_open": "08:00",
          "thu_1_close": "12:00",
          "thu_2_open": "14:00",
          "thu_2_close": "18:00",
          "fri_1_open": "12:00",
          "fri_1_close": "14:00",
          "sat_1_open": "15:00",
          "sat_1_close": "18:00"
        }
      },
      "editorialist":
      {
        "name": "Editorialist",
        "email": "editorialist@1d-lab.eu"
      }
    },
    {...}
  ]
}
```

## Likes

### Créer un like
Créé un "like" pour une capsule donnée

```
POST /likes

{
    like: {
        resource_type: 'capsule',
        resource_id: 3
    }
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  resource_type  |  string  | Type de resource à liker ('capsule', 'capsule_item' ou 'track') |
|  resource_id  |  string  | Identifient de la resource |

#### Réponse

```
201 Created

{
  "id": 318,
  "resource_type": "Divercities::Capsule",
  "resource_id": 3,
  "created_at": "2016-11-16T11:58:37+01:00",
  "updated_at": "2016-11-16T11:58:37+01:00"
}
```

### Supprimer un like
Détruit un "like" pour une capsule donnée

```
DELETE /likes/:id
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  id  |  int  | Identifient du like |

Vous trouverez cet identifiant en utilisant le champ `like_id` qui est retourné dans les données d'une resource liké.
Ex: vous aurez un champ `like_id` dans le retour d'une requête vers une capsule (`/capsules/3` par ex) si cette capsule a été liké par l'utilisateur. En revanche, si il ne l'a pas liké, ce champ ne sera pas présent dans la réponse.

#### Réponse

```
200 Ok
```

ou 

```
400 Bad Request
```

## Favoris

### Liste des favoris
Retourne la liste des capsules présentes dans les favoris de l'utilisateur

```
GET /favorites?lat={lat}&long={long}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
| lat  |  float  | Latitude de l'utilisateur |
| long  |  float  | Longitude de l'utilisateur |

Note: La latitude et la longitude sont nécessaire au calcul de la distance entre l'utilisateur et la capsule

#### Réponse
```
200 Ok

[
  {
    "id": 3,
    "resource_type": "Capsule",
    "resource":
    {
      "id": 10,
      "title": "Capsule 1",
      "summary": "Lorem ipsum",
      "address": "Saint-Etienne",
      "latitude": 45.439695,
      "longitude": 4.3871779,
      "tags": [
        "Rock",
        "Pop"
      ],
      "cover":
      {
        "small_url": "http://placehold.it/100",
        "medium_url": "http://placehold.it/300",
        "large_url": "http://placehold.it/600"
      },
      "favorited": true,
      "favorite_id": 4,
      "liked": false
    },
    "created_at": "2016-10-26T12:41:22+02:00",
    "updated_at": "2016-10-26T12:41:22+02:00"
  },
  {
    "id": 4,
    "resource_type": "Journey",
    "resource":
    {
      "id": 4,
      "title": "Journey 1",
      "summary": "Lorem ispum dolor",
      "description": "Lorem ipsum dolor sin amet",
      "customer":
      {
        "id": 16,
        "name": "Customer 4",
        "email": "customer4@example.com",
        "phone": "0477329562",
        "website": "http://example.com",
        "address": "Saint-Etienne",
        "latitude": 45.439695,
        "longitude": 4.3871779,
        "opening_time":
        {
          "wed_1_open": "08:00",
          "wed_1_close": "12:00",
          "wed_2_open": "15:00",
          "wed_2_close": "18:00",
          "thu_1_open": "08:00",
          "thu_1_close": "12:00",
          "thu_2_open": "14:00",
          "thu_2_close": "18:00",
          "fri_1_open": "12:00",
          "fri_1_close": "14:00",
          "sat_1_open": "15:00",
          "sat_1_close": "18:00"
        }
      }
    },
    "created_at": "2016-10-26T12:41:22+02:00",
    "updated_at": "2016-10-26T12:41:22+02:00"
  }
]
```

### Ajouter aux favoris
Ajoute la capsule donnée aux favoris pour un utilisateur donné

```
POST /favorites

{
  favorite: {
    resource_type: 'capsule',
    resource_id: 3
  }
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  favorite[resource_type]  |  string  | Type de resource du favoris (`'capsule'` (capsule) ou `'journey'` (parcours))  |
|  favorite[resource_id]  |  integer  | Identifient de la resource |

#### Réponse

```
201 Created

{
  "id": 1742,
  "resource_type": "Capsule",
  "resource":
  {
    "id": 3,
    "title": "Capsule 39",
    "summary": "Lorem ipsum",
    "address": "Saint-Etienne",
    "latitude": 45.439695,
    "longitude": 4.3871779,
    "tags": [],
    "cover":
    {
      "small_url": "http://placehold.it/100",
      "medium_url": "http://placehold.it/300",
      "large_url": "http://placehold.it/600"
    },
    "favorited": true,
    "favorite_id": 1742,
    "liked": false
  },
  "created_at": "2016-11-16T12:01:08+01:00",
  "updated_at": "2016-11-16T12:01:08+01:00"
}
```

### Supprimer des favoris
Supprime la capsule donnée des favoris de l'utilisateur

```
DELETE /favorites/:id
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  id  |  int  | Identifient du favoris |

#### Réponse

```
204 No Content
```

ou

```
400 Bad Request
```

## Favoris 1D touch

### Liste des favoris 1D touch
Retourne la liste des favoris 1D touch, incluant : ses propres playlists, ses playlists favorites et ses albums favoris

```
GET /v1/favorites/1dtouch
```

#### Réponse
```
200 Ok

[
    {
        "type": "Album",
        "id": 2,
        "title": "Album 1",
        "cover": {
            "small_url": "http://placehold.it/100",
            "medium_url": "http://placehold.it/300",
            "large_url": "http://placehold.it/600"
        },
        "author": "Chuck Norris"
    },
    {
        "type": "Playlist",
        "id": 1008,
        "title": "Playlist 2",
        "cover": {
            "small_url": "https://unsplash.it/170/65?random",
            "medium_url": "https://unsplash.it/340/130?random",
            "large_url": "https://unsplash.it/580/260?random"
        },
        "author": "Chuck Norris"
    },
    {...}
]
```

### Liste des tracks d'un favori 1D touch
Retourne la liste des tracks d'un favori 1D touch.
Utiliser les champs `type` et `id` du favoris pour réaliser la requête

```
GET /v1/favorites/1dtouch/:type/:id/tracks
```

#### Réponse
```
200 Ok

[
    {
        "id": 956145,
        "resource_type": "Track",
        "provider": "1D touch",
        "title": "Il pleure sur mon cœur paul verlaine, 1844-1896 romances sans paroles",
        "artists": [
            "Delphine Girard"
        ],
        "duration":
        {
            "iso_8601": "PT0H11M7S",
            "seconds": 667,
            "human": "11:07"
        },
        "track_number": 4,
        "explicit": false,
        "high_bitrate_url": "/divercities/tracks/956145/high",
        "low_bitrate_url": "/divercities/tracks/956145/low",
        "cover":
        {
            "small_url": "https://unsplash.it/170/65?random",
            "medium_url": "https://unsplash.it/340/130?random",
            "large_url": "https://unsplash.it/580/260?random"
        }
    },
    {...}
]
```

## Recherche

### Rechercher une capsule
Retourne un tableau de capsules correspondant aux critères de recherche, filtrés par ordre de proximité.
Cette ressource est paginée.

```
GET /v1/search?query={query}&scope={scope}&radius={radius}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  query  |  string | Query de recherche (Cherche sur les champs titre, tags, et résumé des capsules) |
|  scope  |  string | Scope de rechercher (capsules, journeys) |
|  radius  |  integer | [Facultatif] Rayon de recherche en km |

Note:
* lorsque le scope est définit à `capsules`, toutes les capsules correspondant au `query` dans le rayon `radius` seront reotournées.
* lorsque le scope est définit à `journeys`, les capsules qui seront retournées correspondront aux capsules **qui font parties d'un parcours** et qui correspondent également aux paramètres `query` et `radius`
* Comme pour le endpoint [GET /v1/capsules](#liste-des-capsules), si le paramètre `radius` est fourni, les capsules
  situées dans des zones trop denses ne seront pas retournées, et à la place des objets clusters seront donnés. Voir la *Note 3* 
  pour le endpoint `GET /v1/capsules`.


#### Réponse

* Pour un scope à `capsules`

```
200 Ok

{
  "capsules": [  
    {
      "id": 4,
      "title": "Capsule 1",
      "summary": "Lorem ipsum",
      "address": "Saint-Etienne",
      "distance": 1.5253045619377814,
      "latitude": 45.439695,
      "longitude": 4.3871779,
      "tags": [
        "Rock",
        "Pop"
      ],
      "cover":
      {
        "small_url": "http://placehold.it/100",
        "medium_url": "http://placehold.it/300",
        "large_url": "http://placehold.it/600"
      },
      "favorited": false,
      "liked": false
    }
  ],
  "clusters": [
    {
      "latitude": 48.856614,
      "longitude": 2.3522219,
      "nb_items": 12
    }, {
      "latitude": 48.8632114,
      "longitude": 2.31122219,
      "nb_items": 4
    }
  ]
}
```

* Pour un scope à `journeys`

```
200 Ok

{
  "capsules": [
    {
      "id": 42,
      "title": "Concrete",
      "summary": "Ecrin mythique pour films cultes",
      "address": "13 Rue Victor Cousin, 75005 Paris",
      "distance": 407.8004210639356,
      "latitude": 48.8474127,
      "longitude": 2.3423381,
      "tags": [
        "Paris",
        "5ème arrondissement",
        "Panthéon",
        "Place du Panthéon",
        "Mouffetard",
        "Jardins du Luxembourg",
        "Luxembourg",
        "art et essai",
        "librairie",
        "nouvelle vague",
        "Deneuve",
        "Sartre",
        "Prévert",
        "Audiard"
      ],
      "resource_types": [
        "video",
        "playlist",
        "article",
        "book",
        "music",
        "podcast"
      ],
      "cover":
      {
        "small_url": "https://unsplash.it/170/65?random",
        "medium_url": "https://unsplash.it/340/130?random",
        "large_url": "https://unsplash.it/580/260?random"
      },
      "customer":
      {
        "id": 42,
        "name": "Le cinéma du Panthéon",
        "email": "cinemadupantheon@yahoo.fr",
        "phone": "+33140460121",
        "website": "http://www.whynotproductions.fr/pantheon/",
        "address": "13 Rue Victor Cousin, 75005 Paris",
        "latitude": 48.8474127,
        "longitude": 2.3423381,
        "opening_time":
        {}
      },
      "journey":
      {
        "id": 7,
        "title": "Journey 1",
        "summary": "Lorem ispum dolor",
        "center": [
          48.84741270000001,
          2.3423381
        ],
        "radius": 7.073230889886872e-13
        },
        "cover":
        {
          "small_url": "https://unsplash.it/170/65?random",
          "medium_url": "https://unsplash.it/340/130?random",
          "large_url": "https://unsplash.it/580/260?random"
        },
        "resource_types": [
          "video",
          "playlist",
          "article",
          "book",
          "music",
          "podcast"
        ],
        "created_at": "2017-01-11T10:52:26+01:00",
        "updated_at": "2017-01-11T10:52:26+01:00",
        "capsules": [
          {
            "id": 1,
            "latitude": 48.8474127,
            "longitude": 2.3423381
          },
          {
            "id": 7,
            "latitude": 48.9380927,
            "longitude": 2.3427866
          }
        ]
      }
    }
  ],
  "clusters": [
    {
      "latitude": 48.856614,
      "longitude": 2.3522219,
      "nb_items": 12
    }, {
      "latitude": 48.8632114,
      "longitude": 2.31122219,
      "nb_items": 4
    }
  ]
}
```

## Radios

Chacun des appels API concernant les radios peut renvoyer l'erreur suivante : 

```
503 Service unavailable

{
  "error": "The account isn't linked to a niland account (necessary for radio functionalities). We try to resolve the problem, try again later."
}
```

### Récupérer les chansons d'une radio

Retourne un tableau de chansons pour la radio choisie

```
GET /radios?category={category}&tempo={tempo}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  category  |  string | Catégorie de la radio parmis : with_friends - romantic - studious - rest - party - news - moving - sport |
|  tempo  |  string | [FACULTATIF] Tempo de la radio parmis : slow - normal - fast  |

#### Réponse

```
200 Ok

{
  id: 3,
  category: 'with_friends',
  tempo: '',
  tracks: [
    {
      "id": 956145,
      "resource_type": "Track",
      "provider": "1D touch",
      "title": "Il pleure sur mon cœur paul verlaine, 1844-1896 romances sans paroles",
      "artists": [
        "Delphine Girard"
      ],
      "duration":
      {
        "iso_8601": "PT0H11M7S",
        "seconds": 667,
        "human": "11:07"
      },
      "track_number": 4,
      "explicit": false,
      "high_bitrate_url": "/divercities/tracks/956145/high",
      "low_bitrate_url": "/divercities/tracks/956145/low",
      "cover":
      {
        "small_url": null,
        "medium_url": null,
        "large_url": null
      }
    },
    {...}
  ]
}
```

Note: Vous pouvez refaire la même requête sur cet endpoint pour récupérer des nouvelles chansons.
Note 2: Vous aurez besoin de l'identifiant de la radio pour nous signaler quand l'utilisateur saute une chanson.

### Récupérer de nouvelles chansons pour une radio existante

Retourne un tableau de chansons pour la radio choisie

```
GET /radios/:id/next
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  id  |  integer | Identifiant de la radio pour laquelle vous voulez récupérer de nouvelles chansons |

#### Réponse

```
200 Ok

[
  {
    "id": 956145,
    "resource_type": "Track",
    "provider": "1D touch",
    "title": "Il pleure sur mon cœur paul verlaine, 1844-1896 romances sans paroles",
    "artists": [
      "Delphine Girard"
    ],
    "duration":
    {
      "iso_8601": "PT0H11M7S",
      "seconds": 667,
      "human": "11:07"
    },
    "track_number": 4,
    "explicit": false,
    "high_bitrate_url": "/divercities/tracks/956145/high",
    "low_bitrate_url": "/divercities/tracks/956145/low",
    "cover":
    {
      "small_url": null,
      "medium_url": null,
      "large_url": null
    }
  },
  {...}
]
```


### Notifier d'une chanson passée

Lorsque l'utilisateur clique sur "titre suivant", vous devez nous notifier de ce comportement afin d'améliorer les résultats que nous reverrons pour cet utilisateur.

```
POST /radios/:id/skips

{
  track_id: 1234
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  id  |  integer | Identifiant de la radio pour laquelle l'utilisateur a sauté une chanson |
|  track_id  |  integer | Identifiant de la chanson que l'utilisateur a sauté |

#### Réponse

```
204 No Content
```

### Notifier d'un like sur une chanson 

Lorsque l'utilisateur clique sur "like", vous devez nous notifier de ce comportement afin d'améliorer les résultats que nous reverrons pour cet utilisateur.

```
POST /radios/:id/likes

{
  track_id: 1234
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  id  |  integer | Identifiant de la radio pour laquelle l'utilisateur a like une chanson |
|  track_id  |  integer | Identifiant de la chanson que l'utilisateur a liké |

#### Réponse

```
204 No Content
```

### Notifier d'un dislike sur une chanson 

Lorsque l'utilisateur clique sur "dislike", vous devez nous notifier de ce comportement afin d'améliorer les résultats que nous reverrons pour cet utilisateur.

```
POST /radios/:id/dislikes

{
  track_id: 1234
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  id  |  integer | Identifiant de la radio pour laquelle l'utilisateur a dislike une chanson |
|  track_id  |  integer | Identifiant de la chanson que l'utilisateur a disliké |

#### Réponse

```
204 No Content
```


### Notifier d'un ban sur une chanson 


```
POST /radios/:id/bans

{
  track_id: 1234
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  id  |  integer | Identifiant de la radio pour laquelle l'utilisateur a banni une chanson |
|  track_id  |  integer | Identifiant de la chanson que l'utilisateur a banni |

#### Réponse

```
204 No Content
```


### Notifier de la mise en favori d'une chanson 


```
POST /radios/:id/favorites

{
  track_id: 1234
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  id  |  integer | Identifiant de la radio pour laquelle l'utilisateur a ajouté une chanson en favori |
|  track_id  |  integer | Identifiant de la chanson que l'utilisateur a iajouté en favori |

#### Réponse

```
204 No Content
```


## Statistiques d'écoutes

### Nouvelle statistique d'écoute
Retourne la statistique d'écoute nouvellement créée
```
POST /listenings

{
  listening: {
    track_id: 3580,
    three_seconds: true,
    thirty_seconds: false,
    fifty_percents: false,
    ninety_five_percents: false,
    listened_at: "2016-10-25T13:08:35+02:00",
    divercities_capsule_id: 3
  }
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  listening[track_id]  |  integer | Identifiant de la chanson |
|  listening[listened_at]  |  integer | Date correspondant au moment ou la chanson a été jouée (au format ISO 8601) |
|  listening[divercities_capsule_id]  |  integer | Identifiant de la capsule de laquelle provient la chanson |
|  listening[three_seconds]  |  boolean | [Facultatif] True pour signifier que la chanson a été écoute au moins 3 secondes  |
|  listening[thirty_seconds]  |  boolean | [Facultatif] True pour signifier que la chanson a été écoute au moins 30 secondes  |
|  listening[fifty_percents]  |  boolean | [Facultatif] True pour signifier que la chanson a été écoute au moins 50% de sa durée totale  |
|  listening[ninety_five_percents]  |  boolean | [Facultatif] True pour signifier que la chanson a été écoute au moins 95% de sa durée totale  |

Note : Pour créer la statistique d'écoute, vous pouvez seulement envoyer les paramètres `listening[track_id]`, `listening[listened_at]` et `listening[divercities_capsule_id]`. Le champ `listening[three_seconds]` est initialisé par défaut à `true`, tandis que les autres sont à `false` par defaut.
Exemple :
```
POST /listenings

{
  listening: {
    track_id: 3580,
    listened_at: "2016-10-25T13:08:35+02:00",
    divercities_capsule_id: 3
  }
}
```

retournera la même réponse que la requête précédente.

#### Réponse

```
201 Created

{
  "id": 23,
  "track_id": 3580,
  "divercities_user_id": 1770,
  "divercities_capsule_id": 3,
  "three_seconds": true,
  "thirty_seconds": false,
  "fifty_percents": false,
  "ninety_five_percents": false,
  "listened_at": "2016-10-25T13:08:35+02:00", 
  "created_at": "2016-10-25T13:08:37+02:00",
  "updated_at": "2016-10-25T13:08:37+02:00"
}
```

### Mise à jour d'une statistique d'écoute
Retourne la statistique d'écoute mise à jour
```
PUT | PATCH /listenings/:id

{
  listening: {
    track_id: 23,
    divercities_capsule_id: 3,
    three_seconds: true,
    thirty_seconds: true,
    fifty_percents: false,
    ninety_five_percents: false
  }
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  listening[track_id]  |  integer | [Facultatif] Identifiant de la chanson |
|  listening[divercities_capsule_id]  |  integer | [Facultatif] Identifiant de la capsule de laquelle provient la chanson |
|  listening[three_seconds]  |  boolean | [Facultatif] True pour signifier que la chanson a été écoute au moins 3 secondes  |
|  listening[thirty_seconds]  |  boolean | [Facultatif] True pour signifier que la chanson a été écoute au moins 30 secondes  |
|  listening[fifty_percents]  |  boolean | [Facultatif] True pour signifier que la chanson a été écoute au moins 50% de sa durée totale  |
|  listening[ninety_five_percents]  |  boolean | [Facultatif] True pour signifier que la chanson a été écoute au moins 95% de sa durée totale  |

Notes : De la même façon que pour la création d'une statistique d'écoute, vous pouvez envoyer que le champ que vous voulez mettre à jour. Par exemple :
```
PUT /listenings/:id

{
  listening: {
    thirty_seconds: true
  }
}
```

Retournera la même réponse que la requête précédente également.
De plus, les champs `track_id`, `listened_at` et `divercities_capsule_id` ne sont plus obligatoire, la statistique d'écoutes étant déjà créé, et contenant déjà ces informations.

#### Réponse

```
200 Ok

{
  "id": 30,
  "track_id": 3591,
  "divercities_capsule_id": 3,
  "divercities_user_id": 1783,
  "three_seconds": true,
  "thirty_seconds": true,
  "fifty_percents": false,
  "ninety_five_percents": false,
  "created_at": "2016-10-25T13:14:00+02:00",
  "updated_at": "2016-10-25T13:14:14+02:00"
}
```

## Statistiques de visite

### Nouvelle statistique de visite
Retourne un code http `201 Created` ou `400 Bad request` en fonction de la validité des paramètres associés.
```
POST /visits

{
  visit: {
    visited_at: "2016-10-25T13:08:35+02:00",
    divercities_external_resource_id: 5
  }
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  visit[divercities_external_resource_id]  |  integer | Identifiant de la resource externe |
|  visit[visited_at]  |  string | Date correspondant au moment ou l'utilisateur a ouvert la webview (au format ISO 8601) |

#### Réponse

```
201 Created
```

## Mode hors ligne
Ces endpoints servent à nous notifier lorsqu'un utilisateur met ou enlève une capsule du mode hors ligne

### Ajouter au mode hors ligne
Nous notifie de la mise en mode hors ligne d'une capsule donnée, pour un utilisateur donné

```
POST /capsule/:capsule_id/offline
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  capsule_id  |  integer  | Identifiant de la capsule que l'utilisateur connecté rend disponible hors ligne  |

#### Réponse

```
201 Created
```

ou 

```
400 Bad Request
```

### Supprimer du mode hors ligne
Nous notifie que l'utilisateur authentifié a supprimé une capsule du mode hors ligne

```
DELETE /capsule/:capsule_id/offline
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  capsule_id  |  integer  | Identifient de la capsule |

#### Réponse

```
204 No Content
```

ou

```
400 Bad Request
```

## Feedbacks

### Créer un feedback
Crée un feedback pour un utilisateur donné

```
POST /feedbacks

{
    feedback: {
        review: 'This is the feedback review, optionnal',
        note: 4.5
    }
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  review  |  string  | [FACULTATIF] Feedback de l'utilisateur |
|  note  |  float  | Note de l'app (sur 5) |

#### Réponse

```
201 Created
```

ou

```
400 Bad Request
```


## Questions (profiling)

### Liste des questions non posées
Récupère la liste des questions auxquelles l'utilisateur n'a pas répondues, dans la mesure où aucune question ne lui a été proposée pendant 5jours.

```
GET /v1/profiling/questions

[
    {
        id: 2,
        label: "Tu aimes les films de gladiateurs ?",
        multiple: false,
        question_type: "TrueFalse",
        "illustration": {
          "small_url": "http://assets-staging.divercities.eu/divercities/questions/27/small_260.jpeg",
          "medium_url": "http://assets-staging.divercities.eu/divercities/questions/27/medium_260.jpeg",
          "large_url": "http://assets-staging.divercities.eu/divercities/questions/27/large_260.jpeg"
        },
        answers: [
            {
                id: 3,
                label: "Oui",
    value: true
            },
            {
                id: 4,
                label: "Non",
    value: false
            }
        ]
    },
    {
        id: 5,
        label: "Tu aimes la ouich lorraine ?",
        multiple: false,
        question_type: "TrueFalse",
        "illustration": {
          "small_url": "http://assets-staging.divercities.eu/divercities/questions/27/small_260.jpeg",
          "medium_url": "http://assets-staging.divercities.eu/divercities/questions/27/medium_260.jpeg",
          "large_url": "http://assets-staging.divercities.eu/divercities/questions/27/large_260.jpeg"
        },
        answers: [
            {
                id: 7,
                label: "Oui",
                value: true
            },
            {
                id: 8,
                label: "Non",
                value: false
            }
        ]
    }
]
```
Note: `multiple` indique la possibilité ou non de donner plusieurs réponse à la question (toujours `false` dans un premier temps)

Note2: `question_type` (toujours `TrueFalse` dans un premier temps) indique le type de question (permet de varier l'affichage des propositions)

| Type de question | Description |
|  ----- | ------ |
|  TrueFalse  | Pour les questions binaires de type vrai/faux, oui/non  |
|  Pick  | Pour les questions qui demandent de choisir une des propositions : Blues / Reggae / Funk  |

Note3: `/v1/profiling/questions?all` permet de récupérer la liste des questions, même pendant la période des 5 jours.

### Répondre à une question
Enregistre une réponse

```
POST /v1/profiling/users_answers

{
    answer: {
        question_id: 2,
        answer_ids: [3]
   }
}
```

#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  question_id  |  integer  | id de la question posée |
|  answer_ids  |  integer (array)  | id de la ou des réponses (une seule réponse si `multiple` vaut false |


### Passer une question
Passer une question, sans répondre.

```
    GET /v1/profiling/questions/:question_id/skip
```

#### Réponse

```
200 Ok
```

ou

```
400 Bad Request
```


### Notifier qu'une question est posée
Lorsque l'on affiche une question, notifier le backend.
Cet appel repousse à 5 jours la prochaine salve de questions, c'est-à-dire que pendant 5 jours la liste des questions sera vide.

```
    GET /v1/profiling/questions/:question_id/asked
```

#### Réponse

```
200 Ok
```

ou

```
400 Bad Request
```

## Activités

### Liste des activités

```
GET /v1/iwant/activities

[{
  "slug": "cinema",
  "label": "Cinéma",
  "description": "Sortir au cinéma",
  "image": {
    "small_url": "http//foo.bar/small",
    "medium_url": "http//foo.bar/medium",
    "large_url": "http//foo.bar/large"
  }
},
...
]
```

### Liste des capsules par activité

`GET /iwant/activities/:activity_slug?lat={latitude}&long={longitude}&radius={radius}` 

Avec `:activity_slug` valant la propriété `slug` de l'objet [activité](#liste-des-activités). Example `GET /iwant/activities/cinema`.


#### Paramètres

| Nom | Type | Description  |
| ------ | ------ | ----- |
|  lat  |  float  |  Latitude de l'utisateur |
|  long  |  float  |  Longitude de l'utilisateur |
|  radius  |  integer  | [FACULTATIF] Rayon dans lequel on veut les capsules |


#### Réponse

Note : En cas de requête pour une activité non existante, renvoie une liste vide avec status 200.

Tableau de capsules, triées et paginées par ordre de proximité

```
Status: 200 OK

[
  {
    "id": 3,
    "title": "Capsule 1",
    "summary": "Lorem ipsum",
    "address": "Saint-Etienne",
    "distance": 1.5253045619377814,
    "latitude": 45.439695,
    "longitude": 4.3871779,
    "customer": {
      "name": "Le Fil",
      "id": 4
    },
    "categories": [
      "Cinéma"
    ],
    "tags": [
      "Rock",
      "Pop"
    ],
    "cover": {
      "small_url": "http://placehold.it/100",
      "medium_url": "http://placehold.it/300",
      "large_url": "http://placehold.it/600"
    }
  }, {
    "id": 4,
    "title": "Capsule 2",
    "summary": "Lorem ipsum",
    "address": "Paris",
    "distance": 408.4604936240818,
    "latitude": 48.856614,
    "longitude": 2.3522219,
    "customer": {
      "name": "Le Fil",
      "id": 4
    },
    "tags": [
      "Reggae",
      "Ragga",
      "Ska"
    ],
    "cover": {
      "small_url": "http://placehold.it/100",
      "medium_url": "http://placehold.it/300",
      "large_url": "http://placehold.it/600"
    }
  }
]
```
