# Création de votre bot Discord

Ici on va s'attarder sur la façon de créer un bot Discord et de l'ajouter sur notre serveur pour qu'il puisse interagir avec les utilisateurs.

## Création du bot

RDV sur la page d'accueil de [Discord app](https://discordapp.com/developers/applications/me) pour gérer les applications Discord et appuyez sur créer app.
![app_empty](app_empty.png)

Vous devez donner un nom à votre app pour le bot puisse s'adresser à vos utilisateurs sous ce nom. J'ai choisi d'appeler celui de l'exemple LokhlassBot et de mettre une image de mon pokemon préféré.
![new_app](new_app.png)

De cette incroyable nouvelle app nous allons pouvoir commencer à construire la personnalité de notre bot.

> :warning: La création d'un bot est irréversible, son nom est définitif.

![create_bot](create_bot.png)

## Autoriser le bot sur mon serveur

Le bot ici n'est pour l'instant pas très agile puisqu'il n'a le droit de communiquer avec personne.
Dans le même menu de paramétrage utilisé précédemment, aller sur `Generate OAuth2 URL` pour lui attribuer les permissions (création de salon, changement de surnom, envoi de messages intempestifs...).
- [x] `administrateur`.

> Cocher la case `administrateur` doit griser toutes les autres.

> Si ce n'est pas fait automatiquement définir le scope. 
> - [x] `bot`

Je vous invite à présent à copier le lien généré dans la tuile ** application information ** et de le coller dans une nouvelle fenêtre.
Si votre parametrage est bon alors vous devriez obtenir :
![add_bot](add_bot.png)
Choisissez votre serveur dans le menu déroulant et une fois la validation captcha effectuée, quittez la fenêtre.

## Parametrer sa présence

À ce stade le bot est encore un simple spectateur. Il faut donc lui créer un rôle privilégie pour interagir avec les autres membres. Retourner dans le menu de gestion de rôles (paramètres du serveur -> rôles) afin de rajouter :warning: ** au-dessus ** de `@modo` un rôle pour votre bot avec les privilèges suivants :
- [x] administrateur

![new_roles](new_roles.png)

Suite : [deploiement du code](code_deploy)
