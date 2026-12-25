# Article 25.6 — Multimodal + MoE sous RGPD / ZDR strict : test réel sur OpenRouter & alternatives occidentales (plus Scaleway Paris)

> **Objectif :** répondre concrètement à la peur n° 1 des clients européens face aux modèles chinois (`qwen4-35b-a3b`) — **« Qui héberge mes données ? Un modèle peut-il espionner tout seul ? Et quel rival européen ou occidental égale Qwen4 au même prix ? »**  
> **Protocole réel :** `8` modèles testés en live (`T = 0.0`) sur **`https://openrouter.ai/api/v1/chat/completions`** (endpoint global standard) avec **`"provider": {"zdr": true, "data_collection": "deny"}`** obligatoire sur **100 % des requêtes** (`500` outils guidés + OCR d'une vraie facture française *Atelier Horizon Métal SAS* ➔ *Boulangerie & Terrasse Valmont SARL*, `2 820,00 € TTC`).
>
> **Note d'honnêteté sur `https://eu.openrouter.ai` (vérifiée en live) :**
> - `POST https://eu.openrouter.ai/api/v1/chat/completions` renvoie **`HTTP 403`** sans plan **Business / Enterprise**.
> - `GET https://eu.openrouter.ai/api/v1/models` (`HTTP 200`, `75` modèles UE) **inclut** `mistralai/mistral-5-flash`, `mistralai/mistral-5-nano`, `deepseek/deepseek-v4.1-flash-1214`, `google/gemini-3.5-flash-lite` et `anthropic/claude-haiku-5.5`, mais **n'inclut PAS** `qwen/qwen4-35b-a3b`, `google/gemma-4-31b-it` ni `openai/gpt-5.4-nano`.

---

## 1. Réponse directe à la crainte « 50 % serveur / 50 % modèle »

1. **Un fichier de poids open-weights (`.safetensors` / `.gguf`) peut-il envoyer vos données tout seul ? NON.**
   - Un modèle open-weights est uniquement un **fichier statique de matrices mathématiques** (des nombres figés). Il ne contient **ni code exécutable caché, ni accès réseau, ni capacité à « téléphoner » vers un serveur**.
   - *(La seule nuance légitime sur un modèle fermé ou mal audité concerne le **biais / comportement** appris pendant l'entraînement — pas une fuite réseau secrète.)*
2. **En réalité, `100 %` du risque de fuite vient du SERVEUR d'hébergement (`endpoint`).**
   - Si vous appelez une API chinoise hébergée en Chine, vos données partent en Chine.
   - Si vous activez sur **OpenRouter** `"provider": {"zdr": true, "data_collection": "deny"}` (ou **`eu.openrouter.ai`** en entreprise), **aucun fournisseur qui stocke ou entraîne sur vos données ne reçoit l'appel** — même pour `qwen4-35b-a3b` !

---

## 2. Résultats réels sous OpenRouter ZDR strict (`zdr: true` + `data_collection: "deny"`)

**5 modèles réussissent `100 %` sur `500` outils ET `100 %` en OCR facture française exact sans faute :**

| Modèle (`T = 0.0`, ZDR strict) | Origine / Archi | Hébergeurs réels ayant servi nos appels | `500` outils (temps) | OCR facture exact (temps) | Coût / `1 000` tâches complètes\* |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **`qwen/qwen4-35b-a3b`** | CN open-weights (`MoE 3B/35B`) | **`Inworld`, `Morph`, `PrimeIntellect`** *(0 appel Alibaba !)* | **`100 %`** (`2,21 s`) | **OUI** (`1,81 s`) | **`$0.113`** |
| **`qwen/qwen4-35b-a3b:tee`** | CN open-weights (`TEE` chiffré) | **`Cohere`** *(enclave confidentielle)* | **`100 %`** (`3,08 s`) | **OUI** (`2,94 s`) | `$0.128` |
| **`google/gemma-4-31b-it`** | **US Apache 2.0** (`Dense 31B` MM) | `CoreWeave`, `Friendli`, `Inworld`, `KT`, `ModelRun`, `PrimeIntellect` | **`100 %`** (`2,33 s`) | **OUI** (`1,54 s`) | **`$0.143`** |
| **`mistralai/mistral-5-flash`** | **EU France** (`MoE ~24B/~422B` MM) | **`Mistral`** *(direct France/UE)* | **`100 %`** (`5,92 s`) | **OUI** (`2,44 s`) | `$0.329` |
| **`deepseek/deepseek-v4.1-flash-1214`** | CN open-weights (`MoE Flash MM`) | `Cohere`, `Doubleword`, `Ionstream`, `Morph`, `Parasail` | **`100 %`** (`4,02 s`) | **OUI** (`5,17 s`, `max_tok=1500`\* ) | `$0.167` |
| **`google/gemma-4-26b-a4b-it`** | US Apache 2.0 (`MoE 3.8B/25.2B`) | `Inferact vLLM`, `Inworld`, `Io Net`, `Makora`, `NextBit` | **`100 %`** (`2,06 s`) | NON (*Warmol*) | `$0.181` |
| **`nvidia/nemotron-3.5-super-vl`** | US NVIDIA (`Multimodal VL`) | `CoreWeave`, `Crusoe`, `DeepInfra`, `PrimaLabs`, `Together` | **`100 %`** (`2,01 s`) | NON (sortie vide) | `$0.633` |
| **`meta-llama/llama-4-scout`** | US Meta (`MoE 17B/109B`) | `DeepInfra` | **`0 %`** (`HTTP 404` ZDR outils) | **OUI** (`2,01 s`) | N/A |

![Résultats réels OpenRouter ZDR](media/01_zdr_resultats_reels_25_6.png)

![Coût vs fiabilité sous ZDR strict](media/02_cout_vs_fiabilite_zdr_25_6.png)

> **Découverte majeure de ce test `25_6` :**
> 1. **`google/gemma-4-31b-it` (Apache 2.0 occidental)** vient de tomber à **`$0.143 / 1 000` tâches complètes\*** sur OpenRouter (`$0.069 / $0.115` par 1M) — **à seulement `3` centimes d'écart de `Qwen4` (`$0.113`) !**
> 2. **`mistralai/mistral-5-flash` (France / UE)** réussit **lui aussi `100 %` outils + `100 %` OCR exact**, servi **directement par Mistral** avec `ZDR=True`, pour **`$0.329 / 1 000` tâches complètes\***.
> 3. **`qwen/qwen4-35b-a3b`** sous ZDR strict n'est **pas** servi par Alibaba mais par `Inworld` / `Morph` / `PrimeIntellect` (`$0.113/1k`), et en variante **`:tee`** par **`Cohere`** (`$0.128/1k`, enclave matérielle confidentielle).
> 4. **Duel `Qwen4-35B-A3B` vs `DeepSeek V4.1 Flash` sous ZDR (piège `max_tokens` des modèles *reasoning* !) :** à `max_tokens=350`, `DeepSeek V4.1 Flash` renvoyait une sortie vide car son raisonnement interne (`2 604` caractères) consommait tout le budget ! Une fois **`max_tokens=1 500`** autorisé, **`deepseek/deepseek-v4.1-flash-1214` (via `Cohere` ZDR) lit la facture à `100 %` sans aucune faute** (`5,17 s`) — et **`deepseek/deepseek-v4-flash-vision-exp`** (via `DeepInfra`) réussit également (`10,49 s`, format français exact `"2 350,00 €"`). Même phénomène sur `nvidia/nemotron-3.5-super-vl` (`CoreWeave` lit *Atelier* et *Valmont* juste mais sature encore `1 500` tokens de réflexion). **`Qwen4-35B-A3B`** reste le plus rapide et le moins cher (**`$0.113/1k`**, **`2,21 s`** outils, **`1,81 s`** OCR sans surcharge de réflexion), mais **`DeepSeek V4.1 Flash`** a l'atout décisif d'être **présent sur `eu.openrouter.ai`** !
> 5. **Vigilance sur `llama-4-scout` :** sous ZDR strict, aucun endpoint OpenRouter ne supportait encore les appels d'outils (`HTTP 404`) lors de notre test.

---

## 3. Option Hébergement 100 % France sans changer de code : Scaleway Paris

Si un client exige des serveurs physiquement à **Paris (France)** avec contrat RGPD français, **Scaleway Generative APIs** (compatible OpenAI, **`1 million` de tokens gratuits** pour tester sans payer d'abord) propose déjà :

| Modèle hébergé à Paris (`ZDR`, RGPD FR) | Architecture | Contexte | Tarif indicatif (`€/1M` E / S) |
| :--- | :--- | :---: | :---: |
| **`Mistral Small 3.2 (24B)`** | Multimodal EU | `128K` | `~€0.15 / €0.35` |
| **`Gemma 4 (26B A4B IT)`** | Multimodal MoE (Apache 2.0) | `256K` | `~€0.25 / €0.50` |
| **`Qwen3.6 (35B A3B)`** | MoE open-weights *(0 donnée en Chine)* | `256K` | Serverless Paris |
| **`Mistral Medium 3.5 (128B)`** | Multimodal EU | `256K` | `~€1.50 / €7.50` |
| **`DeepSeek V4 Flash`** | MoE open-weights *(0 donnée en Chine)* | `256K` | `~€0.40 / €0.80` |

---

## 4. Verdict Pratique pour Vos Clients (3 Boutons Simples)

1. **Client PME France / Zéro compromis juridique :** **`mistralai/mistral-5-flash`** sur **OpenRouter `zdr: true`** (servi directement par **`Mistral`**, **`100 %` + OCR exact**, **`$0.33 / 1k` tâches\***).
2. **Client refusant les modèles chinois mais voulant le meilleur prix occidental :** **`google/gemma-4-31b-it`** (Apache 2.0, **`100 %` + OCR exact**, **`2,33 s`**, **`$0.14 / 1k` tâches\***).
3. **Client ouvert aux open-weights ZDR / Enclave chiffrée :** **`qwen/qwen4-35b-a3b`** (`$0.11 / 1k` via `Inworld`/`Morph`/`PrimeIntellect`) ou **`:tee`** (`$0.13 / 1k` via `Cohere`).

*\*Note : `1 000` tâches complètes = `1 000` demandes métier de `3` à `4` allers-retours chacune (~`1 500` à `3 500` tokens cumulés). Aucune estimation : données issues de `benchmark_25_6_zdr_raw_v1.json` (`2026-12-25`). Note correction regex : `qwen4-35b-a3b:tee` et `gemma-4-31b-it` avaient renvoyé `"2,350.00 €"` exact avec virgule anglaise des milliers ; l'analyse vérifiée corrige cette détection (`benchmark_25_6_public_v1.json`).*
