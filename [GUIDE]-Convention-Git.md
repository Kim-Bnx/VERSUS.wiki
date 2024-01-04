# Les commits  

Voici la convention de commit que l'on a décider d'appliquer :

**git commit -m ":emoji: type: sujet"**

| Emoji | Type | Sujet | Dans quel context | exemple |
| :---: | :--: | :---- | :---------------- | ------- |
| 🔧 <br>`:wrench:` | config | en anglais, au présent de l'impératif | configuration et mise en place | git commit -m ":wrench: config: add dependencies mantine, axios, clsx, dayjs, redux" |
| 📝 <br>`:memo:` | docs | en anglais, au présent de l'impératif | écriture de documentation | git commit -m ":memo: docs: update readme with installation instructions" |
| ✨ <br>`:sparkles:` | feat | en anglais, au présent de l'impératif | écriture d'une fonctionnalité | git commit -m ":sparkles: feat: add user authentification" |
| ♻️ <br>`:recycle:` | refactor | en anglais, au présent de l'impératif | modification/amélioration de code existant sans changer le fonctionnement/ la logique | git commit -m ":recycle: refactor: improve code structure in user authentication module" |
| 🐛 <br>`:bug:` | fix | en anglais, au présent de l'impératif | régler un bug/problème | git commit -m ":bug: fix: add missing bracket in sum function" |
| ✅ <br>`:white_check_mark:` | test | en anglais, au présent de l'impératif | ajouter ou modifier des tests | git commit -m ":white_check_mark: test: add unit tests for user authentification module" |

Ce sont les principaux types de commit que nous allons utiliser mais il en existe d'autres et d'autres [emoji](https://gitmoji.dev/) correspondants

# Extension(s) et commande(s) utile(s):

## Pour faire des raccourcis de commit:
- **sur bash**:
Dans votre répertoire personnel trouver le fichier .bashrc et ouvrez le avec un éditeur de texte. A la fin du document ajouter le code suivant <br>
```
cconfig() {
    read -p "Entrez votre message de commit : " message
    git commit -m ":wrench: config: $message"
}

cdocs() {
    read -p "Entrez votre message de commit : " message
    git commit -m ":memo: docs: $message"
}

cfeat() {
    read -p "Entrez votre message de commit : " message
    git commit -m ":sparkles: feat: $message"
}

crefactor() {
    read -p "Entrez votre message de commit : " message
    git commit -m ":recycle: refactor: $message"
}

cfix() {
    read -p "Entrez votre message de commit : "
    git commit -m ":bug: fix: $message"
}

ctest() {
    read -p "Entrez votre message de commit : " message
    git commit -m ":white_check_mark: test: $message"
}
```
Une fois cela fait vous enregistrez les modifications et ouvrez un terminal pour lancer la commande `source ~/.bashrc` qui permet de recharger la configuration bash. 
Maintenant lorsque vous rentrez par exemple **cfeat** dans votre terminal, il vous proposera d'entrer directement votre message de commit qui prendra la forme git commit -m ":sparkles: feat: *votre message*"
- **sur zsh**:
Dans votre répertoire personnel trouver le fichier .zshrc et ouvrez le avec un éditeur de texte. A la fin du document ajouter le code suivant <br>
 ```
cconfig() {
    read -r "message?Entrez votre message de commit : "
    git commit -m ":wrench: config: $message"
}

cdocs() {
    read -r "message?Entrez votre message de commit : "
    git commit -m ":memo: docs: $message"
}

cfeat() {
    read -r "message?Entrez votre message de commit : "
    git commit -m ":sparkles: feat: $message"
}

crefactor() {
    read -r "message?Entrez votre message de commit : "
    git commit -m ":recycle: refactor: $message"
}

cfix() {
    read -r "message?Entrez votre message de commit : "
    git commit -m ":bug: fix: $message"
}

ctest() {
    read -r "message?Entrez votre message de commit : "
    git commit -m ":white_check_mark: test: $message"
}
```
Une fois cela fait vous enregistrez les modifications et ouvrez un terminal pour lancer la commande `source ~/.zshrc` qui permet de recharger la configuration zsh. 
Maintenant lorsque vous rentrez par exemple **cfeat** dans votre terminal, il vous proposera d'entrer directement votre message de commit qui prendra la forme git commit -m ":sparkles: feat: *votre message*"


# Pour aller plus loin

Il existe une convention de commit courante et un peu plus détaillé qui s'ecrit comme suit:  
\<type>(<portée>): \<sujet>  
*saut de ligne*  
\<description>  
*saut de ligne*    
\<footer>

- Le \<type> est le type de commit c'est a dire si c'est un fix, une feat etc.
- la \<portée> ou le \<scope> est la partie précise du site affectée comme par exemple la partie authentification. Le scope est optionnel.
- le \<sujet> comme plus haut, il décrit brièvement ce que fait notre commit.
- la \<description> est là pour ajouter plus de détails sur ce que fait cette modification et surtout pourquoi on l'a faite
- le \<footer> permet d'ajouter des informations optionnelles telles que les issues fermées avec ce commit ou les breaking changes.  

Exemple de commit:
<br>  
feat(users): Add new user registration feature  

This commit introduces a new user registration functionality
that allows users to sign up using their email and password.  

Closes #1234


# Aides pour configuer bash sur windows 

- [Créé un fichier .bashrc](https://neutrondev.com/bashrc-file-on-windows-10/)
- [Bash par défaut sur VScode](https://neutrondev.com/vs-code-integrate-git-bash-default-terminal/)