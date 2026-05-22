# Nova Ideation — 0522-Late Window

## KAS PhD Research Alignment

KAS: 清华大学AI硕士，美东PhD（CMU/MIT/Princeton），AI方向

### Standout Papers Relevant to KAS's Research Direction

**Video/LLM/Embodied AI (most relevant to KAS's likely research interests):**
1. **Cambrian-P** (2605.22819) — Camera pose injection into video MLLMs; +4.5-6.5% VSI-Bench; Saining Xie (NYU/CVPR connection)
2. **DeltaDirect** (2605.22823) — Video-LLM motion direction diagnosis; 25.9%→85.4%; strong benchmarking + ablation
3. **AwareVLN** (2605.22816) — VLN + self-awareness reasoning; CVPR 2026; embodied navigation
4. **MotiMotion** (2605.22818) — Video generation with visual reasoning; ICML 2026; motion control reformulation

**Notable from prior windows still highly relevant:**
- STAS (2603.17825) — Activation steering in video DiTs; 9/10
- OlmoEarth (221⭐) — World models for physical commonsense
- SANA-WM (5395⭐) — Fast video generation
- AnyFlow (Apache 2.0) — Flow matching for video
- Stream-R1 — RL for video understanding
- Diffuse to Detect / LLapDiff — ICML 2026 Spotlight

### Research Gaps / Opportunities

1. **Video-LLM evaluation** — DeltaDirect's direction binding gap is a new eval dimension; underexplored
2. **Camera pose as supervisory signal** — Cambrian-P shows this is powerful but underexplored; good entry point
3. **Motion-controlled video generation** — MotiMotion's reasoning-then-generation framing is novel; could be extended
4. **VLN self-awareness** — AwareVLN's self-awareness angle for navigation is fresh

### Papers to Deprioritize (No GitHub / Low Utility)
- OSCToM — pending but no GH found
- MOSS, DeltaBox, GesVLA — no dedicated code repo found

### Nova Verdict
KAS should focus on Cambrian-P + AwareVLN + DeltaDirect as core papers. These cover video MLLM training, evaluation benchmarks, and embodied AI — all strong PhD application themes. MotiMotion is good for video generation interest. ICML 2026 papers (Diffuse to Detect, LLapDiff) from prior windows remain top priority.