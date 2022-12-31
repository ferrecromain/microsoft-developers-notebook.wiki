# Presentation

Git est un logiciel de [contrôle de versions](https://fr.wikipedia.org/wiki/Logiciel_de_gestion_de_versions) (VCS) distribué. Il permet ainsi de **suivre** les modifications effectuées sur une collection de fichiers, et de faire en sorte qu'un fichier puisse être modifiable par **plusieurs** personnes.

Contrairement aux VCS centralisés tel que [Subversion](https://fr.wikipedia.org/wiki/Apache_Subversion), Git enregistre l'historique des modifications sur le client et le serveur. Ainsi il est possible de modifier les fichiers hors ligne et de les publier sur le serveur ultérieurement.


Git est composé de 3 environnements principaux :

```mermaid
flowchart LR
    A[Espace de travail]-- git add --> Index-- git commit --> C[Dépôt local]
```

1. l'**espace de travail** ou *workspace* : le repertoire dans lequel nous travaillons sur nos fichiers.
2. l'**index** ou *staging area* : contient les fichiers prêts à être commité
3. le **dépôt local** ou *local repository* : contient toutes les versions de chaque fichiers

## Initialiser un nouveau dépôt local
```ps
git init
```
```console
Initialized empty Git repository in /path/to/project/.git/
```

A partir de là, nous pouvons commencer à travailler dans notre repertoire ```/path/to/project/```. En aucunes circonstances nous ne devons modifier le sous dossier ```.git```.

# Ajouter des fichiers à l'index

Une fois que nous avons terminé de travailler sur notre projet, nous indexons les modifications que nous souhaiterons dans un deuxième temps persister.

```ps
git add . # Ajouter tous les fichiers présents du repertoire courant.
git add -A # Ajouter tous les fichiers présents dans l'espace de travail.
git add README.md ABOUT.md # Ajouter un ou plusieurs fichiers explicitement.
```

# Afficher les informations de l'espace de travail

```ps
git status
```
```console
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ABOUT.md
```

Ici nous voyons que :
1. ```README.md``` a été ajouté à l'index et est prêt à être commité
2. ```ABOUT.md``` n'a pas été ajouté à l'index et ses modifications ne sont pas suivies.

> **NOTE** : 
Les repertoires vides ne peuvent pas être indexés. Dans ce cas, une convention incite a créer un fichier vide intitulé ```.gitkeep``` dans ces repertoires.

# Enregistrer les modifications dans le dépôt local

La commande ```git commit``` permet de créer une revision des modifications de fichiers ajoutés à l'index :
1. ```-m``` : Indiquer un résumé des modifications
2. ```-a``` : Ajouter au préalable tous les fichiers modifiés et suivis, à l'index.
```ps
git commit -m "Added readme" # Enregistrer les modifications des fichiers indexés
git commit README.md -m "Added readme" # Enregistrer les modifications de fichiers spécifiques indexés.
git commit -a -m "Added readme" # Ajout à l'index et enregistrement de tous les fichiers déjà suivis de l'espace de travail
```

> **ASTUCE** :
Certains paramètres peuvent être compactés. Ainsi ```-a -m``` peut être simplifié en ```-am```.

> **NOTE** :
Par rapport au statut de notre espace de travail, les 3 commandes ci-dessus aboutiront au même résultat du fait que seul le fichier ```ABOUT.md``` n'est pas suivi par git.

A présent si nous réexécutons la commande ```git status```, nous constatons que ```README.md``` n'est plus indexé.

```console
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ABOUT.md
```

# Consulter l'historique des modifications

Avec la commande ```git log```, nous pouvons consulter le journal des revisions ou *commits* effectués :
```ps
git log
git log --oneline
```
```console
commit c075cecb98fb98016de7a3c186a6dc94106192b7 (HEAD -> master)
Author: John Doe <john.doe@example.com>
Date:   Sun Jan 23 14:29:28 2022 +0000

    Added readme
```