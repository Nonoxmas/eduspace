# Spécifications fonctionnelles EduSpace

## Objectif
Créer un dossier personnel d'apprentissage continu, du primaire à la vie professionnelle, sans le réduire à un carnet de notes.

## Utilisateurs
- Apprenant : gère son dossier, consulte son parcours et ses résultats, signale une erreur, importe des documents et utilise l'assistant.
- Parent/tuteur : accompagne l'apprenant dans le cadre d'une relation vérifiée et de permissions adaptées à son âge.
- Établissement : transmet et valide les résultats officiels pour les apprenants qui lui sont rattachés.
- Administrateur : gère les référentiels et opérations autorisées, avec journalisation.

## Fonctions MVP
Comptes individuels et espace familial ; dossier et historique ; établissements, cycles, années et périodes ; systèmes éducatifs et barèmes configurables ; notes et évaluations ; import de bulletins PDF/image ; extraction OCR en brouillon ; vérification/correction humaine ; tableau de bord ; assistant pédagogique et discussion libre ; interface française et anglaise.

## Règles métier
Les notes saisies par l'apprenant ou le parent sont déclaratives. Les données transmises par un établissement ne sont officielles qu'après validation institutionnelle. L'OCR ne valide jamais seul une donnée. Les notes conservent leur barème d'origine. Les notes personnelles sont clairement identifiées comme telles.

## IA
Deux modes séparés : accompagnement pédagogique contextualisé et discussion libre. Le mode pédagogique adapte le langage au niveau de l'apprenant et encourage la compréhension. L'accès au dossier est limité aux données nécessaires et autorisées.

## Langues et appareils
Français et anglais dès le lancement ; interface responsive téléphone, tablette et ordinateur.