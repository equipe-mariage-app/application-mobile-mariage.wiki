# Installation et environnement

La configuration du dépôt fournit le service Compose `flutter-workspace` et un Dev Container VS Code. Il monte le dépôt dans `/workspace` et installe l’extension Flutter. L’image utilise actuellement le tag `stable`. La tâche [#8](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/8) doit fixer la version et vérifier qu’elle correspond aussi à la CI.

## Préparer le poste

1. Installer Git, Docker avec Compose, VS Code et son extension Dev Containers pour suivre le parcours de l’équipe. Démarrer Docker.
2. Cloner le dépôt de l’organisation. Si le clone précède le transfert, vérifier le résultat de `git remote -v` et, si nécessaire, corriger l’adresse avec `git remote set-url origin https://github.com/equipe-mariage-app/application-mobile-mariage.git`.
3. Ouvrir le dossier dans VS Code. Lancer **Dev Containers: Reopen in Container** dans la palette de commandes.

```bash
git clone https://github.com/equipe-mariage-app/application-mobile-mariage.git
cd application-mobile-mariage
code .
```

## Vérifier le SDK et le projet

Dans le terminal du conteneur, depuis la racine du projet :

```bash
flutter --version
flutter doctor -v
flutter pub get
flutter analyze
flutter test
```

Avec Compose seul, démarrer `docker compose up -d`, puis utiliser par exemple `docker compose exec flutter-workspace flutter --version`. Pour diagnostiquer le service, utiliser `docker compose ps` et `docker compose logs flutter-workspace`. Le port 8080 peut servir à un aperçu Flutter Web si la cible Web fonctionne sur la branche. Pour un aperçu depuis le conteneur, utiliser `flutter run -d web-server --web-hostname 0.0.0.0 --web-port 8080`, puis ouvrir `http://localhost:8080`.

## Exécuter sur Android

L’émulateur ou le téléphone doit être détecté par l’environnement qui lance Flutter. L’option simple à valider pour le groupe consiste à utiliser Android Studio ou un appareil avec débogage USB sur la machine hôte, avec le même SDK Flutter que le conteneur. Dans le terminal de cet environnement :

```bash
flutter doctor -v
flutter devices
flutter run -d <identifiant-affiche>
```

Si Android n’apparaît pas, vérifier que l’émulateur est démarré ou que le téléphone a autorisé le débogage USB, puis relancer `flutter devices` depuis le même terminal. Noter la version Flutter, l’appareil et le résultat sur [#24](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/24). L’aperçu Web aide à travailler sur les écrans. La recette du rendu se déroule sur Android.

## Données de développement et version de démonstration

L’équipe doit encore documenter les commandes Firebase, les données fictives et la séparation développement / démonstration dans [#3](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/3). Le test de bout en bout et l’installation de l’APK final sont suivis par [#53](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/53) et [#12](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/12). Garder les clés privées et les comptes de démo hors du dépôt et du wiki.

[README du dépôt](https://github.com/equipe-mariage-app/application-mobile-mariage#readme) · [Guide de contribution](https://github.com/equipe-mariage-app/application-mobile-mariage/wiki/Contribuer)
