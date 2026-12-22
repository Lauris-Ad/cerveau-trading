---
type: lecon
date: 2026-12-22
semaine: Orderflow
theme: Orderflow mesuré, delta, CVD, absorption, divergences
maitrise: 
---
# 📖 Orderflow : ce que le delta dit vraiment, mesuré

## 🧩 L'idée en une phrase
Le delta **explique** très bien la bougie en cours, mais il **n'annonce** presque rien de la bougie suivante.

> Durée : 20 min. Prérequis : [[04 - Le carnet d'ordres]], [[15 - Delta, absorption et footprint]] et [[33 - Confronter la lecture à l'order flow]].

---

## 1. L'image : les traces dans la neige
Des traces de pas te racontent très bien où quelqu'un vient de marcher. Elles ne te disent pas où il posera le pied ensuite.

**Expliquer**, c'est lire les traces. **Annoncer**, c'est deviner le prochain pas. Toute la leçon tient dans cette différence.

## 2. Rappel en cinq mots
**Carnet** : les ordres en attente ([[04 - Le carnet d'ordres]]). Le delta compte autre chose : les ordres déjà exécutés.

**Delta** : achats agressifs moins ventes agressives sur une période ([Bookmap](https://bookmap.com/blog/delta-and-cumulative-volume-delta-what-they-show-and-what-they-dont)). « Agressif » veut dire : qui prend le prix tout de suite ([[15 - Delta, absorption et footprint]]).

**CVD** (delta cumulé) : on ajoute le delta de chaque période au total précédent ([Bookmap](https://bookmap.com/blog/delta-and-cumulative-volume-delta-what-they-show-and-what-they-dont)).

**Absorption** : des ordres en attente encaissent les agressifs et le prix ne suit pas. Pour la compter, il faut une règle. La nôtre : volume fort, delta fort, et prix immobile ou parti à l'envers.

**Divergence** : le prix fait un nouveau sommet, mais pas le CVD ([Bookmap](https://bookmap.com/blog/delta-and-cumulative-volume-delta-what-they-show-and-what-they-dont)). Pour un creux, c'est l'inverse. Chez nous, sommet ou creux « nouveau » veut dire : sur 20 bougies.

## 3. On a mesuré
Données : BTC et ETH, contrats perpétuels Binance (des contrats sans date de fin), à partir de bougies d'une minute, du 01/01/2020 au 26/02/2024.

Les règles ont été écrites avant le calcul, et les 24 résultats sont tous publiés : [[Mesure orderflow 1 - résultats - 22-12-2026]].

C'est une **description** du marché, pas une stratégie.

## 4. La bougie en cours : le delta colle au prix
La **corrélation de rang** dit si deux classements vont ensemble ([NIST](https://itl.nist.gov/div898/software/dataplot/refman2/auxillar/speardis.htm)). On range les bougies par delta, puis par variation de prix. 0 : aucun lien. 1 : même ordre exactement.

Entre delta et prix de la **même** bougie, on trouve **0,66 à 0,69**, en 5, 15 et 60 minutes. C'est un lien fort.

Mais tu ne connais le delta complet d'une bougie qu'une fois la bougie finie. À ce moment-là, le mouvement a déjà eu lieu.

## 5. La bougie suivante : presque plus rien
Entre le delta d'une bougie et la variation de la **suivante**, la corrélation tombe entre **−0,055 et −0,034**. C'est très près de 0, et même un peu à l'envers.

Exemple, BTC en 5 minutes. On prend les 10 % de bougies au delta le plus haut (achats pressés) et les 10 % au plus bas (ventes pressées). Le delta est ici divisé par le volume de la bougie.

| Delta de la bougie | Variation moyenne de la suivante |
|---|---|
| les 10 % les plus bas | +0,007 % |
| les 10 % les plus hauts | −0,006 % |

En 5 et 15 minutes, sur BTC et ETH, l'écart entre ces deux groupes va de **0,007 à 0,013 %**, dans le sens inverse du delta.

Nos frais pour un aller-retour sont de **0,30 %**, soit au moins **20 fois plus**. L'effet existe dans la mesure, il n'est pas exploitable chez nous.

Attention : cela ne veut pas dire « fais l'inverse du delta ». Les frais mangeraient tout.

## 6. L'absorption : trop rare pour conclure
Avec notre règle, on trouve seulement **2 à 60 cas** selon la crypto et la durée, sur plus de quatre ans.

C'est trop peu. Ce n'est **ni une preuve pour, ni une preuve contre**.

Une autre définition donnerait d'autres cas. Elle devrait être écrite avant d'être testée.

## 7. Les divergences : pas plus de retournements
On compare des sommets ou des creux **avec** divergence aux mêmes sommets ou creux **sans** divergence.

Les divergences n'annoncent pas plus de retournement. En 5 minutes sur BTC, elles en annoncent même un peu moins : **+0,003 %** contre **+0,014 %** dans le sens du retournement.

Les deux chiffres sont très loin sous les 0,30 % de frais.

## 8. S'en servir honnêtement
Le delta n'est pas inutile. Il **décrit** : qui a été le plus pressé, pendant cette bougie, et si le prix a suivi.

Il peut **confirmer ou contredire** une lecture préparée avant ([[33 - Confronter la lecture à l'order flow]]). Seul, il n'est pas un signal d'entrée. Même un vendeur d'outil d'orderflow écrit qu'une divergence est un indice, pas un signal automatique ([Bookmap](https://bookmap.com/blog/delta-and-cumulative-volume-delta-what-they-show-and-what-they-dont)).

Une phrase correcte : « sur cette cassure, les acheteurs étaient pressés et le prix a avancé ». Une phrase de trop : « donc il va continuer ».

Tu as peut-être lu que la recherche relie fortement le flux d'ordres au prix. L'étude de Cont, Kukanov et Stoikov ([résumé](https://arxiv.org/abs/1011.6402)) porte sur des actions américaines, sur de courts intervalles, avec un déséquilibre qui compte aussi les ordres en attente et annulés. Elle explique les variations de prix : ce n'est pas la preuve que le delta annonce la suite.

Une moyenne n'exclut pas qu'un **contexte précis** marche (un niveau, une heure, une annonce). Alors il faut l'écrire avant, puis le tester. Voir [[47 - Pourquoi tester des milliers d'idées oblige à monter la barre]].

## 9. Ce qui manque pour le NQ
**BTC et ETH ne sont pas le NQ.** Tu vises le NQ en séance US : rien ici ne dit comment son delta se comporte. Ses frais sont plus bas : nous comptons environ 0,057 % par aller-retour. Même là, un écart de la taille mesurée sur BTC (0,013 %) ne les paierait pas.

Nos données NQ n'ont pas de volume, donc pas de delta : voir [[Données NQ réelles - décision - 22-12-2026]].

Il n'y a pas non plus de carnet d'ordres dans cette mesure : l'absorption y est une approximation.

Enfin, l'idée H8, basée sur le CVD, avait déjà perdu avant frais (cycle 34).

Sur ton compte prop firm, ne traite donc pas un delta ou une divergence comme une raison suffisante d'entrer.

## ✏️ Exercice (à la main, 5 min)
1. Écart mesuré : 0,013 %. Frais : 0,30 %. Combien de fois les frais sont-ils plus gros ?
2. BTC 5 min : avec divergence +0,003 %, sans divergence +0,014 %. Quelle est la différence, et dans quel sens ?
3. Classe en « explique » ou « annonce » : la corrélation 0,69, puis la corrélation −0,055.

> [!success]- Réponses de l'exercice (à ouvrir après)
> 1. 0,30 ÷ 0,013 ≈ 23 fois.
> 2. 0,011 point de moins avec divergence.
> 3. 0,69 : même bougie, elle explique. −0,055 : bougie suivante, elle teste l'annonce, et il n'y a presque rien.

## ✅ Ce qu'il faut retenir
- Expliquer la bougie en cours et annoncer la suivante sont deux choses différentes.
- Même bougie : 0,66 à 0,69. Bougie suivante : −0,055 à −0,034.
- Absorption : trop peu de cas pour conclure.
- Divergence : pas plus de retournements que sans divergence.
- Le delta décrit et confirme ; seul, il ne prédit pas assez pour payer les frais.

## 🧠 Quiz (mes réponses)
1. Avec tes mots, quelle différence entre « expliquer » et « annoncer » ?
2. Qu'est-ce que le delta, et qu'est-ce que le CVD ?
3. Que veut dire la corrélation de 0,66 à 0,69 ?
4. Pourquoi ce lien fort ne permet-il pas de gagner à la bougie suivante ?
5. L'écart de suite va de 0,007 à 0,013 % et les frais sont de 0,30 %. Que conclus-tu ?
6. L'absorption a donné 2 à 60 cas. Est-elle prouvée fausse ?
7. Qu'a montré la mesure sur les divergences ?
8. Pourquoi ces résultats ne disent-ils rien de sûr sur le NQ ?

## 📚 Sources
- Bookmap (vendeur d'un logiciel d'orderflow), [Delta and cumulative volume delta](https://bookmap.com/blog/delta-and-cumulative-volume-delta-what-they-show-and-what-they-dont) : delta, CVD, divergence, limites.
- NIST Dataplot, [rho de Spearman](https://itl.nist.gov/div898/software/dataplot/refman2/auxillar/speardis.htm) : corrélation de rang.
- Cont, Kukanov, Stoikov, [The Price Impact of Order Book Events](https://arxiv.org/abs/1011.6402) (résumé lu).
- Binance, [données publiques](https://github.com/binance/binance-public-data/) : colonne « taker buy volume ».
- Nos chiffres : `Outil/exports/mesure_orderflow_1.json` ; [[Protocole mesure orderflow 1]].

## 📒 Mots à ajouter au [[Glossaire]]
CVD (delta cumulé) · Divergence · Corrélation de rang · Expliquer / annoncer · Contrat perpétuel

## 🔗 Liens
[[04 - Le carnet d'ordres]] · [[15 - Delta, absorption et footprint]] · [[33 - Confronter la lecture à l'order flow]] · [[Mesure orderflow 1 - résultats - 22-12-2026]] · [[Glossaire]]
