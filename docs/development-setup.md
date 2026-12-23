# Installation de développement

## Prérequis
Node.js LTS récent, npm et Git.

## Frontend
Depuis le dossier `frontend` :

```bash
npm install
npm run dev
```

Pour compiler :

```bash
npm run build
```

## Variables
Copier `.env.example` vers `.env.local` si une instance Supabase est configurée. Les variables `VITE_` sont publiques : n'y placer aucune clé secrète. Le frontend initial peut être consulté sans Supabase.

## Déploiement prévu
GitHub héberge le code. Cloudflare Pages construit le projet depuis `frontend` avec la commande `npm run build` et le dossier de sortie `dist`. Supabase sera raccordé après configuration du projet et revue des politiques RLS.

Les versions de dépendances sont indicatives et devront être verrouillées dans le fichier lock après installation et vérification.