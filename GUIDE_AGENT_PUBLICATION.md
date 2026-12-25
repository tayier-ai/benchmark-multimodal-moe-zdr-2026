# Guide pour l'Agent de Publication (Dev.to & LinkedIn)

> **Dépôt public cible (après validation humaine) :** `https://github.com/tayier-ai/benchmark-multimodal-moe-zdr-2026`  
> **Base raw images :** `https://raw.githubusercontent.com/tayier-ai/benchmark-multimodal-moe-zdr-2026/main/`

## Ordre de Publication Conseillé

| Ordre | Épisode | Article Dev.to recommandé (EN) | Post LinkedIn prêt (FR) | Couverture principale |
| :---: | :---: | :--- | :--- | :--- |
| **1** | **`25.5 v2`** | `25_5-multimodal-moe-architecture/article_25_5_en_v2.md` | `25_5-multimodal-moe-architecture/post_linkedin_25_5_fr_v1.md` | `25_5-multimodal-moe-architecture/media/00_cover_25_5_infographie_en_v2.png` (FR : `_fr_v2.png`) |
| **2** | **`25.6`** | `25_6-zdr-gdpr-alternatives/article_25_6_en_v1.md` | À publier avec l'angle `Gemma 4 31B $0.143` vs `Mistral 5 Flash UE $0.329` vs `Qwen4 ZDR $0.113` | `25_6-zdr-gdpr-alternatives/media/01_zdr_resultats_reels_25_6.png` |
| **3** | **`25.4`** | `25_4-why-smaller-slower/article_25_4_en_v1.md` | `25_4-why-smaller-slower/post_linkedin_25_4_fr_v1.md` | `25_4-why-smaller-slower/media/00_cover_25_4_duel_fr_v2.png` |
| **4** | **`25.3`** | `25_3-gemma-multimodal/article_25_3_en_v1.md` | *(voir article)* | `25_3-gemma-multimodal/media/00_cover_25_3_scene_fr_v2.png` |

## Tags Dev.to suggérés (max `4`)
`ai`, `llm`, `benchmark`, `opensource` *(ou `gdpr` / `privacy` pour `25.6`)*

## Checklist avant mise en ligne
1. Remplacer tous les chemins relatifs `media/...` par les URL `https://raw.githubusercontent.com/tayier-ai/benchmark-multimodal-moe-zdr-2026/main/<episode>/media/...` après le premier push public.
2. Vérifier que les liens d'image répondent en `HTTP 200`.
3. Publier le lien GitHub public en **premier commentaire** sur LinkedIn pour préserver la portée organique.
