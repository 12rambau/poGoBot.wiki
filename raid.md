# gestion des raid avec PoGoBot

le PoGoBot est un bot python à destination d'une communauté pokémon qui envisage de s'organiser à travers un server discord. ce dernier permet de gérer les raid de leur création à leur destruction et les membres lors de leur arrivé sur le serveur. Le pilotage du PoGoBot se fait par le bia de commande à taper directement dans les salons discord.  
> :warning: prenez gardes certaines commande ne peuvent pas être taper dans n'importe quel salon.  
> :warning: sauf mention contraire les commandes tapé par les utilisateurs seront retirés par le bot    

[retour home](home)/[retour gestion_membre](user/user)

## creer un raid
### creer un raid déjà éclos
placez vous dans le salon **`#raid`** tapez la commande **`!add [pokeName] [heure_de_fin => hh:mm] [lieu]`**  
le Bot va creer un embed dans le salon décrivant les principales carractéristiques du Raid.
Le bot va créer un nouveau salon **`#[id]_[pokemonName]_[nbParticipant]`** avec ce même embed épinglé.
![add_raid](add_raid.png)
### creer un raid pas encore éclos
placez vous dans le salon`#raid` tapez la commande **`!add T[lvlRaid] [heure_d'eclosion => hh:mm] [lieu]`**  
le Bot va creer un embed dans le salon décrivant les principales carractéristiques du Raid.
Le bot va créer un nouveau salon **`#[id]_T[lvlRaid]_[nbParticipant]`** avec ce même embed épinglé.
![add_egg](add_egg.png)

> :warning: la personne qui a créer le salon se voit attribué le rôle de capitaine et bénéficiera de privilèges particuliers

> :warning: A la création aucune heure de lancement n'est programmée il faudra la rajouter après concertation

> :warning: soyez prescris, les informations renseignées ici ne seront pas modifiables

## faire éclore un oeuf
se placer dans le salon **`#[id]_T[lvlRaid]-[nbParticipant]`** et taper la commande **`!edit [pokeName]`**    
Le PoGoBot va editer le raid en remplaçant toutes occurrences dans le server de _*T[lvlRaid]*_ par le nom du pokemon  
Dans les embed, l'heure d'éclosion est remplacé par l'heure de fin  

avant                          | apres   
------------------------------ | ----------------   
![before_edit](before_edit.png)|![after_edit](after_edit.png)

## annoncer participation
### pour moi
* écrire dans le salon **`#[id]_[pokemonName]_[nbParticipant]`** la commande **`!in`**
* réagir avec l'emoji par défaut (👌)
le nombre de participant sera mis à jours dans le nom du salon et le embed. de plus le surnom de tous les participants apparait en bas du dit embed

### pour les autre
écrire dans le salon **`#[id]_[pokemonName]_[nbParticipant]`** la commande **`!dispo @[surnon/nom]`**.Cette commande n'est pas supprimé pour savoir qui vous a ajouté.

> :warning: si la personne que vous voulez ajouter ne fait pas (encore) parti des membres du server discord alors refaites la commande  in autant de fois que de personne à rajouter

![dispo](dispo.png)

## retirer participation
### pour moi
* écrire dans le salon **`#[id]_[pokemonName]_[nbParticipant]`** la commande **`!out`**
* enlever la reaction avec l'emoji par défaut (👌)
le nombre de participant sera mis à jours dans le nom du salon et le embed. de plus le surnom sera retiré de la liste des participants en bas du dit embed

### pour les autre
écrire dans le salon **`#[id]_[pokemonName]_[nbParticipant]`** la commande plus **`!plus dispo @[surnon/nom]`**. Cette commande n'est pas supprimé pour savoir qui vous a retiré.

> :warning: si la personne que vous voulez retirer ne fait pas (encore) parti des membres du server discord alors refaites la commande out autant de fois que de personne à rajouter

## decider de l'heure de lancement
écrire dans le salon `#[id]_[pokemonName]_[nbParticipant]` la commande `launch [hh:mm]`
toutes les occurrences à l'heure de lancement du raid dans le server seront modifiées.
> :warning: pour l'instant tout le monde à accès à cette commande merci de ne pas en abusé et d'attendre le consensus du plus grand nombre  
> :warning: l'heure de lancement doit impérativement être entre maintenant et a fin du raid

avant                          | apres   
------------------------------ | ----------------   
![before_launch](before_launch.png)|![after_launch](after_launch.png)


***
[retour home](home)/[retour gestion_membre](user/user)  
