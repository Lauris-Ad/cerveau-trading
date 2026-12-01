---
id: e09
numero: 9
titre: "Gamma : quand les niveaux vieillissent"
description: "Complément de la leçon 10 : la dernière photo du 19 novembre, deux walls au même strike, une chaîne vide qui faisait mentir les niveaux, notre formule vérifiée, et pourquoi un niveau de dix jours n'est plus un niveau. Trois erreurs et un exercice."
date: 2026-12-01
sources:
  - "02 - Leçons/10 - Gamma, niveaux, flux et confirmation.md"
  - "02 - Leçons/17 - Régimes de gamma, flip et walls.md"
  - "Outil/archives_gamma/niveaux.csv"
---

## Accroche

Bienvenue dans le cerveau trading. Épisode 9.

Cet épisode ne relit pas ta leçon 10. Il suppose que tu sais déjà ce qu'est un niveau valide, un frein, un accélérateur, et le flux de primes. Ici, on regarde ce qui est arrivé à nos niveaux gamma en vrai, ces deux dernières semaines. Quatre choses que la leçon ne dit pas : ce que montre notre dernière photo, comment une donnée vide a failli nous tromper, comment on a vérifié notre propre formule, et pourquoi un niveau vieillit.

## La dernière photo

Depuis le 20 novembre, le Cboe refuse l'accès gratuit à son ordinateur, avec une page de blocage. On ne contourne pas ce blocage : le collecteur réessaie une fois par heure, c'est tout. Notre dernière photo date donc du 19 novembre, à 21 heures 55, heure de Paris.

Ce soir-là, le S&P 500 est à 7 182. Le point de bascule du gamma, le zéro gamma, est à 7 453. Le prix est donc environ 3,6 pour cent en dessous. Le GEX total est d'environ moins 122 milliards de dollars : régime négatif, celui où, en théorie, les dealers amplifient les mouvements.

Le détail curieux, c'est que le call wall et le put wall tombent sur le même strike : 7 000. Même chose sur le Nasdaq 100 : 27 000 pour les deux. Un chiffre rond attire beaucoup de contrats, des deux côtés. Un niveau qui est à la fois le plus gros mur de calls et le plus gros mur de puts, ça ne dit pas « le prix va rebondir ici ». Ça dit seulement : beaucoup de gens ont parié autour de ce chiffre rond.

## Une chaîne vide qui mentait

Le 17 novembre, vers 9 heures 45 à New York, le Cboe nous a renvoyé une chaîne d'options avec un open interest à zéro partout. Le calcul a tourné quand même, et il a écrit un GEX de zéro. Sur le graphique, ça ressemblait à un régime qui bascule. En réalité, c'était juste une donnée vide.

Depuis, le collecteur refuse une chaîne vide, et les lignes fausses ont été retirées, avec une sauvegarde. La leçon est simple : avant de lire un niveau, regarde d'où vient le chiffre et à quelle heure. Un changement brutal du gamma, c'est souvent d'abord un problème de données.

## Notre formule, vérifiée

On calcule nous-mêmes le gamma de chaque option, avec la formule de Black et Scholes. Le Cboe donne aussi son propre gamma. On a comparé les deux sur les options proches du prix : la corrélation est de 0,997. Nos niveaux ne sont donc pas faux à cause du calcul.

Mais un calcul juste sur une hypothèse fragile reste fragile. On suppose toujours, comme SqueezeMetrics, que les dealers sont acheteurs des calls et vendeurs des puts. Leur position réelle, personne ne la publie gratuitement.

## Un niveau vieillit

L'open interest change chaque jour. Des options expirent, d'autres s'ouvrent. Le zéro gamma bouge avec le prix, parce que le gamma de chaque option dépend de la distance au prix.

Une photo de dix jours n'est donc plus un niveau d'aujourd'hui. C'est pour ça que ton dashboard affiche la date de la photo quand le Cboe ne répond pas. Le 7 000 du 19 novembre n'est peut-être plus le plus gros mur. Et les options qui ont expiré depuis ont disparu de la chaîne.

## Trois erreurs fréquentes

Première erreur : lire une vieille photo comme si elle était en direct. Regarde toujours l'heure de la photo avant le chiffre.

Deuxième erreur : croire qu'un gros mur arrête le prix. Le 19 novembre, le prix était déjà loin sous le zéro gamma. Un niveau dit où il y a des contrats, pas où le prix va s'arrêter.

Troisième erreur : croire un changement brutal sans vérifier la donnée. La chaîne vide du 17 novembre aurait pu passer pour un signal.

## Exercice sur ton dashboard

Ouvre l'onglet Options. Note la date et l'heure de la photo affichée, puis l'écart entre le prix et le zéro gamma, en pour cent. Fais-le trois jours de suite. Si la date ne change pas, c'est que le Cboe bloque encore : note-le aussi. Tu n'en tires aucun trade. Tu apprends à dater un niveau avant de le croire.

## Questions

Deux questions nouvelles, qui ne sont pas dans ton quiz.

Question 1. Le call wall et le put wall sont au même strike, 7 000. Qu'est-ce que ça t'apprend ?

[pause 8]

Réponse : que beaucoup de contrats se concentrent sur ce chiffre rond, des deux côtés. Ça ne dit pas que le prix va s'y arrêter.

Question 2. Le gamma total passe d'un coup à zéro. Quelle est la première chose à vérifier ?

[pause 8]

Réponse : la donnée elle-même. Une chaîne vide, avec un open interest à zéro, donne un GEX de zéro sans que le marché ait changé.

## Fin

La leçon 10 complète est dans ton coffre, avec ses sources, et la leçon 17 parle des walls et du flip. Dans l'épisode 10, on verra comment tester une confirmation sur un niveau sans se raconter d'histoire. À bientôt.
