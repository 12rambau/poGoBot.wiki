# creation de votre bot discord

ici on va s'attarder sur la façon de creer un bot discord et l'ajouter sur notre server pour qu'il puisse interagir avec les utilisateurs.

## creation du bot

rdv sur la page d'acceuil de [discord app](https://discordapp.com/developers/applications/me) la page qui permet de gerer les applications discord. et appuyez sur creer app
![app_empty](app_empty.png)

vous devez donner un nom à votre application. Ce nom est definitif mais n'a pas d'importance. c'est le nom qu'aura votre bot quand il interagira avec vos utilisateurs. J'aichoisi d'appeler celui de l'exemple LokhlassBot et de mettre une image de mon pokemon préféré
![new_app](new_app.png)

de cette incroyable nouvelle app nous allons pouvoir commencer à construire la personalité de notre bot.

> :warning: la creation d'un bot est irreversible. son nom ne pourra plus être changé

![create_bot](create_bot.png)

## autorisé le bot sur mon server

le bot ici présent n'est pas très agile puisqu'il n'a le droit de communiqué avec personne. dans le même menu de paramettrage utilisé précédement aller sur `Generate OAuth2 URL` comme notre bot aura besoin de gerer de nombreu paramettre du server (création de salon, changement de surnom, envoi de messages intempestifs...) il aura besoin de permissions
- [x] `administrateur`.

> cocher la case administrateur doit normalement grisé toutes les autres

> si ce n'est pas fait automatiquement notre scopes est evidement
> - [x] `bot`

je vous invite à présent à copier le lien généré dans la tuile ** application information ** et de le coller dans une nouvelle fenetre.
Si votre parametrage est bon alors vous devriez obtenir
![add_bot](add_bot.png)
choisissez votre server dans le menu déroulant et une fois la validation captcha effectuée quittez la fenetre.

## parametrer sa présence

le bot est ici spectateur il faut donc lui creer un rôle privilegié pour interagir avec les autres membres du forum
retourner dans le menu de gestion de rôles (paramettres du serveur -> rôles) afin de rajouter :warning: ** au-dessus ** de `@modo` un rôle pour votre bot avec les privilègles suivants :
- [x] administrateur

![new_roles](new_roles.png)

on est tout bon on peut passer à la suite : [deploiement du code](admin/code_deploy)
