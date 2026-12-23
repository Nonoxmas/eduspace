# EduSpace

**Personal Learning & Development Ecosystem**  
**Your Learning. Your Journey. Your Future.**

EduSpace est une initiative de Bfamily. La plateforme accompagne chaque apprenant avec un dossier personnel, durable et évolutif, du primaire à la vie professionnelle.

## Vision

EduSpace rassemble le parcours scolaire, les résultats, les documents, les formations, les compétences, les certifications et les expériences. Ce n'est pas seulement un gestionnaire de notes ni une plateforme de recrutement : l'apprenant reste au centre de son évolution.

Le lancement vise le Bénin et l'Afrique de l'Ouest, avec une architecture internationale, multilingue et compatible avec plusieurs systèmes éducatifs et barèmes.

## Principes
- Dossier personnel unique et continu.
- Comptes individuels et espace familial partagé.
- Saisie par apprenants/parents et transmission institutionnelle des résultats officiels.
- Distinction entre données déclarées, extraites, vérifiées et officiellement validées.
- OCR toujours soumis à une vérification humaine.
- Assistant IA en deux modes : accompagnement pédagogique adapté au niveau et discussion libre.
- Protection des mineurs et confidentialité par défaut.
- Interface responsive en français et en anglais.

## MVP
Comptes et profils, rôles apprenant/parent/administrateur, dossier et parcours, systèmes éducatifs et barèmes configurables, notes et périodes, import de bulletins avec extraction en brouillon et validation humaine, tableau de bord et première version de l'assistant IA.

## Architecture
React, TypeScript, Vite, Tailwind CSS, React Router et i18next ; Supabase Auth, PostgreSQL, RLS, Storage privé et Edge Functions ; Cloudflare Pages ; GitHub.

PostgreSQL est la source unique de vérité. Les clés privilégiées restent côté serveur. Les migrations et politiques RLS doivent être conçues et testées avant mise en production.

## Documentation
- [Architecture](docs/architecture.md)
- [Feuille de route MVP](docs/mvp-roadmap.md)
- [Spécifications fonctionnelles](docs/functional-specifications.md)
- [Modèle de données](docs/data-model.md)
- [Sécurité et confidentialité](docs/security-and-privacy.md)
- [Rôles et permissions](docs/roles-permissions.md)
- [Parcours utilisateurs](docs/user-flows.md)
- [Installation](docs/development-setup.md)

## Statut
Le frontend initial est une vitrine de présentation. L'authentification, Supabase, l'OCR, l'IA et les migrations restent à intégrer et tester. Aucune fonctionnalité ne doit être considérée comme opérationnelle sans vérification.

**EduSpace — A Bfamily Initiative**