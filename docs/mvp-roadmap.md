# MVP et feuille de route EduSpace

## Périmètre MVP validé
- Comptes individuels et espace familial partagé.
- Profils apprenant, parent/tuteur et administrateur.
- Saisie d'informations par apprenants/parents.
- Transmission institutionnelle et validation des résultats officiels.
- Dossier personnel et historique durable.
- Systèmes éducatifs et barèmes configurables.
- Périodes, matières, évaluations et notes.
- Import de bulletins et extraction OCR en brouillon.
- Vérification/correction humaine avant validation OCR.
- Tableau de bord et progression.
- Assistant IA en deux modes : accompagnement pédagogique et discussion libre.
- Interface responsive français/anglais.
- Permissions, consentements et audit.

## Étapes
1. **Conception** : spécifications, architecture, modèle de données, permissions, parcours et risques.
2. **Fondations** : frontend, authentification, Supabase, migrations, RLS, stockage privé et tests.
3. **Dossier** : parcours, établissements, systèmes, barèmes, périodes et notes.
4. **Bulletins** : import, stockage privé, OCR, revue humaine et validation.
5. **Accompagnement** : tableau de bord, progression et assistant IA.
6. **Pilote** : tests mobile/ordinateur, sécurité, sauvegardes, documentation et revue réglementaire.

## Critères d'acceptation
Un apprenant peut créer son dossier, renseigner son parcours et ses notes, importer un bulletin, corriger les champs extraits et consulter sa progression. Les données déclaratives sont distinctes des résultats officiels. Un parent n'accède qu'aux données autorisées. Les systèmes de notation conservent leurs barèmes d'origine. L'assistant fonctionne dans les deux modes convenus. Les contrôles RLS, la sauvegarde et la restauration sont testés.

## Risques
| Risque | Mesure |
|---|---|
| Données de mineurs | Confidentialité dès la conception, permissions strictes, revue juridique |
| OCR imparfait | Brouillon obligatoire et validation humaine |
| Diversité des barèmes | Référentiels configurables et contexte conservé |
| Coûts IA/OCR | Quotas, plafonds et suivi |
| Accès parental | Relation vérifiée, droits évolutifs et révocation |
| Fuite de données | RLS, stockage privé, tests et audit |

Les modules carte QR, badges avancés, CV et opportunités viendront après stabilisation du socle. Les livraisons se font par étapes vérifiables.