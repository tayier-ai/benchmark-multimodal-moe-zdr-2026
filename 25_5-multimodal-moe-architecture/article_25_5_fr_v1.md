# Dans le cerveau des IA modernes : pourquoi une « armée de spécialistes » bat un modèle unique (Tests réels Google vs Qwen vs Mistral)

![Couverture Infographie — Armée d'Experts vs Monolithe](media/00_cover_25_5_infographie_fr_v2.png)

> ### En clair : comment fonctionnent les IA les plus rentables d'aujourd'hui
> Pendant longtemps, une IA fonctionnait comme un **bloc unique** : pour répondre à « bonjour », elle devait allumer 100 % de ses neurones. Aujourd'hui, les modèles les plus économiques fonctionnent comme **un château équipé de portes spécialisées et d'une armée d'experts** :
> - **En entrée (Multimodal) :** des portes dédiées (Texte, Vision, Audio) ne s'allument que si vous envoyez ce type de fichier.
> - **À l'intérieur (MoE — *Mixture of Experts*) :** un portier n'appelle que **3 ou 4 milliards de paramètres actifs** sur `35 milliards` disponibles (`qwen4-35b-a3b`).
> - **Résultat mesuré :** **`$0.13` pour `1 000` tâches complètes**, `100 %` de réussite sur `500` outils et **`1 232 ms`** en lecture de facture sans aucune faute — plus rapide et moins cher que des modèles pourtant plus petits sur le papier.

---

## 1. De la « machine unitaire » au « château modulaire » à 2 niveaux

Pour comprendre pourquoi un modèle `35B` peut coûter **`$0.13`** et répondre plus vite qu'un `12B`, il faut regarder les **deux niveaux d'activation** d'une IA moderne :

### Niveau 1 — Les portes d'entrée : Entrée Pure vs Entrée Mixte
Un modèle multimodal moderne possède des modules d'entrée séparés (*encodeurs*) :
- **Si vous envoyez du texte pur** (par exemple piloter des outils métier) : les modules Vision et Audio restent **complètement éteints** (`0` calcul gaspilleur). Le flux part directement au cerveau central.
- **Si vous envoyez une entrée mixte (Texte + Image + Audio/Vidéo ensemble)** : toutes les portes concernées s'allument en parallèle, traduisent chaque média en jetons numériques, puis fusionnent le tout vers le cerveau central. C'est ce qui explique que **`gemini-3.5-flash-lite`** réussisse les **5 épreuves sur 5** (outils + OCR + multi-images + audio natif).

### Niveau 2 — Le cerveau central : Machine Unitaire (Dense) vs Armée de Spécialistes (MoE)
Une fois les portes franchies, deux philosophies s'affrontent :
1. **La machine unitaire (« Dense » — `gemma-3-12b`, `gemma-3-27b`, `gemma-4-31b`) :** chaque mot généré traverse **100 % des neurones** du modèle. Un `27B` Dense fait travailler `27 milliards` de poids pour chaque syllabe.
2. **L'armée de spécialistes (« MoE » — `qwen4-35b-a3b`, `gemma-4-26b-a4b`, même principe que les modèles DeepSeek MoE) :** un petit routeur (le « portier ») trie chaque mot et n'allume que **une fraction d'experts** (`3B` actifs sur `35B` pour `qwen4-35b-a3b` ; `4B` actifs sur `26B` pour `gemma-4-26b-a4b`).

![Architecture à 2 niveaux : entrée pure vs entrée mixte](media/01_archi_2_niveaux_pur_vs_mixte_25_5.png)

---

## 2. Comparatif réel des 3 écoles technologiques (Google vs Qwen vs Mistral AI)

Nous avons testé **7 modèles** à `T = 0.0` sur le même banc terrain : `500` outils métier en mode guidé + lecture OCR d'une vraie facture française (*Atelier Horizon Métal SAS* ➔ *Boulangerie & Terrasse Valmont SARL*, `2 820,00 € TTC`) + calcul sur `2` pages scannées + audio natif.

### Ce qui distingue chaque école sur nos mesures :
- **L'école MoE Chinoise (`qwen/qwen4-35b-a3b`, même paradigme MoE que DeepSeek) :** la championne absolue du rapport **coût / puissance**. Avec seulement **`3B` actifs** sur `35B`, elle atteint **`100,0 %`** sur `500` outils, lit la facture sans aucune faute en **`1 232 ms`**, et ne coûte que **`$0.13` pour `1 000` tâches complètes** (`$0.02 / $0.15` par million de tokens).
- **L'école Google (`gemma-4-31b-it` & `gemini-3.5-flash-lite`) :**
  - `gemma-4-31b-it` (Dense `31B`) prouve qu'un modèle Dense bien calibré reste ultra-concis (`156` tokens en sortie, **`2,85 s`** par tâche outils, `100 %` outils + OCR exact, `$0.43 / 1k`).
  - `gemini-3.5-flash-lite` est le seul modèle **5-en-1** de notre banc (le seul à comprendre l'audio natif sans outil externe, OCR en **`795 ms`**, `$0.86 / 1k`).
- **L'école Mistral AI (`mistralai/mistral-5-nano` `[RGPD UE]`) :**
  - Solide sur le pilotage d'outils texte (**`100,0 %`** sur `500` outils, souveraineté européenne **RGPD UE**, `$0.23 / 1k`).
  - Mais pénalisé en vitesse par son « bavardage » en sortie (**`918` tokens générés** sur `4,0` allers-retours, soit **`7,55 s`** par tâche) et non adapté seul à l'OCR comptable strict ou à l'audio natif.

![Comparatif des 3 écoles technologiques](media/02_comparatif_ecoles_google_qwen_mistral_25_5.png)

| Modèle (`T = 0.0`) | École / Architecture | Actifs / Total | `500` outils | OCR exact | Vitesse OCR | Tokens sortie | Coût / `1 000` tâches |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`qwen/qwen4-35b-a3b`** | MoE Chinois | **`3B`** / `35B` | **`100,0 %`** | **OUI** | `1 232 ms` | `473` | **`$0.13`** |
| **`google/gemini-3.5-flash-lite`** | Google Cloud Multimodal | N/C | **`100,0 %`** | **OUI** | **`795 ms`** | `180` | `$0.86` |
| **`google/gemma-4-31b-it`** | Google Dense | `31B` / `31B` | **`100,0 %`** | **OUI** | `1 682 ms` | `156` | `$0.43` |
| **`mistralai/mistral-5-nano`** | Mistral `[RGPD UE]` | N/C | **`100,0 %`** | NON | `1 943 ms` | **`918`** | `$0.23` |
| **`google/gemma-4-26b-a4b-it`** | Google MoE | `4B` / `26B` | `75,0 %` | NON (*Vallmont*) | `942 ms` | `166` | `$0.15` |
| **`google/gemma-3-27b-it`** | Google Dense | `27B` / `27B` | `75,0 %` | **OUI** | `2 224 ms` | `116` | `$0.22` |
| **`google/gemma-3-12b-it`** | Google Dense | `12B` / `12B` | `50,0 %` | NON (*Armor*) | `1 348 ms` | **`104`** | `$0.12` |

---

## 3. Le futur des petits modèles mixtes : plus rapides, mais attention au piège de la taille !

Une tendance est claire : les prochains petits modèles adopteront presque tous cette architecture **multimodale + MoE** pour devenir encore plus rapides et moins chers.

**Mais nos tests montrent une limite physique à ne pas franchir :** si l'on réduit trop la capacité totale ou la taille de chaque expert pour gagner en vitesse, **la qualité chute brutalement sur les tâches strictes** :
- `gemma-3-12b` (`12B`) lit *« Armor »* au lieu d'*« Atelier »* et tombe à **`50 %`** sur les `500` outils.
- `gemma-4-26b-a4b` (`26B` MoE / `4B` actifs) est ultra-rapide en OCR (`942 ms`), mais lit *« Vallmont »* au lieu de *« Valmont »* et plafonne à **`75 %`** sur les outils.
- Il faut atteindre la zone **`31B` Dense (`gemma-4-31b-it`) ou `35B` MoE (`qwen4-35b-a3b`)** pour obtenir **à la fois** la vitesse et `100 %` de fiabilité sans coquille.

![Compromis futur taille expert vs qualité](media/03_compromis_futur_taille_expert_vs_qualite_25_5.png)

---

## 4. Guide de choix & Conclusion : le modèle multimodal mixte est le grand gagnant économique

Pour une entreprise ou un architecte logiciel en 2026, le modèle **multimodal mixte (MoE ou modulaire)** est la voie la plus rentable : il ne paie que pour les modules qu'il active selon l'entrée.

1. 💰 **Meilleur choix économique global (hors audio) :** **`qwen/qwen4-35b-a3b`** (`$0.13 / 1 000` tâches, `100 %` outils + OCR exact, `3B` actifs sur `35B`).
2. 🎙️ **Meilleur choix tout-en-un (texte + image + audio natif) :** **`google/gemini-3.5-flash-lite`** (`$0.86 / 1 000` tâches, `5/5` modalités).
3. ⚡ **Meilleur modèle Dense concis :** **`google/gemma-4-31b-it`** (`2,85 s` sur outils, `156` tokens en sortie, `100 %` outils + OCR exact).
4. 🇪🇺 **Option souveraine Europe (`[RGPD UE]`) sur outils texte :** **`mistralai/mistral-5-nano`** (`100 %` outils, `$0.23 / 1 000` tâches), en lui associant un module dédié pour l'OCR strict ou l'audio.
