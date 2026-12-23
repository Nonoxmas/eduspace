# Architecture fonctionnelle et technique proposée

> Document de conception initial. Il décrit une architecture logique et des recommandations à valider. Il ne fige pas les technologies, l'hébergement ni les fournisseurs.

## 1. Objectifs d'architecture

L'architecture doit permettre à EduSpace de :
- conserver un dossier personnel unique au fil des changements d'établissement et de pays ;
- représenter plusieurs systèmes éducatifs, cycles et barèmes ;
- distinguer les données déclarées, extraites et institutionnellement vérifiées ;
- intégrer une extraction OCR avec validation humaine obligatoire ;
- proposer deux expériences IA distinctes ;
- appliquer des permissions fines, en particulier pour les mineurs ;
- fonctionner sur smartphone, tablette et ordinateur ;
- évoluer vers des intégrations externes sans exposer les données par défaut.

## 2. Vue logique

Architecture en couches, à préciser lors du choix des technologies :

1. **Interface web responsive, mobile-first** : espaces apprenant, parent et administration.
2. **API et logique métier** : règles du dossier, parcours, notes, permissions, partage et workflows.
3. **Authentification et autorisation** : identité, sessions, récupération de compte, rôles et permissions par ressource.
4. **Base de données** : profils, parcours, référentiels, résultats, documents, consentements et journaux.
5. **Stockage privé de documents** : bulletins et pièces jointes, sans exposition publique directe.
6. **Traitement documentaire** : import, OCR/extraction, proposition de champs, revue humaine et validation.
7. **Couche IA isolée** : assistant pédagogique, discussion libre, filtrage des données transmises, suivi des coûts et gestion des erreurs.
8. **Services transversaux** : notifications, audit, sauvegardes, observabilité et export/suppression.

Les choix de framework, base de données, hébergement, OCR et fournisseur IA sont à comparer avant d'être figés.

## 3. Domaines fonctionnels

### Identité et accès
- Compte et profil utilisateur.
- Rôles : apprenant, parent/tuteur, administrateur.
- Relation parent-apprenant avec preuve et statut de vérification.
- Permissions par type de donnée et par action.
- Historique des accès sensibles.

### Dossier personnel
- Identifiant interne non secret et non utilisable comme mot de passe.
- Informations de profil minimales.
- Historique des établissements, niveaux, classes, séries/filières et années.
- Documents, résultats, diplômes, formations, compétences et expériences.
- Provenance et statut de vérification associés aux informations.

### Systèmes éducatifs et notation
- Pays et système éducatif.
- Cycles, niveaux, séries, matières et périodes.
- Années scolaires et types d'examens.
- Barèmes, coefficients et règles de calcul configurables.
- Conservation de la note originale et de son barème. Aucune conversion inter-systèmes sans règle d'équivalence validée.

### Bulletins et extraction
1. L'utilisateur importe une photo ou un PDF.
2. Le document original est conservé dans un stockage privé, selon la politique de conservation à définir.
3. Le service OCR propose des champs extraits.
4. L'interface présente ces champs comme **brouillon non vérifié**.
5. Une personne autorisée corrige et confirme les matières, notes, coefficients, moyennes, dates et établissement.
6. Le système enregistre la version validée avec sa provenance et son historique.

**Règle bloquante :** aucune extraction automatique ne doit être enregistrée comme exacte sans validation humaine.

### Assistant pédagogique IA
Deux modes doivent être identifiables :
- **Assistant intégré** : analyse autorisée du parcours et des objectifs, explication des résultats, repérage de difficultés et propositions d'actions.
- **Discussion libre** : questions générales, explication de cours, aide à la révision et travail sur un document fourni.

Les réponses sont adaptées à l'âge et au niveau. L'IA guide vers le raisonnement plutôt que de fournir systématiquement la réponse finale. Les données scolaires ne sont transmises au modèle que si nécessaire et autorisé.

### Espace parental
Les droits évoluent selon l'âge et le statut :
- primaire : accompagnement plus étendu, selon les règles applicables ;
- secondaire : autonomie progressive et accès parental limité aux informations autorisées ;
- majeur : contrôle par l'apprenant, qui peut accorder, limiter ou retirer l'accès.

La qualité de représentant légal et le lien avec le mineur doivent être vérifiés. L'accès parental n'est jamais considéré comme illimité par défaut.

### Partage et carte numérique
- QR code ouvrant un mécanisme de partage sécurisé.
- Aucune note ou donnée sensible directement encodée dans le QR.
- Sélection explicite des informations à partager.
- Accès limité dans le temps et révocable.
- Journalisation des accès selon le scénario.

## 4. Modèle conceptuel de données

Entités indicatives, à détailler dans le schéma relationnel :
- `users` : comptes et identités d'authentification ;
- `learner_profiles` : profil apprenant ;
- `parent_relationships` : lien parent/tuteur, preuve et statut ;
- `access_grants` : permissions accordées, périmètre, échéance et révocation ;
- `education_systems`, `countries`, `grading_scales` : référentiels ;
- `institutions`, `academic_periods`, `enrollments` : établissements et parcours ;
- `subjects`, `assessments`, `grades` : matières, évaluations et résultats ;
- `documents`, `document_extractions`, `verification_events` : fichiers, extractions et validation ;
- `learning_goals`, `progress_events`, `badges` : objectifs et progression ;
- `ai_sessions` : sessions IA avec conservation minimale et règles de confidentialité ;
- `consents`, `audit_logs` : consentements et événements sensibles.

Chaque donnée académique doit porter son contexte (période, établissement, système/barème) et sa provenance/statut. Les contraintes d'intégrité et les règles de suppression restent à spécifier.

## 5. Sécurité et confidentialité dès la conception

- Moindre privilège et contrôle d'accès côté serveur.
- Communications chiffrées et protection des données stockées.
- Stockage privé des bulletins et liens temporaires lorsque nécessaires.
- Consentement explicite, retrait, correction, export et suppression selon les droits applicables.
- Vérification parentale adaptée.
- Journalisation des accès et partages sensibles.
- Sauvegardes testées et procédure de restauration.
- Pas de réutilisation des données scolaires pour entraîner ou partager avec des tiers sans base légale et autorisation appropriées.
- Revue des obligations légales au Bénin et dans chaque pays de déploiement avant la mise en production.

## 6. API et évolutivité

Prévoir une API documentée et versionnée pour de futures intégrations avec établissements et organismes de formation. Ces intégrations sont hors du périmètre initial tant que les partenaires, autorisations et formats ne sont pas définis.

## 7. Décisions techniques à prendre

Avant de choisir une stack :
- comparer les options de frontend, backend et base de données ;
- vérifier les possibilités de contrôle d'accès fin et de stockage privé ;
- évaluer les coûts d'hébergement, OCR et IA ;
- vérifier la localisation, la sauvegarde et la portabilité des données ;
- définir les environnements de développement, test et production ;
- documenter les décisions dans des ADR (Architecture Decision Records).

## 8. Questions à résoudre avec le porteur

- Quels niveaux scolaires et référentiels béninois traiter en premier ?
- Quels documents et formats de bulletins seront acceptés au MVP ?
- Qui peut valider les extractions dans les premiers tests ?
- Quelle politique de conservation des bulletins appliquer ?
- Quelles règles d'accès parental et de vérification adopter ?
- Quel budget et quelles limites de coûts mensuels fixer pour l'OCR et l'IA ?
- Quelles obligations réglementaires et formalités doivent être vérifiées avant les tests avec de vrais mineurs ?
