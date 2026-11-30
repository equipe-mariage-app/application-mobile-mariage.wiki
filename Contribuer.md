# Contribuer à Sallio

Le dépôt de référence est [equipe-mariage-app/application-mobile-mariage](https://github.com/equipe-mariage-app/application-mobile-mariage). La branche par défaut est `main`, et la protection est actuellement déclarée sur `develop`. Le README indique de créer les branches de travail depuis `develop` et d’y ouvrir les PR. Les règles précises imposées par GitHub, comme le nombre d’approbations, se vérifient dans les paramètres du dépôt.

## Prendre un lot dans GitHub Projects

1. Ouvrir le [Project Sallio](https://github.com/orgs/equipe-mariage-app/projects/1) et commencer par « Sprint en cours », « Backlog URGENT » ou « My Items ». La vue « Lots » aide à repérer l’issue parente. Chercher l’issue de la story ou du travail technique avant d’en créer une. Les identifiants du backlog comme `US-27` restent dans les titres. Les numéros GitHub identifient les issues et servent à lier les PR.
2. Choisir un résultat que l’on peut vérifier séparément. Renseigner l’issue avec le périmètre, deux à quatre critères d’acceptation, les dépendances, la preuve attendue et la priorité utilisée par l’équipe, `P0`, `P1` ou `P2`. Assigner une personne responsable et convenir de la revue avec un autre membre. Affecter l’itération quand le travail est retenu au sprint.
3. Pour un lot trop gros, créer des sous-issues avec des résultats et des responsabilités distincts. Une checklist dans l’issue suffit pour quelques étapes d’exécution portées par la même personne. Garder l’issue du lot ouverte jusqu’à la validation de son résultat complet.
4. Passer le ticket de `Ready` à `In progress` au démarrage, puis à `In review` quand la PR est prête. En cas de blocage, indiquer dans l’issue la cause, la dépendance concernée et la personne qui peut aider. Mettre à jour le Project à chaque changement significatif.

**Exemple de découpage.** Dans le lot 03, les tickets #29 et #45 couvrent l’affichage des cartes et l’ouverture d’une fiche sans compte. La première issue vérifie qu’un visiteur voit les annonces publiées. La seconde vérifie que la carte ouvre la bonne fiche et qu’une annonce devenue inaccessible affiche un retour au catalogue. Les preuves sont un test de widget et une courte démo Android. [Documentation GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects)

## Travailler sur une branche

`develop` est la branche d’intégration. `main` sert aux versions validées et aux démonstrations. Une branche courte porte un résultat cohérent, avec le type de travail, le numéro d’issue et un nom lisible. Utiliser `feature/` pour une fonctionnalité, `fix/` pour une correction et `docs/` pour un changement documentaire.

Avant de démarrer, vérifier que `origin` pointe vers le dépôt d’équipe. Dans un clone neuf où seule la branche distante existe, créer la branche locale avec `git switch --track origin/develop` après `git fetch origin`.

```bash
git status --short
git remote -v
git fetch origin
git switch develop
git pull --ff-only origin develop
git switch -c feature/45-us-27-fiche-salle
```

L’exemple utilise l’issue réelle #45 pour la fiche de salle. Remplacez ce numéro et le nom de branche pour votre propre tâche. Travailler depuis un espace de travail propre ou isoler les changements en cours avant de changer de branche. Garder les commits lisibles et spécifier les fichiers concernés.

```bash
flutter analyze
flutter test
git diff --check
git status --short
git add -- lib/catalogue/ test/catalogue/
git diff --cached
git commit -m "feat(catalogue): ouvrir la fiche de salle sans compte"
git push -u origin feature/45-us-27-fiche-salle
```

Les dossiers dans `git add` illustrent la commande. Adapter les chemins à la structure réelle et à la modification. Si la configuration ou les dépendances ont changé, suivre aussi les étapes d’installation et de génération documentées. Avant de proposer la fusion, examiner le diff et vérifier que seuls les fichiers utiles figurent dans la PR. Garder les secrets et les données personnelles hors du dépôt.

## Ouvrir et relire une pull request

Ouvrir une PR de la branche de travail vers `develop`. Ajouter `Refs #45` dans sa description et relier l’issue depuis la section « Development » si le lien n’est pas déjà présent. Une PR en brouillon permet de demander un avis tôt. Quand le travail est vérifiable, demander une revue à un autre membre et passer l’issue à `In review`.

La description de la PR contient le résultat livré, les critères vérifiés, les commandes de test, les éventuelles limites et une preuve adaptée. Pour un écran, joindre une capture ou indiquer le scénario Android à reproduire. Pour une règle d’accès, montrer un cas autorisé et un cas refusé. Le relecteur vérifie les critères, les résultats de CI et les impacts sur les parcours voisins, la localisation ou l’accessibilité selon la modification.

**Convention proposée.** Fusionner quand un pair a approuvé la PR et que les contrôles applicables passent. Les quatre membres alternent développement et revue. Si la CI est indisponible, garder le ticket en revue jusqu’à la résolution ou consigner explicitement la décision de l’équipe et les contrôles exécutés.

## Exemple de description de PR

**Titre GitHub** · `feat(catalogue): ouvrir la fiche de salle sans compte`

**Comparaison** · `feature/45-us-27-fiche-salle` vers `develop`

```markdown
Refs #45

## Résultat
Une carte du catalogue ouvre la fiche correspondant à son identifiant.
Le visiteur peut consulter les informations et les disponibilités déclarées.

## Vérification
- [ ] Sur Android, lancer Sallio sans compte et ouvrir une salle du jeu de test.
- [ ] Vérifier le nom, la capacité et le prix, puis tester une salle sans dates.
- [ ] Exécuter flutter analyze et flutter test. Ajouter les résultats réels.
- [ ] Ajouter une capture de la fiche dans la PR.

## À relire
Vérifier le retour au catalogue quand une annonce devient inaccessible
et le libellé « Disponibilités non renseignées » au lecteur d’écran.
```

Ces cases décrivent les vérifications de l’exemple. L’auteur les coche après les avoir exécutées et le relecteur peut reprendre le même scénario.

## Fermer une issue au bon moment

GitHub interprète les mots-clés de fermeture d’une description de PR, comme `Closes #45`, quand la PR cible la branche par défaut. Pour un changement intégré dans `develop`, utiliser `Refs #45` et garder le lien visible. Si l’équipe souhaite fermer l’issue à la livraison, ajouter `Closes #45` à la PR de livraison de `develop` vers `main`. Si elle ferme l’issue manuellement après validation sur `develop`, joindre le lien de la PR et conserver séparément la référence de la version livrée. [Lier une PR à une issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)

Une fois le résultat validé selon la convention choisie, mettre l’issue à jour avec la preuve et vérifier le passage à `Done` dans le Project. À la revue de sprint, montrer le parcours sur appareil et relever les écarts pour l’itération suivante.
