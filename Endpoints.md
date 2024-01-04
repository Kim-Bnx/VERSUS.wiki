| URL  | GET | POST | PATCH | DELETE |
|:-----|:---:|:----:|:-----:|:-------:|
| / | Récupérer la liste des derniers events |(x)|(x)|(x)|
| /signup |(x)| Créer un nouveau profil |(x)|(x)|
| /login |(x)| Connexion au profil de l'utilisateur |(x)|(x)|
| /logout |(x)| Déconnexion du profil de l'utilisateur |(x)|(x)|
| /user/:id | Récupérer le profil de l'utilisateur via son ID |(x)| Mettre à jour le profil de l'utilisateur via son ID | Supprimer le profil de l'utilisateur via son ID |
| /user/:id/myevents | Récupérer la liste de tous les events crée par de l'utilisateur |(x)|(x)|(x)|
| /user/:id/events | Récupérer la liste de tous les events auquel participe l'utilisateur |(x)|(x)|(x)|
| /user/:id/team | Récupérer toutes les teams de l'utilisateur | Créer une nouvelle team |(x)|(x)|
| /user/:id/team/:id | Récupérer la team de l'utilisateur via son ID |(x)| Mettre à jour la team via son ID | Supprimer la team via son ID |
| /search?all=search_query|(x)| Récupérer la liste de tous les events, utilisateurs ou team recherché |(x)|(x)|
| /search?team=team_name |(x)| Récupérer le profil d'une team via son nom |(x)|(x)|
| /search?event=event_name |(x)| Récupérer le profil d'un event via son nom |(x)|(x)|
| /search?profil=profil_name |(x)| Récupérer le profil d'un utilisateur via son nom |(x)|(x)|
| /events | Récupérer la liste de tous les events | Créer un event |(x)|(x)|
| /events?category=category_name | Filtrer les events par catégorie |(x)|(x)|(x)|
| /events/:id | Récupérer un event via son ID |(x)| Mettre à jour l'event via son ID | Archiver l'event via son ID |
| /events/:id/attendees | Récupérer la liste des participants de l'event et l'id de l'organisateur |(x)|(x)|(x)|
| /events/:id/register |(x)| S'inscrire à un event |(x)|(x)|
| /events/:id/unregister |(x)| Se désinscrire à un event via l'ID de l'event |(x)|(x)|