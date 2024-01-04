![mcd_versus_v2 1](https://github.com/O-clock-Cheesecake/projet-5-versus/assets/138364915/fe7bfa7d-969c-4015-8ae6-be2f44d69628)

[Lien MCD](https://drive.google.com/drive/folders/1xdewPJFHo0ZZ5gxBGOmjgYnSEm2Ey_si)

# VERSUS - MCD

## Liste des tables

### utilisateur

- code_utilisateur
- pseudo
- email
- mot de passe
- avatar

### rôle

- code_rôle
- nom

### platforme

- code_plateforme
- nom

### jeu

- code_jeu
- nom

### équipe

- code_équipe
- nom

### évènement

- code_évènement
- titre
- date_début
- date_fin
- bannière
- localisation
- statut
- description
- règlement
- contact
- résultat

### réseau_social

- code_réseau_social
- nom
- lien

### type_évènement

- code_type_évènement
- nom



# MLD
**Note : souligner étant impossible en Markdown, les discriminants ont été mis en** _**italique**_

## user

user(_id_, pseudo, email, password, avatar, #role(id))

## role

role(_id_, name)

## social

social(_id_, name, link, #user(id))

## team

team(_id_, name)

## platform

platform(_id_, name)

## game

game(_id_, name)

## event

event(_id_, title, start_date, end_date, banner, location, status, description, rules, contact, result, #type_event(id), #user(id), #game(id))

## type_event

type_event(_id_, name)


## user_has_team

user_has_team(_#user(id)_, _#team(id)_)

## user_like_team

user_like_team(_#user(id)_, _#team(id)_)

## user_like_user

user_like_user(_#user(id)_, _#user(id)_)

## user_like_platform

user_like_platform(_#user(id)_, _#platform(id)_)

## user_like_game

user_like_game(_#user(id)_, _#game(id)_)

## game_has_platform

game_has_platform(_#game(id)_, _#platform(id)_)

## event_has_user

event_has_user(_#event(id)_, _#user(id)_)

## event_has_team

event_has_team(_#event(id)_, _#team(id)_)



