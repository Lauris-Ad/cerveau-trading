---
type: lecon
date: 2026-12-14
semaine: Méthode
theme: Drawdown, portefeuille, règles figées, CRITERES v2
maitrise: 
---
# 📖 CRITERES v2 : mesurer le risque comme un vrai portefeuille

## 🧩 L'idée en une phrase
Quand une stratégie tient **plusieurs cryptos en même temps**, sa pire baisse doit se mesurer sur **tout le portefeuille, jour après jour**, et pas en enchaînant les trades un par un comme si chacun avait toute la mise. Depuis le 12/12/2026, c'est la règle (CRITERES v2) pour les idées **nouvelles**.

## 1. L'image des tiroirs de la caisse
Imagine un commerçant qui range son argent dans **14 tiroirs**, un par produit. Chaque tiroir contient 1/14 de la caisse.
- La **mesure v1** (trade par trade) fait comme si, à chaque vente, **toute la caisse** était dans un seul tiroir, puis dans le suivant, puis dans le suivant. Si 10 tiroirs perdent chacun 8 % **l'un après l'autre**, elle additionne les pertes : la caisse aurait fondu de plus de moitié.
- La **mesure v2** (portefeuille) regarde la vraie caisse : chaque tiroir n'est qu'un 1/14. Si un tiroir perd 8 %, la caisse perd à peu près 8 % ÷ 14, soit environ 0,6 %.

C'est exactement le test fait au cycle 91 avec de fausses données : 10 marchés qui perdent 8 % chacun à leur tour donnent **≈ 58 %** de baisse en v1, et **≈ 8 %** sur le portefeuille.

Mais attention, ça marche aussi dans l'autre sens : si **tous les tiroirs perdent le même jour**, la caisse entière plonge. La mesure portefeuille voit les deux cas ; la mesure trade par trade ne voit ni l'un ni l'autre correctement.

## 2. Ce qu'on a appris, cycle par cycle
| Cycle | Ce qui s'est passé | Chiffres |
|---|---|---|
| 79 | On ajoute la pire baisse « portefeuille » pour **information** | Élan 30 j achats : 21,1 % en v1, **29,9 %** en portefeuille (les cryptos tombent ensemble). Reprise après krach : 7,7 % → **28,0 %** |
| 83 | Tu décides d'un **contrôle en plus** : pire baisse portefeuille ≤ 30 % | CRITERES ne change pas ; une idée doit aussi passer ce contrôle |
| 88 | Élan en coupe (les 5 cryptos qui ont le plus monté) | Drawdown v1 **100 %**, portefeuille **36,7 %** : refusée par les deux |
| 90 | Même idée avec une taille réduite quand ça s'agite (Barroso et Santa-Clara) | Portefeuille **15,8 %** seulement, mais v1 dit **58,9 %** : refusée par v1 |
| 91 | Tu décides de **CRITERES v2** pour les idées nouvelles | Plusieurs marchés → drawdown ≤ 20 % mesuré sur le portefeuille |
| 92 | Deux idées nouvelles jugées en v2 | Portage en coupe **43,9 %**, basse volatilité **35,1 %** : refusées quand même |

Deux leçons dans ce tableau :
1. La mesure v1 peut **exagérer** (cycle 90 : 58,9 % au lieu de 15,8 %) ou **sous-estimer** (cycle 79 : 21,1 % au lieu de 29,9 %). Elle se trompe dans les deux sens parce qu'elle ignore ce qui se passe **en même temps**.
2. La v2 **n'est pas plus gentille** : au cycle 92, les deux idées échouent aussi avec elle. Elle mesure plus juste, c'est tout.

## 3. Pourquoi on ne rejuge pas les vieilles idées
Tentant : l'élan en coupe risque géré (cycle 90) ferait 15,8 % en v2, sous les 20 %. Pourquoi ne pas la repêcher ?
- La règle a été changée **après** avoir vu ses résultats. La repasser avec la nouvelle règle, c'est comme **déplacer les cages après le tir** : le but compte, mais il ne prouve plus rien.
- Chaque fois qu'on rejuge avec une règle choisie en connaissant la réponse, on fabrique un « gagnant » par hasard. C'est le piège de la leçon 42 (tester beaucoup remonte la barre).
- Donc : chaque idée garde **la version de CRITERES qui l'a jugée** (écrite dans le registre, `criteres_version`). La v1 reste à part dans `CRITERES-v1.md`, intacte. Pour avancer, il faut une **idée nouvelle**, pré-enregistrée, jugée en v2 du premier coup.

## 4. Comment la mesure portefeuille est faite (en simple)
- Une case de **1/14** du capital par crypto (14 cryptos dans la fiche).
- Chaque jour, chaque case suit le prix de sa crypto si une position est ouverte, sinon elle rapporte 0.
- Les frais (0,15 % à l'entrée, 0,15 % à la sortie) sont comptés.
- On trace la courbe du capital jour par jour et on prend la plus grosse chute depuis un sommet. Seuil : **20 %** (même seuil qu'avant, seule la façon de mesurer change).

## ✅ Ce qu'il faut retenir
- Plusieurs positions ensemble → la pire baisse se mesure sur la caisse entière (v2), pas trade par trade.
- La v1 se trompe dans les deux sens : 58,9 % au lieu de 15,8 % (cycle 90), 21,1 % au lieu de 29,9 % (cycle 79).
- La v2 n'ouvre pas la porte : les deux idées du cycle 92 échouent aussi (43,9 % et 35,1 %).
- Une idée déjà jugée n'est jamais rejugée avec une règle choisie après coup.

## 🧠 Quiz (mes réponses)
1. Avec l'image des 14 tiroirs, explique en une phrase la différence entre la mesure v1 et la mesure v2.
2. 10 marchés perdent 8 % chacun, l'un après l'autre. Pourquoi la v1 donne-t-elle environ 58 % alors que le portefeuille ne perd qu'environ 8 % ?
3. Au cycle 79, l'élan 30 j achats passe de 21,1 % (v1) à 29,9 % (portefeuille). Pourquoi la mesure portefeuille est-elle **plus** forte ici ?
4. Au cycle 90, c'est l'inverse : 58,9 % en v1 contre 15,8 % en portefeuille. Qu'est-ce qui explique cet écart ?
5. Pourquoi ne repêche-t-on pas l'élan en coupe risque géré avec la v2, alors qu'il ferait 15,8 % ?
6. Au cycle 92, les deux idées échouent aussi en v2. Qu'est-ce que ça montre sur la v2 ?
7. Où est écrite la version de CRITERES qui a jugé chaque idée, et pourquoi est-ce important ?
8. Une idée nouvelle tient 3 cryptos ensemble, avec 18 % de pire baisse portefeuille et 26 % trade par trade. Laquelle des deux décide en v2, et passe-t-elle cette ligne ?

## 📚 Sources
- [[CRITERES]] (v2) · [[CRITERES-v1]] · [[CONTROLE-DRAWDOWN-PORTEFEUILLE]] · [[Drawdown portefeuille - 12-12]] · [[Lot 7 - 12-12-2026]] · [[Élan en coupe risque géré - résultat]] · [[Lot 8 - 14-12-2026]].
- JOURNAL, cycles 79, 83, 88, 90, 91 et 92 ; `Outil/exports/cycle79_dd_portefeuille.json`, `cycle90_elan_coupe_risque.json`, `cycle92_lot8.json`.

## 📒 Mots à ajouter au [[Glossaire]]
Drawdown portefeuille · CRITERES v2 · Choisi après coup · Pré-enregistrement

## 🔗 Liens
[[42 - Pourquoi tester beaucoup d'idées remonte la barre]] · [[44 - L'élan et la pire baisse, pourquoi 21 % refuse une idée qui gagne]] · [[Fiche - Backtest honnête]] · [[Glossaire]]
