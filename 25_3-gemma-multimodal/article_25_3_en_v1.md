# Article 25.3 — Which Cheap Small Model Can Do Everything? (Gemma 3 & 4 vs. References: Tools, Vision/OCR, Multi-Image & Audio)

![Article 25.3 Cover](media/00_cover_25_3_1000x420_en_v1.png)

> ### Plain-English Summary for Business Leaders
> **In our tables, the prices (`$0.13`, `$0.43`, `$0.86`) are for `1,000` complete business tasks (1 to 3 months of real SMB usage) — NOT `1,000` words or `1 million` tokens.**
> - 🥇 **Best budget open-weights all-rounder (without audio):** **`qwen/qwen4-35b-a3b`** (`$0.13` per `1,000` complete tasks, `100%` on 500 tools & exact invoice OCR).
> - 🥈 **Best Gemma model:** **`google/gemma-4-31b-it`** (`$0.43` per `1,000` complete tasks, `100%` on 500 tools & exact invoice OCR).
> - 🎙️ **Only true 5-in-1 (native audio included):** **`google/gemini-3.5-flash-lite`** (`$0.86` per `1,000` complete tasks, `100%` everywhere).

---

## What Does "`1,000` Complete Tasks" Mean (and How We Tested)?

AI providers quote prices per **`1 million` tokens** (~750,000 words), which is hard to translate into a monthly software budget. We measured the **actual cost per `1,000` complete multi-step tasks**:
- **1 complete task = 1 full business request end-to-end** (`~3` to `4` round-trips, `~2,000` to `3,800` cumulative tokens — roughly 3 to 5 pages of text).
- **`1,000` complete tasks** equals roughly **1 to 3 months of daily SMB usage**.

**3 concrete examples ("What we showed the AI ➔ What it answered"):**
1. **Driving `500` business buttons:** *"Scan blocked cash (`€2,850`) then send a mobile approval card."* ➔ Must pick the right buttons out of 500, chain outputs, and refuse traps (like chasing an already-paid invoice).
2. **Reading a real invoice photo (OCR):** we sent a real invoice PNG (*Atelier Horizon Métal SAS* ➔ *Boulangerie & Terrasse Valmont SARL*, `€2,350.00` net, `€470.00` VAT, `€2,820.00` gross).
   - `qwen4-35b`, `gemma-4-31b`, `gemma-3-27b`, and `gemini-3.5-flash-lite` extracted **every field with zero errors**.
   - `gemma-3-12b` misread *"Atelier"* as *"Armor"*, and `gemma-4-26b` misread *"Valmont"* as *"Vallmont"* (unacceptable for automated accounting).

![Real invoice sent to the 7 models](media/03_entree_facture_pme_ocr_25_3.png)

3. **2-page math + native audio:**
   - *2 scanned pages (`€1,200 + €450`):* **`7/7` models** answered `€1,650`.
   - *Direct audio clip:* **only `gemini-3.5-flash-lite`** handles native audio; the other 6 need a separate speech-to-text tool.

![2 scanned pages sent to the 7 models](media/04_entree_multi_images_2pages_25_3.png)

---

## Full Scoreboard (`7` Models × `5` Capabilities)

| Model (`T = 0.0`, `0` dangerous errors) | Step-by-Step (`500` tools `FUSED`) | Grouped Script | Real Invoice OCR | Multi-Image (`2` pages) | Native Audio | Official Rate (`$/1M` in/out) | Actual Cost / `1,000` complete tasks |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemini-3.5-flash-lite`** | **`100.0%`** | **`100.0%`** | **YES** (`795 ms`) | **YES** (`681 ms`) | **YES** | `$0.30` / `$2.50` | `$0.86` (`1,561` tok/task) |
| **`qwen/qwen4-35b-a3b`** | **`100.0%`** | `75.0%` | **YES** (`1,232 ms`) | **YES** (`774 ms`) | NO | `$0.02` / `$0.15` | **`$0.13`** (`3,284` tok/task) |
| **`google/gemma-4-31b-it`** | **`100.0%`** | `75.0%` | **YES** (`1,682 ms`) | **YES** (`404 ms`) | NO | `$0.20` / `$0.40` | `$0.43` (`2,004` tok/task) |
| **`google/gemma-3-27b-it`** | `75.0%` | `50.0%` | **YES** (`2,224 ms`) | **YES** (`716 ms`) | NO | `$0.08` / `$0.16` | `$0.22` (`2,619` tok/task) |
| **`google/gemma-4-26b-a4b-it`** | `75.0%` | `75.0%` | NO (*Vallmont*) | **YES** (`336 ms`) | NO | `$0.064` / `$0.191` | `$0.15` (`2,072` tok/task) |
| **`mistralai/mistral-5-nano` `[EU GDPR]`** | **`100.0%`** | `50.0%` | NO (format) | **YES** (`778 ms`) | NO | `$0.042` / `$0.12` | `$0.23` (`3,844` tok/task) |
| **`google/gemma-3-12b-it`** | `50.0%` | `75.0%` | NO (*Armor*) | **YES** (`360 ms`) | NO | `$0.05` / `$0.15` | `$0.12` (`2,213` tok/task) |

![Polyvalence Matrix 7 Models](media/01_matrice_polyvalence_7_modeles_25_3.png)

![Cost vs Polyvalence](media/02_cout_vs_polyvalence_gemma_vs_refs_25_3.png)

---

## Why Is a Smaller Model Sometimes Slower — and Why Is `~31B–35B` the Real Reliability Threshold?

At first glance, it sounds backwards: a smaller model has fewer weights, so it should respond faster. In real tests, we saw the opposite (`mistral-5-nano` took **`7.55 s`** per tool task on average, versus **`4.04 s`** for `qwen4-35b-a3b`). Four simple reasons explain this:

1. **It writes far more unnecessary text (verbosity):** `mistral-5-nano` generated an average of **`918` output tokens** across `4.0` round-trips per task, whereas `gemma-4-31b-it` wrote only **`156`** (`3.25` round-trips) and `qwen4-35b-a3b` wrote **`473`** (`3.5` round-trips). Since an LLM generates tokens one by one, writing `6×` more output makes it slower overall.
2. **A modern "35B" or "26B" model does not fire all 35B weights on every word:** *Mixture-of-Experts* (MoE) architectures only activate a small slice per token (`qwen4-35b-a3b` activates **`3B` active parameters**, `gemma-4-26b-a4b` activates **`4B` active**). Per token, they do less math than an older dense `12B` or `27B` model that activates 100% of its weights.
3. **Cloud routing favors newer flagship endpoints:** on API providers, newer releases (`gemini-3.5-flash-lite`, `gemma-4`, `qwen4`) often run on faster, less congested hardware queues than older small models.
4. **Why `~31B–35B` is the reliability floor:** below `~30B` total capacity, models struggle to combine exact French proper-noun OCR (*"Atelier"* misread as *"Armor"* on `gemma-3-12b`, *"Valmont"* as *"Vallmont"* on `gemma-4-26b`) with multi-step selection across `500` tools. Starting at **`31B` dense (`gemma-4-31b-it`) or `35B` MoE (`qwen4-35b-a3b`)**, accuracy hits **`100%`** on both.

---

## Conclusion: Who Is the Winner?

There is no single magic model — there is **a clear winner per business goal**:

1. 🥇 **Best Price + All-Rounder (excluding audio): `qwen/qwen4-35b-a3b` (`$0.13` / `1,000` complete tasks)**
   - Hits **100%** on `500` tools and **100%** on exact invoice OCR for **under $0.15 per 1,000 complete tasks**.
2. 🥈 **Best Gemma open-weights: `google/gemma-4-31b-it` (`$0.43` / `1,000` complete tasks)**
   - The only Gemma 3/4 model hitting **100%** on tools **and** **100%** on exact invoice OCR with zero typos.
3. 🎙️ **Only True 5-in-1 Winner (native audio included): `google/gemini-3.5-flash-lite` (`$0.86` / `1,000` complete tasks)**
   - The only candidate passing **all 5/5 modalities** out of the box.
4. 🇪🇺 **European Sovereignty Option (`[EU GDPR]`): `mistralai/mistral-5-nano` (`$0.23` / `1,000` complete tasks)**
   - Strong at **`100%`** on `500` text tools, but should not be used alone for strict accounting OCR or audio.
