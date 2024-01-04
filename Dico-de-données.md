# VERSUS - Dico de données

## Table user

| Champ | Type | Spécificités | Description |
| :---- | :--- | :----------- | :---------- |
| id | INT | PRIMARY KEY, NOT NULL, AUTO_INCREMENT | L'identifiant de l'utilisateur |
| pseudo | VARCHAR(64) | NOT NULL, UNIQUE | Le pseudo de l'utilisateur |
| email | VARCHAR(64) | NOT NULL, UNIQUE | L'adresse email de l'utilisateur |
| password | TEXT | NOT NULL | Le mot de passe chiffré de l'utilisateur |
| avatar | TEXT | NULLABLE | L'URL de l'avatar de l'utilisateur |
| role | ENTITY | NOT NULL, DEFAULT 'member' | Le rôle de l'utilisateur (role_id, en "membre" par défaut) |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de création de l'utilisateur |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de mise à jour de l'utilisateur |

## Table role

| Champ | Type | Spécificités | Description |
| :---- | :--- | :----------- | :---------- |
| id | INT | PRIMARY KEY, NOT NULL, AUTO_INCREMENT | L'identifiant du rôle |
| name | VARCHAR(64) | NOT NULL | Le nom du rôle |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de création du rôle |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de mise à jour du rôle |

## Table social

| Champ | Type | Spécificités | Description |
| :---- | :--- | :----------- | :---------- |
| id | INT | PRIMARY KEY, NOT NULL, AUTO_INCREMENT | L'identifiant du réseau social |
| name | VARCHAR(64) | NOT NULL | Le nom du réseau social |
| link | TEXT | NOT NULL | L'URL du réseau social de l'utilisateur |
| user_id | ENTITY | NOT NULL | L'identifiant de l'utilisateur (user_id) |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de création du réseau social |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de mise à jour du réseau social |

## Table team

| Champ | Type | Spécificités | Description |
| :---- | :--- | :----------- | :---------- |
| id | INT | PRIMARY KEY, NOT NULL, AUTO_INCREMENT | L'identifiant de l'équipe |
| name | VARCHAR(64) | NOT NULL | Le nom de l'équipe |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de création de l'équipe |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de mise à jour de l'équipe |

## Table platform

| Champ | Type | Spécificités | Description |
| :---- | :--- | :----------- | :---------- |
| id | INT | PRIMARY KEY, NOT NULL, AUTO_INCREMENT | L'identifiant de la plateforme |
| name | VARCHAR(64) | NOT NULL | Le nom de la plateforme |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de création de la plateforme |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de mise à jour de la plateforme |

## Table game

| Champ | Type | Spécificités | Description |
| :---- | :--- | :----------- | :---------- |
| id | INT | PRIMARY KEY, NOT NULL, AUTO_INCREMENT | L'identifiant du jeu |
| name | VARCHAR(64) | NOT NULL | Le nom de la plateforme |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de création du jeu |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de mise à jour du jeu |

## Table event

| Champ | Type | Spécificités | Description |
| :---- | :--- | :----------- | :---------- |
| id | INT | PRIMARY KEY, NOT NULL, AUTO_INCREMENT | L'identifiant du jeu |
| title | TEXT | NOT NULL | L'intitulé de l'évènement |
| start_date | DATE | NOT NULL | La date de début de l'évènement |
| end_date | DATE | NOT NULL | La date de fin de l'évènement |
| banner | TEXT | NULLABLE | L'URL de la bannière de l'évènement |
| location | TEXT | NULLABLE | La localisation de l'évènement |
| status | VARCHAR(64) | NOT NULL | Le statut de l'évènement |
| description | TEXT | NULLABLE | La description détaillée de l'évènement |
| rules | TEXT | NULLABLE | Le règlement de l'évènement |
| contact | TEXT | NULLABLE | Le contact de l'organisation de l'évènement |
| result | TEXT | NULLABLE | Les résultats de l'évènement |
| type | ENTITY | NOT NULL | Le type de l'évènement (type_event_id) |
| game | ENTITY | NOT NULL | Le jeu de l'évènement (game_id) |
| organizer | ENTITY | NOT NULL | L'organisateur de l'évènement (user_id) |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de création du jeu |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de mise à jour du jeu |

## Table type_event

| Champ | Type | Spécificités | Description |
| :---- | :--- | :----------- | :---------- |
| id | INT | PRIMARY KEY, NOT NULL, AUTO_INCREMENT | L'identifiant du type d'évènement |
| name | VARCHAR(64) | NOT NULL | Le nom du type d'évènement |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de création du type d'évènement |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | La date de mise à jour du type d'évènement |

