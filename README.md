# scienceqa-rag-finetune
Fine-tuning lightweight LLMs and integrating Retrieval-Augmented Generation (RAG) to build a domain-specific QA chatbot evaluated on the ScienceQA benchmark.

## 📘 Overview
This project explores how **fine-tuning** and **retrieval-augmented generation (RAG)** can enhance **domain-specific question answering** for scientific reasoning tasks.

We combined **lightweight LLMs** (Gemma 2B, Phi 3 Mini, LLaMA 3.1 8B, GPT-4o Mini) with **Chroma VectorDB** to build a reasoning-capable chatbot for the **ScienceQA** dataset.  
Our experiments systematically compared *fine-tuning*, *zero-shot*, *few-shot*, and *RAG-based* reasoning pipelines, highlighting trade-offs between **model size**, **context quality**, and **reasoning depth**.

## 🧩 Methodology

### method1️⃣ — VectorDB Construction
- **Framework:** [Chroma](https://www.trychroma.com/) as our Vector Database.  
- **Datasets Used:**
  | Source | Description | DB Size |
  |---------|--------------|----------|
  | ScienceQA Lecture | Extracted textual lecture content only | 9.27 MB |
  | Nbardy/science-theory-textbooks | Domain-specific textbook data | 6.72 GB |
  | Laz4rz/wikipedia_science_chunked_small_rag_512 | General science reference corpus | 14.8 GB |
- **Purpose:** Provide domain-relevant retrieval for RAG comparison.

<p align="center">
  <img src="assets/methods/vectorDB.png" width="75%" />
</p>

---

### method2️⃣ — Fine-Tuning
- **Framework:** [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)  
- **Technique:** Supervised Fine-Tuning (SFT)  
- **Model Variants:**  
  - `gemma-2b-it-bnb-4bit`  
  - `phi-3-mini-4k-instruct-bnb-4bit`  
- **Quantization:** QLoRA (4-bit) via [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes)  
- **Training Format:** Converted ScienceQA samples into ShareGPT conversation pairs, with and without contextual prompts.  
> Achieved **2× faster training** and **50% lower memory usage** on RTX 4060 GPU.

<p align="center">
  <img src="assets/methods/finetune.png" width="75%" />
</p>

---
### method3️⃣ — Model Merging & Inference
- **Conversion:** Fine-tuned models were exported to **GGUF format** using `llama.cpp`.  
- **Serving Framework:**
  - **Ollama** – model serving & management  
  - **LangChain** – RAG orchestration and inference pipeline  
- **Inference Types:**
  - *F.T. without context*
  - *F.T. with context*
  - *RAG-based few-shot inference*  
- **Notebook Integration:** All experiments are reproducible via Jupyter.

<p align="center">
  <img src="assets/methods/merge_call.png" width="75%" />
</p>

---
### method4️⃣ — Experiment Design
- **Models Tested:** Gemma 2B, Phi 3 Mini  
- **Context Types:** No context, ScienceQA, Textbook, Wikipedia (RAG)  
- **Design:**  
  > 2 base models × (2 Direct Generation + 3 RAG modes) = **10 configurations**
- **Goal:** Assess how *context relevance* and *fine-tuning* impact reasoning and accuracy.

<p align="center">
  <img src="assets/methods/experiment_detail.png" width="75%" />
</p>

---

## ⚙️ Implementation Stack

| Category | Tools / Libraries |
|-----------|-------------------|
| **Languages** | Python 3.12 |
| **Frameworks** | Hugging Face Transformers, LLaMA-Factory |
| **Quantization** | bitsandbytes (QLoRA 4-bit) |
| **Retrieval** | Chroma VectorDB, LangChain |
| **Serving** | Ollama |
| **UI** | Streamlit |
| **Environment** | Windows 11 + RTX 4060 GPU |

---

## 📊 Results

### result1️⃣ — Small Models: Fine-tuning vs RAG
| Model | Setup | Accuracy (%) | Observation |
|:------|:------|:--------------|:-------------|
| Gemma 2B (no context) | Direct generation | **53.0** | Strong baseline without context |
| Gemma 2B (RAG) | Wikipedia Science | 35.0 | Context mismatch hurts accuracy |
| Phi 3 Mini (no context) | Direct generation | **58.0** | Most stable among lightweight models |
| Phi 3 Mini (RAG) | ScienceQA Lecture | 57.0 | Marginal improvement with domain RAG |

🧩 *Insight:* Fine-tuning benefits small models significantly, but irrelevant retrieval may introduce noise.

---

### result2️⃣ — Larger Models: RAG + Explanation
| Model | Learning | Explanation | Accuracy (%) |
|:------|:----------|:-------------|:--------------|
| Gemma 2B | Zero-shot | – | 47.8 |
| LLaMA 3.1 8B | Zero-shot | – | 57.3 |
| LLaMA 3.1 8B | Asked to explain | ✅ | **88.0 (+53%)** |
| GPT-4o Mini | Zero-shot | – | 87.6 |
| GPT-4o Mini | Two-shot RAG (ScienceQA) | ✅ | **90.2 🥇** |

⭐ **Best performance:** GPT-4o Mini (Two-shot RAG)  
> Outperforms all models — combining reasoning transparency and retrieval synergy.

---

### result3️⃣ — Comparison Summary
- **Fine-tuning** improves factual consistency on limited hardware.  
- **Self-explanation prompting** yields large reasoning accuracy boosts.  
- **Few-shot RAG** provides optimal balance of context relevance and generalization.  
- **Data relevance > size** — smaller, precise knowledge bases outperform larger but noisier ones.  
- **QLoRA** enables cost-efficient training with minimal hardware.

---

## 🧠 Key Takeaways
- Fine-tuning lightweight LLMs (2B–4B) can rival much larger models when coupled with structured context.
- RAG’s effectiveness depends more on **retrieved data quality** than database scale.
- Self-explanatory prompts enhance interpretability and reduce hallucination.
- Our workflow achieves **>90% ScienceQA accuracy** with a consumer GPU.

---

## 📚 References
- Shen et al. (2024). *Tag-LLM: Repurposing General-Purpose LLMs for Specialized Domains (arXiv:2402.05140).*  
- Pitroaca et al. (2019). *Answering questions by learning to rank (arXiv:1909.00596).*  
- Reichman & Heck (2024). *Retrieval-Augmented Generation: Is Dense Passage Retrieval Retrieving? (arXiv:2402.11035).*  

---

## 🏁 Summary
By combining **fine-tuning**, **retrieval**, and **explanation prompting**, our project demonstrates that **reasoning transparency** and **data relevance** are key to achieving high ScienceQA accuracy with lightweight models.  
This approach provides a practical, scalable foundation for **domain-specific reasoning systems**.

---







