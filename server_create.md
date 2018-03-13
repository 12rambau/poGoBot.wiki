# creation du serveur discord

La première étape consiste évidement à creer votre serveur discord. Ce dernier doit respecter une certaine structure minimale pour fonctionner correctement avec le poGoBot.

## creation du serveur source

évidement la première étape est de se creer un compte sur discord. pour ça je vous invite à vou srendre directement sur leur [page](https://discordapp.com/login) et de vous creer un compte.

on va ensuite creer un server depuis cette [page](https://discordapp.com/channels/@me) en cliquant sur le bouton `+`
![landing_page](landing_page.png)

- choisissez **creer un serveur**
Ce serveur sera le pilier de votre communauté, choisissez son nom avec soin et metez une photo de là ou vous habitez.
Ne vous trompez pas dans la selection de la région.
![creer_server](creer_server.png)

votre server est alors bien vide mais nous allons le peupler de salons qui seront le minimum vital pour le bon fonctionnement du server. ![empty_server](empty_server.png)


## creation des rôles
### modérateur
avan même de creer de nouveau salon nous alons d'abord nous attardés sur les rôles. cliquez en haut à gauche sur le chevron à côté du nom de votre server et suivez **parametres du server -> Rôles**

Pour que le salon soit géré correctement je vous suggère fortement de creer un rôle de modérateur. il devra s'appeler `@modo` et héritera des privilèges de `@everyone`on lui permettra cependant de gerer les messages des autres utilisateurs et des bot. voici les champs à modifier :
- permettre à tous le monde de @mention ce rôle
- gerer les salons
- expulser des membres
- bannir des membres
- gerer les messages

### équipes
Pokemon Go s'articule autour de 3 équipes il conviendra donc de leur attribuer des rôles spécifiques. Nous allons donc creer 3 rôles dont les noms devront êtres :
- bravoure
- intuition
- sagesse  

Ils héritent des mêmes privilèges que le rôle @everyone.
je vous invite à leur attribuer leur couleurs respectives pour plus de simplicité dans la lecture des membres de votre discord

voilà un aperçut de ce à quoi doit ressemblé votre liste de rôle.
![role_list](role_list.png)

Pour l'instant nous avons besoin d'une seconde série de 3 rôle sans couleurs pour garder en mémoire les transferts lorsque le bot sera en veille. Créez donc 3 rôle héritant de @everyone avec ces 3 noms :
- almost_bravoure
- almost_sagesse
- almost_intuition
 
> :warning: l'ordre au sein de cette liste definit l'ordre de priorité.   

> :warning: si vous n'avez pas le même ordre vous pouvez en changer en déplaçant les @modo au dessus des team (un simple drag'n'drop suffit)


## creation des salons
### admin
Admin est un sous-salon dans lequel on placera les salons de gestion des bots
il se présente comme suit et possede des restrictions fortes. seul les bots et les admins seront autorisé à écrire dans ces salons.
![admin_permission](admin_permission.png)
### raid
raid est le salon le plus important. il vous permettra de gerer et de visualiser tous les raids en cours.
tous les joueurs doivent pouvoir écrire dans ce salon.

### gymhuntr (facultatif)
Pour l'instant le poGoBot ne peut pas lire les information du gymHuntrBot. Je vous suggère quand même de le creer car il est très pratique. Creer donc un salon gymHuntr. les privilèges de ce salon doivent être extremement restricitifs puisque seul le gymhuntrbot doit pouvoir écrire dedans. Je vous invite à suivre les liens de ce [forum reddit](https://www.reddit.com/r/pokemongodev/comments/6lrd0j/huntrbot_gymhuntrbot_free_discord_bots_for/) pour réaliser son installation dans votre salon

> :warning: n'oubliez pas de regler le gymhuntrBot sur votre localisation géographique avant de le mettre en marche

### accueil
un salon accueil doit être creer pour permettre la gestion des membres par le bot. Il servira aussi de salon d'accueil pour les nouveaux arrivant.  
Copiez le message d'intro de cette [doc](prout) dans le salon #admin ou écrivez simplement le votre.

> :warning: si vous décidez d'écrire votre propre message d'info il devra tout de même commencer par !intro pour être envoyer par le bot à chaque nouvel arrivant

### team
dans un sous salon `team` vous creerez 3 salons privés qui permettront aux membres de chaque team de communiquer entre eux. nomez les comme bon vous semble. Il me parait toutefois judicieux de les nommer :
- bravoure
- intuition
- sagesse

Ces salon seront des salons privé. reglez donc la confidentialité de chacun à un rôle uniquement en lecture et en écriture. L'exemple suivant montre le paramettrage du salon `sagesse`. faites de même pour les 2 autres couleurs

![sagesse_permission](sagesse_permission.png)

## résumé
à l'issu de ce montage votre server doit ressembler à ce dernier :
![server_salons](server_salon.png)


on est tout bon on peut passer à la suite : [creation bot discord](admin/bot_create)