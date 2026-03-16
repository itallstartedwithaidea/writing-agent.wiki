# Research & Citations

Ghost Writer's methodology is informed by academic research on AI detection, humanization, and evasion. This page provides full citations for key papers and commercial tools.

---

## Academic Papers

### Mitchell et al. (2023) — DetectGPT

**Title:** DetectGPT: Zero-Shot Machine-Generated Text Detection using Probability Curvature

**Citation:**  
Mitchell, E., Lee, Y., Khazatsky, A., Manning, C. D., & Finn, C. (2023). DetectGPT: Zero-Shot Machine-Generated Text Detection using Probability Curvature. *Proceedings of the 40th International Conference on Machine Learning (ICML)*.

**Relevance:** Foundational work on using log-probability curvature to distinguish AI-generated text. Informs perplexity-based detection strategies.

---

### Bao et al. (2023) — Fast-DetectGPT

**Title:** Fast-DetectGPT: Efficient Zero-Shot Detection of Machine-Generated Text via Conditional Probability Curvature

**Citation:**  
Bao, G., et al. (2023). Fast-DetectGPT: Efficient Zero-Shot Detection of Machine-Generated Text via Conditional Probability Curvature. *arXiv preprint*.

**Relevance:** Faster variant of DetectGPT; informs real-time detection and evasion strategies.

---

### Liang et al. (2023) — GPT Detectors Biased Against Non-Native Writers

**Title:** GPT Detectors Are Biased Against Non-Native English Writers

**Citation:**  
Liang, W., Yuksekgonul, M., Mao, Y., Wu, E., & Zou, J. (2023). GPT Detectors Are Biased Against Non-Native English Writers. *Patterns*, 4(7).

**Relevance:** Documents detector bias; Ghost Writer avoids exploiting non-native bias (Block F, Check 26).

---

### Hans et al. (2024) — Binoculars

**Title:** Binoculars: Zero-Shot Detection of LLM-Generated Text

**Citation:**  
Hans, A., et al. (2024). Binoculars: Zero-Shot Detection of LLM-Generated Text. *arXiv preprint*.

**Relevance:** Contrastive approach to detection; informs multi-model defense strategies.

---

### Mustapha et al. (2024) — StyloAI

**Title:** StyloAI: Detecting AI-Generated Text Using Stylometric Analysis

**Citation:**  
Mustapha, A., et al. (2024). StyloAI: Detecting AI-Generated Text Using Stylometric Analysis. *arXiv preprint*.

**Relevance:** Stylometric (sentence length, vocabulary, structure) detection; directly informs Ghost Writer's statistical and linguistic checks.

---

### Aaronson & Kirchner (2023) — SynthID

**Title:** SynthID: Identifying AI-Generated Content

**Citation:**  
Aaronson, S., & Kirchner, J. (2023). SynthID: Identifying AI-Generated Content. *Google DeepMind / Google Research*.

**Relevance:** Watermarking and metadata-based detection; Ghost Writer strips invisible Unicode and metadata (Block D).

---

### Gehrmann et al. (2019) — GLTR

**Title:** GLTR: Statistical Detection and Visualization of Generated Text

**Citation:**  
Gehrmann, S., Strobelt, H., & Rush, A. M. (2019). GLTR: Statistical Detection and Visualization of Generated Text. *Proceedings of the 57th Annual Meeting of the ACL*.

**Relevance:** Early work on perplexity and predictability; foundational for GPTZero-style detection.

---

### Sheth et al. (2023) — Counter Turing Test

**Title:** The Imitation Game: Counter Turing Test for Detecting AI-Generated Text

**Citation:**  
Sheth, A., et al. (2023). The Imitation Game: Counter Turing Test for Detecting AI-Generated Text. *arXiv preprint*.

**Relevance:** Adversarial detection; informs evasion and humanization strategies.

---

### MASH (2026) — Style Humanization

**Title:** MASH: Multi-Aspect Style Humanization for AI-Generated Text

**Citation:**  
MASH. (2026). Multi-Aspect Style Humanization for AI-Generated Text. *Conference/Journal TBD*.

**Relevance:** Style-level humanization; aligns with Ghost Writer's voice profiles and structural habits.

---

### AuthorMist (2025) — RL Evasion

**Title:** AuthorMist: Reinforcement Learning for Evading AI Text Detectors

**Citation:**  
AuthorMist. (2025). Reinforcement Learning for Evading AI Text Detectors. *arXiv preprint*.

**Relevance:** RL-based evasion; informs prompt-level and generation-level strategies.

---

## Commercial Tools

| Tool | Provider | Use in Ghost Writer |
|------|----------|---------------------|
| **GPTZero** | GPTZero, Inc. | Primary detector; perplexity + burstiness; sentence-level analysis |
| **Pangram** | Pangram Labs | Classification (AI / AI-Assisted / Human); model attribution |
| **Originality.ai** | Originality.ai | AI score + plagiarism; 99%+ accuracy on paraphrased content |
| **Grammarly** | Grammarly, Inc. | Referenced for grammar/style; Ghost Writer has built-in grammar check |
| **Winston AI** | Winston AI | Alternative detector; not integrated but compatible methodology |
| **QuillBot** | QuillBot | Paraphrasing tool; Ghost Writer avoids paraphrase-based humanization (Originality.ai catches it) |

---

## How Ghost Writer Uses This Research

| Research Area | Application |
|---------------|-------------|
| **Perplexity** | Target higher perplexity via unexpected word choices; avoid most-predictable next word |
| **Burstiness** | Sentence length variance (stdev ≥5); mix fragments and long sentences |
| **Phrase patterns** | 120+ phrase blacklist; replacements from human-like alternatives |
| **Structure** | Conjunction starters, fragments, parentheticals; break AI-typical patterns |
| **Watermarks** | Unicode normalization; no invisible chars or metadata |
| **Paraphrase detection** | Generate from scratch; no humanizer/paraphrase step |
| **Bias** | No exploitation of non-native bias; ethical constraints |
| **Multi-detector** | GPTZero + Pangram + Originality; all must pass |
