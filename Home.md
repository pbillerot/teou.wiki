
# Bienvenue dans l'application TEOU

Une application toute simple qui va vous permettre de visualiser votre position ou la position de votre contact sur une carte OpenStreetMap.

## Son principe

Pour connaître la position de votre contact, 
l'application va émettre un `SMS teou` vers le n° de téléphone de votre contact 
que vous aurez préalablement saisi dans l'application'.

Si votre contact a lui aussi installé l'application TEOU sur son smartphone ANDROID,
l'application va réagir au SMS et vous répondra en transmettant la position de l'appareil du contact.

A la réception de la réponse, la position de l'appareil de votre contact sera affichée sur la carte.
L'application utilise le portail `osmand.net` pour afficher la carte el la position.
La réponse au `SMS teou` sera de la forme 
``
SUILA http://osmand.net/go?z=<zoom>&lat=<lalitude>&lon=<longitude> 
``

## La page de l’application

L'application ne propose qu'une seule page.

![](https://github.com/pbillerot/teou/blob/master/app/src/main/assets/images/ecran1.png)

En haut à droite le **menu**

- **Contact** pour renseigner le n° de téléphone de votre contact.
- **Obtenir la position du contact** pour envoyer un SMS au contact et en retour obtenir la position de son appareil
- **Dernière position du contact** pour réafficher la dernière position du contact obtenu
- **Quitter** pour quitter définitivement l'application. L'application ne surveillera plus l'arrivée de SMS

En bas

- le bouton **bleu** qui va interroger le GPS et afficher votre position sur la carte
- le bouton **rouge** qui va demander la position de votre contact via un SMS et l'afficher sur la carte dès la réception du SMS de réponse
 `SUILA http://osmand.net/go?...`. 

## Avertissements

Pour bénéficier de toutes les fonctionnalités, il faudra autoriser l'application :

- recevoir et envoyer des SMS
- voir vos contacts
- accès complet au réseau
- accéder à votre position

_Pour pouvoir réagir à la réception de SMS sur l’appareil, 
l’application sera toujours active. 
Une icône dans la barre de notification de l’appareil permet à tous moments d'afficher l’application en avant plan et de l'arrêter via le menu **Quitter**'._

Dès que vous aurez démarré l'application TEOU sur votre smartphone 
toute personne pourra connaître votre position en vous envoyant simplement un SMS avec comme contenu `teou`.

L'application va réagir à ce SMS et renvoyer votre position dans une SMS sous la forme

``
SUILA http://osmand.net/go?z=15&lat=46.3844553&lon=-0.2544898 
``

Il suffira alors au demandeur de cliquer sur le lien pour visualiser votre position dans son navigateur internet.

En résumé, pour connaître votre position, il n'est pas nécessaire d'avoir installé TEOU sur son smartphone ANDROID, IOS ou Windows.





.
