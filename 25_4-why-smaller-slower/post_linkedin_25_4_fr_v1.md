🧠 **Pourquoi un « petit » modèle d'IA est parfois `2×` plus lent qu'un modèle `3×` plus gros ?**

En testant `7` modèles sur `500` outils métier et la lecture OCR d'une vraie facture, nous sommes tombés sur un paradoxe contre-intuitif :
- `mistral-5-nano` met **`7,55 s`** par tâche.
- `qwen4-35b-a3b` (`35B`) met **`4,04 s`** (et lit la facture en `1,23 s` sans faute).
- `gemma-4-31b-it` (`31B`) met **`2,85 s`**.

Voici les **3 raisons concrètes** observées sur le terrain :
1️⃣ **Dense vs MoE (neurones actifs par mot) :** `qwen4-35b-a3b` n'allume que **`3B` de paramètres par mot**, contre **`12B`** ou **`27B`** sur les modèles Dense. Moins de calcul par mot = réponse plus rapide.
2️⃣ **Le « bavardage » en sortie :** `mistral-5-nano` écrit **`918` tokens en sortie** sur `4` allers-retours, contre **`156`** pour `gemma-4-31b-it`. Comme un LLM écrit mot par mot, `6×` plus de texte = `2,6×` plus lent.
3️⃣ **Le seuil de fiabilité `~31B–35B` :** sous `30B` au total, les modèles font des coquilles OCR (*« Armor »* au lieu d'*« Atelier »*) ou ratent des enchaînements d'outils. À partir de **`31B` Dense / `35B` MoE**, tout passe à **`100 %`**.

👉 **Leçon pratique :** ne choisissez plus un modèle à son étiquette « nano / 12B ». Regardez les **paramètres actifs**, la **concision en sortie** et la **capacité totale (`>= 31B`)**.

#IA #LLM #FinOps #ArchitectureIA #PME #Gemma4 #Qwen4
