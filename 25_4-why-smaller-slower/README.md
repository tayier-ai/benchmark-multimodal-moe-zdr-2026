# Benchmark 25.4 — Pourquoi un petit modèle d'IA est parfois plus lent (et moins fiable) qu'un plus grand ?
# Why Is a Smaller LLM Sometimes Slower (and Less Reliable) Than a Larger One?

![Cover FR](media/00_cover_25_4_1000x420_fr_v1.png)

- 🇫🇷 **[Lire l'article complet (Français)](article_25_4_fr_v1.md)** · [Post LinkedIn FR](post_linkedin_25_4_fr_v1.md)
- 🇬🇧 **[Read the full article (English)](article_25_4_en_v1.md)** · [LinkedIn Post EN](post_linkedin_25_4_en_v1.md)
- 📊 **[Données brutes vérifiées (JSON)](data/benchmark_25_4_public_v1.json)**

---

## Ce que montrent nos mesures terrain (`7` modèles, `0` donnée inventée)

| Modèle | Architecture | Temps moyen / tâche (`500` outils) | Tokens écrits en sortie | Temps OCR facture réelle | Fiabilité (`500` outils + OCR) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`google/gemma-4-31b-it`** | Dense (`31B` actifs) | **`2,85 s`** | `156` | `1 682 ms` | **`100 %` + OCR exact** |
| **`qwen/qwen4-35b-a3b`** | MoE (`35B` tot / **`3B` actifs**) | `4,04 s` | `473` | **`1 232 ms`** | **`100 %` + OCR exact** |
| **`google/gemma-4-26b-a4b-it`** | MoE (`26B` tot / `4B` actifs) | **`2,74 s`** | `166` | `942 ms` | `75 %` + coquille OCR |
| **`google/gemma-3-12b-it`** | Dense (`12B` actifs) | `2,82 s` | `104` | `1 348 ms` | `50 %` + coquille OCR |
| **`google/gemma-3-27b-it`** | Dense (`27B` actifs) | `5,26 s` | `116` | `2 224 ms` | `75 %` + OCR exact |
| **`mistralai/mistral-5-nano`** | Compact (`arch. fermée`) | **`7,55 s`** *(le plus lent)* | **`918`** *(6× plus)* | `1 943 ms` | `100 %` outils / OCR KO |
| **`google/gemini-3.5-flash-lite`** | Cloud optimisé | `4,39 s` | `180` | **`795 ms`** | **`100 %` + OCR exact** |
