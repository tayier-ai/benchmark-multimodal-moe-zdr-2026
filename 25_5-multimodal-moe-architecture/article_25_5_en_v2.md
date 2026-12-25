# Inside Modern AI Brains: Why a "Team of Specialists" Beats a Single Monolith (Real Benchmarks: Google vs. Qwen vs. OpenAI vs. Claude vs. Mistral)

> **Version:** `v2` *(enriches `article_25_5_en_v1.md`, preserved intact: plain-English glossary, **Multimodal ≠ MoE/Dense** clarification, **`1,000` tasks ➔ token** conversion, **GPT-5.4 Nano** & **Claude Haiku 5.5**, **2 new infographics**, and the **Balanced Enterprise Strategy**).*

![Infographic Cover — Expert Team vs Monolith](media/00_cover_25_5_infographie_en_v2.png)

> ### Plain-English Takeaway
> Early AI models fired 100% of their weights just to say "hello". Today's most cost-effective models combine **two independent ideas**:
> - **Multimodal (the "senses"):** separate input doors (Text, Vision, Audio) stay off unless you send that media type.
> - **MoE — *Mixture of Experts* (the "engine"):** a router wakes up only **3B–4B active parameters** out of `35B` total (`qwen4-35b-a3b`).
> - **Measured result:** **`$0.13` per `1,000` complete tasks\***, `100%` on `500` business tools, and **`1,232 ms`** exact French invoice OCR.

---

## 0. Plain-English Glossary (30-Second Read)

| Term | One-sentence explanation |
| :--- | :--- |
| **Multimodal** | What the AI can **accept as input**: text + images (and sometimes audio/video) via dedicated encoders. |
| **Dense model** | Fires **100% of its weights** for every word (`e.g. Gemma 4 31B`). Strong and simple, heavier compute per word. |
| **MoE** (*Mixture of Experts*) | A **router** wakes up only a small slice of specialists per word (`e.g. Qwen4 35B-A3B` = `3B` active out of `35B`). |
| **Total vs. active params** | *Total* = memory size (accuracy floor). *Active* = compute fired per token (speed & cost). |
| **Token** | A word piece (`1,000` tokens ≈ `750` words). Cloud APIs quote prices per **`1 million` tokens**. |
| **Round-trip (injection)** | One full exchange "your app sends request ➔ AI picks a tool or answers." One task averages **`3`–`4` round-trips**. |
| **`1,000` complete tasks\*** | `1,000` end-to-end business requests (`1,561`–`5,213` cumulative tokens each) ≈ **1–3 months of SMB usage**. *(Exact formula in Section 5\*).* |
| **Closed architecture** | Providers (**OpenAI, Anthropic, Mistral, Google Gemini**) do not disclose exact internal layers (Dense vs. MoE). We mark it *undisclosed* rather than guessing. |

---

## 1. Key Clarification: `Multimodal` and `MoE / Dense` Are TWO Independent Axes

**`MoE` is not the opposite of `Multimodal`**, and **`Gemma 4 31B` IS indeed Multimodal**:
- **Axis 1 (Senses / Inputs):** *Text-only* vs. *Multimodal* (Text + Image [+ Audio/Video]).
- **Axis 2 (Internal Engine):** *Dense* (`100%` active) vs. *MoE* (`3B–4B` active per token) vs. *Closed* (undisclosed).

Inside the **Gemma 4** family itself:
- **`google/gemma-4-31b-it`** = **Multimodal (`Text + Image`, 256K) + Dense (`31B` active)**.
- **`google/gemma-4-26b-a4b-it`** = **Multimodal (`Text + Image`, 256K) + MoE (`~3.8B` active / `25.2B` total)**.
- *(Note: Gemma 4 also includes compact `E2B`, `E4B`, and **`12B` native-audio variants**, worth testing next as local/audio options.)*

![2-axis matrix: Multimodal vs Dense vs MoE](media/04_matrice_2_axes_multimodal_vs_moe_25_5.png)

![2-level architecture: pure vs mixed input](media/01_archi_2_niveaux_pur_vs_mixte_25_5.png)

---

## 2. Real Benchmark Across 5 Major Families (`Qwen`, `Google`, `OpenAI`, `Claude`, `Mistral`)

| Model (`T = 0.0`) | Modalities & Engine | Active / Total | `500` Tools | Round-Trips | Avg Tokens In / Out | Tool Latency | Exact OCR | Cost / `1,000` tasks\* | List Rate (`$/1M` In / Out) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`qwen/qwen4-35b-a3b`** | Multimodal + MoE | **`3B`** / `35B` | **`100.0%`** | `3.50` | `2,812` / `473` | `4.04 s` | **YES** (`1,232 ms`) | **`$0.13`** | `$0.02–0.06` / `$0.15–0.36` |
| **`google/gemma-4-31b-it`** | Multimodal + Dense | `31B` / `31B` | **`100.0%`** | `3.25` | `1,848` / **`156`** | **`2.85 s`** | **YES** (`1,682 ms`) | `$0.43` | `$0.20` / `$0.40` |
| **`google/gemini-3.5-flash-lite`** | Multimodal (Closed, Audio) | Undisclosed | **`100.0%`** | `3.25` | **`1,381`** / `180` | `4.39 s` | **YES** (`795 ms`) | `$0.86` | `$0.30` / `$2.50` |
| **`openai/gpt-5.4-nano`** | Multimodal (Closed) | Undisclosed | **`100.0%`** | `3.25` | `1,591` / `184` | `4.39 s` | Not tested here | `$0.55` | `$0.20` / `$1.25` |
| **`anthropic/claude-haiku-5.5`** | Multimodal (Closed) | Undisclosed | **`100.0%`** | `3.50` | `4,557` / `656` | `6.58 s` | Not tested here | `$0.78` | `$0.10` / `$0.50` |
| **`mistralai/mistral-5-nano`** | Compact `[EU GDPR]` (Closed) | Undisclosed | **`100.0%`** | `4.00` | `2,926` / **`918`** | `7.55 s` | NO (format) | `$0.23` | `$0.042` / `$0.12` |
| **`google/gemma-4-26b-a4b-it`** | Multimodal + MoE | `3.8B` / `25.2B` | `75.0%` | `3.25` | `1,906` / `166` | `2.74 s` | NO (*Vallmont*) | `$0.15` | `$0.064` / `$0.191` |
| **`google/gemma-3-27b-it`** | Multimodal + Dense | `27B` / `27B` | `75.0%` | `2.75` | `2,503` / `116` | `5.26 s` | **YES** (`2,224 ms`) | `$0.22` | `$0.08` / `$0.16` |
| **`google/gemma-3-12b-it`** | Multimodal + Dense | `12B` / `12B` | `50.0%` | `2.75` | `2,108` / **`104`** | `2.82 s` | NO (*Armor*) | `$0.12` | `$0.05` / `$0.15` |

![Comparison of the 3 tech schools](media/02_comparatif_ecoles_google_qwen_mistral_25_5.png)

---

## 3. The Balanced Enterprise Zone: Neither "Too Cheap & Fragile" Nor "Overpriced Flagships"

- **Extreme 1 — Too small / free (`gemma-3-12b`, `gemma-4-26b-a4b`):** cheap on paper (`$0.12–$0.15/1k`), yet `50–75%` on tools and typos on French proper nouns (*"Armor"*, *"Vallmont"*). Human cleanup destroys the savings.
- **Extreme 2 — Overpriced flagships (`gemini-3.7-flash` ~8× pricier, `gpt-5.4-mini` ~3.5× pricier):** waste on 90% of routine SMB workflows already solved at `100%`.
- **The Sweet Spot:** one modern multimodal model (`>= 31B–35B` or certified `100%` compact) avoids chaining fragile pipeline fragments while costing **pennies per `1,000` complete tasks\***.

![Balanced Enterprise Zone vs two extremes](media/05_equilibre_entreprise_vs_extremes_25_5.png)

![Future expert size vs quality trade-off](media/03_compromis_futur_taille_expert_vs_qualite_25_5.png)

---

## 4. What If Your Clients Refuse Chinese Models? (Western Alternatives & GDPR)

1. **Separate "who trained the weights" from "where your data goes":**
   - `qwen4-35b-a3b` is **open-weight**: hosted on EU servers (**Scaleway**, **OVHcloud AI Endpoints**, or your own VPS), **zero bytes leave Europe**.
   - On **OpenRouter**, enforce `"provider": {"zdr": true, "data_collection": "deny"}` (*Zero Data Retention*) and, on Business/Enterprise plans, target **`eu.openrouter.ai`** for EU/EEA/Swiss residency.
2. **Swap `Qwen4` for a non-Chinese model in the exact same Balanced Zone (only `+$0.10` to `+$0.42` per `1,000` tasks\*):**
   - 🇪🇺 **100% European (`[EU GDPR]`):** **`mistral-5-nano`** (`$0.23/1k*`, `100%` text tools) and **`mistral-5-flash`** (*European multimodal MoE*, ~`422B` total / `~24B` active).
   - 🌐 **Western Open-Weights (Apache 2.0):** **`google/gemma-4-31b-it`** (`$0.43/1k*`, **`100%`** tools + exact OCR, **`2.85 s`** — just `+$0.30` more than `Qwen4` per `1,000` complete tasks\*). *(Also worth testing next: **`Meta Llama 4`** and **`NVIDIA Nemotron`**.)*
   - 🛡️ **US APIs with `zdr: true`:** **`openai/gpt-5.4-nano`** (`$0.55/1k*`, `100%`), **`anthropic/claude-haiku-5.5`** (`$0.78/1k*`, `100%`), or **`google/gemini-3.5-flash-lite`** (`$0.86/1k*`, `5/5` native audio).

---

## 5. Verdict & Methodology (\* Converting `1,000` Complete Tasks to Tokens)

1. 💰 **Best Budget All-Rounder (excl. audio):** `qwen/qwen4-35b-a3b` (`$0.13/1k*`, `3B` active / `35B` MoE Multimodal).
2. 🎙️ **Best 5-in-1 (native audio included):** `google/gemini-3.5-flash-lite` (`$0.86/1k*`, `795 ms` OCR).
3. ⚡ **Best Concise Open-Weights:** `google/gemma-4-31b-it` (Multimodal + Dense `31B`, `2.85 s`, `156` out tokens).
4. 🛠️ **Cloud Specialists:** `openai/gpt-5.4-nano` (`100%`, `$0.55/1k*`) & `anthropic/claude-haiku-5.5` (`100%`, `$0.78/1k*`).
5. 🇪🇺 **EU GDPR Option:** `mistralai/mistral-5-nano` (`100%` text tools, `$0.23/1k*`).

**\*Exact formula:** `(Avg_In_Tokens × Price_In_1M + Avg_Out_Tokens × Price_Out_1M) / 1,000`. Example on the measured low-cost OpenRouter route for `qwen/qwen4-35b-a3b` (`$0.02 / $0.15` per 1M): `(2,812 × 0.02 + 473 × 0.15) / 1,000 = $0.127 ≈ $0.13` per `1,000` complete tasks (~3–4 round-trips each).
