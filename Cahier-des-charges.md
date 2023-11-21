# Présentation du contexte du projet

Le client est Martin Fourmi, Entomologue spécialiste des fourmis travaillant comme chercheur au Musée des Sciences Naturelles. Il a besoin d'une simulation de colonie de fourmi dans le cadre de ses recherches afin de tester de multiples scénarios.

## Parties prenantes du projet

Client: Monsieur Martin fourmi
Prestataire: Mr Bastien Patureau, Jerome Verkyndt et Mr Timothy Truong, membres du groupe 2TL-8

## Objectif

Aider les recherche du client en lui permettant de simuler des colonies de fourmis dans différents contextes afin d'en observer leur évolution.

## Profil des utilisateurs

Seul Mr Fourmi utilisera ce projet dans le cadre de ses recherches. 

## Les fonctionnalités

- Interface graphique de la fourmilière.
- pouvoir changer les paramètres de départ lors du lancement d'une simulation (nombre de reines, nourriture, démographie de départ, race des fourmis, ...)
- auto-gestion de la colonie via des IA.
- Affichage des statistiques sur l'état de la fourmilière et de ces habitantes.
- Système de phéromone.
- passage du temps.
- permettre de suavegarder l'état d'une simulation et pouvoir la charger plus tard.
- Séparer les fourmis dans les différentes castes. (ouvirère, larve, reine, soldat, mâle).
- Provoquer des évènements aléatoires sur la colonie.

## Exigences non-fonctionnelles

- charte graphique à thème fourmi.

## Contrainte

- Le client demande spécifiquement que la solution à ses problèmes soit en Python.
- doit pouvoir simuler plusieurs milliers de fourmis.

## Gestion de projet

semaine du 6 novembre : Démo MVP et remise UML
semaine du 20 novembre : Remise des spécifications + réflexion gestion de projet et planification
Semaine du 27 novembre : Démo d'une version fonctionnelle (client et prof?)
Semaine du  4 decembre: Tests unitaires
Semaine du 11 décembre et après : Fin du projet (itérations supplémentaires, déploiement, maintenance,...) 

## Minimum Viable Product

Une simulation en console qui consiste en l'observation de l'évolution au fur et à mesure du temps d'une seule colonie de fourmis (ici Lasius Niger), avec comme paramètre de départ une reine. L'utilisateur pourra visualiser ces différentes statistiques sur la colonie : Durée de vie de la colonie, population de la colonie et quantité de nourriture consommée. L'utilisateur pourra passer au jour suivant dans la simulation via sa touche enter. Ces différentes statistiques évolueront au fil des jours. La nourriture sera consommée et réapprovisionnée en fonction du nombre de fourmi dans la colonie. La population grandira en fonction du cycle de ponte de la reine et la durée de vie de la colonie augmentera de 1 par jours passés.


