# Gestion des raids avec PoGoBot

Le PoGoBot est un bot Python à destination d'une communauté de joueurs de Pokémon Go pour faciliter l'organisation des raids sur un serveur Discord. <br>
Le pilotage se fait par le biais de commandes à taper directement dans les salons du Discord.  
> :warning: Toutes les commandes doivent commencer par un !

[Retour home](home)/[Retour gestion_membres](user)

## Créer un raid
### Si l’œuf a déjà éclos

Dans le salon **#raid**, tapez la commande :<br>
**`!add [pokemonName] [hh:mm (heure de fin)] [lieu]`**
 <br>
Le bot va générer un nouveau salon **#[id]\_[pokemonName]\_[nbParticipants]** avec les caractéristiques du raid.

![add_raid](add_raid.png)

> :warning: Toutes les messages tapés dans le salon **#raid** seront supprimés par le bot pour préserver la lisibilité
 
### Si l’œuf n'a pas encore éclos

Dans le salon **#raid**, tapez la commande :<br>
**`!add T[niveauRaid] [hh:mm (heure éclosion)] [lieu]`**  
<br>
Le bot va générer un nouveau salon **#[id]\_[pokemonName]\_[nbParticipants]** avec les caractéristiques du raid.

![add_egg](add_egg.png)

> La personne qui crée le raid se voit attribué le rôle de capitaine et bénéficiera de privilèges particuliers.

Une fois l’œuf éclos, dans le salon généré **#[id]\_[pokemonName]\_[nbParticipants]** et tapez la commande :<br>
**`!edit [pokeName]`**    
<br>
Le bot va remplacer le niveau du raid par le nom du pokémon dévoilé et indique l'heure de fin du raid à la place de l'heure d'éclosion.

Avant                          | Après   
------------------------------ | ----------------   
![before_edit](before_edit.png)|![after_edit](after_edit.png)

## Rejoindre le raid

Dans le salon généré **#[id]\_[pokemonName]\_[nbParticipants]**, tapez la commande :<br>
**`!in`**<br>
ou * réagir avec l'emoji par défaut (👌)

## Ajouter une autre personne

Dans le salon généré **#[id]\_[pokemonName]\_[nbParticipants]**, tapez la commande :<br>
**`!in @[nom]`**

> :warning: Cette commande reste apparente pour permettre à la personne concernée de voir qui l'a ajouté. Si cette personne ne fait pas partie des membres du serveur Discord, faites une nouvelle fois la commande !in. 

![dispo](dispo.png)

## Se retirer du raid

Dans le salon généré **#[id]\_[pokemonName]\_[nbParticipants]**, tapez la commande :<br>
**`!out`**<br>
ou * retirer l'emoji par défaut (👌)

## Retirer une autre personne

Dans le salon généré **#[id]\_[pokemonName]\_[nbParticipants]**, tapez la commande :<br>
**`!out @[surnon/nom]`**. 

> Si cette personne ne fait pas partie des membres du serveur Discord, faites la commande !out. 

## Décider de l'heure de lancement

Dans le salon généré **#[id]\_[pokemonName]\_[nbParticipants]**, tapez la commande :<br>
**`!launch [hh:mm]`**

> :warning: Merci de ne pas abuser de cette commande et d'attendre le consensus du plus grand nombre.   
> L'heure de lancement doit être cohérente par rapport à la fin du raid.

Avant                          | Après   
------------------------------ | ----------------   
![before_launch](before_launch.png)|![after_launch](after_launch.png)

## Privilèges de l'organisateur 
> Seul le chef du raid possède la permission d’exécuter ces commandes :
### Annuler un raid
Dans le salon généré **#[id]\_[pokemonName]\_[nbParticipants]**, tapez la commande :<br>
**`!abort`**<br>

### Changer d'organisateur
Dans le salon généré **#[id]\_[pokemonName]\_[nbParticipants]**, tapez la commande :<br>
**`!chef @[user]`**<br>

`user` deviendra le nouveau chef du raid. Cette décision est irrévocable. 

***
[Retour home](home)/[Retour gestion_membres](user)  