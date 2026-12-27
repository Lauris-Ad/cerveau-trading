---
type: lecon
date: 2026-12-24
semaine: NQ
theme: Objectif, rapport objectif / stop, taux de réussite, hasard, heure, frais
maitrise: 
---
# 📖 L'objectif, l'autre moitié de l'histoire

## 🧩 L'idée en une phrase
Un bel objectif ou un beau taux de réussite ne prouve rien sans le comparer au **hasard**.

> Durée : 20 min. Prérequis : [[02 - Le stop-loss]], [[09 - Les coûts, le vrai adversaire]] et [[49 - Le bruit du NQ : où mettre son stop en séance US]].

---

## 1. L'image : le dé
Un dé : tu gagnes 2 € sur un 1 ou un 2, tu perds 1 € sinon. Le gain est double, mais deux fois plus rare. À la longue, le total tend vers zéro.

## 2. Rappel des mots
**Stop** : un ordre qui se déclenche quand le prix atteint un niveau choisi. Le prix obtenu peut être nettement différent ([FINRA](https://www.finra.org/investors/insights/stop-orders-factors-consider-during-volatile-markets), sur les actions).

**Objectif** : le prix où l'on prévoit de sortir avec un gain. On peut le poser avec un **ordre à cours limité** : il s'exécute au prix choisi ou mieux, mais il peut ne pas s'exécuter ([FINRA](https://www.finra.org/investors/investing/investment-products/stocks/order-types), sur les actions).

**Glisser** (slippage) : être exécuté à un prix moins bon que prévu.

**MNQ** : petit contrat sur le Nasdaq 100, 2 $ par point ([Cannon Trading](https://www.cannontrading.com/tools/futures-market/indices/Micro-e-mini-NQ-Futures)).

**Taux d'équilibre** (nom utilisé ici) : la part d'objectifs qu'il faut pour finir à zéro.

**Milieu** (nom utilisé ici) : la taille annoncée pour la séance par la carte « De combien la séance peut bouger ». Une séance sur deux fait moins.

**VIX** : une mesure de l'agitation attendue à court terme, calculée sur les options du S&P 500 ([Cboe](https://www.cboe.com/tradable_products/vix/)).

## 3. Comment on a mesuré
**Nasdaq 100 au comptant** (l'indice, pas le contrat), 2 696 séances entières du 15/11/2010 au 30/11/2021, minute par minute. Les années d'après sont gardées de côté pour le test final.

« Au hasard » : la moyenne d'un achat et d'une vente au même moment. Sortie au stop, à l'objectif, ou au dernier prix de la séance. Les deux dans la même minute : on compte le stop. Heures de Paris (15 h 30 = 9 h 30 à New York).

Pour la séance du lundi 28 décembre 2026, le milieu est d'environ 325 points. Donc 0,20 milieu ≈ 65 points et 0,40 milieu ≈ 130 points.

## 4. Idée 1 : « 2 pour 1 » ne donne aucun avantage
La règle, avant frais :

**taux d'équilibre = stop ÷ (stop + objectif)**

Stop 65 points, objectif 130 : 65 ÷ 195 = 33,3 %.

Mesure à 15 h 30, stop à 0,20 milieu, parmi les trades qui touchent l'un des deux.

| Objectif / stop | Taux d'équilibre | Mesuré au hasard |
|---|---|---|
| 1 pour 1 | 50 % | 50,0 % |
| 2 pour 1 | 33,3 % | 33,6 % |
| 3 pour 1 | 25 % | 24,1 % |

À 2 pour 1, le hasard réussit environ **1 fois sur 3**, juste ce qu'il faut pour être à zéro avant frais.

**Et les frais ?** Le projet compte 2 points aller-retour sur MNQ, soit 4 $.

Exemple de calcul : 99 trades sur 1 MNQ, stop 65 points, objectif 130 points, 33 objectifs et 66 stops.

- Avant frais : 33 × 260 $ − 66 × 130 $ = **0 $**.
- Frais : 99 × 4 $ = 396 $.
- Résultat : **−396 $**, exactement les frais.

Avec les frais, le taux d'équilibre monte : (65 + 2) ÷ (65 + 130) = **34,4 %**.

Sur 2010-2021, après frais, le hasard a perdu dans **tous** les couples stop / objectif mesurés (1 040 cases, calcul ajouté après la mesure principale).

## 5. Idée 2 : un taux de réussite élevé ne prouve rien
L'inverse : entrée à 15 h 30, stop à 0,40 milieu, objectif à 0,20 milieu, deux fois **plus proche**. Sur 100 entrées au hasard : objectif en premier 65, stop 33, ni l'un ni l'autre 2.

Environ **2 réussites sur 3**, sans aucune méthode. Mais chaque stop coûte le double d'un objectif : le taux d'équilibre est lui aussi de 2 sur 3 avant frais (130 ÷ 195 = 66,7 %).

Avant de croire un taux, pose cette question : **« que ferait le hasard avec le même stop et le même objectif ? »**

## 6. Idée 3 : un objectif à la taille de la séance et de l'heure
Sans stop, sur 100 entrées au hasard, combien de fois le prix va aussi loin dans ton sens avant la clôture ?

| Entrée (Paris) | 1/4 du milieu | 1/2 milieu | Milieu entier |
|---|---|---|---|
| 15 h 30 | 68 | 43 | 14 |
| 17 h | 57 | 30 | 7 |
| 18 h | 52 | 23 | 4 |
| 20 h | 39 | 12 | 2 |
| 21 h | 26 | 5 | 0 |

Et avec un stop à 0,20 milieu et un objectif à 0,40 milieu, sur 100 entrées au hasard :

| Entrée (Paris) | Objectif en premier | Ni l'un ni l'autre | Stop en premier |
|---|---|---|---|
| 15 h 30 | 33 | 2 | 65 |
| 16 h | 31 | 4 | 65 |
| 16 h 30 | 31 | 7 | 62 |
| 17 h | 29 | 11 | 60 |
| 18 h | 25 | 18 | 57 |
| 19 h | 22 | 25 | 53 |
| 20 h | 17 | 35 | 48 |
| 21 h | 10 | 55 | 35 |

Plus on entre tard, **plus l'objectif doit être proche**.

« Ni l'un ni l'autre » sort au dernier prix, en gain ou en perte : la règle ne suffit pas quand ce groupe est grand.

## 7. Les limites
- C'est le passé (2010-2021), sur l'indice et non sur le contrat.
- Le stop est supposé exécuté à son prix. En vrai, il **glisse**.
- Une vraie entrée n'est pas au hasard : ce tableau est le **point zéro à battre**, il ne juge pas une méthode.
- Si le **VIX** de la veille est à 25 ou plus, une case s'écarte jusqu'à 12 points de l'ensemble. La carte prévient.
- S&P 500 : pas de tableau. La mesure a raté une règle écrite d'avance (écart de 11,5 points entre deux périodes, 10 permis).

## ✏️ Exercice 1 : sur le dashboard (5 min)
Onglet **Ouverture US**, carte « De combien la séance peut bouger », bloc **« Essaie ton stop et ton objectif »**. Si le bloc n'apparaît pas, ferme puis relance le dashboard. Il n'y a pas d'essai pour une demi-séance.

1. Choisis 15 h 30, un stop de 65 points et un objectif de 130 points. Note les trois nombres.
2. Ne change que l'heure : 20 h. Note-les à nouveau.
3. Qu'est-ce qui a le plus grandi ?

> [!success]- Réponses de l'exercice 1 (à ouvrir après)
> Avec le milieu du lundi 28 décembre 2026, environ 325 points. Un autre jour, les nombres changent : la carte part du milieu du jour.
> 1. Environ 33 / 2 / 65 (objectif / ni l'un ni l'autre / stop).
> 2. Environ 16 / 37 / 47. C'est à peine différent du tableau, car 65 et 130 points ne font pas pile 0,20 et 0,40 milieu.
> 3. « Ni l'un ni l'autre » : de 2 à 37.

## ✏️ Exercice 2 : à la main (5 min)
Sur 1 MNQ : stop 100 points, objectif 50 points, 60 trades, 40 objectifs, 20 stops.

1. Quel est le taux de réussite ?
2. Quel est le taux d'équilibre avant frais ?
3. Quel est le résultat avant frais, puis après 4 $ de frais par trade ?
4. Quel est le taux d'équilibre frais compris (2 points) ?

> [!success]- Réponses de l'exercice 2 (à ouvrir après)
> 1. 40 ÷ 60 = 66,7 %.
> 2. 100 ÷ (100 + 50) = 66,7 %.
> 3. Avant frais : 40 × 100 $ − 20 × 200 $ = 0 $. Frais : 60 × 4 $ = 240 $. Résultat : −240 $.
> 4. (100 + 2) ÷ (100 + 50) = 68 %.

## ✅ Ce qu'il faut retenir
- Taux d'équilibre avant frais = stop ÷ (stop + objectif).
- À 2 pour 1, le hasard réussit 1 fois sur 3 : le rapport seul ne donne aucun avantage.
- Objectif proche et stop loin : beaucoup de réussites, même au hasard.
- Plus on entre tard, plus l'objectif doit être proche.
- Après frais, le hasard a perdu dans les 1 040 cases.

## 🧠 Quiz (mes réponses)
1. Stop 65 points, objectif 130 points : quel est le taux d'équilibre avant frais ?
2. À 2 pour 1, combien de fois le hasard touche-t-il l'objectif en premier ?
3. Pourquoi un rapport de 2 pour 1 ne suffit-il pas à gagner ?
4. Pour ce même couple, quel est le taux d'équilibre frais compris ?
5. Quelqu'un annonce 65 % de réussite. Quelle question poses-tu ?
6. Sans stop, à quelle fréquence le prix fait-il un demi-milieu dans ton sens à 15 h 30, puis à 20 h ?
7. Entre 15 h 30 et 21 h, que devient le groupe « ni l'un ni l'autre » ?
8. Cite deux limites de ces tableaux.

## 📚 Sources
- FINRA, [Stop Orders](https://www.finra.org/investors/insights/stop-orders-factors-consider-during-volatile-markets) : ordre stop, écart de prix.
- FINRA, [Order Types](https://www.finra.org/investors/investing/investment-products/stocks/order-types) : ordre à cours limité.
- Cannon Trading (courtier), [fiche du Micro E-mini Nasdaq-100](https://www.cannontrading.com/tools/futures-market/indices/Micro-e-mini-NQ-Futures) : 2 $ × l'indice.
- Cboe, [VIX](https://www.cboe.com/tradable_products/vix/).
- Nos chiffres : `Outil/exports/objectif_stop.json` (script `Outil/objectif_stop.py`) et [[Stop et objectif au hasard - résultat - 24-12-2026]].

## 📒 Mots à ajouter au [[Glossaire]]
Objectif · Ordre à cours limité · Taux de réussite · Taux d'équilibre · Milieu

## 🔗 Liens
[[02 - Le stop-loss]] · [[09 - Les coûts, le vrai adversaire]] · [[13 - Taille de position en dollars de risque (NQ, MNQ)]] · [[38 - Battre le hasard]] · [[49 - Le bruit du NQ : où mettre son stop en séance US]] · [[Stop et objectif au hasard - résultat - 24-12-2026]] · [[Glossaire]]
