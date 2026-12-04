# Quantum Calibration Activation v2 (`ARR-2026-0S8D4XJMZS9PDV1Z`)

Companion formal verification, exact-$\mathbb{Q}$ certificate archive, unitary circuit replay, and reproducible sweep repository for:

> **Lluis Eriksson**, *Sharp Signal-Count Threshold ($n_{\min}=5$), Coherent-Over-Measured Calibration Amplification, and Causal-Order Cliffs in Frozen-versus-Renewed Quantum Dephasing Tests*, AIRR Record `ARR-2026-0S8D4XJMZS9PDV1Z` v2 (December 4, 2026).

## Key Verified Results

1. **Exact universal signal-count threshold ($n_{\min}=5$, all $\eta\in[-1,1]$, $L=\infty$):**
   No exact one-sided causal strategy can beat $\beta_{\mathrm{par}}(n,\eta)$ for $n\in\{1,2,3,4\}$ even with infinite noiseless carrier calibration $L=\infty$. Proved in closed form for $n=2$, via a 6-square polynomial SOS identity for $n=3$, and via a compact pure-integer degree-2 matrix-SOS dual (`data/n4_sos_dual.json`, entries in $[-12,14]$) verified across $[-1,1]$ by pure-kernel Lean 4 (`by decide`).
2. **Universal classically-mediated measured-$L=1$ reduction & $>25.48\times$ coherent amplification:**
   At $(n,L,\eta)=(5,1,7/10)$ ($\beta_{\mathrm{par}}=46603/100000=0.46603$):
   - Classically-mediated measured $L=1$: $\beta \in [0.46569480, 0.46572081]$, $\Delta \in [0.00030919, 0.00033520]$ ($+30.3\%$ over v1).
   - Coherent $L=1$ ($\mathrm{pos}=0$): $\beta \in [0.45743090, 0.45748756]$, $\Delta \in [0.00854244, 0.00859910]$ ($>25.48\times$ over *every* classically-mediated measured-$L=1$ protocol, $>35.99\times$ over v1, and $>96.4\%$ of $L=\infty$).
   - Coherent-only phase window: certified primal-over-dual separations $>963\times$ at $\eta=1/2$ and $>2915\times$ at $\eta=3/5$.
3. **Sharp causal-order cliff ($\mathrm{pos}\in\{0,\dots,5\}$ at $(5,1,7/10)$):**
   Direct exact-$\mathbb{Q}$ primal and dual certificates establish $\beta_{\mathrm{coh}}^{\mathrm{primal}}(0)\approx 0.457488 < \beta_{\mathrm{coh}}^{\mathrm{lb}}(3)=0.45768330 < \beta_{\mathrm{coh}}^{\mathrm{lb}}(5)=0.46602790 < \beta_{\mathrm{coh}}^{\mathrm{lb}}(4)=0.46602850$, certifying collapses of $>5694\times$ at $\mathrm{pos}=4$ and $>4067\times$ at $\mathrm{pos}=5$.
4. **Universal fungible no-go at $N=6$ & explicit unitary circuits:**
   Every $(5,L)$ causal strategy ($L\le\infty$) strictly loses to 6 parallel signal queries at $\eta=7/10$ ($\beta_{\mathrm{par}}(6,7/10)=0.38442745 < 0.457 < 0.45717030$). Explicit 5-gate ($D=32$) and 6-gate ($D=64$) unitary circuits with a 7-point classical laboratory phase-frame twirl reproduce exact rational certificates to $<10^{-15}$.

## Quick Reproduction

```bash
# 1. Lean 4.36.0 standalone verification (22 public theorems, zero Mathlib, zero sorry, zero native_decide)
LEAN_PATH=lean lean -DwarningAsError=true -o lean/QuantumCalibrationV2.olean lean/QuantumCalibrationV2.lean
LEAN_PATH=lean lean lean/AuditAxioms.lean

# 2. AST-audited zero-float exact-Q verification (15 certificates + 24/24 red-team battery)
python scripts/verify_calibration_v2.py

# 3. Full automated test suite (AST audit, exact-Q + red-team, SymPy n=3 SOS, unitary circuit replay)
pytest -v tests/test_calibration_v2.py
```

- **Master SHA-256 Digest:** `5a65d34a316345ba5ed8e19a4f9b9b7cfd2f0c7b4602c71952672579727f77f5`
- **Licenses:** Code & Lean 4 proofs under MIT (`LICENSE`); rational certificate data & metadata under CC0-1.0; manuscript under CC-BY-4.0.
