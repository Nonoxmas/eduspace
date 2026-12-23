# Backend Supabase

Services prévus : Auth, PostgreSQL, Row Level Security, Storage privé et Edge Functions.

Les appels OCR, IA et opérations privilégiées passent par des fonctions serveur. La clé `service_role` ne doit jamais être intégrée au frontend. Les documents sont privés par défaut. Les extractions OCR restent en brouillon jusqu'à vérification humaine. Les politiques RLS et migrations seront ajoutées après revue détaillée du modèle et des scénarios de permissions.