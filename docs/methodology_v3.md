# MLX TTS Benchmark v3.1 Methodology (中英双语)

## 1. Why v3? / 为什么重构？

v2's `score_quality` averaged only over *tested* axes and omitted unique capabilities (dialogue, paralinguistic tags, long-form stability, streaming TTFA, voice design, SFX, editing). High-capability models attempting harder tracks were penalized relative to basic-only models.

v3.1 splits evaluation into **three orthogonal dimensions** with **fixed HELM-style anchors**:

1. **Core Quality (`CQ`, 0–100)** — apples-to-apples performance on mandatory `T0` only.
2. **Capability Index (`CI`, 0–100, headline)** — weighted sum over all **17 tracks** ($\sum w_t \cdot s_t$, total weight = `100.0`). Unsupported tracks score `0`. `port_gap` (upstream supports, MLX port lacks) and `unverified` are marked `N/A`.
3. **Deployment Profile (`DP`)** — `size_tier` (`tiny` / `small` / `medium` / `large`), `RTF p50`, and per-tier Pareto frontiers (never collapsed into a single number).

Auxiliary metrics:
- **Claim Fidelity (`CF`)** — fraction of claimed `supported` tracks scoring `>= 60.0` (prevents claim inflation).
- **Scenario Fit** — 7 use-case leaderboards with hard capability/language gates and task-specific weights.

## 2. Track Scoring & v3.1 Guardrails / 赛道分与 v3.1 护栏

Each track uses:

$$s_t = \text{quality}_t \times \left(0.6 + 0.4 \cdot \text{depth\_ratio}_t\right)$$

- `depth_ratio_t` is `passed_subitems / taxonomy_size` (or `log(1 + passed) / log(1 + total)` for multilingual `T3`). Only *tested and passed* subitems earn depth credit.
- **v3.1 Dead-Air Guardrail**: `UTMOSv2` strips silence (`remove_silent_section=True`), so dead leading air previously escaped penalty. For non-exempt tracks (excluding `T8`, `T10`, `T12`, `T15` and `mos_exempt` tracks), leading silence beyond `0.8s` measured at `-30.5 dB` relative to the clip's P95 active speech RMS (`max(p95_rms * 0.03, 1e-4)`) deducts `15 pts/s`, capped at `-40 pts/row`. Intelligible ultra-quiet clips (`peak < 0.08` or `p95_rms < 0.015`) are flagged separately as `ultra_quiet` instead of false `99%` silence.
- **v3.1 Empty/Unintelligible FAIL Gate**: Clips with `silence_ratio >= 0.98` and ASR error `>= 0.90` are promoted to `FAIL` (`catastrophic=True`, score `0.0`).
- **v3.1 Long-Form (`T10`) Stability**: Uses per-clip isolated temp directories (fixing the v2–v4 `WavLMSim` path-cache collision) and scores **both** `longform_sim_drift_abs` (`ceiling=0.005, floor=0.10`) **and** `longform_sim_mean` (`ceiling=0.95, floor=0.35`) so flat-slope yet collapsed-voice outputs are caught honestly.

## 3. Judge Stack (Local Triple Judge) / 本地三审裁判分工

Because `GEMINI_API_KEY` returned `HTTP 401` and no human calibration set is used, judge policy is labeled `no_human_calibration_dual_judge_agreement` (local-only triple judge, empirically gated on Wave 2 AB/BA swaps):

| Track | Evaluator | Gate Evidence |
|---|---|---|
| `T0 / T1 / T5 / T9` naturalness | `UTMOSv2` + `Audiobox PQ/CE` + **`SpeechJudge-GRM-MLX-8bit`** (swap-averaged vs `mlx_qwen3_tts`) | Slot-2 bias `+2.491/10` removed by AB/BA mean; 3/3 `100%` agreement with `WeMM` on mutually decisive pilot pairs |
| `T8 / T15` paralinguistic / SFX | **`WeMM-Video-35BA3B-mlx-6bit` + `Qwen-Audio-3.1-Jev-MLX-4bit` (`Noul`)** | Cross-family agreement `24/29 = 82.8%` (`>= 0.70` gate) |
| `T7` emotion | **`emotion2vec_plus_large`** | Pure acoustic (avoids LLM text-semantics leakage on `sad`) |

Open-weight MLX judge checkpoints:
- `vanch007/SpeechJudge-GRM-MLX-8bit` (`CC BY-NC 4.0`)
- `vanch007/SpeechJudge-GRM-MLX-4bit` (`CC BY-NC 4.0`)
- `vanch007/Qwen-Audio-3.1-Jev-MLX-4bit` (`CC BY-NC-SA 4.0`)

## 4. Known Limitations / 已知局限

- Current published v3.1 run is **3-take** (`seeds = 42, 1042, 2042`; `7,331 / 7,332` OK across `34` active models; `mlx_drama3_ja` excluded; only `mlx_drama3 t10_long_5min_en_001 t=1` timed out at `3000s` and is recorded as `ERROR`, not `0`). Stratified item-level bootstrap 95% CIs and CI-overlap tie groups are active on `CI` and `CQ`.
- External `Gemini` 15% spot-check is pending valid API credentials (`HTTP 401`).
- `UTMOSv2` runs uniformly on MPS `bs=16` (`~0.04–0.2` single-clip variance vs CPU/`bs=1`).
- v2 scores remain frozen and archived at [`/v2/`](../v2/index.html); v2 and v3.1 scores are **not directly comparable**.
