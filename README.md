# Instagram Clone

Un clone d’Instagram construit avec Next.js, React, Tailwind CSS et Firebase.

## Fonctionnalités

- Authentification par e-mail et mot de passe
- Publication d’images et de stories
- Upload de photo de profil
- Système de like et de notifications
- Messagerie interne / conversations
- Mode sombre et interface responsive

## Prérequis

- Node.js 16+ ou version compatible
- Un projet Firebase configuré avec Firestore et Storage

## Installation

1. Cloner le dépôt

```bash
npm install
```

2. Configurer Firebase

- Dans Firebase, activez la méthode de connexion par e-mail/mot de passe.
- Créez les dossiers Storage suivants : `posts`, `profilePhotos`, `stories`.
- Créez dans Firestore les collections : `userList` et `users`.
- Mettez à jour `util/firbaseConfig.ts` avec votre configuration Firebase.

3. Lancer l’application

```bash
npm run dev
```

Ouvrez ensuite `http://localhost:3000`.

## Scripts utiles

- `npm run dev` : démarre le serveur de développement
- `npm run build` : compile l’application pour la production
- `npm run start` : lance l’application en production
- `npm run lint` : vérifie le code avec ESLint

## Structure du projet

- `pages/` : pages Next.js
- `components/` : composants UI et pages partielles
- `hooks/` : hooks React personnalisés
- `util/` : fonctions utilitaires et gestion Firebase
- `public/` : ressources publiques
- `styles/` : styles globaux

## Dépendances principales

- `next` - framework React
- `react` / `react-dom` - bibliothèque UI
- `firebase` - backend Firebase
- `jotai` - gestion d’état
- `tailwindcss` - utilitaires CSS
- `browser-image-compression` - compression d’images côté client
- `react-textarea-autosize` - zone de texte auto-ajustable

## Remarques

Assurez-vous que les règles de sécurité Firebase autorisent les opérations nécessaires pour Firestore et Storage pendant le développement. Pour un déploiement, adaptez les règles Firebase avant de mettre l’application en production.

