# Base de données EduSpace

PostgreSQL via Supabase est la source unique de vérité. Le modèle doit couvrir les comptes/profils, espaces familiaux et liens vérifiés, parcours et inscriptions, systèmes éducatifs et barèmes, matières, périodes, évaluations, résultats, documents, extractions OCR, validations, consentements et journaux d'audit.

Aucune migration SQL n'est ajoutée dans ce lot : le schéma relationnel, les contraintes et chaque politique Row Level Security doivent être revus et testés avant création. Toute table accessible depuis le client doit avoir des politiques RLS explicites. Les données déclaratives, extraites et institutionnellement validées doivent être distinguées.