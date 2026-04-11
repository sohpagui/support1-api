# Support 1 API - Gestion de Cours

API REST de gestion de cours universitaires développée avec Node.js et Express.

##  URL de déploiement

https://support1-api.onrender.com

## Technologies utilisées

- Node.js v24
- Express v5
- REST Client (tests)

##  Endpoints

| Méthode | URL | Statut | Description |
|---------|-----|--------|-------------|
| GET | /api/health | 200 | Vérifier que le serveur tourne |
| GET | /api/courses | 200 | Liste tous les cours |
| GET | /api/courses?teacher=... | 200 | Filtre par enseignant |
| GET | /api/courses/:id | 200 / 404 | Un cours par id |
| POST | /api/courses | 201 / 400 | Créer un cours |
| DELETE | /api/courses/:id | 204 / 404 | Supprimer un cours |

## Lancer le projet en local

```bash
npm install
npm start
```

##  Auteur

Pascal Rummel - Licence 2 Informatique - Université de Yaoundé 1