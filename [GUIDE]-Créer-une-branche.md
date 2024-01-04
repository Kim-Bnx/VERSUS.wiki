# Etapes pour créer la branche spécifique à ma feature/fonctionnalité:  

## ⚠️ A FAIRE A CHAQUE FOIS AVANT DE CREER SA BRANCHE ⚠️ 
Avant de pouvoir créer la branche pour sa feature il ne faut pas oublier de faire les commandes suivantes:
- `git pull --rebase origin dev` => cette commande permet de récupérer les dernières modifications faite sur la branche dev afin de partir sur la même base et éviter les conflits (on aime pas les conflits ici ☮️)
- `git fetch` => cette commande est optionnelle, elle permet de récupérer localement toutes les branches du repo distant (donc les branches feat crées par les autres)

## Méthode commandes CLI
- S'assurer que je suis bien sur la branche `dev`
![tuto current branch](https://github.com/O-clock-Cheesecake/projet-5-versus/assets/137801880/eaefb55e-92b7-4fce-b9e1-615d4b221aab)
- Si ce n'est pas le cas j'utilise `git checkout dev`
- Une fois sur la branche dev je créer ma branche et je me déplace directement dessus en faisant `git checkout -b feat/nomDeMaFeature`
- c'est parti pour coder 🤓 
- une fois que j'ai fini mon code je fais un git add et un git commit puis un `git push origin feat/nomDeMaFeature`

## Méthode Graphique avec GitHub
![image](https://github.com/O-clock-Cheesecake/projet-5-versus/assets/137801880/4194d1c2-053e-4597-9d11-4cfac9819622)
<br>
![image](https://github.com/O-clock-Cheesecake/projet-5-versus/assets/137801880/f877d536-4a42-48b3-8518-e6da0e04faac)
![image](https://github.com/O-clock-Cheesecake/projet-5-versus/assets/137801880/71c3b309-bef2-4244-9842-cc3dbf5abe77)
![image](https://github.com/O-clock-Cheesecake/projet-5-versus/assets/137801880/507b9075-c21a-45ca-aa18-1f6c7880aed6)
⚠️ Attention à bien vérifier que la source est la branche dev ⚠️
- il ne reste plus qu'à lancer vscode, se déplacer sur la nouvelle branche crée avec `git checkout feat/nomDeMaFeature`
- c'est parti pour coder 🤓 
- une fois que j'ai fini mon code je fais un git add et un git commit puis un `git push origin feat/nomDeMaFeature`

## Après le code, la **PULL REQUEST**
Une fois que j'ai fini de coder, que j'ai tout pusher sur ma branche feat/nomDeMaFeature, je fais une pull request. Elle permet de demander une review du code afin de pouvoir merge ma feature avec la branche dev. <br>
Pour ce faire:
![image](https://github.com/O-clock-Cheesecake/projet-5-versus/assets/137801880/ab2d6bed-ede5-4724-8068-48d01f234412)
![image](https://github.com/O-clock-Cheesecake/projet-5-versus/assets/137801880/99f41e62-678b-41dc-99b7-079e6e5a9f33)  
Toujours faire attention a la "base" soit la branche sur laquelle on veut merge. On veut que ce soit dev et non main. <br>
Ensuite il faut ajouter votre Git Master préféré dans la partie assignees (pseudo github: Sasha-Polgar) et si vous souhaitez ajouter une autre personne pour review votre code il faut l'ajouter dans les reviewers. <br>
Vous pouvez également modifier le titre de la pull request mais laissez le nom de la branche "feat/nomDeMaFeature" et ajouter une description si besoin et enfin cliquez sur Create pull request

## Pour aller plus loin

[Récap](https://github.com/O-clock-Cheesecake/github-conflict/blob/master/cours/commande-git.md) sur le travail en équipe et la gestion de conflit fait par Quentin


