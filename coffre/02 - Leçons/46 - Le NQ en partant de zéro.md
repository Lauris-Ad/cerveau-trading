---
type: lecon
date: 2026-12-15
semaine: Parcours futures NQ
theme: Futures, NQ, MNQ, ticks, marge, échéances, coûts
maitrise: 
---
# 📖 Le NQ en partant de zéro

## 🧩 L'idée en une phrase
Le **NQ** est un contrat à terme (future) qui suit le **Nasdaq-100** : chaque point vaut **20 $** (2 $ sur le micro **MNQ**), la marge n'est **pas** ton risque, et les coûts se comptent **en ticks**, comme les gains.

> Durée : 30 min. Prérequis : [[13 - Taille de position en dollars de risque (NQ, MNQ)]] et [[19 - Le taux de base, combien de day traders gagnent]]. Contexte : ta veille TikTok du 15/12 (« NQ from zero », @nyxfullports), voir [[Veille vidéos/tiktok-15-12/Synthese|Synthèse TikTok 15-12]].

---

## 1. L'image : le bon de commande du fermier
Un céréalier et un fermier se mettent d'accord **aujourd'hui** sur le prix du maïs livré **dans 6 mois**. Si le maïs flambe, le fermier a raté une hausse ; s'il s'effondre, c'est le céréalier qui a perdu. Les deux ont **échangé leur risque**. Ce bon de commande standardisé, c'est un **contrat à terme**.

Le NQ, c'est le même bon de commande, mais sur **l'indice Nasdaq-100** (les 100 plus grosses sociétés non financières du Nasdaq : Apple, Microsoft, Nvidia…). Personne ne livre d'actions : à l'échéance, on règle **en argent** la différence de prix.

## 2. La fiche d'identité (spécifications officielles CME)
| | **NQ** (E-mini Nasdaq-100) | **MNQ** (Micro E-mini Nasdaq-100) |
|---|---|---|
| Valeur d'un point | **20 $** × l'indice | **2 $** × l'indice |
| Plus petit pas (tick) | 0,25 point | 0,25 point |
| Valeur d'un tick | **5 $** | **0,50 $** |
| Exposition, indice à ~26 400 (fin novembre 2026) | ≈ 528 000 $ | ≈ 52 800 $ |
| Bourse | CME (Chicago), plateforme Globex | idem |
| Échéances | mars (**H**), juin (**M**), septembre (**U**), décembre (**Z**) | idem |
| Fin du contrat | 3e vendredi du mois d'échéance, réglé en argent | idem |

Nom d'un contrat = symbole + lettre du mois + année : **NQZ26** = NQ décembre 2026, **NQH27** = mars 2027. Sur TradingView, **NQ1!** est le graphique continu (il passe tout seul au contrat suivant).

## 3. Combien bouge le NQ ? (nos données)
Mesuré sur nos bougies NQ 1 h (`Outil/donnees/gaps_ouverture/NQ-F_1h.csv`, 734 jours, juillet 2024 → novembre 2026) :
| Mesure | Points | En $ sur 1 NQ | En $ sur 1 MNQ |
|---|---|---|---|
| Écart haut-bas d'une **heure** (médiane) | ≈ 63 | ≈ 1 265 $ | ≈ 127 $ |
| Écart haut-bas d'une **journée** (médiane) | ≈ 344 (≈ 1,45 %) | ≈ 6 880 $ | ≈ 688 $ |
| Journée agitée (1 jour sur 10 au-delà) | ≈ 733 | ≈ 14 650 $ | ≈ 1 465 $ |

Lecture : sur un NQ, **une heure ordinaire** peut faire bouger ton compte de plus de 1 000 $. C'est pour ça qu'on apprend **en micro**.

## 4. La marge n'est pas ton risque
- **Marge** = un dépôt de garantie, pas le prix du contrat. Il en existe deux : la marge de **nuit**, fixée par la bourse (élevée), et la marge de **journée**, fixée par le courtier pour une position fermée le jour même (souvent bien plus basse). Le montant dépend du courtier : à vérifier chez le tien.
- **Ton risque**, c'est le **contrat entier** : si le Nasdaq-100 baisse de 1 % (≈ 264 points à 26 400), **1 NQ perd ≈ 5 280 $**, 1 MNQ ≈ 528 $, quelle que soit la marge déposée.
- Règle de la leçon 13 : on part du **risque en $**, on place le stop là où l'idée est fausse, et le nombre de contrats se déduit : `contrats = risque $ ÷ (stop en points × valeur du point)`.

## 5. Les coûts se comptent en ticks
Un trade aller-retour paie :
1. la **commission + frais de bourse** du courtier (un montant fixe par contrat, à lire sur sa grille) ;
2. le **glissement** : un ordre au marché paie souvent **1 tick** de chaque côté (5 $ sur NQ, 0,50 $ sur MNQ ; plus quand le marché s'agite, à l'ouverture US ou sur les chiffres).

Exemple de calcul (chiffres **inventés pour l'exemple**, prends ceux de ton courtier) : sur MNQ, 1 tick de glissement par côté = 1 $, plus 1,50 $ de commission aller-retour → **2,50 $ par trade, soit 1,25 point**. Avec un stop de 15 points (30 $), ça fait déjà **8 % du risque** mangés par les coûts à chaque trade. Plus le stop est petit, plus les coûts pèsent : c'est ce qui a fait échouer nos idées en bougies de 5 min sur BTC (ouverture US, 26/11 : les coûts mangeaient tout le signal).

## 6. Futures contre CFD : la plus petite marche
| | **Futures (NQ, MNQ)** | **CFD sur le Nasdaq-100** |
|---|---|---|
| Ce qu'on achète | un contrat **standard** coté en bourse (CME) | un contrat **avec le courtier** (ou la prop firm), pas en bourse |
| Taille | **contrats entiers** : 1 MNQ minimum (2 $ par point), puis 2, 3… | **lots fractionnés** : 0,01 lot, 0,1 lot… la taille se règle presque au dollar près |
| Plus petite marche de risque | 1 MNQ × ton stop : stop de 20 points = **40 $**, impossible de risquer moins avec ce stop | aussi petite qu'on veut |
| Prix | le même pour tout le monde, visible dans le carnet | fixé par le courtier (écart, frais de financement la nuit) |

Conséquence pour un petit compte : en futures, **le MNQ est la plus petite marche**. Sur un compte (ou une évaluation) de 10K avec un drawdown de quelques centaines de dollars, 1 MNQ avec un stop de 30 points (60 $) est déjà une grosse part de la marge d'erreur. C'est une des raisons pour lesquelles les petites évaluations se font souvent en CFD (voir [[Simulateur prop firm]]).

## 7. Pourquoi c'est le terrain des prop firms
Un contrat standard, coté presque 23 h sur 24 du dimanche soir au vendredi soir (heure de Chicago, avec une pause chaque jour), très liquide, vente à découvert en un clic : c'est le marché préféré des **évaluations de prop firm**. Mais le **taux de base** de la leçon 19 ne change pas : au Brésil, sur les futures d'indice, **97 %** de ceux qui ont persisté ont perdu. Le NQ n'est pas un raccourci, c'est un terrain où **tout se mesure en points**, ce qui le rend facile à backtester honnêtement.

## ✅ Ce qu'il faut retenir
- NQ = 20 $ par point, tick 0,25 = 5 $ ; MNQ = 2 $ par point, tick = 0,50 $. Un MNQ = 1/10 de NQ.
- La marge est une garantie ; le risque réel est le contrat entier (1 % de baisse ≈ 5 280 $ sur un NQ).
- Échéances H M U Z, réglées en argent le 3e vendredi ; on passe au contrat suivant environ une semaine avant (le « roll »).
- Les coûts se comptent en ticks et pèsent d'autant plus que le stop est petit.
- Futures = contrats entiers (le MNQ est la plus petite marche) ; CFD = lots fractionnés, prix fixé par le courtier.
- On apprend en MNQ et en paper ; aucun argent réel.

## 🧠 Quiz (mes réponses)
1. En une phrase, qu'est-ce qu'un contrat à terme ? Utilise l'image du fermier.
2. Le NQ monte de 37,5 points. Combien gagne 1 NQ ? Et 1 MNQ ? Combien de ticks cela fait-il ?
3. Ton courtier demande 1 000 $ de marge de journée pour 1 NQ. Pourquoi ce n'est pas ton risque ? Combien perd 1 NQ si l'indice baisse de 1 % à 26 400 ?
4. Que veut dire **NQH27** ? Quel jour ce contrat se termine-t-il en principe ?
5. Qu'est-ce que le « roll », et pourquoi le graphique peut-il « sauter » à ce moment-là ?
6. Tu acceptes de risquer 150 $ avec un stop à 25 points. Combien de MNQ ? Combien de NQ ? (Formule de la leçon 13.)
7. Avec 2,50 $ de coûts par trade sur MNQ, quelle part de ton risque partent en coûts avec un stop de 10 points ? et de 40 points ? Qu'en conclus-tu ?
8. Pourquoi les prop firms aiment le NQ, et pourquoi le taux de base (leçon 19) reste vrai ?

## 📚 Sources
- CME Group, fiches contrats « E-mini Nasdaq-100 » (NQ : 20 $ × indice, tick 0,25 = 5 $) et « Micro E-mini Nasdaq-100 » (MNQ : 2 $ × indice, tick 0,25 = 0,50 $), échéances trimestrielles H M U Z, règlement en argent : cmegroup.com, rubrique Equity Index.
- Chague, De-Losso, Giovannetti (2019), day trading sur les futures d'indice au Brésil (voir leçon 19).
- Nos données : `Outil/donnees/gaps_ouverture/NQ-F_1h.csv` (Yahoo, 734 jours, juillet 2024 → novembre 2026), calculs du 15/12/2026.
- Veille : « NQ from zero, lesson 1 », @nyxfullports, TikTok, notes dans `Veille vidéos/tiktok-15-12/7714216657517890830/notes.md`.

## 📒 Mots à ajouter au [[Glossaire]]
Contrat à terme (future) · NQ · MNQ · Tick · Marge de journée · Marge de nuit · Échéance (H M U Z) · Roll · NQ1!

## 🔗 Liens
[[13 - Taille de position en dollars de risque (NQ, MNQ)]] · [[19 - Le taux de base, combien de day traders gagnent]] · [[Simulateur prop firm]] · [[Glossaire]]
