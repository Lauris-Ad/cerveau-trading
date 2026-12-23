---
type: lecon
date: 2026-12-23
semaine: NQ
theme: Bruit du NQ, stop, heure, VIX, Fed, risque en dollars
maitrise: 
---
# 📖 Le bruit du NQ : où mettre son stop en séance US

## 🧩 L'idée en une phrase
Un stop placé dans le **bruit** est souvent touché, et ce bruit change beaucoup selon **l'heure** et l'agitation du marché.

> Durée : 20 min. Prérequis : [[02 - Le stop-loss]], [[13 - Taille de position en dollars de risque (NQ, MNQ)]] et [[46 - Le NQ en partant de zéro]].

---

## 1. L'image : les vagues sur la plage
Tu poses ta serviette au bord de l'eau. Trop près, la première petite vague la mouille, même si la marée ne monte pas.

Les petites vagues, c'est le **bruit** : ici, on appelle ainsi les allers-retours ordinaires du prix. La serviette, c'est ton stop.

Et la mer n'est pas pareille à toute heure.

## 2. Rappel en cinq mots
**Stop** : un ordre qui se déclenche quand le prix atteint un niveau choisi. Le prix obtenu peut être nettement différent de ce niveau ([FINRA](https://www.finra.org/investors/insights/stop-orders-factors-consider-during-volatile-markets), qui parle des actions).

**MNQ** : le petit contrat sur le Nasdaq 100. Il vaut 2 $ par point d'indice ([Cannon Trading](https://www.cannontrading.com/tools/futures-market/indices/Micro-e-mini-NQ-Futures)).

**Médiane** : la valeur du milieu ; la moitié des cas sont en dessous ([NIST](https://www.itl.nist.gov/div898/handbook/eda/section3/eda351.htm)).

**Amplitude** : ici, le haut moins le bas sur une durée.

**VIX** : une mesure de l'agitation attendue à court terme, calculée sur les options du S&P 500 ([Cboe](https://www.cboe.com/tradable_products/vix/)).

## 3. On a mesuré
Données : **Nasdaq 100 au comptant** (l'indice, pas le contrat MNQ), 2 774 séances du 15/11/2010 au 30/11/2021. Les 30 % les plus récents sont gardés de côté.

Méthode : on entre **au hasard** à l'ouverture d'une tranche horaire. On regarde si le stop est touché dans les 30 minutes. On fait la moyenne d'une entrée à l'achat et d'une entrée à la vente.

C'est une **description** du bruit, pas une stratégie. Rien ici ne dit où va le prix.

Pour convertir : points = pourcentage × prix. Avec un prix **d'exemple** de 20 000, 0,20 % = 40 points = 80 $ par MNQ. Avec des frais d'aller-retour comptés 2 points (4 $), cela fait 84 $.

## 4. L'heure change tout
Stop à 0,20 % (40 points dans l'exemple). Les heures sont celles de New York.

| Heure d'entrée | Stop touché dans les 30 min |
|---|---|
| 9 h 30 (ouverture) | 51 % |
| 10 h 00 | 41 % |
| 11 h 00 | 29 % |
| 12 h 30 | 18 % |
| 14 h 00 | 24 % |
| 15 h 00 | 24 % |
| 15 h 30 | 28 % |

À l'ouverture, environ **1 entrée sur 2** est sortie par ce stop en moins de 30 minutes. À 12 h 30, moins d'1 sur 5.

Une bougie de 5 minutes a une amplitude médiane de **0,23 %** à 9 h 30 (46 points) contre **0,08 %** à 12 h 30 (16 points).

## 5. La largeur du stop
Entrée à 9 h 30, toujours sur 30 minutes, prix d'exemple 20 000.

| Stop | Points | Coût si touché, par MNQ, frais compris | Touché |
|---|---|---|---|
| 0,10 % | 20 | 44 $ | 73 % |
| 0,20 % | 40 | 84 $ | 51 % |
| 0,30 % | 60 | 124 $ | 34 % |
| 0,50 % | 100 | 204 $ | 15 % |

Plus large, il est touché moins souvent. Mais quand il l'est, il coûte plus cher.

## 6. L'agitation : le VIX de la veille
Stop à 0,20 %, entrée à 9 h 30, selon le VIX à la clôture précédente.

| VIX de la veille | Stop touché |
|---|---|
| moins de 15 (calme) | 41 % |
| 15 à 20 | 53 % |
| 20 à 30 | 63 % |
| 30 et plus | 76 % |

La même distance n'a donc pas le même sens un jour calme et un jour agité.

## 7. Les jours de Fed
La Fed tient huit réunions prévues par an ([calendrier FOMC](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)). Depuis mars 2013, son communiqué sort à 14 h, heure de New York ([annonce de la Fed](https://www.federalreserve.gov/newsevents/pressreleases/monetary20130313a.htm)).

Ces jours-là, un stop à 0,20 % posé à 14 h 00 est touché dans **62 %** des cas, contre **24 %** sur l'ensemble des jours.

La bougie de 5 minutes de 14 h 00 a une amplitude médiane de **0,42 %** (84 points), contre **0,09 %** d'habitude.

Attention : cela ne repose que sur **69 séances**. L'ordre de grandeur compte plus que le chiffre exact.

## 8. La journée entière
L'amplitude médiane d'une journée est de **1,07 %** (214 points dans l'exemple). Un jour sur 10 dépasse **2,23 %** (446 points).

En médiane, environ **45 %** de l'amplitude du jour est déjà faite à 10 h 00, et **75 %** à 11 h 30.

Ce chiffre se calcule une fois la journée finie. En direct, tu ne sais pas quelle sera l'amplitude totale.

## 9. Sur un compte prop firm
L'ordre est : la somme risquée en dollars d'abord, la distance du stop ensuite, et le **nombre de contrats** en résulte.

Exemple de calcul : somme choisie pour l'exercice, 200 $ (ce n'est pas un conseil).

| Stop | Coût par MNQ | Contrats possibles | Risque réel |
|---|---|---|---|
| 0,10 % | 44 $ | 4 | 176 $ |
| 0,20 % | 84 $ | 2 | 168 $ |
| 0,50 % | 204 $ | 0 | pas de trade |

Repère : sur le Topstep 50K, la perte maximale permise est de 2 000 $ ([Topstep](https://help.topstep.com/en/articles/8284197-trading-combine-parameters)).

Un stop large **ne crée aucun gain**. Dans un marché sans direction, le résultat moyen d'une entrée au hasard reste **moins les frais**, quel que soit le stop.

## 10. Les limites
- Données de 2010 à 2021 : le marché d'aujourd'hui peut être plus ou moins agité.
- C'est l'indice, pas le contrat future.
- Le calcul suppose le stop exécuté à son prix. En vrai, il peut **glisser**.
- Le stop n'est que **la moitié** de l'histoire : l'objectif n'est pas mesuré.

## ✏️ Exercice (à la main, 5 min)
1. Nouveau prix d'exemple : 24 000. Combien de points fait un stop à 0,20 % ?
2. Combien coûte-t-il par MNQ, avec 2 points de frais ?
3. Somme d'exercice : 300 $. Combien de MNQ entiers ?
4. Sur 100 entrées au hasard à 9 h 30 avec un stop à 0,20 %, combien environ sont stoppées en 30 minutes ?

> [!success]- Réponses de l'exercice (à ouvrir après)
> 1. 0,20 % × 24 000 = 48 points.
> 2. (48 + 2) × 2 $ = 100 $.
> 3. 300 ÷ 100 = 3 MNQ.
> 4. Environ 51, d'après la mesure 2010-2021.

## ✅ Ce qu'il faut retenir
- Le bruit dépend de l'heure : 51 % à 9 h 30, 18 % à 12 h 30 (stop 0,20 %, 30 min).
- Il dépend aussi de l'agitation : 41 % avec un VIX sous 15, 76 % à 30 et plus.
- Autour d'une annonce de la Fed, il grandit fortement.
- Un stop large est touché moins souvent mais coûte plus : le risque en dollars décide du nombre de contrats.
- Aucune largeur de stop ne crée un gain à elle seule.

## 🧠 Quiz (mes réponses)
1. Qu'appelle-t-on ici le « bruit » ?
2. Stop à 0,20 % : à quelle heure est-il le plus souvent touché, 9 h 30 ou 12 h 30 ? Avec quels chiffres ?
3. Prix d'exemple 20 000 : que vaut un stop à 0,20 % en points et en dollars par MNQ, hors frais ?
4. À 9 h 30, que se passe-t-il quand le stop passe de 0,10 % à 0,50 % ?
5. Quel effet a le VIX de la veille sur un stop à 0,20 % à l'ouverture ?
6. Jours de Fed à 14 h 00 : qu'a-t-on mesuré, et pourquoi rester prudent ?
7. Qu'est-ce qui décide du nombre de contrats ?
8. Un stop plus large fait-il gagner de l'argent ?

## 📚 Sources
- FINRA, [Stop Orders](https://www.finra.org/investors/insights/stop-orders-factors-consider-during-volatile-markets) : ordre stop, écart de prix.
- Cannon Trading (courtier), [fiche du Micro E-mini Nasdaq-100](https://www.cannontrading.com/tools/futures-market/indices/Micro-e-mini-NQ-Futures) : 2 $ × l'indice. La page officielle du CME n'a pas pu être ouverte.
- NIST, [mesures de position](https://www.itl.nist.gov/div898/handbook/eda/section3/eda351.htm) : médiane.
- Cboe, [VIX](https://www.cboe.com/tradable_products/vix/).
- Réserve fédérale, [calendrier FOMC](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm) et [horaire des communiqués](https://www.federalreserve.gov/newsevents/pressreleases/monetary20130313a.htm).
- Topstep, [Trading Combine](https://help.topstep.com/en/articles/8284197-trading-combine-parameters) : perte maximale.
- Nos chiffres : `Outil/exports/atlas_nq.json` (script `Outil/atlas_nq.py`).

## 📒 Mots à ajouter au [[Glossaire]]
Bruit · Amplitude · Médiane · VIX · FOMC · Glissement

## 🔗 Liens
[[02 - Le stop-loss]] · [[03 - Amplitude et taille de position]] · [[13 - Taille de position en dollars de risque (NQ, MNQ)]] · [[25 - Les stops créés par les breakouts]] · [[46 - Le NQ en partant de zéro]] · [[Glossaire]]
