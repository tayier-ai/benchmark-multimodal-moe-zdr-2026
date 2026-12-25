# Article 25.4 — Pourquoi un petit modèle d'IA est parfois plus lent (et moins fiable) qu'un plus grand ?

![Couverture Duel Article 25.4](media/00_cover_25_4_duel_fr_v2.png)

> ### En clair : pourquoi un modèle `3×` plus gros peut répondre `2×` plus vite
> Sur le papier, un petit modèle a moins de poids, donc on s'attend à ce qu'il réponde plus vite. Sur le terrain (`7` modèles mesurés sur `500` outils métier et la lecture OCR d'une vraie facture française), nous avons observé **exactement l'inverse** :
> - **`mistral-5-nano`** met **`7,55 secondes`** en moyenne par tâche, alors que **`qwen4-35b-a3b`** (`35B`) met **`4,04 secondes`** et **`gemma-4-31b-it`** (`31B`) met **`2,85 secondes`**.
> - En lecture de facture (OCR), **`qwen4-35b-a3b`** répond en **`1 232 ms`** sans aucune faute, plus vite que **`gemma-3-12b-it`** (`1 348 ms`, qui fait une faute) et **`gemma-3-27b-it`** (`2 224 ms`).
>
> **La règle d'or à retenir :** ce n'est **pas** le chiffre sur l'étiquette (`12B` vs `35B`) qui fait la vitesse — c'est **combien de neurones travaillent par mot** (architecture **Dense vs MoE**) et **combien de mots inutiles le modèle écrit** (« bavardage »).

---

## 1. L'architecture : Dense vs MoE (la question des neurones actifs)

Une question revient souvent : *« Est-ce que les petits modèles allument plus de neurones actifs que les grands ? »*

La réponse est **OUI, très souvent** — et voici pourquoi avec une image simple :
- **Un modèle « Dense » (`gemma-3-12b`, `gemma-3-27b`, `gemma-4-31b`)** fonctionne comme un **généraliste qui mobilise 100 % de son cerveau à chaque mot**. Pour écrire une seule syllabe, un `27B` Dense fait passer le calcul dans tous ses `27 milliards` de paramètres.
- **Un modèle « MoE » (*Mixture of Experts*, comme `qwen4-35b-a3b` ou `gemma-4-26b-a4b`)** fonctionne comme une **équipe de 35 spécialistes où seuls 3 ou 4 spécialistes travaillent sur chaque mot**.
  - `qwen4-35b-a3b` affiche **`35B` au total**, mais n'active que **`3B` de paramètres par mot**.
  - `gemma-4-26b-a4b` affiche **`26B` au total**, mais n'active que **`4B` de paramètres par mot**.

Résultat mesuré sur la lecture d'une vraie facture (`OCR`) :
- `gemma-4-26b-a4b` (`4B` actifs) répond en **`942 ms`**.
- `qwen4-35b-a3b` (`3B` actifs) répond en **`1 232 ms`** avec `0` faute.
- Pendant ce temps, `gemma-3-12b` (`12B` actifs) prend **`1 348 ms`** et `gemma-3-27b` (`27B` actifs) prend **`2 224 ms`**.

**Conclusion n° 1 :** à chaque mot généré, un `35B MoE` (`3B` actifs) fait **`4×` moins de calcul** qu'un `12B Dense` (`12B` actifs) et **`9×` moins** qu'un `27B Dense` (`27B` actifs).

![Dense vs MoE : paramètres actifs et vitesse réelle](media/01_dense_vs_moe_actifs_vs_vitesse_25_4.png)

---

## 2. Le comportement : le « bavardage » en sortie et les allers-retours

La deuxième cause est encore plus surprenante : **un modèle d'IA écrit ses mots un par un**. Plus il est bavard, plus le chronomètre tourne, même s'il est petit.

Dans nos tests sur `500` outils métier (en mode guidé pas-à-pas) :
- **`mistral-5-nano`** écrit en moyenne **`918` tokens en sortie** et a besoin de **`4,0` allers-retours** pour boucler une tâche ➔ **`7,55 secondes`** au total.
- **`qwen4-35b-a3b`** écrit **`473` tokens en sortie** sur **`3,5` allers-retours** ➔ **`4,04 secondes`**.
- **`gemma-4-31b-it`** va droit au but avec seulement **`156` tokens en sortie** sur **`3,25` allers-retours** ➔ **`2,85 secondes`**.

**Pourquoi `mistral-5-nano` est-il plus lent malgré sa petite taille ?** Parce qu'il génère **`6×` plus de texte en sortie** que `gemma-4-31b-it` et enchaîne davantage d'étapes. Sur une API cloud, le facteur limitant n'est pas seulement la taille du modèle, mais le nombre de tokens qu'il décide d'écrire.

*(À cela s'ajoute le routage matériel : sur les API cloud, les modèles phares récents tournent souvent sur des puces plus rapides et moins encombrées que d'anciennes gammes.)*

![Bavardage en sortie vs latence réelle](media/02_bavardage_tokens_vs_latence_25_4.png)

---

## 3. Le seuil de fiabilité `~31B–35B` : mémoire totale vs vitesse active

Si `3B` ou `4B` actifs suffisent pour aller vite, pourquoi ne pas utiliser un tout petit modèle `4B` ou `12B` pour tout faire ?

Parce que la **vitesse** dépend des **paramètres actifs**, mais la **mémoire et la précision** dépendent de la **capacité totale** :
- **En dessous de `~30B` de capacité totale**, les modèles manquent de marge pour réussir **en même temps** deux épreuves strictes :
  1. Lire une facture française réelle sans coquille sur les noms propres (`gemma-3-12b` lit *« Armor »* au lieu d'*« Atelier »* ; `gemma-4-26b` lit *« Vallmont »* au lieu de *« Valmont »*).
  2. Planifier plusieurs actions d'affilée parmi `500` outils (`gemma-3-12b` tombe à `50 %`, `gemma-4-26b` et `gemma-3-27b` à `75 %`).
- **À partir de `31B` Dense (`gemma-4-31b-it`) ou `35B` MoE (`qwen4-35b-a3b`)**, la capacité totale franchit le seuil critique : **`100 %` sur les 500 outils ET `100 %` en lecture OCR exacte sans aucune coquille**.

![Seuil de fiabilité 31B-35B](media/03_seuil_31b_35b_precision_vs_taille_25_4.png)

---

## 4. Tableau complet des mesures vérifiées (`0` chiffre estimé)

| Modèle (`T = 0.0`) | Architecture | Paramètres totaux / actifs | Outils (`500`, guidé) | Allers-retours moyens | Tokens écrits en sortie | Temps / tâche outils | OCR facture exact | Temps OCR | Coût / `1 000` tâches |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemma-4-31b-it`** | Dense | `31B` / `31B` | **`100,0 %`** | `3,25` | `156` | `2,85 s` | **OUI** | `1 682 ms` | `$0.43` |
| **`qwen/qwen4-35b-a3b`** | MoE | `35B` / **`3B`** | **`100,0 %`** | `3,50` | `473` | `4,04 s` | **OUI** | `1 232 ms` | **`$0.13`** |
| **`google/gemini-3.5-flash-lite`** | Cloud opt. | N/C | **`100,0 %`** | `3,25` | `180` | `4,39 s` | **OUI** | **`795 ms`** | `$0.86` |
| **`google/gemma-4-26b-a4b-it`** | MoE | `26B` / `4B` | `75,0 %` | `3,25` | `166` | **`2,74 s`** | NON (*Vallmont*) | `942 ms` | `$0.15` |
| **`google/gemma-3-27b-it`** | Dense | `27B` / `27B` | `75,0 %` | `2,75` | `116` | `5,26 s` | **OUI** | `2 224 ms` | `$0.22` |
| **`google/gemma-3-12b-it`** | Dense | `12B` / `12B` | `50,0 %` | `2,75` | **`104`** | `2,82 s` | NON (*Armor*) | `1 348 ms` | `$0.12` |
| **`mistralai/mistral-5-nano`** | Compact | N/C | **`100,0 %`** | **`4,00`** | **`918`** | **`7,55 s`** | NON (format) | `1 943 ms` | `$0.23` |

---

## 5. Ce qu'un dirigeant ou architecte doit retenir

1. **Ne choisissez jamais un modèle uniquement sur son étiquette « petit / nano / 12B ».** Un modèle `35B` MoE (`3B` actifs) comme `qwen4-35b-a3b` est à la fois **plus rapide en OCR**, **plus précis (`100 %`)** et **moins cher (`$0.13` / `1 000` tâches)** qu'un `12B` ou un `nano`.
2. **Surveillez le « bavardage » (`output tokens`) :** un modèle concis à `156` tokens en sortie (`gemma-4-31b-it`) répond `2,6×` plus vite qu'un modèle compact qui écrit `918` tokens (`mistral-5-nano`).
3. **Gardez la barre des `~31B–35B` en tête** dès que votre entreprise combine plusieurs exigences (lecture exacte de factures françaises + pilotage de dizaines ou centaines d'outils).
