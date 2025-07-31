# Runs

## Run 1 
* Création d’un nouveau projet Symfony.
* Génération des entités de base nécessaires au projet (Ecole, Enfant, Message, Point, Reservation, Trajet, User, Voiture).
* Création du dépôt GitHub GLG105 et connexion du projet local à ce dépôt.
* Réalisation et push du commit initial contenant uniquement la structure de base et les entités.

## Run 2

### Pages Utilisateur
* Accueil /
* Connexion /login
* Inscription /register
* Suggérer une école /ecole/suggestion/ajouter
* Déconnexion /logout

### Pages Admin
* Dashboard /admin/dashboard
* Ajouter école /admin/ecole/ajouter
* Suggestions écoles /admin/ecole-suggestion/
* Valider suggestion /admin/ecole-suggestion/{id}/valider
* Rejeter suggestion /admin/ecole-suggestion/{id}/rejeter
* Utilisateurs en attente /admin/users/pending
* Valider utilisateur /admin/users/{id}/approve
* Rejeter utilisateur /admin/users/{id}/reject
* Voir utilisateur /admin/users/{id}/view
