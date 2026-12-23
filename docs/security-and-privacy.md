# Sécurité et confidentialité

## Principes
Confidentialité par défaut, moindre privilège, minimisation des données, transparence, traçabilité et protection renforcée des mineurs.

## Contrôles obligatoires
- RLS activée et testée pour toute table exposée au client.
- Permissions par apprenant, famille et établissement, sans accès transversal implicite.
- Vérification du lien parent/tuteur et permissions évolutives avec l'âge et le statut légal.
- Stockage privé des bulletins et documents ; liens temporaires si partage nécessaire.
- Secrets et clé `service_role` exclusivement côté serveur.
- OCR en brouillon jusqu'à validation humaine.
- Consentement explicite, retrait, correction, export et suppression selon les droits applicables.
- Audit des accès et actions sensibles.
- Sauvegardes régulières et exercices de restauration.
- Minimisation des données envoyées aux fournisseurs IA et OCR.

## QR et partage
Un QR code ne contient jamais directement les notes ou informations privées. Il sert uniquement à ouvrir un partage contrôlé, limité dans le temps et révocable.

## Gouvernance
Avant tout pilote impliquant de vrais apprenants ou mineurs, effectuer une revue des obligations légales au Bénin et dans chaque pays concerné, définir les durées de conservation et les procédures d'incident.