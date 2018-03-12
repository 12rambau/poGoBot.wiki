# creation du serveur discord

La première étape consiste évidement à creer votre serveur discord. Ce dernier doit respecter une certaine structure minimale pour fonctionner correctement avec le poGoBot.

## creation du serveur source

## creation des rôles
### modérateur
avan même de creer de nouveau salon nous alons d'abord nous attardés sur les rôles. Pour que le salon soit géré correctement je vous suggère fortement de creer un rôle de modérateur. il devra s'appeler `modo` et héritera des privilèges de `@everyone`on lui permettra cependant de gerer les messages des autres utilisateurs et des bot. voici les champs à modifier :
- prout
- prout 2
- prout 3

### équipes
Pokemon Go s'articule autour de 3 équipes il conviendra donc de leur attribuer des rôles spécifiques. Nous allons donc creer 3 rôle dont les nom devront être :
- bravoure
- intuition
- sagesse

je vous invite à leur attribuer leur couleurs respectives pour plus de simplicité dans la lecture des membres de votre discord

## creation des salons
### admin
Admin est un sous-salon dans lequel on placera les salons de gestion des bots
il se présente comme suis et possede des restriction fortes. seul les bots et les admins seront autorisé à écrire dans ces salons.
### raid
raid est le salon le plus important. il vous permettra de gerer et de visualiser tous les raids en cours.
je vous conseil de creer un groupe dans lequel vou sinstallerez ce salon.
tous les joueurs doivent pouvoir écrire dans ce salon
### gymhuntr (facultatif)
Pour l'instant le poGoBot ne peut pas lire les information du gymHuntrBot. Je vous suggère quand même de le creer car il est très pratique. Creer donc un salon gymHuntr. les privilèges de ce salon doivent être extremement restricitifs

on installe ensuite le gymHuntrBot. rdv à cette adresse et autorisez le bot en question
reglez ensuite ses paramettre sur votre region à l'aide de la commande `bite`

## accueil
un salon accueil doit être creer pour permettre la gestion des membres par le bot. Il servira aussi de salon d'accueil pour les nouveaux arrivant. Copiez le message d'intro de cette [doc](prout) ou écrivez simplement le votre.

## team
dans un sous salon `team`vous creerez 3 salon privés qui permettront aux membres de chaque team de communiquer entre eux. nomez les comme bon vous semble. Il me parait toutefois judicieux de les nommer :
- bravoure
- intuition
- sagesse

Ces salon seront des salons privé. reglez donc la confidentialité de chacun à un rôle uniquement en lecture et en écriture. L'exemple suivant montre le paramettrage du salon `sagesse`. faites de même pour les 2 autres couleurs

on est tout bon on peut passer à la suite : [creation bot discord](admin/bot_create)
