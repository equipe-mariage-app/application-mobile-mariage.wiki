# Architecture et choix techniques

Le premier parcours à livrer relie une publication par un propriétaire à sa consultation par un visiteur sans compte. Ce parcours valide la navigation, la persistance et les permissions. Le calendrier et la réservation s’appuient ensuite sur la même fiche. Dans la branche de documentation consultée, le dépôt contient le squelette Flutter et le Dev Container. Les choix ci-dessous décrivent l’architecture proposée pour l’application.

## Flutter, MVVM et Riverpod

Le code Flutter est organisé par fonctionnalité, par exemple catalogue, compte, espace propriétaire et réservation. Le schéma MVVM donne à chaque écran une vue qui affiche, et un ViewModel qui reçoit les actions et prépare l’état à afficher. Riverpod fournit les dépendances du ViewModel et propage les changements d’état aux widgets. Un repository présente une interface Dart pour lire ou modifier les données. Son implémentation peut utiliser des données fictives, puis Firebase.

Dans un découpage MVC, le contrôleur reçoit aussi les actions, mais le ViewModel offre à Sallio un point explicite où traiter les transitions dont l’interface a besoin. Par exemple, le catalogue passe de chargement à résultat, liste vide ou erreur, avec un état de réessai. Le choix MVVM et Riverpod permet de vérifier ces transitions sans démarrer Firebase. Les règles métier réutilisées ou complexes, comme le choix d’une date et les transitions de réservation, peuvent vivre dans des cas d’usage Dart indépendants des widgets. [Guide d’architecture Flutter](https://docs.flutter.dev/app-architecture/guide) · [Providers Riverpod](https://riverpod.dev/docs/concepts2/providers)

```mermaid
flowchart LR
    A["Écran Flutter"] --> B["ViewModel et état Riverpod"]
    B --> C["Contrat du repository"]
    C --> D["Données fictives en développement et en test"]
    C --> E["Implémentation FlutterFire"]
    E --> F["Firebase"]
```

## Contrats et données

Avant de relier les écrans à Firebase, définir des objets et des contrats partagés. Le catalogue et la fiche utilisent le même identifiant de salle. Les opérations de recherche et de consultation exposent également leurs états d’erreur. Un modèle minimal permet à une personne de développer les écrans avec des données fictives pendant qu’une autre prépare Firestore et ses règles.

| Donnée | Contenu minimal et confidentialité |
| --- | --- |
| Salle publiée | Nom, ville, description, capacité, types d’événements, prix par jour et références des photos visibles. La recherche publique cible les annonces publiées. |
| Profil Sallio | Identifiant Firebase, état d’activation et rôles nécessaires. Les données de compte vivent dans des documents séparés des annonces publiques. |
| Disponibilité | Salle et journée locale de l’événement. Un jour non renseigné reste de disponibilité inconnue. La consultation du calendrier peut être publique. |
| Réservation | Salle, jour, client et statut. Le client concerné et le propriétaire de la salle accèdent aux informations utiles à leur rôle. |

Firestore est proposé pour les fiches et les données du projet, Cloud Storage pour les photos, et des fonctions backend pour les opérations sensibles. Les requêtes publiques doivent respecter les contraintes des règles Firestore dès leur construction. Le backend vérifie aussi le rôle, l’activation du compte et la propriété de la salle lorsqu’une fonction utilise un compte de service. Conserver les règles et les jeux de données fictifs dans le dépôt et vérifier les cas visiteur, propriétaire A et propriétaire B avec les émulateurs. [Règles et requêtes Firestore](https://firebase.google.com/docs/firestore/security/rules-query) · [Firebase Emulator Suite](https://firebase.google.com/docs/rules/emulator-setup)

## Compte et réservation

Firebase Authentication doit fournir la session. Le profil Sallio complète cette identité et détermine si l’utilisateur peut accéder aux fonctions réservées. La fiche et le calendrier publié restent accessibles aux visiteurs. Une tentative de réservation sans session reprend sur la même salle après la connexion ou l’inscription. La publication et la modification vérifient les droits du propriétaire.

La connexion par e-mail et mot de passe est la première méthode proposée. Google Sign-In est un second mode à valider sur Android, avec la configuration Firebase et l’empreinte SHA‑1. L’e-mail figure au jalon M2. Google est marqué P2 et reste à planifier. Les conditions d’activation du profil doivent être confirmées par l’équipe. [E-mail #34](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/34) · [Profil #35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35) · [Google #36](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/36) [Firebase Authentication avec Flutter](https://firebase.google.com/docs/auth/flutter/start) · [Connexion fédérée Google](https://firebase.google.com/docs/auth/flutter/federated-auth)

Le parcours proposé pour US-36 est une demande à la journée, acceptée ou refusée par le propriétaire. L’équipe doit décider de cette règle, du rôle d’un jour non renseigné dans le parcours de demande et du périmètre du paiement. Si l’acceptation par le propriétaire est retenue, le serveur valide la session et les droits, puis confirme atomiquement la demande et l’occupation de la journée. Un identifiant stable de demande évite qu’une relance après un délai réseau crée un doublon. Vérifier par test que deux demandes concurrentes ne peuvent pas réserver la même salle le même jour. [Transactions Firestore](https://firebase.google.com/docs/firestore/manage-data/transactions)

## Réseau et extensions mobiles

Commencer par la lecture hors ligne du catalogue déjà consulté. Afficher l’origine des données quand elles proviennent du cache, permettre de réessayer et rafraîchir au retour du réseau. Demander une réponse du serveur pour toute confirmation de réservation. La synchronisation d’écritures hors ligne, si retenue, demande une stratégie de reprise et de résolution des conflits. [Persistance hors ligne Firestore](https://firebase.google.com/docs/firestore/manage-data/enable-offline)

Pour le premier parcours, l’accès aux données passe par FlutterFire derrière les repositories. GraphQL fait partie du cours et reste une option d’API si un besoin de Sallio le justifie. Les notifications push peuvent ensuite signaler l’acceptation d’une réservation sans y inclure de données privées. Les tâches de fond restent liées à un besoin concret de synchronisation différée. Pour le catalogue, démarrer avec des vignettes adaptées et une liste paginée ou paresseuse, puis mesurer sur Android physique avec Flutter DevTools en mode profile. [Messagerie Firebase pour Flutter](https://firebase.google.com/docs/cloud-messaging/flutter/client) · [Analyse des performances Flutter](https://docs.flutter.dev/tools/devtools/performance)

## Décisions d’équipe et vérification

Consigner la validation de MVVM/Riverpod et les conséquences sur le dépôt dans [#2](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/2). Les contrats Dart et le schéma Firestore sont suivis dans [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26) et [#10](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/10). La décision de réservation est suivie dans [#30](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/30). Le premier test architectural peut comparer le même écran de catalogue avec un repository fictif, une liste vide et une erreur. Le test d’intégration vérifie ensuite qu’une annonce créée par un propriétaire apparaît dans une session visiteur. La démo doit utiliser un environnement dédié et des comptes fictifs. Si l’équipe veut déployer Cloud Storage ou Cloud Functions, valider les conditions de facturation avant le déploiement. [Conditions Cloud Storage](https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024) · [Déploiement Cloud Functions](https://firebase.google.com/docs/functions/get-started)
