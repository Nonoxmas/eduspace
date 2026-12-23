# Rôles et permissions

| Rôle | Accès prévu | Limites |
|---|---|---|
| Apprenant | Son dossier, ses documents, résultats, objectifs et paramètres de partage | Ne peut pas déclarer ses propres saisies comme résultats officiels |
| Parent/tuteur vérifié | Informations de l'enfant explicitement autorisées selon âge et règles applicables | Aucun accès sans relation vérifiée ; accès révocable et limité |
| Établissement | Données des apprenants qui lui sont rattachés et fonctions de transmission/validation | Pas d'accès aux autres établissements ni aux notes privées |
| Administrateur | Gestion technique et référentiels nécessaires | Accès exceptionnel, justifié et journalisé ; pas de consultation générale injustifiée |

Les permissions doivent être implémentées côté serveur et testées avec des scénarios positifs et négatifs. Le rôle seul ne suffit pas : chaque accès doit aussi vérifier la relation avec la ressource concernée.