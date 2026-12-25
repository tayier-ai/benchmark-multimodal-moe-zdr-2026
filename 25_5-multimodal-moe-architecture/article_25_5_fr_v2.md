# Dans le cerveau des IA modernes : pourquoi une « armée de spécialistes » bat un modèle unique (Tests réels Google vs Qwen vs OpenAI vs Claude vs Mistral)

> **Version :** `v2` *(enrichissement de `article_25_5_fr_v1.md`, conservée intacte : glossaire sans jargon, clarification **Multimodal ≠ MoE/Dense**, conversion **`1 000` tâches ➔ tokens**, ajout de **GPT-5.4 Nano** & **Claude Haiku 5.5**, **2 nouvelles infographies**, et guide d'**Équilibre Entreprise**).*

![Couverture Infographie — Armée d'Experts vs Monolithe](media/00_cover_25_5_infographie_fr_v2.png)

> ### En clair : comment fonctionnent les IA les plus rentables d'aujourd'hui
> Pendant longtemps, une IA fonctionnait comme un **bloc unique** : pour répondre à « bonjour », elle devait allumer 100 % de ses neurones. Aujourd'hui, les modèles les plus efficaces combinent **deux idées complémentaires** :
> - **Multimodal (les « sens ») :** des portes dédiées (Texte, Vision, Audio) ne s'allument que si vous envoyez ce type de média.
> - **MoE — *Mixture of Experts* (le « moteur interne ») :** un portier n'appelle que **3 à 4 milliards de paramètres actifs** sur `35 milliards` disponibles (`qwen4-35b-a3b`).
> - **Résultat mesuré :** **`$0.13` pour `1 000` tâches complètes\***, `100 %` de réussite sur `500` outils et **`1 232 ms`** en lecture de facture sans aucune faute — plus rapide et moins cher que des modèles pourtant plus petits sur le papier.

---

## 0. Mini-glossaire sans jargon (à lire en 30 secondes)

| Mot technique | Explication simple en une phrase |
| :--- | :--- |
| **Multimodal** | Ce que l'IA sait **recevoir** en entrée : texte + image (et parfois audio/vidéo), grâce à des capteurs dédiés. |
| **Modèle Dense** | À chaque mot écrit, l'IA allume **100 % de ses neurones** (`ex. Gemma 4 31B`). Simple, puissant, mais plus gourmand en calcul par mot. |
| **Modèle MoE** (*Mixture of Experts*) | À chaque mot écrit, un **portier** ne réveille qu'une petite équipe d'experts (`ex. Qwen4 35B-A3B` = `3B` actifs sur `35B`). Même capacité mémoire, beaucoup moins de calcul. |
| **Paramètres totaux vs actifs** | *Totaux* = la taille complète de la bibliothèque (mémoire). *Actifs* = le nombre de spécialistes qui travaillent vraiment sur un mot (vitesse & coût). |
| **Token** | Un « morceau de mot » (en moyenne `1 000` tokens ≈ `750` mots ≈ 1 à 2 pages). Les fournisseurs affichent leurs prix par **`1 million` de tokens**. |
| **Aller-retour (injection)** | Un échange complet « votre logiciel envoie la demande ➔ l'IA réfléchit et choisit un outil ou répond ». Une tâche métier prend **`3` à `4` allers-retours**. |
| **`1 000` tâches complètes\*** | `1 000` vraies demandes métier bouclées de bout en bout (chacune = **`3` à `4` allers-retours**, soit **`1 561` à `5 213` tokens cumulés** selon le modèle) ≈ **1 à 3 mois d'usage PME**. *(Voir le détail et la conversion en `$/1M` tokens en Section 6\*).* |
| **Architecture fermée** | Le fabricant (**OpenAI, Anthropic, Mistral, Google Gemini**) ne publie pas le schéma interne exact (Dense ou MoE). On dit honnêtement *« non publié »* plutôt que d'inventer. |

---

## 1. Clarification essentielle : `Multimodal` et `MoE / Dense` sont DEUX axes indépendants !

C'est la confusion la plus fréquente — même chez les ingénieurs. **`MoE` n'est pas l'opposé de `Multimodal`**, et **`Gemma 4 31B` EST bien un modèle Multimodal** :
- **Axe 1 — Les « sens » (Entrées) :** *Texte seul* vs *Multimodal* (Texte + Image [+ Audio/Vidéo]).
- **Axe 2 — Le « moteur interne » (Calcul) :** *Dense* (`100 %` actifs) vs *MoE* (`3B–4B` actifs par mot) vs *Fermé* (non publié).

Ainsi, dans la même famille **Gemma 4** :
- **`google/gemma-4-31b-it`** est **Multimodal (`Texte + Image`, 256K) + Dense (`31B` actifs)**.
- **`google/gemma-4-26b-a4b-it`** est **Multimodal (`Texte + Image`, 256K) + MoE (`~3,8B` actifs / `25,2B` totaux)**.
- *(Note recherche 2026 : la famille Gemma 4 propose aussi des variantes plus compactes `E2B`, `E4B` et **`12B` avec audio natif** — à tester prochainement comme option locale/audio si elle dépasse nos exigences OCR strictes.)*

![Infographie — Matrice 2 axes Multimodal vs Dense vs MoE](media/04_matrice_2_axes_multimodal_vs_moe_25_5.png)

### Niveau 1 (Entrée Pure vs Entrée Mixte) & Niveau 2 (Dense vs MoE)
- **Sur du texte pur** (piloter des outils métier) : les encodeurs Vision et Audio restent **complètement éteints** (`0` calcul gaspilleur).
- **Sur une entrée mixte (Texte + Image + Audio/Vidéo ensemble)** : toutes les portes concernées s'allument en parallèle, traduisent chaque média en jetons numériques, puis fusionnent le flux vers le cerveau central (`gemini-3.5-flash-lite` réussit ainsi `5/5` modalités).

![Architecture à 2 niveaux : entrée pure vs entrée mixte](media/01_archi_2_niveaux_pur_vs_mixte_25_5.png)

---

## 2. Comparatif réel des 5 grandes familles (Qwen, Google, OpenAI, Claude, Mistral)

Nous avons testé ces modèles à `T = 0.0` sur le même banc terrain (`500` outils métier en mode guidé ; plus OCR d'une vraie facture française *Atelier Horizon Métal SAS* ➔ *Boulangerie & Terrasse Valmont SARL* `2 820,00 € TTC` et audio natif pour l'épreuve multimodale) :

- **Famille MoE Chinoise (`qwen/qwen4-35b-a3b`, même paradigme MoE que DeepSeek) :** la championne absolue **coût / puissance**. Avec **`3B` actifs** sur `35B` (`Texte + Image + Vidéo`, contexte `1M`), elle atteint **`100,0 %`** sur `500` outils, lit la facture sans faute en **`1 232 ms`**, et coûte **`$0.13` pour `1 000` tâches complètes\***.
- **Famille Google (`gemma-4-31b-it` & `gemini-3.5-flash-lite`) :**
  - **`gemma-4-31b-it` (Multimodal + Dense `31B`) :** très concis (**`156` tokens** en sortie, **`2,85 s`** sur outils), `100 %` outils + OCR exact, **`$0.43 / 1k`**.
  - **`gemini-3.5-flash-lite` (Multimodal cloud, arch. fermée) :** le seul **5-en-1** avec **audio natif** et OCR en **`795 ms`** (`$0.86 / 1k`).
- **Famille OpenAI (`openai/gpt-5.4-nano`, Multimodal `Texte + Image`, arch. fermée) :** **`100,0 %`** sur `500` outils (`3,25` allers-retours, `4,39 s`, très concis avec **`184` tokens** en sortie, **`$0.55 / 1k`** en `25.2` guidé ; `$0.15 / 1k` en pré-filtrage `Top-12`).
- **Famille Anthropic / Claude (`anthropic/claude-haiku-5.5`, Multimodal `Texte + Image`, arch. fermée) :** **`100,0 %`** sur `500` outils (`3,50` allers-retours, `6,58 s`, **`656` tokens** en sortie, **`$0.78 / 1k`** en mode guidé ; très solide en écriture de scripts groupés).
- **Famille Mistral AI (`mistralai/mistral-5-nano`, `[RGPD UE]`, arch. fermée) :** **`100,0 %`** sur `500` outils texte (`$0.23 / 1k`, souveraineté européenne **RGPD UE**), mais plus lent (**`7,55 s`**) car plus bavard (**`918` tokens** en sortie sur `4,0` allers-retours) et non validé seul sur notre OCR comptable strict.

![Comparatif des 3 écoles technologiques](media/02_comparatif_ecoles_google_qwen_mistral_25_5.png)

| Modèle (`T = 0.0`) | Modalités & Moteur | Actifs / Total | `500` outils | Allers-retours | Tokens E / S (moy.) | Temps outils | OCR exact | Coût / `1 000` tâches\* | Tarif officiel (`$/1M` E / S) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`qwen/qwen4-35b-a3b`** | Multimodal + MoE | **`3B`** / `35B` | **`100,0 %`** | `3,50` | `2 812` / `473` | `4,04 s` | **OUI** (`1 232 ms`) | **`$0.13`** | `$0.02–0.06` / `$0.15–0.36` |
| **`google/gemma-4-31b-it`** | Multimodal + Dense | `31B` / `31B` | **`100,0 %`** | `3,25` | `1 848` / **`156`** | **`2,85 s`** | **OUI** (`1 682 ms`) | `$0.43` | `$0.20` / `$0.40` |
| **`google/gemini-3.5-flash-lite`** | Multimodal (Fermé, Audio) | Non publié | **`100,0 %`** | `3,25` | **`1 381`** / `180` | `4,39 s` | **OUI** (`795 ms`) | `$0.86` | `$0.30` / `$2.50` |
| **`openai/gpt-5.4-nano`** | Multimodal (Fermé) | Non publié | **`100,0 %`** | `3,25` | `1 591` / `184` | `4,39 s` | Non mesuré ici | `$0.55` | `$0.20` / `$1.25` |
| **`anthropic/claude-haiku-5.5`** | Multimodal (Fermé) | Non publié | **`100,0 %`** | `3,50` | `4 557` / `656` | `6,58 s` | Non mesuré ici | `$0.78` | `$0.10` / `$0.50` |
| **`mistralai/mistral-5-nano`** | Compact `[RGPD UE]` (Fermé) | Non publié | **`100,0 %`** | `4,00` | `2 926` / **`918`** | `7,55 s` | NON (format) | `$0.23` | `$0.042` / `$0.12` |
| **`google/gemma-4-26b-a4b-it`** | Multimodal + MoE | `3,8B` / `25,2B` | `75,0 %` | `3,25` | `1 906` / `166` | `2,74 s` | NON (*Vallmont*) | `$0.15` | `$0.064` / `$0.191` |
| **`google/gemma-3-27b-it`** | Multimodal + Dense | `27B` / `27B` | `75,0 %` | `2,75` | `2 503` / `116` | `5,26 s` | **OUI** (`2 224 ms`) | `$0.22` | `$0.08` / `$0.16` |
| **`google/gemma-3-12b-it`** | Multimodal + Dense | `12B` / `12B` | `50,0 %` | `2,75` | `2 108` / **`104`** | `2,82 s` | NON (*Armor*) | `$0.12` | `$0.05` / `$0.15` |

---

## 3. L'Équilibre Entreprise : pourquoi ni le « gratuit » ni le « hors de prix » ne sont le bon choix

On entend souvent deux discours opposés :
- *« Si c'est gratuit ou ultra-petit, c'est nul et on perd du temps ! »* — **Parfois vrai !** Dans nos tests, `gemma-3-12b` (`$0.12 / 1k`) et `gemma-4-26b-a4b` (`$0.15 / 1k`) échouent sur des noms propres français (*« Armor »*, *« Vallmont »*) et tombent à `50–75 %` sur `500` outils. L'économie apparente est détruite par le temps humain perdu à corriger.
- *« Alors il faut prendre le plus gros modèle hors de prix ! »* — **Gaspillage sur 90 % des tâches PME.** Payer `3,5×` (`gpt-5.4-mini`) à `8×` (`gemini-3.7-flash`) plus cher pour des tâches déjà réussies à **`100 %`** par la zone d'équilibre ne fait pas rentrer plus de chiffre d'affaires.

**La bonne stratégie (passerelle IA / PME) : viser la Zone d'Équilibre — un seul modèle multimodal moderne (`>= 31B–35B` ou compact certifié `100 %`) qui évite d'empiler dix fragments de pipeline, tout en restant à quelques centimes pour `1 000` tâches complètes\*.**

![Infographie — Zone d'Équilibre Entreprise vs les deux extrêmes](media/05_equilibre_entreprise_vs_extremes_25_5.png)

![Compromis futur taille expert vs qualité](media/03_compromis_futur_taille_expert_vs_qualite_25_5.png)

---

## 4. Et si vos clients refusent les modèles chinois ? (Alternatives Occidentales & RGPD)

C'est une objection légitime en Europe : beaucoup de dirigeants PME hésitent à utiliser un modèle d'origine chinoise (`qwen4-35b-a3b`). **Bonne nouvelle : deux solutions concrètes existent dès aujourd'hui :**

1. **Ne pas confondre « qui a créé les poids » et « où vont vos données » :**
   - `qwen4-35b-a3b` est **open-weights** : hébergé sur un serveur français/européen (**Scaleway**, **OVHcloud AI Endpoints**, ou votre propre VPS), **aucune donnée ne part en Chine**.
   - Sur **OpenRouter**, activez systématiquement `"provider": {"zdr": true, "data_collection": "deny"}` (*Zero Data Retention* — zéro stockage, zéro entraînement) et, en offre entreprise, l'endpoint régional **`eu.openrouter.ai`** (résidence UE/EEE/Suisse).
2. **Remplacer `Qwen4` par un modèle non-chinois dans la même Zone d'Équilibre (`+$0.10` à `+$0.42` / `1 000` tâches\* seulement !) :**
   - 🇪🇺 **Choix 100 % Européen (`[RGPD UE]`) :** **`mistral-5-nano`** (`$0.23/1k*`, `100 %` outils texte) et **`mistral-5-flash`** (*architecture MoE multimodale européenne*, ~`422B` tot / `~24B` actifs, `5/5` Factur-X avec remises).
   - 🌐 **Choix Open-Weights Occidental (Apache 2.0) :** **`google/gemma-4-31b-it`** (`$0.43/1k*`, **`100 %`** outils + OCR exact, **`2,85 s`** — seulement **`+$0.30`** de plus que `Qwen4` pour `1 000` tâches complètes\* !). *(À tester aussi : **`Meta Llama 4 Scout / Maverick`** et **`NVIDIA Nemotron`**, eux aussi MoE multimodaux occidentaux.)*
   - 🛡️ **Choix API US avec `zdr: true` :** **`openai/gpt-5.4-nano`** (`$0.55/1k*`, `100 %`), **`anthropic/claude-haiku-5.5`** (`$0.78/1k*`, `100 %`), ou **`google/gemini-3.5-flash-lite`** (`$0.86/1k*`, seul `5/5` audio natif).

---

## 5. Verdict & Recommandation Finale

1. 💰 **Champion Équilibre Économique (hors audio) :** **`qwen/qwen4-35b-a3b`** (`$0.13 / 1 000` tâches\*, `3B` actifs / `35B` MoE Multimodal, `100 %` outils + OCR exact).
2. 🎙️ **Champion Tout-en-Un (audio natif inclus) :** **`google/gemini-3.5-flash-lite`** (`$0.86 / 1 000` tâches\*, `5/5` modalités, OCR `795 ms`).
3. ⚡ **Champion Open-Weights Concis :** **`google/gemma-4-31b-it`** (Multimodal + Dense `31B`, **`2,85 s`** sur outils, `156` tokens en sortie, `100 %` outils + OCR exact).
4. 🛠️ **Champions Spécialistes Cloud :** **`openai/gpt-5.4-nano`** (`100 %` outils, `4,39 s`, `$0.55 / 1k` guidé) et **`anthropic/claude-haiku-5.5`** (`100 %` outils & scripts groupés, `$0.78 / 1k`).
5. 🇪🇺 **Option Souveraine Europe (`[RGPD UE]`) :** **`mistralai/mistral-5-nano`** (`100 %` outils texte, `$0.23 / 1k`), à associer à un module dédié pour l'OCR strict ou l'audio.

---

## 6. Note méthodologique (\* Conversion « `1 000` tâches complètes » ➔ Tokens)

- **Comment est calculé le prix d'une tâche complète ?** Chaque tâche métier demande **`3` à `4` allers-retours** (chercher l'outil ➔ lire sa notice ➔ exécuter ➔ répondre), ce qui consomme réellement entre **`1 561` tokens** (`gemini-3.5-flash-lite`) et **`5 213` tokens** (`claude-haiku-5.5`) cumulés.
- **Formule exacte :** `(Tokens_Entrée_Moyens × Tarif_Entrée_1M + Tokens_Sortie_Moyens × Tarif_Sortie_1M) / 1 000`.
- **Exemple concret (`qwen/qwen4-35b-a3b`, route éco mesurée `$0.02 / $0.15` par 1M tokens) :** `(2 812 × 0.02 + 473 × 0.15) / 1 000 = $0.127 ≈ $0.13` pour `1 000` tâches complètes.
- **Transparence tarifaire :** les coûts affichés correspondent aux routes OpenRouter réellement facturées lors de nos exécutions ; sur des routes standards plus chères (`$0.06 / $0.36`), `qwen4-35b-a3b` reste autour de `~$0.34 / 1 000` tâches complètes — toujours très économique.
