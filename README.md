# nodeBase — socle d'API Node.js (Express + MongoDB + JWT)

> Base d'API REST avec inscription / connexion et CRUD protégé par jeton, issue d'un parcours de formation Node.js.

![Node](https://img.shields.io/badge/Node.js-Express_4-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_7-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT_%2B_bcrypt-000000?logo=jsonwebtokens&logoColor=white)

## Contexte

Projet de formation (septembre 2023) pour reprendre les fondamentaux d'un back-end Node.js. Il sert de point de départ pour mes autres projets.

## Fonctionnalités

- `POST /api/auth/signup` et `POST /api/auth/login` (mot de passe haché avec bcrypt, jeton JWT).
- Ressource « Thing » : liste, détail, création, modification, suppression, **toutes protégées** par un middleware d'authentification.
- Upload d'image avec Multer.
- Validation d'unicité de l'email (`mongoose-unique-validator`).

## Architecture

```
app.js / server.js     application Express, CORS, connexion MongoDB
routes/                stuff.js, user.js
controllers/           StuffController, UserController
middleware/            auth.js (JWT), multer-config.js (images)
models/                Thing, User (Mongoose)
```

## Installation et lancement

```bash
npm install
node server.js
```

Configuration par variables d'environnement (voir `.env.example`) : `MONGODB_URI`, `JWT_SECRET`, `PORT`. Copier `.env.example` en `.env`, le renseigner, puis `npm start` (Node 20.6 ou plus). [À COMPLÉTER : nom des routes exactes (préfixes), à confirmer dans `server.js`]

## Ce que ce projet m'a appris

- Le modèle MVC côté API, les middlewares Express et la sécurisation des routes par JWT.
- La modélisation avec Mongoose et la gestion des fichiers téléversés.

## Pistes d'amélioration

- **Sécurité (prioritaire)** : l'URI MongoDB et le secret JWT ont été sortis du code (variables d'environnement), mais l'ancien mot de passe MongoDB reste visible dans l'historique Git : le changer sur Atlas.
- Validation des entrées (Joi/Zod), CORS restreint, limitation de débit.
- Tests (Jest/Supertest), TypeScript, Dockerfile.
- Écrire ce README plus complet ou **archiver** le dépôt s'il ne sert plus de modèle.
