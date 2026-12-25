# Benchmark Multimodal & MoE Under Strict GDPR / ZDR (2026)

![Cover — Expert Team vs Monolith](25_5-multimodal-moe-architecture/media/00_cover_25_5_infographie_en_v2.png)

> **4 independent, reproducible field benchmarks** measuring **small & budget Multimodal / MoE LLMs** on **500 business tools**, **real French invoice OCR**, **multi-image math**, **native audio**, and **strict Zero Data Retention (ZDR) / GDPR routing** — **zero fabricated numbers**, **zero proprietary source code**.

---

## Series Index (Bilingual FR / EN)

| Episode | Topic | Français | English | Key Finding |
| :--- | :--- | :---: | :---: | :--- |
| **`25.3`** | Gemma 3 & 4 vs References (Tools, OCR, Multi-Image, Audio) | [Article FR](25_3-gemma-multimodal/article_25_3_fr_v1.md) | [Article EN](25_3-gemma-multimodal/article_25_3_en_v1.md) | `qwen4-35b-a3b` `$0.13/1k`, `gemma-4-31b-it` `$0.43/1k`, `gemini-3.5-flash-lite` only `5/5` (native audio) |
| **`25.4`** | Why a Smaller LLM Is Sometimes Slower (Dense vs MoE & Verbosity) | [Article FR](25_4-why-smaller-slower/article_25_4_fr_v1.md) | [Article EN](25_4-why-smaller-slower/article_25_4_en_v1.md) | `mistral-5-nano` writes `918` out tokens (`7.55 s`) vs `gemma-4-31b-it` `156` (`2.85 s`); `~31B–35B` OCR floor |
| **`25.5 v2`** | Inside Modern AI Brains: Multimodal vs Dense/MoE & Enterprise Balance | [Article FR v2](25_5-multimodal-moe-architecture/article_25_5_fr_v2.md) | [Article EN v2](25_5-multimodal-moe-architecture/article_25_5_en_v2.md) | 2-axis matrix (`Multimodal` × `Dense/MoE`), `GPT-5.4 Nano`, `Claude Haiku 5.5`, 2 HD infographics |
| **`25.6`** | Multimodal + MoE Under Strict ZDR/GDPR (`OpenRouter` & EU Alternatives) | [Article FR](25_6-zdr-gdpr-alternatives/article_25_6_fr_v1.md) | [Article EN](25_6-zdr-gdpr-alternatives/article_25_6_en_v1.md) | 4 models hit `100%` tools + exact OCR under ZDR (`qwen4` `$0.113`, `qwen4:tee` `$0.128`, `gemma-4-31b` `$0.143`, `mistral-5-flash` EU `$0.329`) |

---

## Verified Raw Data (JSON)

- [25_4/data/benchmark_25_4_public_v1.json](25_4-why-smaller-slower/data/benchmark_25_4_public_v1.json)
- [25_5/data/benchmark_25_5_public_v1.json](25_5-multimodal-moe-architecture/data/benchmark_25_5_public_v1.json)
- [25_6/data/benchmark_25_6_public_v1.json](25_6-zdr-gdpr-alternatives/data/benchmark_25_6_public_v1.json)

## License & Transparency

All benchmark data in this repository is published for educational and reproducible comparison under **MIT License** (data & articles only). All invoice test samples use **100% fictional company data**.
