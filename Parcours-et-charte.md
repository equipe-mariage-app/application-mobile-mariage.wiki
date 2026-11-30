# Parcours, cas d’utilisation et charte graphique

## Vision produit

Une personne qui organise un événement veut comparer des salles et comprendre leurs conditions de location avant de créer un compte. Le propriétaire veut publier et suivre ses salles depuis son téléphone. Sallio reprend des conventions de découverte familières, comme les cartes photo, les filtres et une fiche détaillée. Le logo, les couleurs et les écrans de référence proviennent de la maquette Sallio.

## Acteurs et droits

| Acteur | Peut faire | Condition |
| --- | --- | --- |
| Visiteur | Rechercher, filtrer, consulter une annonce publiée et ses dates déclarées | Sans compte |
| Client | Reprendre la réservation, soumettre une demande après validation et consulter son historique | Session et compte Sallio actif |
| Propriétaire | Ouvrir **Mes salles**, publier, modifier ses annonces et gérer leur calendrier | Compte actif et droits sur la salle |
| Service de réservation | Vérifier le compte, l’état de l’annonce, les conflits et écrire le résultat | Validation côté serveur. Les transitions exactes sont cadrées dans #30. |

## Cas d’utilisation

### CU-01 · Explorer et ouvrir une fiche sans compte

**Acteur** · Visiteur ou client. **Point de départ** · Accueil public.

1. Consulter les cartes avec les informations essentielles comme la photo, la ville et le prix par jour.
2. Saisir un mot-clé ou choisir un type d’événement. Les critères peuvent se combiner.
3. Ouvrir une fiche de salle et consulter description, photos, capacité, prix, ville et disponibilités déclarées.

**Cas à vérifier** · Résultat vide avec retour possible à l’ensemble des salles. Erreur réseau avec réessai. Annonce devenue inaccessible avec retour au catalogue. Un calendrier vide affiche « Disponibilités non renseignées ». [Catalogue #29](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/29) · [Fiche #45](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/45)

### CU-02 · Créer un compte ou ouvrir une session

**Acteur** · Visiteur. **Déclencheur** · Le visiteur choisit « Réserver », « Proposer une salle » ou l’entrée de connexion.

1. Proposer le mode de connexion prévu pour le jalon. La connexion par e-mail est planifiée en premier, et Google Sign-In est suivi séparément.
2. Pour une inscription, valider les informations demandées, l’âge déclaré et l’acceptation de la charte selon la règle d’activation retenue.
3. Une fois la session et le compte actifs, reprendre l’action initiale. L’annulation d’une connexion depuis une fiche ramène à cette fiche.

**Cas à vérifier** · Identifiants non acceptés, profil incomplet, annulation et déconnexion. [Session #9](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/9) · [E-mail #34](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/34) · [Profil et charte #35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35)

### CU-03 · Publier et gérer mes salles sur mobile

**Acteur** · Propriétaire connecté. **Point de départ** · Espace **Mes salles**.

1. Afficher les annonces du propriétaire et une action de création en cas de liste vide.
2. Encoder les champs requis puis publier. La nouvelle salle apparaît dans **Mes salles** et dans le catalogue public.
3. Ouvrir une annonce, vérifier son formulaire prérempli et enregistrer une modification.
4. Depuis la salle, ajouter ou retirer des disponibilités si le propriétaire le souhaite. Une salle peut rester publiée avec un calendrier vide.

**Cas à vérifier** · Champs invalides, photo indisponible, date passée, accès refusé à un autre propriétaire, changement visible sur la fiche publique. [Écrans #46](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/46) · [Publication #39](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/39) · [Calendrier #40](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/40) · [Accès #37](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/37)

### CU-04 · Réserver depuis une fiche

**Acteur** · Client, ou visiteur qui se connecte en cours de parcours. **Point de départ** · Fiche d’une annonce publiée.

1. Choisir « Réserver » puis reprendre sur la même salle après connexion si nécessaire.
2. Choisir une journée selon les règles retenues. Demander au serveur de valider la disponibilité et l’action.
3. Afficher un statut correspondant au résultat. Retrouver ses propres réservations dans l’historique prévu.

**Cas à vérifier** · Annulation de la connexion, date prise entre deux consultations, coupure après l’envoi, nouvelle tentative sans doublon. La demande à accepter par le propriétaire est un scénario à acter, avec la règle des jours inconnus et la place éventuelle du paiement. [Décision #30](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/30) · [Backend #41](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/41) · [Parcours #47](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/47) · [Reprise #42](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/42)

### CU-05 · Gérer mes données et ma session

L’utilisateur connecté peut se déconnecter, accéder à ses options de confidentialité et demander l’accès à ses données ou la suppression de son compte. La procédure, la vérification du titulaire et le devenir des données liées sont à préciser. [Confidentialité #38](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/38)

### CU-06 · Contacter un propriétaire

La prise de contact est un plus. Si le lot la retient, un client pourra contacter le propriétaire depuis la fiche et le propriétaire pourra lui répondre. Les échanges restent accessibles à leurs participants. La réservation doit pouvoir suivre son propre parcours. [Option #58](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/58)

## Charte et comportements des écrans

| Élément | Référence de réalisation |
| --- | --- |
| Identité | Logo de `sallio_mockups.drawio`, bleu nuit `#0F2942` et orange `#FF6B00`. Centraliser ces couleurs dans le thème et vérifier chaque combinaison de texte et fond. |
| Accueil et fiche | Cartes photo, hiérarchie des informations, navigation basse et action principale visible. |
| Espace propriétaire | Vue mobile « Mes salles », formulaire et calendrier. Afficher le nom de la salle dans les écrans de gestion pour éviter d’agir sur la mauvaise annonce. |
| États d’écran | Prévoir chargement, vide, erreur, réessai et confirmation d’enregistrement. Indiquer si les données sont issues du cache. |
| Accessibilité | Libellés lisibles par TalkBack, texte agrandissable, contrastes vérifiés. Utiliser un libellé en plus des couleurs du calendrier. |

La validation des maquettes et la construction du thème sont suivies par [#1](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/1) et [#28](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/28). Les critères par besoin sont sur la page [User stories](https://github.com/equipe-mariage-app/application-mobile-mariage/wiki/User-stories).
