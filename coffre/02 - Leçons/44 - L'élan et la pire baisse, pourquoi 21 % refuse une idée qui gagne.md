---
type: lecon
date: 2026-12-12
semaine: Méthode
theme: Élan (momentum), drawdown, risque de portefeuille
maitrise: 
---
# 📖 L'élan et la pire baisse : pourquoi 21 % refuse une idée qui gagne

## 🧩 L'idée en une phrase
Une stratégie peut gagner beaucoup en moyenne et être quand même refusée, parce que **la pire baisse en chemin** (le drawdown) serait trop dure à tenir. Ce n'est pas le gain final qui te fait abandonner, c'est le trou du milieu.

## 1. L'image de la randonnée
Tu pars pour une randonnée qui finit au sommet, bien plus haut que le départ. Super. Mais en route, le sentier descend au fond d'un ravin de 300 mètres avant de remonter.
- Le **sommet**, c'est le gain final.
- Le **ravin**, c'est le drawdown : la plus grosse chute depuis le plus haut point atteint.
- Beaucoup de randonneurs font demi-tour au fond du ravin, fatigués et sans savoir que le sommet existe. En trading, c'est pareil : au fond d'une baisse de 30 %, on coupe tout, et on rate la remontée.

C'est pour ça que CRITERES.md fixe un **maximum de 20 %** de drawdown, et que ce chiffre ne se négocie pas après coup.

## 2. Pourquoi 20 % et pas 30 % ? Les maths de la remontée
Perdre et regagner ne sont pas symétriques :

| Baisse | Gain qu'il faut ensuite pour revenir au départ |
|---|---|
| −10 % | +11 % |
| −20 % | +25 % |
| −30 % | +43 % |
| −50 % | +100 % |

Avec 1 000 €, une baisse de 30 % te laisse 700 €. Pour revenir à 1 000 €, il faut gagner 300 € sur 700 €, soit +43 %. Plus le trou est profond, plus la remontée est longue, et plus la tentation d'abandonner est forte.

## 3. Le cas réel : l'élan de 30 jours (cycles 76, 77, 79)
L'idée : quand une crypto a pris plus de 25 % en 30 jours, elle a tendance à continuer quelques semaines (c'est **l'élan**, ou *momentum*). On achète, on garde 20 jours au plus, stop à 3 ATR. Testée sur les 70 % anciens de l'historique de 14 cryptos (2017 → début 2025).

| Version | Trades | Gain moyen par trade | t (exigé 3,3) | Bat le hasard ? | Drawdown (max 20 %) | Verdict |
|---|---|---|---|---|---|---|
| Deux sens (cycle 76) | 836 | +6,63 % | 4,43 ✔ | oui (100e percentile) | **23,3 %** ✘ | archivée |
| Achats seulement (cycle 77) | 509 | +11,81 % | 5,12 ✔ | oui, même contre le hasard « quand ça monte » (99,1e) | **21,1 %** ✘ | archivée |

Les achats seuls réussissent **8 conditions sur 9**. Il ne manque que le drawdown, et seulement de 1,1 point. On l'archive quand même : si on assouplissait la règle chaque fois qu'une idée passe tout près, la règle ne voudrait plus rien dire. C'est la même logique que pour le t qui monte avec chaque variante (leçon 42).

## 4. Le vrai trou était encore plus profond (cycle 79)
Le drawdown de CRITERES enchaîne les trades **l'un après l'autre**, comme si on n'en tenait qu'un à la fois. Or l'élan achète souvent **plusieurs cryptos la même semaine**, et les cryptos montent et baissent ensemble.

Au cycle 79, on a recalculé avec un vrai portefeuille : 14 cases, une par crypto, chacune avec 1/14 du capital, jour après jour.

| Version | Drawdown CRITERES (trade par trade) | Drawdown portefeuille (positions ensemble) |
|---|---|---|
| Élan deux sens | 23,3 % | **44,2 %** |
| Élan achats seulement | 21,1 % | **29,9 %** |

Les deux versions touchent leur fond **le même jour, le 18/10/2023**, à la fin d'une longue période où les cryptos ne montaient plus. Les achats seuls finissent pourtant à **× 21,9** sur l'ensemble de la période. Le sommet est très haut, mais il fallait traverser un ravin de 30 %, soit +43 % à regagner avant de revenir à zéro.

L'analogie : 14 cryptos, c'est comme 14 randonneurs **encordés**. Quand l'un glisse, les autres glissent avec lui. On ne divise pas le risque par 14.

## 5. Ce qu'il faut retenir pour la suite
- Une idée se juge sur **le gain ET le chemin**. Un gros gain moyen ne rattrape pas un drawdown trop profond.
- La règle des 20 % est fixée **avant** de voir les résultats. On ne la bouge pas pour une idée qui « passe presque ».
- Plusieurs positions sur des actifs liés (cryptos entre elles) font un risque **plus gros** que la somme des trades pris un par un.
- Depuis le 12/12/2026 (cycle 83, décision de Lauris), le drawdown portefeuille est un **contrôle en plus**, comme le témoin : 30 % au maximum pour aller vers le hors échantillon. CRITERES.md, lui, n'a pas changé.

## ✅ Ce qu'il faut retenir
- Drawdown = la plus grosse chute depuis un sommet, en chemin.
- −20 % demande +25 % pour revenir ; −30 % demande +43 %.
- Élan 30 j achats : +11,81 % par trade, t 5,12, mais 21,1 % de drawdown → archivée.
- En portefeuille, le vrai trou était de 29,9 % : les cryptos chutent ensemble.

## 🧠 Quiz (mes réponses)
1. Dans l'image de la randonnée, que représentent le sommet et le ravin ?
2. Tu as 1 000 € et tu perds 30 %. Combien te reste-t-il, et de combien de % faut-il remonter pour revenir à 1 000 € ?
3. L'élan 30 j en achats réussit 8 conditions sur 9. Pourquoi est-il quand même archivé ?
4. Pourquoi est-ce dangereux de changer la limite de 20 % pour laisser passer une idée qui fait 21,1 % ?
5. Quelle différence y a-t-il entre le drawdown « trade par trade » de CRITERES et le drawdown « portefeuille » du cycle 79 ?
6. Pourquoi le drawdown portefeuille de l'élan (29,9 %) est-il plus fort que celui de CRITERES (21,1 %) ? Utilise l'image des randonneurs encordés.
7. Les deux versions de l'élan touchent leur fond le même jour (18/10/2023). Qu'est-ce que ça dit sur les cryptos ?
8. Une nouvelle idée gagne +3 % par trade, t 4,0, avec un drawdown de 12 % trade par trade. Quel chiffre irais-tu vérifier en plus avant d'y croire, et pourquoi ?

## 📚 Sources
- [[Lot 4 - 11-12-2026]] · [[Élan 30 j achats - résultat]] · [[Protocole élan 30 j achats]] · [[Drawdown portefeuille - 12-12]].
- `Outil/exports/cycle77_elan_achats.json` · `Outil/exports/cycle79_dd_portefeuille.json` ; JOURNAL, cycles 76, 77 et 79.

## 📒 Mots à ajouter au [[Glossaire]]
Drawdown (pire baisse) · Élan (momentum) · Drawdown portefeuille · Corrélation · Choisi après coup

## 🔗 Liens
[[42 - Pourquoi tester beaucoup d'idées remonte la barre]] · [[43 - Le témoin en tendance, pourquoi le MACD n'était qu'un filtre]] · [[Fiche - Backtest honnête]] · [[Glossaire]]
