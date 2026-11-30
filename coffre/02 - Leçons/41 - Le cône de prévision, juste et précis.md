---
type: lecon
date: 2026-11-30
semaine: Stratégies
theme: Prévision en cône, calibration et règle d'acceptation
maitrise: 
---
# 📖 Le cône de prévision : juste, précis, et pas forcément utile

## 🧩 L'idée en une phrase
Au lieu d'annoncer « le prix va monter », un **cône** annonce une fourchette : « dans 5 séances, la moitié des fois le prix sera entre ici et là, et 9 fois sur 10 entre ici et là ». On peut vérifier si ce cône dit vrai, et ça ne suffit pas pour gagner de l'argent.

## 1. D'où vient l'idée
Dans une vidéo TikTok (@bleriot04, 30/11/2026), une IA décrit à l'auteur un « moteur » : on prend **200 analogues** (des moments du passé qui ressemblent à aujourd'hui), on regarde où le prix est allé après chacun, et on dessine :
- une **médiane** (la moitié des analogues a fini au-dessus, l'autre en dessous) ;
- une **bande 50 %** (entre le 25e et le 75e analogue sur 100) ;
- une **bande 90 %** (entre le 5e et le 95e).

Le simulateur de la vidéo affiche « Long possible » quand les analogues ont plus souvent fini en forte hausse qu'en forte baisse. Mais sous le graphique, il est écrit en petit que les données et probabilités sont **simulées à titre pédagogique**. Rien n'avait été testé.

## 2. Juste et précis : deux qualités qui tirent en sens contraire
Définitions données dans la vidéo, qu'on garde :
- **Juste** (on dit aussi *calibré*) : le prix tombe dans la bande 50 % environ **une fois sur deux**, dans la bande 90 % environ **9 fois sur 10**. Si la bande 90 % n'attrape le prix que 7 fois sur 10, le cône est trop sûr de lui.
- **Précis** : les bandes sont **étroites**.

Un cône énorme est toujours juste mais inutile (« entre 0 et l'infini »). Un cône très fin est précis mais souvent faux. Il existe des notes qui mesurent les deux à la fois ; la vidéo cite le **CRPS** (*Continuous Ranked Probability Score*, plus il est bas, mieux c'est).

## 3. Ce qu'on a mesuré (30/11/2026, NDX et SPX journaliers, 70 % les plus anciens)
| Indice | Cône | Dans la bande 50 % | Dans la bande 90 % | Largeur de la bande 50 % |
|---|---|---|---|---|
| NDX | 200 analogues | 49,6 % | 89,5 % | 4,06 % |
| NDX | témoin : tout le passé | 49,1 % | 90,4 % | 4,10 % |
| SPX | 200 analogues | 47,7 % | 90,0 % | 2,90 % |
| SPX | témoin : tout le passé | 47,8 % | 90,5 % | 2,90 % |

Lecture : le cône d'analogues est **juste** (≈ 50 % et ≈ 90 %), mais le cône « bête » fait de tout le passé l'est autant, avec des bandes **aussi larges**. Chercher les 200 passés qui ressemblent n'a rien ajouté.

Et la règle de la vidéo (acheter quand le cône penche vers le haut, stop sous la bande 90 %, objectif en haut de la bande 50 %) : **710 trades, −0,157 % par trade après nos 0,30 % de coûts** (+0,143 % avant), t −1,63, baisse maximale 43 %, et **pire que les mêmes trades placés au hasard**. Archivée. Rapport : `Outil/rapports_backtest/cone_analogues_rapport.md`.

## 4. Pourquoi un cône juste ne fait pas gagner
- Un cône bien calibré décrit **l'incertitude**. Pour gagner, il faut un **décalage** : savoir que le prix montera plus souvent que d'habitude. Un cône qui se contente de reproduire la fourchette habituelle est juste… et sans avantage.
- Un taux de réussite élevé (56 % ici) ne veut rien dire tout seul : l'objectif (haut de la bande 50 %) est proche, le stop (bas de la bande 90 %) loin. Beaucoup de petits gains, quelques grosses pertes, et les frais par-dessus.

## 5. La règle d'acceptation (le meilleur passage de la vidéo)
L'IA de la vidéo le dit elle-même : **si tu testes 10 modifications par semaine, au bout d'un an tu en as testé 500, et certaines gagneront par pur hasard.** Ses garde-fous :
- le nouveau modèle (le *challenger*) doit battre l'ancien (le *champion*) sur **la plupart des blocs** de l'historique, pas seulement en moyenne ;
- l'amélioration doit dépasser un **seuil minimum** ;
- une **période de contrôle finale** n'est **jamais** utilisée pour décider ;
- chaque version est archivée.

C'est exactement ce que fait déjà notre `CRITERES.md` : le **compteur de variantes** qui relève le seuil de t, les **30 % hors échantillon** jamais regardés, le registre qui ne redescend jamais. Une « revue du vendredi » qui modifie le modèle chaque semaine sans compteur, c'est l'inverse : on finit par garder ce qui a eu de la chance.

Bonus de la vidéo : pour tester sur des **blocs** d'historique mélangés, on garde l'ordre **à l'intérieur** de chaque bloc et on retire quelques jours entre deux blocs (une *zone tampon*), sinon l'information « fuit » d'un bloc à l'autre (validation croisée « purgée », attribuée dans la vidéo à Marcos López de Prado).

## 6. La qualité des données d'abord
Autre passage utile : avant tout calcul, vérifier que les bougies sont **clôturées**, qu'il n'y a **pas de doublons**, repérer les **trous**, et tout mettre dans **une seule heure (UTC)**. Le dashboard le fait maintenant pour nos fichiers (carte « Santé des collecteurs ») : au 30/11/2026, 0 doublon partout, une bougie de 1 h manquante dans chaque fichier crypto.

## ✅ Ce qu'il faut retenir
- Un cône se juge sur deux choses : **juste** (les bandes contiennent le prix aussi souvent qu'annoncé) et **précis** (bandes étroites).
- Toujours le comparer à un **cône témoin** fait de tout le passé : s'il ne fait pas mieux, il n'apporte rien.
- Juste ne veut pas dire rentable.
- Plus on essaie de réglages, plus il faut être sévère : c'est le rôle du compteur de variantes.

## ❓ Quiz
1. Un cône annonce une bande 90 %. Sur 100 jours, le prix en sort 25 fois. Le cône est-il juste ?
2. Pourquoi un cône immense est-il toujours juste ?
3. Le cône d'analogues du NDX attrape le prix 49,6 % du temps dans sa bande 50 %, le cône témoin 49,1 %. Qu'en conclure ?
4. Une règle gagne 56 % de ses trades mais perd de l'argent. Comment est-ce possible ?
5. Quelle règle de `CRITERES.md` joue le rôle de la « période de contrôle finale » de la vidéo ?

## 📚 Sources
- Vidéo TikTok @bleriot04, 7713689946929876257 (30/11/2026) : images 0:00 (moteur, 200 analogues, filtre à particules), 0:01-0:02 (qualité des données), 0:03 (blocs purgés, juste/précis, CRPS), 0:04 (règle d'acceptation), 0:08 (simulateur, « données et probabilités simulées à titre pédagogique »). Notes et images : `Veille vidéos/tiktok-7713689946929876257/`.
- Mesures : nos données Yahoo ^NDX et ^GSPC (04/01/2016 → 16/08/2023), calcul du 30/11/2026, `Outil/strategies/cone_analogues.py`.

## 📒 Mots à ajouter au [[Glossaire]]
Cône de prévision · Analogue · Bande 50 % / 90 % · Calibration (juste) · Précision · CRPS · Champion / challenger · Validation croisée purgée

## 🔗 Liens
[[38 - Battre le hasard]] · [[Fiche - Backtest honnête]] · [[09 - Les coûts, le vrai adversaire]] · [[Glossaire]]
