---
type: lecon
date: 2026-12-22
semaine: Méthode
theme: Tests multiples à grande échelle, découverte et confirmation, puissance
maitrise: 
---
# 📖 Pourquoi tester des milliers d'idées oblige à monter la barre

## 🧩 L'idée en une phrase
Quand on essaie des milliers d'idées, le hasard fabrique forcément de beaux résultats : il faut donc exiger beaucoup plus, puis vérifier sur des données que la recherche n'a pas utilisées.

> Durée : 20 min. Prérequis : [[38 - Battre le hasard]] et [[42 - Pourquoi tester beaucoup d'idées remonte la barre]]. La leçon 42 parlait de 41 essais. Ici, on en a près de 200 000.

---

## 1. L'image : pile ou face avec beaucoup de joueurs
Chaque joueur lance une pièce normale 10 fois. On appelle « champion » celui qui fait **au moins 9 fois pile**.

Pour un joueur seul, il y a 11 suites gagnantes sur 1 024 possibles, soit **1,07 %**.

| Joueurs | Champions attendus | Chance d'en avoir au moins un |
|---|---|---|
| 1 | 0,01 | 1,07 % |
| 10 | 0,1 | 10,2 % |
| 100 | 1,1 | 66 % |
| 1 000 | 10,7 | plus de 99,99 % |

(Calcul exact : 1 − (1 − 11/1024) puissance « nombre de joueurs ».)

Avec 1 000 joueurs, tu trouves des champions presque à coup sûr. Aucun n'a de talent : la pièce est la même pour tous.

## 2. Une stratégie, c'est un joueur
Un **essai** est un jeu de règles précis : un marché, un signal, un stop, une sortie. Changer un seul réglage fait un nouveau joueur.

Pour chaque essai, on calcule un **score** (le t de la leçon 42) : plus il est haut, moins le résultat ressemble à de la chance.

Si on ne garde que le meilleur score parmi des milliers, on a choisi le champion **après** la partie.

## 3. Monter la barre : la correction de Bonferroni
On accepte au départ un risque de se tromper, par exemple 5 %. On **partage** ce risque entre tous les essais : 5 % divisé par le nombre d'essais. C'est la correction de Bonferroni ([NIST, manuel de statistiques, 7.4.7.3](https://www.itl.nist.gov/div898/handbook/prc/section4/prc473.htm) : avec g conclusions à la fois, on donne à chacune α/g).

Chez nous, pour 199 140 essais, chaque essai n'a plus droit qu'à environ **1 chance sur 4 millions** de passer par hasard. C'est à peu près faire **22 fois pile d'affilée**.

Voici comment la barre a bougé :

| Criblage | Essais de ce tour | Essais depuis le début | Barre de Bonferroni |
|---|---|---|---|
| 1 | 2 952 | 2 952 | 4,146 |
| 2 | 8 376 | 11 328 | 4,444 |
| 3 | 1 584 | 12 912 | 4,472 |
| 4 | 186 228 | 199 140 | **5,025** |

Le compteur additionne tous les tours. Oublier les anciens essais reviendrait à cacher des joueurs.

Aux criblages 1 et 2, nos grilles au hasard montaient plus haut que ce calcul : la barre réellement utilisée a été relevée à 4,97 puis 5,18. La mesure a changé ensuite, donc ces scores ne se comparent pas directement d'un tour à l'autre.

## 4. Vérifier avec du faux : les grilles au hasard
Au criblage 4, on a relancé toute la grille **99 fois** en décalant les dates. Le lien entre signal et prix est alors cassé : il n'y a rien à trouver.

Résultat : **2 de ces 99 grilles** ont quand même produit un score au-dessus de 5,025. La barre est haute, pas infranchissable.

## 5. Le piège des faux joueurs
Les cryptos montent et descendent souvent ensemble. Si 40 cryptos donnent un signal le même jour, ce ne sont pas 40 preuves différentes.

Sur des données simulées **sans aucun effet**, compter chaque trade comme indépendant donnait **23 %** de faux « t > 2 ». En regroupant les trades par date : **1,0 %**.

## 6. Découverte, puis confirmation
On coupe l'historique en deux. La **découverte** sert à chercher. La **confirmation**, plus récente, sert à vérifier les gagnants sans rien retoucher. C'est comme demander au champion de rejouer.

Au criblage 4, sur les 186 228 essais, **59 383** avaient le droit de concourir (les autres : trop peu de trades, trop proches d'idées déjà abandonnées, ou impossibles à vérifier).

**2** ont franchi la barre. C'était la même idée en deux versions, sur 40 cryptos en bougies de 4 h : acheter à la bougie de minuit (UTC) des cryptos en baisse et peu échangées, pour une seule bougie.

| Version | Découverte (par trade, coûts payés) | Confirmation |
|---|---|---|
| avec un filtre de tendance | **+0,270 %** (1 514 trades) | **−0,179 %** (763 trades) |
| sans filtre | **+0,077 %** (3 788 trades) | **−0,231 %** (1 901 trades) |

**0 confirmé.** Sans la deuxième étape, on aurait cru tenir une stratégie.

Il reste une troisième réserve, les 30 % de données les plus récentes (le « hors échantillon »). Elle n'a pas été ouverte : aucun essai ne le méritait.

## 7. « Rien trouvé » est une vraie information
Cela dit que, dans cette grille, sur ces données, avec ces coûts, aucune idée n'a tenu les deux étapes. On n'a donc pas de raison d'en jouer une.

Cela ne dit **pas** qu'aucun effet n'existe. La **puissance** d'un test est sa chance de détecter un effet ([définition du NIST](https://www.nist.gov/glossary-term/44886) : la probabilité que le test rejette l'idée « il n'y a rien »). Rater un effet qui existe s'appelle l'erreur de seconde espèce ([NIST, 7.1.3](https://www.itl.nist.gov/div898/handbook/prc/section1/prc13.htm)).

Une barre très haute rate plus d'effets petits. Chez nous, en cryptos journalières avec environ 300 trades, il fallait un avantage d'environ **12,8 % par trade** pour avoir une chance sur deux de le voir. Seul un effet énorme passait.

C'est comme chercher avec une lampe faible : ne rien voir ne prouve pas que la pièce est vide.

## 8. Et les captures de gains sur TikTok ?
Une capture montre un champion. Elle ne montre ni le nombre de joueurs, ni ceux qui ont perdu, ni le nombre d'essais du même compte avant celui-là.

Une capture peut être vraie et ne rien prouver. Les questions à poser : combien d'essais ? sur quelle période ? quels résultats perdants ? l'idée a-t-elle été écrite **avant** ? (Voir [[20 - Lire un récap TikTok]].)

## ✏️ Exercice (à la main, 5 min)
1. 1 024 joueurs lancent chacun une pièce 10 fois. Combien en attends-tu avec **10 piles** (1 chance sur 1 024) ? Et avec **au moins 9** (11 chances sur 1 024) ?
2. Tu testes **20 idées** et tu acceptes 5 % de risque au total. Quel risque donnes-tu à chacune ?
3. Version « sans filtre » : de combien de points le résultat par trade a-t-il chuté entre découverte et confirmation ?

> [!success]- Réponses de l'exercice (à ouvrir après)
> 1. 1 joueur avec 10 piles ; 11 joueurs avec au moins 9.
> 2. 5 % ÷ 20 = 0,25 % par idée.
> 3. De +0,077 % à −0,231 %, soit 0,308 point.

## ✅ Ce qu'il faut retenir
- Plus il y a d'essais, plus le hasard fabrique de gagnants.
- On partage le risque entre les essais : la barre monte (5,025 pour 199 140 essais).
- Un gagnant de la découverte doit rejouer en confirmation : chez nous, 2 passants et 0 confirmé.
- « Rien trouvé » veut dire « rien d'assez fort pour être vu », pas « rien n'existe ».
- Une capture de gains sans le nombre d'essais ne prouve rien.

## 🧠 Quiz (mes réponses)
1. Avec 100 joueurs, pourquoi n'est-ce pas étonnant que l'un d'eux fasse 9 piles sur 10 ?
2. Que fait la correction de Bonferroni, avec tes mots ?
3. Au criblage 4, 2 grilles au hasard sur 99 ont dépassé 5,025. Qu'est-ce que ça t'apprend ?
4. L'idée faisait +0,270 % en découverte puis −0,179 % en confirmation. Que conclus-tu, et que ne dois-tu pas faire ensuite ?
5. Pourquoi « 0 confirmé » ne prouve-t-il pas qu'aucune stratégie ne marche ?

## 📚 Sources
- NIST/SEMATECH, *e-Handbook of Statistical Methods*, [7.4.7.3, méthode de Bonferroni](https://www.itl.nist.gov/div898/handbook/prc/section4/prc473.htm) et [7.1.3, risques d'erreur](https://www.itl.nist.gov/div898/handbook/prc/section1/prc13.htm).
- NIST OSAC Lexicon, [statistical power](https://www.nist.gov/glossary-term/44886).
- Nos chiffres : `Outil/criblages/criblage_1.json` à `criblage_4.json` ; [[Protocole criblage 4]] (puissance, trades groupés par date) ; `JOURNAL.md`, cycle 122.
- Calcul du pile ou face : fait en Python le 22/12/2026.

## 📒 Mots à ajouter au [[Glossaire]]
Essai · Correction de Bonferroni · Grille au hasard (placebo) · Découverte · Confirmation · Puissance

## 🔗 Liens
[[38 - Battre le hasard]] · [[42 - Pourquoi tester beaucoup d'idées remonte la barre]] · [[20 - Lire un récap TikTok]] · [[Fiche - Backtest honnête]] · [[Glossaire]]
