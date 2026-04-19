# Laravel + Vue.js Authentication SPA

## 🚀 Aperçu

Application **Single Page Application (SPA)** d'**authentification utilisateur** construite avec **Laravel 11 API** + **Vue.js 3**, **Pinia**, **Vue Router** et **Tailwind CSS**.

**Fonctionnalités principales :**

- ✅ Inscription (`/register`)
- ✅ Connexion (`/login`)
- ✅ Dashboard utilisateur protégé
- ✅ Déconnexion
- ✅ Validation côté backend (email unique, password confirmé ≥8)
- ✅ Guards de navigation (guest/auth)
- ✅ State management avec Pinia
- ✅ API RESTful avec Sanctum

## 🛠️ Stack Technique

| Backend    | Frontend     | Outils         |
| ---------- | ------------ | -------------- |
| Laravel 12 | Vue.js 3.5   | Vite 7         |
| Sanctum    | Pinia 3      | Tailwind CSS 4 |
| Eloquent   | Vue Router 4 | Axios          |

## 📦 Installation

1. **Cloner/Accéder au projet** :

    ```
    cd c:/wamp64/www/lar-vue-auth
    ```

2. **Backend** :

    ```
    composer install
    cp .env.example .env
    php artisan key:generate
    php artisan migrate
    php artisan serve
    ```

3. **Frontend** :

    ```
    npm install
    npm run dev
    ```

4. **Accéder** : Ouvrir `http://127.0.0.1:8000` (Laravel) → SPA Vue chargée.

## 🔗 Routes

### API (Laravel)

| Méthode | Endpoint        | Middleware     | Description |
| ------- | --------------- | -------------- | ----------- |
| POST    | `/api/register` | -              | Inscription |
| POST    | `/api/login`    | -              | Connexion   |
| GET     | `/api/user`     | `auth:sanctum` | Profil user |
| POST    | `/api/logout`   | `auth:sanctum` | Déconnexion |

### Frontend (Vue Router)

| Path        | Composant | Accès |
| ----------- | --------- | ----- |
| `/`         | Dashboard | Auth  |
| `/login`    | Login     | Guest |
| `/register` | Register  | Guest |

## 📁 Structure du Projet

```
├── app/Http/Controllers/API/AuthController.php  # Logique auth
├── app/Http/Requests/                           # Validations
├── routes/api.php                               # API routes
├── resources/js/
│   ├── App.vue                          # Router-view
│   ├── stores/auth.js                    # Pinia store
│   ├── router/index.js                   # Routes + guards
│   └── components/{Login,Register,Dashboard}.vue
└── resources/views/welcome.blade.php     # Mount SPA
```

## 🧪 Test Rapide

1. Aller sur `/register` → Créer compte (email unique, pwd ≥8).
2. `/login` → Se connecter.
3. Dashboard → `/` redirige si non auth.
4. Logout → Retour login.

## 🔧 Configuration Supplémentaire

- **CORS** : Configuré dans `config/cors.php`.
- **Sanctum** : `config/sanctum.php` & `.env SESSION_DRIVER`.
- **DB** : MySQL/PostgreSQL via `.env`.

## 🚀 Prochaines Étapes Idéas

- Ajout reset password (email).
- Profils utilisateurs (upload avatar).
- Roles/Permissions (Spatie).
- Tests (PHPUnit/Vitest).
- Déploiement (Forge/Vapor + Vercel/Netlify).


