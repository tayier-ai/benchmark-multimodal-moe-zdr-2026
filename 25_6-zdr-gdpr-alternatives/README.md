# Benchmark 25.6 — Multimodal + MoE sous RGPD / ZDR Strict (OpenRouter `zdr: true` & Alternatives Occidentales / Scaleway Paris)

- 🇫🇷 **[Lire l'article complet (Français)](article_25_6_fr_v1.md)**
- 🇬🇧 **[Read the full article (English)](article_25_6_en_v1.md)**
- 📊 **[Données brutes vérifiées (JSON)](data/benchmark_25_6_public_v1.json)**

## Résultat clé (`provider: {"zdr": true, "data_collection": "deny"}`)

**5 modèles atteignent `100 %` sur `500` outils ET `100 %` OCR facture FR exact sous ZDR strict :**
- **`qwen/qwen4-35b-a3b`** (`$0.113 / 1k` — servi par `Inworld`, `Morph`, `PrimeIntellect`, **0 appel vers Alibaba**)
- **`qwen/qwen4-35b-a3b:tee`** (`$0.128 / 1k` — enclave matérielle confidentielle `Cohere`)
- **`google/gemma-4-31b-it`** (**`$0.143 / 1k`** — Apache 2.0 occidental, **`2,33 s`** outils, **`1,54 s`** OCR)
- **`deepseek/deepseek-v4.1-flash-1214`** (`$0.167 / 1k` — **MoE Multimodal**, **`OCR=OUI`** avec `max_tokens=1500` via `Cohere`, **présent sur `eu.openrouter.ai`**)
- **`mistralai/mistral-5-flash`** (`$0.329 / 1k` — **MoE multimodal européen**, servi directement par **`Mistral`** France/UE)
