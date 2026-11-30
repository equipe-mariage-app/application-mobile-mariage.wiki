# Qualité et preuves d’évaluation

Chaque fonctionnalité livrée dans Sallio doit pouvoir être démontrée et reliée à une issue, à une PR relue et à un résultat de test. Cette page rassemble les exigences du cours, les contrôles proposés pour l’application et les preuves à conserver au fil des sprints.

## Exigences du cours

| Domaine | Attendu | Preuve à conserver |
| --- | --- | --- |
| Fonctionnalités et interface | Application Flutter originale validée et présentée, maquettes et parcours utilisables | Maquettes reliées aux stories, captures de l’application et démo Android |
| Architecture et gestion d’état | Code structuré, logique métier testable, gestion adaptée des états | Schéma des couches, PR représentative et test d’un état asynchrone |
| CI et tests | Tests unitaires exécutés par la CI. Les tests de widgets et d’intégration complètent la stratégie proposée dans le cours | Workflow versionné, lien vers une exécution GitHub Actions et résultats de tests |
| Internationalisation | Textes et formats adaptés aux locales retenues par l’équipe | Ressources ARB et le même parcours montré dans les langues retenues |
| Accessibilité | Navigation compréhensible, contrastes, libellés et cibles tactiles adaptés | Test de widget, vérification TalkBack et captures avec texte agrandi |
| Sécurité | Accès en lecture et écriture conformes aux rôles, secrets exclus du dépôt | Règles versionnées et tests d’autorisation avec plusieurs profils |
| Organisation du projet | Travail suivi sur GitHub, contributions régulières, branches et PR relues | Issues avec critères d’acceptation, tableau de suivi, revues et historique des contributions |
| Documentation et rendu | README produit et technique, progression du projet et soutenance | README vérifié depuis un clone neuf, liens vers les décisions et déroulé de la démo |

Le build APK en CI est facultatif selon le cours. Les fonctionnalités mobiles comme le hors-ligne, la caméra, le GPS et les notifications sont souhaitées. L’équipe choisit lesquelles démontrer selon l’état du parcours principal. Le [plan de travail](https://github.com/equipe-mariage-app/application-mobile-mariage/blob/242bdc6e0a45d82b26f298443d7962e243a6fd79/docs/plan-travail-sallio.md) contient la matrice de référence du cours, préparée sur la branche de documentation.

## État du suivi au 30 novembre 2026

- Le dépôt ne contient encore aucun workflow GitHub Actions. L’[issue #32](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/32) suit la première CI au jalon M1. L’[issue #44](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/44) suit le profilage du catalogue au jalon M4. L’[issue #12](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/12) suit la version Android de démonstration.
- La visibilité observée du dépôt est publique. Le support 01 demande un dépôt privé et un accès en lecture pour l’enseignant. La visibilité et les droits effectifs de l’enseignant restent à vérifier avec le propriétaire du dépôt.

## Contrôles proposés à chaque PR

1. Relier la PR à son issue et indiquer les critères validés. Ajouter une capture ou une courte vidéo si le parcours visible change.
2. Exécuter en CI la récupération des dépendances, le contrôle du format, l’analyse statique et les tests unitaires. Exécuter les tests de widgets dans la même vérification lorsque leur environnement le permet. Utiliser la même version Flutter que l’environnement de l’équipe.
3. Faire relire le changement par un autre membre. Pour les écrans, contrôler aussi les textes traduits, les états de chargement, de résultat vide et d’erreur, et l’usage avec un lecteur d’écran si le parcours concerné change.
4. Après intégration, consigner dans l’issue ou le compte rendu de sprint le lien vers la PR, le résultat CI et la preuve de démo, lorsque ces éléments s’appliquent.

Commandes locales proposées pour reproduire les vérifications de base.

```sh
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
```

Le test d’intégration Android se lance séparément sur émulateur ou appareil. Si le groupe retient un APK de démo, versionner la procédure de build et relier l’artefact au commit qui l’a produit. Les comptes de test et les secrets restent dans les paramètres ou l’environnement prévus pour leur usage. [GitHub Actions du dépôt](https://github.com/equipe-mariage-app/application-mobile-mariage/actions)

## Scénarios de test Sallio

| Niveau | Cas à couvrir en priorité | Conditions de vérification |
| --- | --- | --- |
| Unitaire | Recherche ou filtres du catalogue. Validation des champs d’une annonce. Calcul des états du calendrier et gestion des erreurs. | Dépendances remplacées par des doublures. Chaque résultat attendu est vérifié sans réseau réel. |
| Widget | Catalogue en chargement, vide puis renseigné. Fiche ouverte sans compte. Action Réserver et reprise du parcours vers la même salle après connexion. | Données fictives, route ou écran attendu, libellés sémantiques et affichage avec texte agrandi. |
| Règles d’accès | Un visiteur lit une annonce publiée. Un propriétaire modifie sa propre salle. La règle refuse la modification d’une annonce par un autre propriétaire et la réservation anonyme. | Exécuter les cas autorisés et refusés sur le backend retenu ou son émulateur avec des comptes distincts. |
| Intégration Android | Publier une salle depuis un compte propriétaire, la retrouver depuis le catalogue public, puis ouvrir la fiche en visiteur. | Données fictives reproductibles, lien vers les stories US-21 et US-27 et résultat du test. La réservation complète suit la décision métier de US-36. |

Pour les disponibilités, couvrir une salle avec des dates renseignées et une salle avec un calendrier vide. Les dates non renseignées sont présentées comme inconnues. Une disponibilité déclarée et une réservation confirmée ont chacune leur affichage et leur règle de validation.

## Internationalisation et accessibilité

- Centraliser les libellés, erreurs et textes de navigation dans les ressources ARB. Formater les dates du calendrier et les prix selon la locale. Le plan propose le français et le néerlandais. L’équipe valide les langues avant d’établir la couverture des traductions.
- Vérifier les écrans d’exploration, de fiche et de publication dans les locales retenues. Relire les messages d’erreur et vérifier que le texte tient avec une taille de police agrandie.
- Contrôler sous TalkBack qu’une personne peut trouver une salle, lire les informations essentielles et identifier l’action principale. Donner aux icônes des libellés accessibles et rendre les états du calendrier compréhensibles à l’aide de texte ou d’un symbole en plus de la couleur.
- Vérifier le contraste des combinaisons de la charte et la taille des cibles tactiles. Lors d’un changement d’interface, conserver le résultat des contrôles automatiques et la vérification manuelle pertinente.

## Preuves pour la soutenance

La démo proposée part du catalogue public, ouvre la fiche d’une salle, puis montre sa publication ou sa gestion avec le compte propriétaire. Pour chaque écran ou contrôle montré, garder un lien vers la story, la PR et sa vérification. Préparer deux comptes de test distincts et des annonces fictives pour illustrer les règles d’accès.

Pour la lecture en cache planifiée, démontrer l’ouverture d’une fiche déjà consultée, le passage en mode avion et l’indication que les disponibilités en cache peuvent être périmées. Si elle mesure la fluidité du catalogue, conserver une capture Flutter DevTools obtenue en mode profile sur un appareil physique. Les notifications, les tâches de fond et GraphQL sont des options techniques à retenir selon les besoins du produit. Si une mesure ou une démonstration manque, la noter dans le bilan avec le scénario restant à vérifier.

## Références des supports

- Support 01, p. 11 à 19 pour les attentes du projet, les preuves et le workflow GitHub.
- Supports 02 et 03, p. 15 à 23 et p. 23 à 25, 34 à 44 puis 46 à 48 respectivement pour les couches et l’état.
- Support 04, p. 9, 29 et 32 pour la stratégie de tests. Support 05, p. 38 à 48, 49 à 61 et 63 à 75 pour la CI, l’internationalisation et l’accessibilité.
- Support 06, p. 8 et 18 à 28 pour le cache et la résilience. Support 07, p. 39 à 42 pour le choix d’architecture API. Support 08, p. 18 à 43 puis 46 à 61 pour les tâches de fond, les notifications et les mesures.
