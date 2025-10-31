# 🔐 API REST - TODO List avec Authentification JWT

API REST complète permettant de gérer une liste de tâches (**CRUD**) avec **authentification JWT**, développée avec Node.js, Express et un stockage en mémoire.  
Ce projet est l'**Exercice 2.2** visant à maîtriser l'authentification sécurisée avec JSON Web Tokens.

---

## 🚀 Fonctionnalités

### Authentification
- ✅ Inscription utilisateur (register)
- ✅ Connexion avec JWT (login)
- ✅ Profil utilisateur protégé (/api/auth/me)
- ✅ Hachage des mots de passe avec bcrypt
- ✅ Validation email et mot de passe

### Gestion des tâches
- ✅ Récupérer toutes les tâches de l'utilisateur connecté
- ✅ Récupérer une tâche par ID  
- ✅ Créer une nouvelle tâche  
- ✅ Modifier une tâche existante  
- ✅ Supprimer une tâche  
- ✅ Protection par JWT de toutes les routes tasks
- ✅ Association des tâches aux utilisateurs
- ✅ Validation complète des données  
- ✅ Gestion des erreurs (400, 401, 403, 404, 500)

---

## 🧩 Structure des données

### Utilisateur
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "password": "hashed_password",
  "createdAt": "2025-10-31T10:00:00Z"
}
```

### Tâche
```json
{
  "id": "uuid",
  "userId": "uuid_utilisateur",
  "title": "Faire les courses",
  "description": "Acheter du pain et du lait",
  "completed": false,
  "priority": "high",
  "dueDate": "2025-10-25",
  "createdAt": "2025-10-21T10:00:00Z"
}
```

---

## ⚙️ Technologies utilisées

- [Node.js](https://nodejs.org/)
- [Express.js](https://expressjs.com/)
- [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) - Gestion des JWT
- [bcryptjs](https://www.npmjs.com/package/bcryptjs) - Hachage des mots de passe
- [dotenv](https://www.npmjs.com/package/dotenv) - Variables d'environnement
- [uuid](https://www.npmjs.com/package/uuid) - Génération d'IDs uniques

---

## 📦 Installation

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/oumazizefeveo/todo-api-rest-2-1.git
   cd todo-api-rest-2-1
   ```

2. **Installer les dépendances**
   ```bash
   npm install
   ```

3. **Configurer les variables d'environnement**
   ```bash
   # Copier le fichier .env.example
   cp .env.example .env
   ```
   Puis éditer le fichier `.env` et définir votre clé secrète JWT :
   ```
   JWT_SECRET=votre_cle_secrete_tres_securisee
   PORT=3000
   ```

4. **Lancer le serveur**
   ```bash
   npm start
   # ou en mode développement
   npm run dev
   ```
   👉 L'API sera accessible sur : [http://localhost:3000](http://localhost:3000)

---

## 📡 Routes disponibles

### 🔐 Routes d'authentification (publiques)

| Méthode | Endpoint | Description | Body requis |
|---------|----------|-------------|-------------|
| **POST** | `/api/auth/register` | Inscription utilisateur | `{ email, password }` |
| **POST** | `/api/auth/login` | Connexion (retourne JWT) | `{ email, password }` |
| **GET** | `/api/auth/me` | Profil utilisateur | Header: `Authorization: Bearer <token>` |

### ✅ Routes des tâches (protégées par JWT)

| Méthode | Endpoint | Description | Header requis |
|---------|----------|-------------|---------------|
| **GET** | `/api/tasks` | Récupère toutes les tâches de l'utilisateur | `Authorization: Bearer <token>` |
| **GET** | `/api/tasks/:id` | Récupère une tâche spécifique | `Authorization: Bearer <token>` |
| **POST** | `/api/tasks` | Crée une nouvelle tâche | `Authorization: Bearer <token>` |
| **PUT** | `/api/tasks/:id` | Met à jour une tâche | `Authorization: Bearer <token>` |
| **DELETE** | `/api/tasks/:id` | Supprime une tâche | `Authorization: Bearer <token>` |

---

## 🧪 Tests avec Postman

### 1. Inscription d'un utilisateur
```http
POST http://localhost:3000/api/auth/register
Content-Type: application/json

{
  "email": "test@example.com",
  "password": "motdepasse123"
}
```

### 2. Connexion (récupérer le token)
```http
POST http://localhost:3000/api/auth/login
Content-Type: application/json

{
  "email": "test@example.com",
  "password": "motdepasse123"
}
```
**Réponse :** `{ "message": "Connexion réussie.", "token": "eyJhbGc..." }`

### 3. Créer une tâche (avec le token)
```http
POST http://localhost:3000/api/tasks
Authorization: Bearer eyJhbGc...
Content-Type: application/json

{
  "title": "Réviser le cours d'API",
  "description": "Faire les exercices CRUD",
  "completed": false,
  "priority": "medium",
  "dueDate": "2025-11-01"
}
```

### 4. Récupérer le profil utilisateur
```http
GET http://localhost:3000/api/auth/me
Authorization: Bearer eyJhbGc...
```

**Note :** Remplace `eyJhbGc...` par le token JWT reçu lors de la connexion.

---

## 🧱 Structure du projet

```
📁 api_rest_2.2/
├── app.js              # Code principal du serveur Express
├── package.json        # Dépendances du projet
├── .env                # Variables d'environnement (à ne pas commiter)
├── .env.example        # Exemple de configuration
├── .gitignore          # Fichiers à ignorer par Git
└── README.md           # Documentation
```

---

## 🛠️ Erreurs gérées

| Code | Signification | Exemple |
|------|----------------|----------|
| **400** | Mauvaise requête | Données invalides, email/password manquant |
| **401** | Non autorisé | Token manquant ou utilisateur non authentifié |
| **403** | Interdit | Token invalide ou expiré |
| **404** | Ressource non trouvée | Tâche ou utilisateur inexistant |
| **500** | Erreur serveur | Problème interne du code |

---

## 🔒 Sécurité

- ✅ Mots de passe hachés avec **bcrypt** (salt rounds: 10)
- ✅ Tokens JWT avec expiration (1 heure)
- ✅ Validation des emails (format)
- ✅ Validation des mots de passe (minimum 6 caractères)
- ✅ Protection des routes sensibles
- ✅ Isolation des données par utilisateur
- ✅ Variables d'environnement pour les secrets

---

## 📋 Validation des données

### Utilisateur
- **Email** : Format valide requis (ex: `user@example.com`)
- **Password** : Minimum 6 caractères

### Tâche
- **Title** : Requis, chaîne non vide
- **Completed** : Booléen (optionnel)
- **Priority** : `low`, `medium`, ou `high` (optionnel)
- **DueDate** : Date ISO valide (optionnel)

---

## 🔗 Dépôt Git

**Repository GitHub :** https://github.com/oumazizefeveo/todo-api-rest-2-1.git

### Commandes Git utiles

```bash
# Cloner le projet
git clone https://github.com/oumazizefeveo/todo-api-rest-2-1.git

# Vérifier le statut
git status

# Ajouter des modifications
git add .

# Créer un commit
git commit -m "Description des modifications"

# Pousser vers GitHub
git push origin main

# Récupérer les dernières modifications
git pull origin main
```

---

## 📄 Licence

Ce projet est libre d’utilisation à des fins pédagogiques.  
**Exercice 2.2 - Authentification JWT**  
Auteur : **Assane Oumazize**
