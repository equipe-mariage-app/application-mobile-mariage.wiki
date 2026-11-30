# Plan du projet

Le travail est découpé en **8 lots et 47 sous-tâches**. Un lot correspond à une issue parente qui regroupe un objectif, un critère de fin et des tickets réalisables séparément. Le référent du lot suit le résultat et les blocages. Chaque sous-tâche conserve son propre responsable, sa priorité, son jalon et sa PR. Les quatre membres choisissent les affectations en réunion.

## Les huit lots

| Lot | Résultat de sortie | Point d’entrée et dépendances |
| --- | --- | --- |
| [01 · Organisation et environnement #15](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/15) | Les quatre membres peuvent lancer l’app et faire relire une PR. | Accès GitHub et SDK reproductible débloquent le socle. |
| [02 · Architecture et gestion d’état #16](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/16) | Un premier flux mobile traverse Vue, ViewModel et repository. | Démarre avec le SDK puis fixe les contrats Dart utilisés par les lots 03 à 05. |
| [03 · Frontend et expérience utilisateur #17](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/17) | Les écrans couvrent catalogue public, espace propriétaire et réservation. | Maquettes et contrats pour travailler sur des données fictives. Authentification et persistance pour la démo complète. |
| [04 · Authentification et sécurité #18](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/18) | Un compte actif enclenche les actions privées et les droits sont testés. | Squelette Flutter, modèle Firebase et émulateurs. Le compte actif débloque la publication et la réservation. |
| [05 · Backend Firebase et données #19](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/19) | Annonces, disponibilités et réservations sont persistées et protégées. | Contrats Dart et règles d’accès. Le scénario de réservation doit être acté avant l’écriture de sa confirmation serveur. |
| [06 · Réseau et capacités mobiles #20](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/20) | L’app rend les erreurs lisibles, retrouve le catalogue en cache et gère la reprise. | Le catalogue persistant débloque le cache. L’opération de réservation débloque la reprise sans doublon. |
| [07 · Qualité, tests, CI/CD et accessibilité #21](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/21) | Les tests et contrôles du cours produisent des preuves reproductibles. | CI et localisation à amorcer tôt. Le test Android complet suit l’intégration des parcours. |
| [08 · Documentation, livraison et soutenance #22](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/22) | Un membre installe la version finale et peut rejouer la soutenance. | Le journal démarre dès le socle. APK, README et démonstration convergent après la recette. |

## Priorités, statut et jalons

- **P0** · Travail à traiter pour débloquer le groupe ou sécuriser le rendu. Exemples : contrats Dart, CI des PR et confirmation de réservation. [Issues P0](https://github.com/equipe-mariage-app/application-mobile-mariage/issues?q=is%3Aissue+is%3Aopen+label%3AP0)
- **P1** · Travail planifié pour le rendu, dont les écrans et la vérification de leur accessibilité. [Issues P1](https://github.com/equipe-mariage-app/application-mobile-mariage/issues?q=is%3Aissue+is%3Aopen+label%3AP1)
- **P2** · Extension à décider selon la capacité, comme la messagerie ou la carte. [Issues P2](https://github.com/equipe-mariage-app/application-mobile-mariage/issues?q=is%3Aissue+is%3Aopen+label%3AP2)

`lot-01` à `lot-08` identifient le lot, `lot-parent` identifie les huit issues parentes et `option` signale un périmètre ajustable. Par exemple le profilage [#44](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/44) est planifié en P1 avec l’étiquette `option`. Le statut indique l’avancement. L’itération indique la période de travail. Le jalon indique le résultat de livraison auquel contribue l’issue.

| Date cible | Jalon | Ce qu’on doit pouvoir montrer |
| --- | --- | --- |
| 11 décembre 2026 | [M1 · Socle opérationnel](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | Démarrage Android sur les postes, SDK et contrats communs, première PR relue avec tests en CI. |
| 23 décembre 2026 | [M2 · Catalogue public et publication](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | Le propriétaire publie une salle, le visiteur la retrouve sans compte. Les droits et disponibilités sont vérifiables. |
| 13 janvier 2027 | [M3 · Réservation et résilience](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/3) | Reprise sur la même fiche après connexion, validation de la réservation et reprise réseau sans doublon, lecture des données déjà en cache. |
| 20 janvier 2027 | [M4 · Version finale et soutenance](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | Version Android installable, scénario rejoué, preuves de qualité disponibles, README et soutenance prêts. |

## Ordre de travail et répartition à quatre

1. **Démarrer en parallèle** · Accès GitHub et SDK (#7, #8), validation des maquettes (#1), décision d’architecture (#2) et cadrage de la réservation (#30).
2. **Partager les contrats** · Dès #26, le frontend peut bâtir ses écrans sur de fausses données pendant que le backend configure Firebase et les règles. La CI (#32) démarre au socle.
3. **Intégrer un parcours à la fois** · Publier puis retrouver une salle sans compte. Ajouter les disponibilités. Relier ensuite l’action de réserver à la session et à la validation backend.
4. **Valider l’ensemble** · Tester la reprise, les droits, les langues et l’accessibilité sur la même version Android que celle de la soutenance.

Répartition proposée pour la réunion : un référent pour le **frontend et l’UX**, un pour les **comptes et autorisations**, un pour **Firebase et la réservation**, un pour le **socle, la CI et la livraison**. Les décisions d’architecture et les revues restent partagées. Avant chaque itération, vérifier les dépendances et choisir un résultat à démontrer. En revue d’itération, rejouer le résultat et mettre à jour les tickets et les preuves.

| Vue du Project | Quand l’utiliser |
| --- | --- |
| Backlog URGENT | Repérer les tickets P0 et les blocages à traiter en premier. |
| Sprint en cours | Suivre le travail de l’itération active. |
| Prochain Sprint | Préparer les tickets qui pourraient rejoindre l’itération suivante. |
| My Items | Retrouver ses propres tâches. |
| In review | Repérer les tickets prêts pour une revue. |
| Roadmap | Situer le travail dans le calendrier de livraison. |
| Lots | Suivre les issues parentes et leurs sous-tâches. |

Quand un filtre est vide, vérifier d’abord la vue et ses conditions. La vue **Backlog URGENT** part de `label:P0`. Pour consulter P1, utiliser le lien ci-dessus ou une vue qui permet de remplacer le filtre courant. La vue **Lots** n’affiche que les parents. Les exemples de filtres sont détaillés dans la documentation GitHub. [Filtres GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/filtering-projects)

[Index de toutes les tâches et de leurs dépendances](https://github.com/equipe-mariage-app/application-mobile-mariage/wiki/Index-des-taches) · [Project Sallio](https://github.com/orgs/equipe-mariage-app/projects/1)
