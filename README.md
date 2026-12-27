<div align="center">

# Sleep Is All You Need

**A Rigorous Cognitive Architecture for Doing Absolutely Nothing While AI Evolves Exponentially**

[**English**](README.md) · [中文](README_zh.md) · [Read PDF](sleep_is_all_you_need.pdf) · [LaTeX Source](sleep_is_all_you_need.tex) · [MITNC-1.1](LICENSE)

*By **Joey Chen** — Department of Horizontal Computing & Cognitive Conservation*

</div>

---

> **TL;DR:** By the time you finish reading a 32-page AI technical report, two newer frontier models, three agent frameworks, and four *"everything you learned yesterday is dead"* threads have already dropped. We prove mathematically that human upskilling converges to $0$ relative to exponential AI scaling—and introduce **The Sleeper**, a pure circadian rest architecture that achieves **99.4 Serenity Score** and **0.0% Knowledge Obsolescence Regret** on a single mattress.

## Why This Paper Exists

Every week, the AI ecosystem releases a new model, a new agent orchestrator, and a new reason to feel behind. Traditional human adaptation pipelines rely on:
- **Continuous arXiv Grinding** (high cortisol, $O(n)$ sequential late nights),
- **Weekend Bootcamps** (deprecated before Monday stand-up), and
- **Bookmark-and-Forget** (4,000 unread PDFs accumulating sublinear guilt).

In ***Sleep Is All You Need*** (a deadpan academic parody of Vaswani et al.'s *Attention Is All You Need*), we dispense with studying, upskilling, and documentation reading entirely.

## Architecture: The Sleeper

<div align="center">
  <img src="assets/sleeper_architecture.png" alt="The Sleeper Model Architecture" width="560"/>
</div>

- **Napper (Encoder) & Snoozer (Decoder):** $N=6$ identical REM cycles with residual blanket connections and `Add & Snore` (`SnoreNorm`) layers.
- **Scaled Dot-Product Napping:** Scales down sudden Thursday triple-model launches by $1/\sqrt{d_k}$ to prevent SoftMax anxiety saturation.
- **Multi-Pillow Sleep ($h=8$):** Projects comfort jointly across cervical, lumbar, knee-bolster, and decorative subspaces.
- **Airplane-Mode Masking:** Prevents leftward/future information leakage from midnight *"AGI Achieved Internally!"* posts.
- **Adam-Don't-Wake-Me Optimizer:** Linear 3-minute doomscroll warmup followed by inverse-square-root decay into deep REM.

## Key Theorem: Asymptotic Futility of Hustle

Let frontier AI capability scale as $C_{\text{AI}}(t) = C_0 e^{\lambda t}$ ($\lambda > 0$), while biological human learning under maximum effort $E \le E_{\max}$ is bounded by $C_{\text{human}}(t) = C_0 + \alpha \log(1 + \beta E t)$. Then for **any** finite human study effort $E$:

$$\lim_{t \to \infty} \frac{C_{\text{human}}(t)}{C_{\text{AI}}(t)} = 0$$

Since chronic burnout ($E = E_{\max}$) and total sleep ($E = 0$) converge to the exact same asymptotic competence ratio of $0$, the uniquely rational utility-maximizing policy is **$E^* = 0$**.

## Benchmarks

Evaluated on the **2026 Keeping-Up-With-AI (KUWAI)** benchmark:

| Model | Serenity ($\uparrow$) | Obsolescence Regret ($\downarrow$) | Cortisol ($\downarrow$) | Waking Cost |
| :--- | :---: | :---: | :---: | :---: |
| Daily arXiv Grinding | 31.4 | 88.7% | High | 14,000 kcal |
| Prompt Engineering Guru | 38.1 | 94.2% | Very High | 9,800 kcal |
| 10x Weekend Framework Chaser | 24.6 | 91.5% | Critical | 21,000 kcal |
| Doomscrolling Ensemble | 11.2 | 99.1% | Severe | 33,000 kcal |
| **Sleeper (base, 8h)** | **97.8** | **0.4%** | **Minimal** | **520 kcal** |
| **Sleeper (big, 3-day weekend)** | **99.4** | **0.0%** | **Trace** | **480 kcal** |

## Quick Start (Deployment)

1. Enable **Airplane Mode** (`P_drop = 1.0`).
2. Align body horizontally on a `1x KSM-2026` (King-Size Mattress).
3. Close eyes for 8 hours. Do **not** check X/Twitter or Hacker News.
4. Wake up to discover that 83% of the APIs you skipped were deprecated overnight.

## Build the Paper from LaTeX

The paper is a single, self-contained LaTeX file (`sleep_is_all_you_need.tex`) with embedded TikZ diagrams and PGFPlots figures:

```bash
lualatex sleep_is_all_you_need.tex
lualatex sleep_is_all_you_need.tex
```

Or simply read the pre-compiled PDF directly: [**sleep_is_all_you_need.pdf**](sleep_is_all_you_need.pdf).

## Citation

If this paper saved you from buying another weekend AI bootcamp, consider starring the repo and citing:

```bibtex
@article{chen2026sleep,
  title   = {Sleep Is All You Need},
  author  = {Chen, Joey},
  journal = {Proceedings of the Institute for Post-Effort Intelligence},
  year    = {2026},
  note    = {Work performed entirely in a supine position}
}
```

---

<div align="center">
  <b>Star this repo before going to bed. Your future self (and cortisol levels) will thank you.</b>
</div>

## License scope

MITNC-1.1 applies only to original project material that the project copyright holder has authority to relicense. Third-party material, dependencies, and assets remain subject to their respective licenses. See [LICENSE](LICENSE).
