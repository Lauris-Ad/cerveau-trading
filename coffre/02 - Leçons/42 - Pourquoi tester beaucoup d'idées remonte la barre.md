---
type: lecon
date: 2026-12-08
semaine: Méthode
theme: Tests multiples, compteur de variantes, seuil t
maitrise: 
---
# 📖 Pourquoi tester beaucoup d'idées remonte la barre

## 🧩 L'idée en une phrase
Plus on essaie d'idées, plus il y a de chances que l'une d'elles ait l'air de gagner **par pure chance**. Il faut donc exiger plus de chaque idée à mesure que la liste s'allonge.

## 1. L'image des pièces de monnaie
Prends une pièce normale et lance-la 10 fois. Faire 9 « face » ou plus arrive environ **1 fois sur 100**. Si tu le vois avec une seule pièce, c'est étonnant.
Maintenant, donne une pièce à **100 personnes**. Il y a environ **2 chances sur 3** qu'au moins une fasse 9 « face » ou plus. Avec 500 personnes, c'est presque certain. Et cette personne n'a aucun don. Elle a juste été la plus chanceuse du groupe.

Une stratégie testée, c'est une pièce. Le registre de nos idées, c'est la salle remplie de gens qui lancent des pièces.

## 2. La statistique t, en clair
Pour chaque idée, on calcule un **t** : le gain moyen par trade divisé par son « bruit » (à quel point les trades varient), en tenant compte du nombre de trades.
- t proche de 0 : le gain moyen se confond avec le bruit.
- t = 2 : si l'idée ne valait rien, un résultat aussi bon n'arriverait qu'environ **2 fois sur 100** (en comptant seulement les résultats positifs).
- t = 3,3 : environ **5 fois sur 10 000**.

## 3. Le calcul qui fait peur
Supposons que **aucune** de nos idées ne vaille rien. Quelle est la chance qu'**au moins une** dépasse le seuil par hasard ?

| Seuil t | Chance pour une idée nulle | Avec 41 essais (notre registre) |
|---|---|---|
| 2,0 | ≈ 2,3 % | **≈ 61 %** |
| 3,0 | ≈ 0,13 % | ≈ 5 % |
| 3,3 | ≈ 0,05 % | **≈ 2 %** |

Avec un seuil de 2,0 et 41 essais, on aurait plus d'une chance sur deux de « trouver » une stratégie qui n'existe pas. Avec 3,3, ce risque tombe à environ 2 %.
(Calcul approché : 1 − (1 − p)⁴¹, comme si les essais étaient indépendants. Ils ne le sont pas tout à fait, mais l'ordre de grandeur est le bon.)

## 4. Notre règle : le compteur de variantes
`CRITERES.md` (figé le 13/11/2026) le prévoit depuis le premier jour :

| Variantes au registre | t exigé |
|---|---|
| 1 | 2,0 |
| 2 à 3 | 2,4 |
| 4 à 10 | 2,8 |
| 11 à 30 | 3,0 |
| plus de 30 | **3,3** |

Une **variante** est chaque jeu de règles lancé sur les 70 %. Changer le stop de 2 % à 3 % compte pour 2 variantes. Depuis le cycle 48, on compte **toutes les variantes du registre**, pas seulement celles d'une idée : l'histoire de la salle entière compte.
Le compteur **ne redescend jamais**. « Oublier » un essai raté, c'est retirer une pièce de la salle après avoir vu qu'elle avait perdu.

L'idée vient de la correction de Bonferroni : diviser le risque accepté par le nombre d'essais. Harvey, Liu et Zhu (2016) recommandent un t supérieur à 3 quand un domaine a déjà beaucoup cherché.

## 5. Nos vrais chiffres (registre au 08/12/2026)
- **33 idées, 41 variantes, 0 candidate.**
- Le compteur a atteint 30 avec les idées « LIT » du 04/12 (Motion). Il a dépassé 30 avec le premier lot de l'usine, et le seuil est passé à **3,3**.
- **Usine, lot 1** (04/12) : 7 variantes, la meilleure est « fort volume + hausse » avec 169 trades, +2,64 % par trade et **t 2,26**.
- **Usine, lot 2** (cette nuit) : 4 variantes, la meilleure est « MACD 3-10 dans le biais SMA 50 » avec 254 trades, +2,66 % par trade et **t 2,27**.
- Sur nos 41 variantes, **6 dépassent t = 2** : cassure hebdo (2,06), structure du VIX (2,14), fort volume + hausse (2,26), MACD 3-10 (2,27), SMA 50 (2,79) et prime de variance (3,40). Si toutes nos idées étaient nulles, on en attendrait environ 1. On en a 6, mais attention : ce sont surtout des **achats de cryptos ou d'indices pendant une période haussière**. Pour plusieurs d'entre elles (MACD 3-10, prime de variance), le contrôle témoin montre qu'acheter au hasard pendant les mêmes semaines fait autant ou mieux, et la SMA 50 fait moins bien que l'achat-conservation.
- La seule à dépasser 3,3, la **prime de variance**, a été archivée pour d'autres raisons : une baisse maximale de 21 % (limite 20 %) et un témoin qui fait mieux.

## 6. Ce que ça change pour l'usine
L'usine peut tester une idée en quelques secondes. C'est une force, et c'est aussi un piège :
- **Petit lot, idées réfléchies** : 4 à 8 fiches sourcées par cycle, **1 variante** si possible.
- **Règles écrites avant** le calcul, puis jamais retouchées. Une version modifiée est une **nouvelle** idée, et elle compte.
- **Plusieurs barrières, pas seulement t** : 100 trades minimum, les deux moitiés positives, le témoin au hasard, le contexte, puis les 30 % hors échantillon, utilisés **une seule fois**.
- Une idée qui passe tout de justesse reste suspecte : c'est le hors échantillon et le paper trading qui tranchent.

## ✅ Ce qu'il faut retenir
- Chaque essai est un nouveau ticket de loterie : à force d'en acheter, on finit par « gagner » par hasard.
- Le **t exigé monte** avec le nombre de variantes (2,0 → 3,3) et le compteur ne redescend jamais.
- Chez nous : 41 variantes, seuil 3,3, 0 candidate. Les meilleurs t (≈ 2,3) **ne suffisent pas**.
- Tester moins d'idées, mais mieux choisies, protège la valeur de chaque test.

## 🧠 Quiz (mes réponses)
1. Pourquoi 100 personnes qui lancent une pièce 10 fois ne prouvent-elles rien, même si l'une fait 9 « face » ?
2. Que mesure la statistique t d'une stratégie, en une phrase ?
3. Avec 41 idées nulles et un seuil de t = 2,0, quelle est à peu près la chance qu'au moins une ait l'air de marcher ?
4. Pourquoi le compteur de variantes ne redescend-il jamais ?
5. Le meilleur résultat du lot 2 a t = 2,27. Pourquoi est-il archivé ?
6. Tu changes le stop d'une idée déjà archivée pour qu'elle passe. Que dit notre règle ?

## 📚 Sources
- `CRITERES.md` v1 §1 (tableau du t exigé, figé le 13/11/2026).
- Harvey C., Liu Y., Zhu H. (2016), « … and the Cross-Section of Expected Returns », *Review of Financial Studies* 29(1) ([NBER w20592](https://nber.org/papers/w20592)).
- Nos chiffres : `Outil/registre_variantes.json` (08/12/2026), [[Lot 1 - 04-12-2026]], [[Lot 2 - 08-12-2026]].

## 📒 Mots à ajouter au [[Glossaire]]
Tests multiples · Statistique t · Seuil t · Compteur de variantes · Correction de Bonferroni · Faux positif · Data snooping

## 🔗 Liens
[[38 - Battre le hasard]] · [[Fiche - Backtest honnête]] · [[41 - Le cône de prévision, juste et précis]] · [[Glossaire]]
