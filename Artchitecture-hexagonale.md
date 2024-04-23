L'**architecture hexagonale** est un patron de conception logiciel visant à créer des composants d'application faiblement couplés, modulaires et interchangeable.

# Projet Core

# Projet Infrastructure
Il comporte la logique d'accès aux données, qu'elles soit situées sur une base de données, un système de fichier ou encore une WebAPI.
Nous y retrouvons les types suivants :
* Repositories: 
* Migrations: fichiers contenant les différentes mises à jours incrémentales du schéma de mèle de persistance.
* Logging: permet de journaliser les différents événements survenus ou déclenchés par l’application.
* File: 
* Mail: Création et envoi de courriels 
# Porjet Business

# Projet d'application