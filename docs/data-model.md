# Modèle de données conceptuel

Ce document décrit les domaines à modéliser. Il ne constitue pas encore un schéma SQL prêt à exécuter.

- `profiles` : profil utilisateur lié à Supabase Auth.
- `learner_profiles` : informations propres à l'apprenant.
- `family_spaces`, `family_memberships` : espaces familiaux et membres.
- `guardian_relationships` : lien parent/tuteur, preuve, statut et dates de vérification.
- `institutions`, `institution_memberships` : établissements et utilisateurs autorisés.
- `countries`, `education_systems`, `education_levels`, `grading_scales` : référentiels configurables.
- `enrollments`, `academic_periods`, `subjects`, `assessments`, `grades` : parcours et résultats.
- `documents`, `ocr_extractions`, `verification_events` : documents, propositions OCR et validations.
- `learning_goals`, `progress_events`, `badges` : objectifs et progression.
- `consents`, `access_grants`, `audit_logs` : consentements, accès délégués et audit.
- `ai_conversations` : métadonnées minimales des sessions IA.

Chaque donnée académique doit inclure son contexte (apprenant, période, établissement, système/barème) et sa provenance/statut. Prévoir contraintes d'intégrité, horodatage, correction et suppression conformément aux règles légales applicables. Les politiques RLS doivent être définies table par table.