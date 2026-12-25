# Article 25.4 — Why Is a Smaller LLM Sometimes Slower (and Less Reliable) Than a Larger One?

![Article 25.4 Cover](media/00_cover_25_4_1000x420_en_v1.png)

> ### Plain-English Takeaway: Why a `3×` Larger Model Can Reply `2×` Faster
> On paper, a smaller model has fewer weights, so it should respond faster. In real production tests (`7` models measured across `500` business tools and real French invoice OCR), we observed **the exact opposite**:
> - **`mistral-5-nano`** averages **`7.55 seconds`** per task, while **`qwen4-35b-a3b`** (`35B`) takes **`4.04 seconds`** and **`gemma-4-31b-it`** (`31B`) takes **`2.85 seconds`**.
> - On real invoice OCR, **`qwen4-35b-a3b`** finishes in **`1,232 ms`** with zero typos — faster than **`gemma-3-12b-it`** (`1,348 ms`, typo) and **`gemma-3-27b-it`** (`2,224 ms`).
>
> **The golden rule:** speed is **not** driven by the label size (`12B` vs `35B`) — it is driven by **how many weights fire per word** (**Dense vs MoE**) and **how much unnecessary text the model writes** (output verbosity).

---

## 1. Architecture: Dense vs. MoE (Active Parameters Per Token)

A common question is: *"Do smaller models activate more neurons per word than larger ones?"*

**Yes, very often — here is why:**
- **A "Dense" model (`gemma-3-12b`, `gemma-3-27b`, `gemma-4-31b`)** works like a **generalist firing 100% of its brain for every single word**. A `27B` Dense model runs all `27 billion` parameters per token.
- **A "MoE" (*Mixture of Experts*, such as `qwen4-35b-a3b` or `gemma-4-26b-a4b`)** works like a **team of 35 specialists where only 3 or 4 work on each word**:
  - `qwen4-35b-a3b` has **`35B` total**, but only **`3B` active parameters per token**.
  - `gemma-4-26b-a4b` has **`26B` total**, but only **`4B` active parameters per token**.

Measured result on real invoice OCR:
- `gemma-4-26b-a4b` (`4B` active) finishes in **`942 ms`**.
- `qwen4-35b-a3b` (`3B` active) finishes in **`1,232 ms`** with zero errors.
- Meanwhile, `gemma-3-12b` (`12B` active) takes **`1,348 ms`** and `gemma-3-27b` (`27B` active) takes **`2,224 ms`**.

**Takeaway #1:** per token, a `35B MoE` (`3B` active) performs **`4×` less compute** than a `12B Dense` (`12B` active) and **`9×` less** than a `27B Dense` (`27B` active).

![Dense vs MoE active parameters and speed](media/01_dense_vs_moe_actifs_vs_vitesse_25_4.png)

---

## 2. Behavior: Output Verbosity and Extra Round-Trips

An LLM generates tokens sequentially, one by one. A "small" model that writes 6× more text will almost always lose on wall-clock latency.

In our `500`-tool guided benchmark:
- **`mistral-5-nano`** writes **`918` output tokens** across **`4.0` round-trips** per task ➔ **`7.55 seconds`** total.
- **`qwen4-35b-a3b`** writes **`473` output tokens** across **`3.5` round-trips** ➔ **`4.04 seconds`**.
- **`gemma-4-31b-it`** stays concise with **`156` output tokens** across **`3.25` round-trips** ➔ **`2.85 seconds`**.

*(Cloud hardware routing also plays a role: flagship releases like `gemma-4` or `gemini-3.5-flash-lite` often run on faster, less congested accelerator queues.)*

![Output verbosity vs real latency](media/02_bavardage_tokens_vs_latence_25_4.png)

---

## 3. The `~31B–35B` Reliability Floor: Total Memory vs. Active Compute

If `3B` or `4B` active parameters are fast, why not use a tiny `4B` or `12B` model everywhere?

Because **speed** follows **active parameters**, while **memory and precision** follow **total capacity**:
- **Below `~30B` total parameters**, models struggle to pass both strict tests at once:
  1. Reading a real French invoice with zero proper-noun typos (`gemma-3-12b` misread *"Atelier"* as *"Armor"*; `gemma-4-26b` misread *"Valmont"* as *"Vallmont"*).
  2. Multi-step orchestration across `500` tools (`gemma-3-12b` drops to `50%`, `gemma-4-26b` and `gemma-3-27b` to `75%`).
- **Starting at `31B` Dense (`gemma-4-31b-it`) or `35B` MoE (`qwen4-35b-a3b`)**, total capacity crosses the threshold: **`100%` on 500 tools AND `100%` exact invoice OCR**.

![31B-35B reliability floor](media/03_seuil_31b_35b_precision_vs_taille_25_4.png)

---

## 4. Complete Verified Measurements (`0` Estimated Numbers)

| Model (`T = 0.0`) | Architecture | Total / Active Params | Tools (`500`, guided) | Avg Round-Trips | Output Tokens | Tool Task Latency | Exact Invoice OCR | OCR Latency | Cost / `1,000` tasks |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemma-4-31b-it`** | Dense | `31B` / `31B` | **`100.0%`** | `3.25` | `156` | `2.85 s` | **YES** | `1,682 ms` | `$0.43` |
| **`qwen/qwen4-35b-a3b`** | MoE | `35B` / **`3B`** | **`100.0%`** | `3.50` | `473` | `4.04 s` | **YES** | `1,232 ms` | **`$0.13`** |
| **`google/gemini-3.5-flash-lite`** | Cloud opt. | N/A | **`100.0%`** | `3.25` | `180` | `4.39 s` | **YES** | **`795 ms`** | `$0.86` |
| **`google/gemma-4-26b-a4b-it`** | MoE | `26B` / `4B` | `75.0%` | `3.25` | `166` | **`2.74 s`** | NO (*Vallmont*) | `942 ms` | `$0.15` |
| **`google/gemma-3-27b-it`** | Dense | `27B` / `27B` | `75.0%` | `2.75` | `116` | `5.26 s` | **YES** | `2,224 ms` | `$0.22` |
| **`google/gemma-3-12b-it`** | Dense | `12B` / `12B` | `50.0%` | `2.75` | **`104`** | `2.82 s` | NO (*Armor*) | `1,348 ms` | `$0.12` |
| **`mistralai/mistral-5-nano`** | Compact | N/A | **`100.0%`** | **`4.00`** | **`918`** | **`7.55 s`** | NO (format) | `1,943 ms` | `$0.23` |

---

## 5. Practical Takeaway for Leaders & Architects

1. **Never pick an AI model solely by its "small / nano / 12B" label.** A `35B` MoE (`3B` active) like `qwen4-35b-a3b` is simultaneously **faster on OCR**, **more accurate (`100%`)**, and **cheaper (`$0.13` / `1,000` tasks)** than a `12B` or `nano`.
2. **Watch output verbosity (`output tokens`):** a concise model writing `156` tokens (`gemma-4-31b-it`) finishes `2.6×` faster than a compact model writing `918` tokens (`mistral-5-nano`).
3. **Keep the `~31B–35B` floor in mind** whenever your workflow combines strict accounting OCR with multi-step tool orchestration.
