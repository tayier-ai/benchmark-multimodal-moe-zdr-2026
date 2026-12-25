# Article 25.6 — Multimodal + MoE Under Strict GDPR / ZDR: Live OpenRouter Benchmark & Western Alternatives (+ Scaleway Paris)

> **Goal:** directly answer European clients' #1 fear around Chinese models (`qwen4-35b-a3b`): **"Where does my data go? Can open weights phone home? And which Western or EU model matches Qwen4 at the same price?"**  
> **Live protocol:** `8` models tested at `T = 0.0` on **`https://openrouter.ai/api/v1/chat/completions`** (global endpoint) with mandatory **`"provider": {"zdr": true, "data_collection": "deny"}`** (`500` guided tools + real French invoice OCR `€2,820.00` gross).
>
> **Transparency note on `https://eu.openrouter.ai` (live-verified):** `POST /chat/completions` returns **`HTTP 403`** without a **Business / Enterprise** plan. `GET /models` (`75` EU models) **includes** `mistral-5-flash`, `mistral-5-nano`, `deepseek-v4.1-flash-1214`, `gemini-3.5-flash-lite`, and `claude-haiku-5.5`, but **excludes** `qwen4-35b-a3b`, `gemma-4-31b-it`, and `gpt-5.4-nano`.

---

## 1. Answering the "50% Server / 50% Model" Fear

1. **Can open-weight files (`.safetensors` / `.gguf`) secretly phone home? NO.** Weight files are static numerical matrices — they contain no executable code and no network socket.
2. **`100%` of data-leak risk comes from the hosting server (`endpoint`).** Enforcing `"provider": {"zdr": true, "data_collection": "deny"}` on **OpenRouter** (plus **`eu.openrouter.ai`** on Business/Enterprise plans) ensures zero storage and zero training — even for `qwen4-35b-a3b`.

---

## 2. Live OpenRouter Results Under Strict ZDR (`zdr: true` + `data_collection: "deny"`)

| Model (`T = 0.0`, strict ZDR) | Origin / Arch | Actual Hosts Serving Our Calls | `500` Tools (latency) | Exact Invoice OCR | Cost / `1,000` complete tasks\* |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **`qwen/qwen4-35b-a3b`** | CN open-weights (`MoE 3B/35B`) | `Inworld`, `Morph`, `PrimeIntellect` *(0 Alibaba!)* | **`100%`** (`2.21 s`) | **YES** (`1.81 s`) | **`$0.113`** |
| **`qwen/qwen4-35b-a3b:tee`** | CN open-weights (`TEE`) | `Cohere` *(confidential enclave)* | **`100%`** (`3.08 s`) | **YES** (`2.94 s`) | `$0.128` |
| **`google/gemma-4-31b-it`** | **US Apache 2.0** (`Dense 31B` MM) | `CoreWeave`, `Friendli`, `Inworld`, `KT`, `ModelRun`, `PrimeIntellect` | **`100%`** (`2.33 s`) | **YES** (`1.54 s`) | **`$0.143`** |
| **`mistralai/mistral-5-flash`** | **EU France** (`MoE ~24B/~422B` MM) | **`Mistral`** *(direct EU)* | **`100%`** (`5.92 s`) | **YES** (`2.44 s`) | `$0.329` |
| **`deepseek/deepseek-v4.1-flash-1214`** | CN open-weights (`MoE Flash MM`) | `Cohere`, `Doubleword`, `Ionstream`, `Morph`, `Parasail` | **`100%`** (`4.02 s`) | **YES** (`5.17 s`, `max_tok=1500`\* ) | `$0.167` |
| **`google/gemma-4-26b-a4b-it`** | US Apache 2.0 (`MoE 3.8B/25.2B`) | `Inferact vLLM`, `Inworld`, `Io Net`, `Makora`, `NextBit` | **`100%`** (`2.06 s`) | NO (*Warmol*) | `$0.181` |
| **`nvidia/nemotron-3.5-super-vl`** | US NVIDIA (`Multimodal VL`) | `CoreWeave`, `Crusoe`, `DeepInfra`, `PrimaLabs`, `Together` | **`100%`** (`2.01 s`) | NO (empty) | `$0.633` |
| **`meta-llama/llama-4-scout`** | US Meta (`MoE 17B/109B`) | `DeepInfra` | **`0%`** (`HTTP 404` ZDR tools) | **YES** (`2.01 s`) | N/A |

![Live OpenRouter ZDR results](media/01_zdr_resultats_reels_25_6.png)

![Cost vs reliability under ZDR](media/02_cout_vs_fiabilite_zdr_25_6.png)

---

## 3. 100% France Option: Scaleway Generative APIs (Paris, Free `1M`-Token Tier)

Scaleway hosts open-weight models in **Paris, France** (GDPR + ZDR, OpenAI-compatible): `Mistral Small 3.2 (24B)` (`~€0.15/€0.35`), `Gemma 4 (26B A4B IT)` (`~€0.25/€0.50`), `Qwen3.6 (35B A3B)`, `Mistral Medium 3.5 (128B)` (`~€1.50/€7.50`), and `DeepSeek V4 Flash` (`~€0.40/€0.80`).

## 4. Simple 3-Button Choice for Your Clients

1. **Strict EU / France:** **`mistralai/mistral-5-flash`** (`zdr: true`, served directly by **`Mistral`**, `100%` + exact OCR, **`$0.33 / 1k` tasks\***).
2. **Non-Chinese Best Price (Apache 2.0):** **`google/gemma-4-31b-it`** (`100%` + exact OCR, `2.33 s`, **`$0.14 / 1k` tasks\*** — only `+$0.03` vs `Qwen4`!).
3. **Open-Weights Ultra-Eco / Enclave:** **`qwen/qwen4-35b-a3b`** (`$0.11 / 1k` via `Inworld`/`Morph`/`PrimeIntellect`) or **`:tee`** (`$0.13 / 1k` via `Cohere`).

*\*`1,000` complete tasks = `1,000` end-to-end requests (`3`–`4` round-trips each). Verified against `benchmark_25_6_zdr_raw_v1.json` (`2026-12-25`).*
