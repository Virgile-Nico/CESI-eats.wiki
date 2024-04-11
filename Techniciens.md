# Techniciens

## Introduction

Cette page détaille les spécifications techniques destinées au service technique interne de l'application CESI Eats. Ces spécifications décrivent les fonctionnalités disponibles pour le service technique, telles que l'administration des composants réutilisables, la gestion des logs, la surveillance des performances et la gestion des déploiements de nouveaux services.

## Gestion des Composants Réutilisables

Le service technique a la responsabilité d'ajouter et de supprimer des composants réutilisables dans l'application. Les actions disponibles sont les suivantes :

- **Ajouter des Composants Réutilisables**: Le service technique peut ajouter de nouveaux composants réutilisables à l'application pour étendre ses fonctionnalités.
- **Supprimer des Composants Réutilisables**: De même, le service technique peut supprimer les composants réutilisables qui ne sont plus nécessaires ou qui posent des problèmes.

Ces modifications peuvent-être apportées en modifiant la librairie créer par l'équipe technique ([libcomponentscesieats](https://www.npmjs.com/package/libcomponentscesieats))

## Documentation

Le service technique peut consulter et gérer la documentation de l'application, notamment :

- **Consulter les Logs de Connexion**: Le service technique a accès aux logs de connexion pour surveiller l'activité et détecter toute anomalie.
- **Consulter les Statistiques de Performances**: Il peut également consulter les statistiques de performances des serveurs et microservices pour optimiser les performances de l'application.
- **Consulter les Logs de Téléchargement**: Le service technique peut examiner les logs de téléchargement des composants réutilisables pour suivre leur utilisation.

Ces informations sont disponibles sur l'interface de monitoring de [kubernetes](https://kubernetes.io/fr/) mise en place par nos soins. 

## Gestion des Services

Le service technique a la responsabilité d'orchestrer les routes pour les résolutions de demandes entrantes et de déployer de nouveaux services ou microservices sans interruption du service client. Les fonctionnalités incluent :

- **Orchestrer les Routes**: Le service technique peut configurer les routes pour le traitement efficace des demandes entrantes.
- **Déployer de Nouveaux Services**: Il peut également déployer de nouveaux services ou microservices sans interruption du service client pour garantir la disponibilité continue de l'application.

Là aussi ces fonctionnalités sont rendu disponibles par [kubernetes](https://kubernetes.io/fr/) qui permet de gérer les instances des différents services.

## Notifications

Le service technique peut recevoir des notifications de type popup pour rester informé des événements importants liés à l'application.

## Considérations de Sécurité

Il est important que le service technique respecte les bonnes pratiques de sécurité lors de l'administration de l'application, en veillant à protéger les données sensibles et à limiter l'accès aux informations critiques.

---

Cette page offre un aperçu des spécifications techniques destinées au service technique interne, en mettant en avant les fonctionnalités disponibles, les considérations de sécurité et les responsabilités associées à l'administration de l'application CESI Eats.
