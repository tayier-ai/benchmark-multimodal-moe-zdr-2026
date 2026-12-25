# Article 25.3 — Quel petit modèle pas cher sait tout faire ? (Famille Gemma 3 & 4 vs Références : Outils, Vision/OCR, Multi-Images & Audio)

![Couverture Scène Métier Article 25.3](media/00_cover_25_3_scene_fr_v2.png)

> ### En clair pour un dirigeant PME (sans jargon)
> **Dans nos tableaux, les prix (`$0.13`, `$0.43`, `$0.86`) correspondent à `1 000` tâches complètes en entreprise (1 à 3 mois d'utilisation réelle), et non pas à `1 000` mots ou `1 million` de tokens.**
> - 🥇 **Meilleur modèle ouvert pas cher (hors audio) :** **`qwen/qwen4-35b-a3b`** (`$0.13` pour `1 000` tâches complètes, `100 %` sur 500 outils & lecture exacte de factures).
> - 🥈 **Meilleur Gemma :** **`google/gemma-4-31b-it`** (`$0.43` pour `1 000` tâches complètes, `100 %` sur 500 outils & lecture exacte de factures).
> - 🎙️ **Seul modèle tout-en-un (audio natif inclus) :** **`google/gemini-3.5-flash-lite`** (`$0.86` pour `1 000` tâches complètes, `100 %` partout).

---

## Que veut dire « `1 000` tâches complètes » (et comment les modèles ont été testés) ?

Les fournisseurs d'IA affichent leurs prix par **`1 million` de tokens** (environ 750 000 mots). Pour un dirigeant, ce chiffre ne veut rien dire. Nous avons donc mesuré le **coût réel pour `1 000` tâches complètes** :
- **1 tâche complète = 1 vraie demande métier du début à la fin** (qui prend en moyenne `3` à `4` allers-retours entre votre logiciel et l'IA, soit `~2 000` à `3 800` tokens cumulés, l'équivalent de 3 à 5 pages de texte).
- **`1 000` tâches complètes** représentent donc environ **1 à 3 mois d'utilisation quotidienne** dans une PME.

**3 exemples concrets « Ce qu'on a montré à l'IA ➔ Ce qu'elle a répondu » :**
1. **Piloter `500` boutons métier :** *« Scanne la trésorerie bloquée (`2 850 €`) puis envoie une carte d'approbation sur mon téléphone. »* ➔ L'IA doit trouver les bons boutons parmi 500, enchaîner les étapes et ne jamais tomber dans les pièges (comme relancer une facture déjà payée).
2. **Lire la photo d'une vraie facture (OCR) :** nous avons envoyé l'image d'une vraie facture (*Atelier Horizon Métal SAS* ➔ *Boulangerie & Terrasse Valmont SARL*, `2 350,00 € HT`, `470,00 € TVA`, `2 820,00 € TTC`).
   - `qwen4-35b`, `gemma-4-31b`, `gemma-3-27b` et `gemini-3.5-flash-lite` ont tout lu **au centime près sans aucune faute**.
   - `gemma-3-12b` a lu *« Armor »* au lieu d'*« Atelier »*, et `gemma-4-26b` a lu *« Vallmont »* au lieu de *« Valmont »* (coquilles trop risquées en comptabilité).

![Facture réelle envoyée aux 7 modèles](media/03_entree_facture_pme_ocr_25_3.png)

3. **Additionner 2 pages scannées + comprendre un fichier audio :**
   - *2 pages scannées (`1 200 € + 450 €`) :* **`7/7` modèles** ont trouvé `1 650 €`.
   - *Fichier audio direct :* **seul `gemini-3.5-flash-lite`** le comprend nativement ; les 6 autres nécessitent un petit outil vocal séparé.

![2 pages scannées envoyées aux 7 modèles](media/04_entree_multi_images_2pages_25_3.png)

---

## Tableau comparatif complet (`7` modèles × `5` épreuves)

| Modèle (`T = 0.0`, `0` erreur dangereuse) | Outils Pas-à-Pas (`500` outils `FUSED`) | Script Groupé | Vision / OCR Facture réelle | Multi-Images (`2` pages) | Audio natif | Tarif officiel (`$/1M` tokens E/S) | Coût réel / `1 000` tâches complètes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemini-3.5-flash-lite`** | **`100,0 %`** | **`100,0 %`** | **OUI** (`795 ms`) | **OUI** (`681 ms`) | **OUI** | `$0.30` / `$2.50` | `$0.86` (`1 561` tok/tâche) |
| **`qwen/qwen4-35b-a3b`** | **`100,0 %`** | `75,0 %` | **OUI** (`1 232 ms`) | **OUI** (`774 ms`) | NON | `$0.02` / `$0.15` | **`$0.13`** (`3 284` tok/tâche) |
| **`google/gemma-4-31b-it`** | **`100,0 %`** | `75,0 %` | **OUI** (`1 682 ms`) | **OUI** (`404 ms`) | NON | `$0.20` / `$0.40` | `$0.43` (`2 004` tok/tâche) |
| **`google/gemma-3-27b-it`** | `75,0 %` | `50,0 %` | **OUI** (`2 224 ms`) | **OUI** (`716 ms`) | NON | `$0.08` / `$0.16` | `$0.22` (`2 619` tok/tâche) |
| **`google/gemma-4-26b-a4b-it`** | `75,0 %` | `75,0 %` | NON (*Vallmont*) | **OUI** (`336 ms`) | NON | `$0.064` / `$0.191` | `$0.15` (`2 072` tok/tâche) |
| **`mistralai/mistral-5-nano` `[RGPD UE]`** | **`100,0 %`** | `50,0 %` | NON (format) | **OUI** (`778 ms`) | NON | `$0.042` / `$0.12` | `$0.23` (`3 844` tok/tâche) |
| **`google/gemma-3-12b-it`** | `50,0 %` | `75,0 %` | NON (*Armor*) | **OUI** (`360 ms`) | NON | `$0.05` / `$0.15` | `$0.12` (`2 213` tok/tâche) |

![Matrice de Polyvalence 7 Modèles](media/01_matrice_polyvalence_7_modeles_25_3.png)

![Coût vs Polyvalence](media/02_cout_vs_polyvalence_gemma_vs_refs_25_3.png)

---

## Pourquoi un modèle plus petit est-il parfois plus lent — et pourquoi `~31B–35B` est le vrai seuil de fiabilité ?

À première vue, cela semble contre-intuitif : un petit modèle a moins de poids, donc il devrait répondre plus vite. Sur le terrain, nous avons observé exactement l'inverse (`mistral-5-nano` met **`7,55 s`** en moyenne par tâche sur les outils, contre **`4,04 s`** pour `qwen4-35b-a3b`). Quatre raisons simples expliquent ce phénomène :

1. **Il rédige beaucoup plus de texte inutile (« bavardage ») :** `mistral-5-nano` génère en moyenne **`918` tokens en sortie** sur `4,0` allers-retours par tâche, alors que `gemma-4-31b-it` n'en écrit que **`156`** (`3,25` allers-retours) et `qwen4-35b-a3b` **`473`** (`3,5` allers-retours). Comme un LLM génère ses mots un par un, écrire `6×` plus de texte le rend mécaniquement plus lent.
2. **Un modèle « 35B » ou « 26B » récent n'active pas ses 35 milliards de poids à chaque mot :** les architectures modernes *Mixture-of-Experts* (MoE) n'allument qu'une petite fraction de leur cerveau à chaque calcul (`qwen4-35b-a3b` n'active que **`3B` de paramètres actifs**, et `gemma-4-26b-a4b` **`4B` actifs**). Elles sont donc plus légères à calculer qu'un ancien modèle dense de `12B` ou `27B` qui allume 100 % de ses poids à chaque token.
3. **Les serveurs d'hébergement favorisent les modèles récents :** sur les API cloud, les nouveaux modèles phares (`gemini-3.5-flash-lite`, `gemma-4`, `qwen4`) tournent sur des puces plus rapides et moins saturées que certains petits modèles d'ancienne génération.
4. **Pourquoi le seuil de fiabilité tombe autour de `~31B–35B` :** sous `~30B` de capacité totale, un modèle manque de réserve pour deux tâches exigeantes en même temps : recopier des noms propres français sans coquille (*« Atelier »* transformé en *« Armor »* sur `gemma-3-12b`, *« Valmont »* en *« Vallmont »* sur `gemma-4-26b`) et planifier plusieurs boutons parmi `500` sans erreur. À partir de **`31B` dense (`gemma-4-31b-it`) ou `35B` MoE (`qwen4-35b-a3b`)**, la précision atteint **`100 %`** sur les deux tableaux.

---

## Conclusion : Qui est le gagnant ?

Il n'y a pas un seul gagnant magique — il y a **un gagnant clair selon votre objectif** :

1. 🥇 **Gagnant Prix + Polyvalence (hors audio) : `qwen/qwen4-35b-a3b` (`$0.13` / `1 000` tâches complètes)**
   - Il réussit **100 %** sur les `500` outils et **100 %** sur la lecture exacte de factures pour **moins de 15 centimes les 1 000 tâches**.
2. 🥈 **Meilleur Gemma open-weights : `google/gemma-4-31b-it` (`$0.43` / `1 000` tâches complètes)**
   - Le seul de la famille Gemma 3 & 4 à atteindre **100 %** sur les outils **et** **100 %** en lecture exacte de facture sans coquille.
3. 🎙️ **Seul Gagnant 100 % Tout-en-Un (audio natif inclus) : `google/gemini-3.5-flash-lite` (`$0.86` / `1 000` tâches complètes)**
   - Le seul qui réussit les **5 épreuves sur 5** sans outil externe supplémentaire.
4. 🇪🇺 **Option Souveraine Europe (`[RGPD UE]`) : `mistralai/mistral-5-nano` (`$0.23` / `1 000` tâches)**
   - Excellent à **`100 %`** sur les `500` outils texte, mais à ne pas utiliser seul pour l'OCR comptable strict ni pour l'audio.

---

## Note technique pour ingénieurs

- **Calcul exact du coût (`$/1k tâches`) :** `(avg_prompt_tokens × price_in_1M + avg_completion_tokens × price_out_1M) / 1 000` sur les tokens réellement mesurés en mode `FUSED` (`3` à `4` injections par tâche).
- **Tests exécutés (`T = 0.0`, zéro fallback) :** `500` outils en `FUSED` (Top-5 + guide inline) et Script Groupé guidé AST ; Vision/OCR sur facture PNG HD réelle (`facture_pme_demo_visuel.png`) ; Multi-Images sur 2 planches (`1 200 € + 450 € = 1 650 €`) ; Audio WAV 16 kHz (`input_audio`) sur les modèles déclarant la modalité `audio`.
