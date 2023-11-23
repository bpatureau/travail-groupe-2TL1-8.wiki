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

- Interface graphique de la fourmilière : Implémentation d’une interface 2D permettant de visualiser les galeries, les différentes fourmis composant la colonie ainsi que la nourriture (et à terme les phéromones ?).
- Paramètres de départ de la simulation : L’utilisateur pourra avant chaque début de simulation décider de la valeur initiale de plusieurs paramètres tels que la race de fourmis, le nombre de reines, la quantité de nourriture initiale ou encore la taille de la colonie.
- Auto-gestion de la colonie via IA (mdr)
- Affichage de statistiques sur l’état de la fourmilière : durant la simulation, l’utilisateur devra pouvoir visualiser différentes informations sur l’état de la colonie, le nombre de fourmis en vie, la quantité de nourriture en stock, le nombre d’œufs, etc.
- Système de phéromone : Les fourmis doivent pouvoir utiliser de manière réaliste différents types de phéromones, leurs permettant notamment de se déplacer ou d’acheminer la nourriture.
- Passage du temps : L’utilisateur doit pouvoir agir sur la temporalité de la simulation en faisant défiler plus ou moins vite les jours passés dans la simulation.
- Sauvegarde : Au début de la simulation, l’utilisateur se verra offrir la possibilité de lancer une simulation vierge ou bien de charger une simulation ayant déjà été jouée, par extension, à la fin de la simulation, l’utilisateur pourra si il le souhaite la sauvegarder.
- Castes de fourmis : La colonie doit être composée des différentes variétés de castes à savoir ; Reine, mâle, soldat, ouvrière,…
- Evènements aléatoires : Pour éviter la linéarité de la simulation, des évènements "aléatoires" pourront se produire, impactant plus ou moins fortement la vie de la colonie ; mort d'une certaine quantité de fourmis, perte de stock de nourriture, etc.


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


