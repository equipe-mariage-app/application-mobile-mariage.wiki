# Réunions et décisions

Cette page enregistre les décisions qui changent le périmètre, les contrats techniques ou les conditions de livraison. Les affectations et l’avancement quotidien sont suivis dans [GitHub Projects](https://github.com/orgs/equipe-mariage-app/projects/1).

## Décisions de cadrage

| Sujet | Statut | Effet sur les travaux |
| --- | --- | --- |
| Consultation publique | Acté | Le visiteur accède à la recherche, à la fiche et aux disponibilités déclarées sans créer un compte. |
| Réservation et publication | Acté | Une réservation demande un compte actif. Un propriétaire se connecte avant de publier et gère ses annonces dans l’application mobile. |
| Disponibilités facultatives | Acté | Un propriétaire peut publier avec un calendrier vide. Les dates sans indication sont affichées comme inconnues. |
| Prise de contact | Option | Cette fonction n’est pas un prérequis du parcours de réservation. [#58](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/58) |
| Organisation | En place | Huit lots, sous-issues, priorités P0 à P2, tableau Sallio et quatre jalons. Les responsables sont choisis par l’équipe. |
| Échéance | Acté | Version finale prête le 20 janvier 2027, avant le 21 janvier 2027. [Jalon M4](https://github.com/equipe-mariage-app/application-mobile-mariage/milestone/4) |

## Décisions à instruire

| Sujet | Question à trancher | Consigner dans |
| --- | --- | --- |
| Réservation | Demande à accepter ou confirmation directe ? Une date inconnue peut-elle être demandée ? Que fait-on du paiement ? | [#30](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/30) avant [#41](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/41) |
| Architecture et SDK | Valider MVVM/Riverpod, la structure des fonctionnalités, la version Flutter et le contrat commun. | [#2](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/2), [#8](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/8), [#26](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/26) |
| Comptes et démo | Valider l’e-mail en premier, les règles d’activation et les projets Firebase utilisés. Google Sign-In reste une option du backlog. | [#34](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/34), [#35](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/35), [#36](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/36) |
| Langues et Android | Choisir les langues couvertes, l’appareil de référence et la procédure d’installation reproductible. | [#11](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/11), [#24](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/24) |
| Accès enseignant | Vérifier la visibilité et le mode d’accès attendus au regard du support de cours et de l’offre GitHub. | [#7](https://github.com/equipe-mariage-app/application-mobile-mariage/issues/7) |

## Modèle de compte rendu

```markdown
## AAAA-MM-JJ · Objectif de la réunion

- Présents et capacité pour le prochain sprint
- Version présentée, scénario essayé et résultat
- Décision, alternatives examinées et raison
- Effets sur les issues, dépendances et jalons
- Action, responsable, échéance et lien vers l’issue
- Objectif de la prochaine revue
```

Quand un choix technique engage plusieurs lots, ajouter son contexte, les options examinées, la décision, les conséquences et la preuve attendue. Lier le compte rendu à l’issue de décision et à la PR qui l’applique. [Architecture](https://github.com/equipe-mariage-app/application-mobile-mariage/wiki/Architecture) · [Plan du projet](https://github.com/equipe-mariage-app/application-mobile-mariage/wiki/Plan-du-projet)
