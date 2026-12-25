🧠 **Why is a "small" AI model sometimes `2×` slower than a `3×` larger one?**

While benchmarking `7` models across `500` business tools and real invoice OCR, we hit a counter-intuitive result:
- `mistral-5-nano` averages **`7.55 s`** per task.
- `qwen4-35b-a3b` (`35B`) takes **`4.04 s`** (and reads the invoice in `1.23 s` with zero typos).
- `gemma-4-31b-it` (`31B`) takes **`2.85 s`**.

Here are the **3 real reasons** from field telemetry:
1️⃣ **Dense vs. MoE (active weights per token):** `qwen4-35b-a3b` only fires **`3B` active parameters per word**, versus **`12B`** or **`27B`** on Dense models.
2️⃣ **Output verbosity:** `mistral-5-nano` writes **`918` output tokens** across `4.0` round-trips, vs. **`156`** for `gemma-4-31b-it`. Since LLMs stream token by token, `6×` more output = `2.6×` slower.
3️⃣ **The `~31B–35B` reliability floor:** below `30B` total parameters, models make OCR typos or miss multi-step tools. At **`31B` Dense / `35B` MoE**, both hit **`100%`**.

👉 **Practical takeaway:** stop picking models by their "nano / 12B" label — look at **active parameters**, **output conciseness**, and **total capacity (`>= 31B`)**.

#AI #LLM #FinOps #AIEngineering #Gemma4 #Qwen4 #MoE
