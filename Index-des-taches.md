# Index des tâches et dépendances

Cet index reprend les **47 sous-tâches** des huit lots au 30 novembre 2026. Chaque issue contient ses critères d’acceptation et la preuve attendue. Les priorités et les jalons sont ceux du dépôt. Un tiret indique qu’aucune issue préalable n’est citée dans la rubrique « Dépendances ». Les dates, statuts et affectations à jour se consultent dans GitHub.

## Comment lire les dépendances

Une tâche dépendante peut être préparée sur maquettes ou données fictives. Avant d’annoncer son résultat comme démontrable, vérifier que les contrats ou comportements attendus de ses dépendances sont réellement disponibles. S’il manque un prérequis, décrire le blocage dans l’issue et choisir une autre tâche prête.

- **Socle** · [#8](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/8) fixe le SDK et débloque notamment le démarrage Android, le squelette Flutter, les émulateurs et la CI.
- **Catalogue et publication** · [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26) fixe les contrats Dart. Les écrans peuvent avancer avec des données fictives. La consultation des disponibilités [#45](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/45) rejoint le catalogue [#29](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/29) et les dates persistées [#40](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/40).
- **Réservation** · [#41](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/41) attend le choix métier [#30](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/30), la session [#9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9), les droits [#37](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/37) et le calendrier [#40](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/40). Le parcours mobile [#47](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/47) relie la fiche et la validation serveur. La reprise sans doublon [#42](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/42) s’appuie sur le backend et la gestion des erreurs réseau.
- **Livraison** · [#53](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/53) combine le parcours propriétaire, la persistance et la CI. La version de démo [#12](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/12), les preuves [#13](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/13) et la localisation/accessibilité [#11](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/11) alimentent la préparation de la soutenance [#54](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/54).

## Lot 01 · Organisation et environnement

Issue parente [#15](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/15).

| Tâche | Priorité | Jalon | Dépendances directes indiquées dans l’issue |
| --- | --- | --- | --- |
| [#7](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/7) · TECH-01 · Mettre en place les accès et le flux GitHub | P0 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | — |
| [#8](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/8) · TECH-02 · Fixer le SDK Flutter et reproduire le Dev Container | P0 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | — |
| [#23](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/23) · Préparer le premier sprint et le suivi des contributions | P1 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | [#7](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/7) |
| [#24](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/24) · Valider le démarrage Android sur les postes de l’équipe | P1 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | [#8](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/8) |

## Lot 02 · Architecture Flutter et gestion d’état

Issue parente [#16](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/16).

| Tâche | Priorité | Jalon | Dépendances directes indiquées dans l’issue |
| --- | --- | --- | --- |
| [#2](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/2) · Adopter MVVM et Riverpod et définir l’arborescence Flutter | P0 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | — |
| [#25](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/25) · Créer le squelette Flutter et injecter les dépendances | P1 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | [#8](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/8), [#2](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/2) |
| [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26) · Définir les modèles et contrats Dart partagés | P0 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | [#2](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/2) |
| [#27](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/27) · Valider le flux Vue, ViewModel et repository sur le catalogue | P1 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | [#25](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/25), [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26) |

## Lot 03 · Frontend et expérience utilisateur

Issue parente [#17](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/17).

| Tâche | Priorité | Jalon | Dépendances directes indiquées dans l’issue |
| --- | --- | --- | --- |
| [#1](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/1) · Valider les maquettes et parcours Sallio | P1 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | — |
| [#28](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/28) · Mettre en place le thème Sallio et les composants communs | P1 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | [#1](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/1), [#25](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/25) |
| [#29](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/29) · Afficher le catalogue public avec recherche et filtres | P1 | [M2](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26), [#28](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/28) |
| [#45](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/45) · Afficher la fiche publique et les disponibilités d’une salle | P1 | [M2](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26), [#29](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/29), [#40](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/40) |
| [#46](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/46) · Créer les écrans Mes salles, publication et calendrier | P1 | [M2](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26), [#28](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/28), [#9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9), [#39](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/39), [#40](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/40) |
| [#47](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/47) · Réaliser le parcours client de réservation et son historique | P1 | [M3](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/3) | [#45](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/45), [#9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9), [#41](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/41) |
| [#55](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/55) · Explorer les salles par ville et sur une carte | P2 · option | À planifier | [#29](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/29), [#45](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/45) |
| [#56](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/56) · Enregistrer des salles favorites et organiser des dossiers | P2 · option | À planifier | [#45](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/45), [#9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9) |
| [#57](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/57) · Afficher le profil, les paramètres et les pages d’aide | P2 · option | À planifier | [#35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35), [#9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9) |
| [#58](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/58) · Permettre les échanges entre client et propriétaire | P2 · option | À planifier | [#45](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/45), [#9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9), [#37](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/37) |
| [#59](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/59) · Cadrer et réaliser le parrainage d’un propriétaire | P2 · option | À planifier | [#35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35) |

## Lot 04 · Authentification et sécurité

Issue parente [#18](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/18).

| Tâche | Priorité | Jalon | Dépendances directes indiquées dans l’issue |
| --- | --- | --- | --- |
| [#9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9) · TECH-03 · Gérer la session et reprendre le parcours après connexion | P1 | [M2](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | [#25](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/25), [#34](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/34), [#35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35) |
| [#34](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/34) · Configurer Firebase Auth et la connexion par e-mail | P1 | [M2](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | [#25](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/25), [#3](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/3) |
| [#35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35) · Valider le profil, l’âge déclaré et l’acceptation de la charte | P1 | [M2](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | [#34](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/34), [#10](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/10) |
| [#36](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/36) · Valider Google Sign-In sur Android | P2 · option | À planifier | [#34](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/34), [#35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35) |
| [#37](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/37) · Appliquer et tester les droits d’accès Firebase | P0 | [M2](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | [#3](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/3), [#10](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/10), [#35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35) |
| [#38](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/38) · Rendre l’accès aux données et la demande de suppression disponibles | P1 | [M3](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/3) | [#35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35), [#37](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/37) |

## Lot 05 · Backend Firebase et données

Issue parente [#19](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/19).

| Tâche | Priorité | Jalon | Dépendances directes indiquées dans l’issue |
| --- | --- | --- | --- |
| [#3](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/3) · Configurer les émulateurs Firebase et les données de démonstration | P0 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | [#8](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/8) |
| [#10](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/10) · TECH-04 · Définir les collections Firestore et les requêtes du catalogue | P0 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26), [#3](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/3) |
| [#30](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/30) · Décider les règles de demande et de confirmation | P0 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | — |
| [#39](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/39) · Persister la publication, la modification et les photos des salles | P0 | [M2](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | [#10](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/10), [#37](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/37) |
| [#40](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/40) · Enregistrer et lire les disponibilités par journée | P1 | [M2](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/2) | [#10](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/10), [#37](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/37) |
| [#41](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/41) · Implémenter la demande et la confirmation de réservation | P0 | [M3](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/3) | [#9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9), [#37](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/37), [#40](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/40), [#30](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/30) |

## Lot 06 · Réseau et capacités mobiles

Issue parente [#20](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/20).

| Tâche | Priorité | Jalon | Dépendances directes indiquées dans l’issue |
| --- | --- | --- | --- |
| [#31](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/31) · Traduire les erreurs réseau en états utiles et permettre un nouvel essai | P1 | [M3](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/3) | [#27](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/27), [#29](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/29) |
| [#42](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/42) · Reprendre une demande après une coupure sans créer de doublon | P1 | [M3](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/3) | [#41](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/41), [#31](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/31) |
| [#48](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/48) · Lire le catalogue public en cache et le rafraîchir après reconnexion | P1 | [M3](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/3) | [#45](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/45), [#39](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/39), [#31](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/31) |
| [#49](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/49) · Prendre ou choisir une photo dans le formulaire propriétaire | P2 · option | À planifier | [#46](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/46), [#39](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/39) |
| [#50](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/50) · Notifier le client après acceptation d’une réservation | P2 · option | À planifier | [#41](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/41), [#47](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/47) |
| [#51](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/51) · Cadrer une synchronisation hors ligne et les tâches de fond | P2 · option | À planifier | [#48](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/48) |

## Lot 07 · Qualité, tests, CI/CD et accessibilité

Issue parente [#21](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/21).

| Tâche | Priorité | Jalon | Dépendances directes indiquées dans l’issue |
| --- | --- | --- | --- |
| [#11](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/11) · TECH-05 · Internationaliser les écrans et vérifier leur accessibilité | P1 | [M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | [#25](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/25), [#28](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/28) |
| [#32](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/32) · Mettre en place GitHub Actions pour les PR Flutter | P0 | [M1](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/1) | [#8](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/8) |
| [#43](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/43) · Couvrir les règles métier par des tests unitaires | P1 | [M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26), [#35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35), [#32](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/32) |
| [#44](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/44) · Mesurer les performances du catalogue sur Android | P1 · option | [M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | [#29](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/29), [#39](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/39) |
| [#52](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/52) · Tester les widgets et leurs états essentiels | P1 | [M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | [#27](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/27), [#45](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/45), [#9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9), [#32](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/32), [#11](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/11) |
| [#53](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/53) · Automatiser le scénario Android de bout en bout | P0 | [M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | [#46](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/46), [#39](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/39), [#32](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/32) |

## Lot 08 · Documentation, livraison et soutenance

Issue parente [#22](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/22).

| Tâche | Priorité | Jalon | Dépendances directes indiquées dans l’issue |
| --- | --- | --- | --- |
| [#12](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/12) · TECH-06 · Préparer la version Android de démonstration | P1 | [M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | [#53](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/53) |
| [#13](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/13) · TECH-07 · Compléter le README et relier les preuves d’évaluation | P1 | [M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | [#8](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/8) |
| [#33](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/33) · Tenir le Wiki et le journal des décisions | P1 | [M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | [#23](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/23), [#2](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/2) |
| [#54](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/54) · Préparer et répéter la soutenance | P0 | [M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) | [#13](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/13), [#12](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/12), [#11](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/11) |

[Plan et jalons](https://github.com/equipe-mariage-app/application-mobile-mariage/wiki/Plan-du-projet) · [Toutes les issues](https://github.com/equipe-mariage-app/application-mobile-mariage/issues)
