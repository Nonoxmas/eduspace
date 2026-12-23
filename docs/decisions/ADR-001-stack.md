# ADR-001 : stack technique

- Statut : accepté.
- Frontend : React, TypeScript, Vite, Tailwind CSS, React Router, i18next.
- Backend : Supabase Auth, PostgreSQL, RLS, Storage privé, Edge Functions.
- Hébergement frontend : Cloudflare Pages.
- Versionnement : GitHub.

## Motifs
Stack web responsive, adaptée à une première version mobile-first et à une évolution future vers une application mobile. Supabase fournit une base PostgreSQL unique, l'authentification, le stockage et des fonctions serveur.

## Conséquences
Les règles d'accès doivent être conçues et testées en RLS. Les opérations privilégiées et secrets restent côté serveur. Éviter une deuxième base de données sans besoin documenté.