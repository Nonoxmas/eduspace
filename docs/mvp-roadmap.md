# MVP et feuille de route EduSpace

> Plan de travail initial à ajuster avec le porteur selon le budget, les délais, l'équipe et les résultats des premiers tests.

## 1. Règle de priorisation

Construire d'abord un produit fiable et réellement utilisable par l'apprenant. Ne pas commencer par le recrutement, les intégrations institutionnelles complexes ou une accumulation de fonctionnalités secondaires.

## 2. MVP proposé

### Inclus dans le premier périmètre
- Création de compte, connexion et récupération de compte.
- Profils et rôles apprenant, parent/tuteur et administrateur.
- Dossier personnel unique.
- Parcours scolaire : pays, système, établissement, niveau, classe/série, année et périodes.
- Référentiels de notation configurables.
- Saisie manuelle des notes, matières, coefficients et résultats.
- Import de bulletins PDF ou image.
- Extraction OCR présentée comme brouillon.
- Écran de vérification et correction humaine obligatoire avant enregistrement.
- Tableau de bord de résultats et progression.
- Première analyse pédagogique IA et espace de discussion, avec contrôles adaptés à l'âge.
- Permissions de base, consentements et audit des actions sensibles.

### À reporter après validation du socle
- Badges et gamification avancée.
- CV évolutif et portefeuille complet de compétences.
- Carte académique et partage QR.
- Intégrations automatisées avec établissements.
- Place de marché de formations ou opportunités.
- Mise en relation avec recruteurs et entreprises.

Ce report est une proposition de cadrage, pas une suppression de la vision produit.

## 3. Étapes de réalisation et critères de sortie

### Étape 0 — Conception et décisions
Livrables :
- parcours utilisateurs apprenant, parent et administrateur ;
- spécifications fonctionnelles détaillées ;
- architecture logique et choix techniques argumentés ;
- modèle de données initial ;
- matrice des rôles et permissions ;
- registre des risques, coûts et décisions ouvertes.

Critère de sortie : le porteur valide le périmètre MVP, les technologies, le budget cible et les règles de données avant le développement central.

### Étape 1 — Fondations techniques
Livrables :
- dépôt structuré et conventions de code ;
- environnements séparés ;
- authentification et profils ;
- migrations et modèle de données ;
- contrôles d'accès côté serveur ;
- stockage privé configuré ;
- tests de base et documentation de lancement.

Critère de sortie : les comptes et rôles fonctionnent et un utilisateur ne peut pas consulter les données d'un autre sans autorisation.

### Étape 2 — Dossier et parcours scolaire
Livrables :
- création et édition du dossier ;
- établissements, niveaux, années et périodes ;
- référentiels de notation configurables ;
- saisie manuelle des matières et notes ;
- historique et provenance des informations.

Critère de sortie : un apprenant peut construire son parcours et saisir des résultats dans au moins le premier référentiel éducatif retenu.

### Étape 3 — Bulletins et validation humaine
Livrables :
- import PDF/image ;
- stockage privé de l'original ;
- extraction OCR ;
- écran de revue, correction et confirmation ;
- historique de validation.

Critère de sortie : aucune donnée extraite n'est publiée dans le dossier comme validée avant confirmation humaine. Les erreurs d'extraction peuvent être corrigées.

### Étape 4 — Tableau de bord et accompagnement IA initial
Livrables :
- vues synthétiques des résultats ;
- graphiques de progression compréhensibles ;
- assistant intégré ;
- espace de discussion libre ;
- limites, garde-fous et gestion des coûts IA.

Critère de sortie : l'apprenant comprend ses résultats et reçoit des pistes d'amélioration adaptées à son niveau, sans divulgation non autorisée de ses données.

### Étape 5 — Tests pilotes et préparation
Livrables :
- tests fonctionnels et de sécurité ;
- essais sur smartphone et ordinateur ;
- tests de sauvegarde/restauration ;
- procédure de support et de gestion d'incident ;
- revue des exigences réglementaires ;
- documentation utilisateur et administrateur.

Critère de sortie : les scénarios critiques sont testés, les risques majeurs traités et les conditions d'un pilote sont approuvées.

## 4. Risques et dépendances

| Risque / dépendance | Réponse à prévoir |
|---|---|
| Données de mineurs et résultats scolaires | Privacy by design, permissions strictes, revue juridique et tests limités |
| OCR imparfait | Brouillon obligatoire, validation humaine et correction |
| Diversité des barèmes | Référentiels configurables et conservation de la note originale |
| Coûts IA/OCR | Mesure par usage, plafonds, suivi et possibilité de changer de fournisseur |
| Accès parental inapproprié | Vérification du lien, droits évolutifs et révocation |
| Dépendance à un fournisseur | API et couche d'abstraction lorsque cela est raisonnable |
| Complexité du périmètre | MVP strict, livraisons testables et décisions documentées |

## 5. Décisions attendues du porteur

1. Quel niveau scolaire et quel système éducatif lancer en premier ?
2. Quels types de bulletins utiliser pour les premiers tests ?
3. Qui validera les bulletins importés pendant le pilote ?
4. Quels rôles et accès parentaux doivent être disponibles dès le MVP ?
5. Quel budget mensuel maximal prévoir pour hébergement, OCR et IA ?
6. Quel calendrier et quelles ressources humaines sont disponibles ?
7. Quelles règles de conservation et de suppression retenir après revue réglementaire ?

## 6. Indicateurs de validation du MVP

- Un apprenant peut créer et retrouver son dossier.
- Le dossier conserve le parcours malgré un changement d'établissement.
- Les notes sont liées à leur système et barème.
- Un bulletin peut être importé, relu, corrigé et validé par une personne.
- Les tableaux de bord sont compréhensibles sur mobile et ordinateur.
- L'assistant propose une aide pédagogique pertinente et contrôlée.
- Les permissions apprenant/parent sont vérifiables par des tests.
- Un identifiant ou un QR code seul ne révèle aucune donnée privée.
- Les sauvegardes et procédures de restauration ont été testées.

---

**Principe de livraison :** avancer par étapes vérifiables, documenter les décisions et ne déclarer aucune fonctionnalité, intégration ou mise en production comme réalisée sans preuve.
