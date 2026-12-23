# Architecture technique EduSpace

## Décisions validées
- Frontend : React + TypeScript + Vite.
- UI : Tailwind CSS, responsive téléphone/ordinateur.
- Navigation : React Router.
- Internationalisation : i18next, français et anglais dès le départ.
- Backend : Supabase Auth, PostgreSQL, Row Level Security, Storage privé et Edge Functions.
- Hébergement frontend : Cloudflare Pages.
- Dépôt : GitHub.

PostgreSQL est l'unique source de vérité. Pas de Firebase ni de seconde base de données sans justification documentée.

## Vue logique

```text
Utilisateur
   |
React + TypeScript (Cloudflare Pages)
   |
Supabase Auth + API sécurisée
   |
PostgreSQL + RLS | Storage privé
   |
Edge Functions : validation, OCR, IA, opérations privilégiées
```

## Domaines fonctionnels
Identité et profils ; espace familial ; liens parent/tuteur vérifiés ; dossier et historique ; systèmes éducatifs, établissements, cycles et barèmes ; périodes, matières, évaluations et résultats ; documents et OCR ; tableau de bord ; assistant IA ; consentements, audit, export et suppression.

## Provenance des données
Chaque donnée distingue sa provenance : déclaration personnelle, saisie parentale, transmission institutionnelle ou extraction automatisée. Les données personnelles sont déclaratives. Les résultats institutionnels ne sont officiels qu'après validation par une personne habilitée. Les extractions OCR restent en brouillon jusqu'à vérification humaine.

## Notation internationale
Conserver le pays, le système éducatif, le niveau, la période, le barème original, les coefficients et les notes. Aucune conversion automatique entre barèmes sans règle d'équivalence validée.

## Assistant IA
Deux modes distincts : accompagnement pédagogique contextualisé et discussion libre. Adapter les réponses à l'âge et au niveau. Le dossier n'est consulté que lorsque cela est nécessaire et autorisé. Les appels aux fournisseurs IA passent par des fonctions serveur avec contrôle des coûts.

## Sécurité
RLS activée et testée sur chaque table exposée ; permissions minimales par utilisateur, famille et établissement ; stockage privé ; URLs temporaires ; clé service_role exclusivement côté serveur ; consentement, retrait, correction, export et suppression ; audit ; sauvegardes et tests de restauration ; revue juridique dans chaque pays de déploiement.

## Environnements
Prévoir développement, test et production séparés. Les migrations SQL sont versionnées, relues et testées avec des scénarios RLS. Les secrets ne sont jamais intégrés au frontend.

## Évolutions
Carte académique avec QR sécurisé, badges, CV évolutif, intégrations institutionnelles, certifications et opportunités, sans compromettre la confidentialité.