# Scalpel Review — 0522-Late Window (May 22-23 UTC)

## Papers Evaluated

### 1. AwareVLN — CVPR 2026 ⭐ 12 | Apache 2.0
- **arXiv:** 2605.22816 | **GitHub:** GWxuan/AwareVLN
- **Relevance:** 9/10 — Embodied AI / VLN / self-awareness reasoning; strong connection to KAS's AI PhD interests
- **Novelty:** 7/10 — Self-awareness angle for VLN is fresh; existing VLN benchmarks improved
- **Metrics:** 8/10 — Solid gains on VLN benchmarks; CVPR 2026
- **Code:** Real code, Apache 2.0, 12⭐ — strong
- **Verdict:** ✅ INCLUDE — High priority for 60-day list

### 2. MotiMotion — ICML 2026 ⭐ 2 | Project page
- **arXiv:** 2605.22818 | **GitHub:** motimotion/motimotion
- **Relevance:** 7/10 — Video generation with visual reasoning; interesting for temporal/video understanding
- **Novelty:** 8/10 — Reformulates motion control as reasoning-then-generation; training-free reasoner; ICML 2026
- **Metrics:** 8/10 — VLM-based + human study on MotiBench
- **Code:** New repo, only 2⭐, but paper is ICML 2026 + project page
- **Verdict:** ✅ INCLUDE — Worth monitoring; ICML 2026 is top venue

### 3. DeltaDirect — CVPR ⭐ 6
- **arXiv:** 2605.22823 | **GitHub:** KHU-VLL/DeltaDirect
- **Relevance:** 8/10 — Video-LLM diagnostic; motion direction understanding
- **Novelty:** 8/10 — Direction binding gap analysis + projector-level objective; 25.9%→85.4% accuracy
- **Metrics:** 9/10 — Massive gains on MoDirect benchmarks
- **Verdict:** ✅ INCLUDE — From prior window (Checkpoint #13)

### 4. Cambrian-P — CVPR ⭐ 17
- **arXiv:** 2605.22819 | **GitHub:** cambrian-mllm/cambrian-p
- **Relevance:** 8/10 — Video MLLM + camera pose injection
- **Novelty:** 7/10 — Camera pose as supervisory signal; +4.5-6.5% on VSI-Bench
- **Verdict:** ✅ INCLUDE — From prior window (Checkpoint #13)

### 5. SegCompass — CVPR 2026 ⭐ 6
- **arXiv:** 2605.22658 | **GitHub:** ZhenyuLU-Heliodore/SegCompass
- **Relevance:** 7/10 — White-box segmentation reasoning
- **Verdict:** ✅ INCLUDE — From prior window (Checkpoint #13)

## Summary
- **Add to 60-day standout list:** AwareVLN (12⭐), MotiMotion (2⭐)
- **Maintain:** DeltaDirect, Cambrian-P, SegCompass
- **Total confirmed GitHub papers:** ~33 papers

## Notes
- AwareVLN stars are real (12⭐, Apache 2.0) — Scout estimate was accurate for once
- MotiMotion ICML 2026 with real GH code but only 2⭐ — paper quality high despite low adoption
- Cambrian-P 17⭐ confirmed via GitHub API (Scout reported 3⭐ — significant underestimate)