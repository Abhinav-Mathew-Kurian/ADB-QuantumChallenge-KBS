# Sample results

These files were exported by script from the evidence of the frozen build. Nothing in them was typed by hand. All results are ideal simulation on Qiskit Aer.

| File | What it holds |
|---|---|
| `joint-wipeout-frozen-run.json` | The frozen demo run: the request, the solver fingerprint, the estimate, the independent checks, the decision and confidence, the worst-case composition, the budget study, and the software versions |
| `joint-wipeout-equal-budget-checks.csv` | Exact reference, IQAE runs A and B, Monte Carlo and cross-entropy importance sampling at the same 77,370-query budget |
| `joint-wipeout-budget-study.csv` | Many-seed study at 8,192 and 65,536 queries: IQAE vs Monte Carlo, measured alongside the binomial formula |
| `worst-case-composition.csv` | 1,000 amplitude-amplified worst-case scenarios: sampled vs exact conditional fractions |
| `headline-figures-check.csv` | Each headline figure used in the film, checked against the frozen run, with its exact meaning and denominator |
| `benchmark-25-cells-equal-budget.csv` | 5 scenarios × 5 targets: IQAE relative RMSE and coverage vs six classical methods at equal budget (20 seeds) |
| `dce-calibration-summary.json` | DCE calibration on 1,584 held-out records: Brier skill, results per decision, results per method, and the caveat |
| `pre-recording-checks.csv` | The 18 checks run through the full stack before the film was recorded |
| **We also have: the catastrophe bond digital twin** | exported from live runs of the presets shown in its film |
| `twin-kyrgyz-note-events.csv` | One note: each event's qualification, payout rate, payout before and after the cap, report date, principal-cut date, and principal before and after |
| `twin-projected-payments.csv` | When each payout reaches the country: event date, report date, payment date and the days in between |
| `twin-interest-schedule.csv` | Every payment date: calculated or projected, principal before, principal cut, interest |
| `twin-joint-three-events.csv` | Both notes, two quakes and a rainfall months apart: what each note paid and the principal left |
| `twin-quantum-per-event.csv` | The quantum estimate after each event (one note, and both notes): state, years left, estimate, interval, exact value, circuit and run counts |

**Target names in the CSVs:**

| Name | Meaning |
|---|---|
| `expected_loss` | expected loss over the term |
| `joint_attachment` | both bonds pay something |
| `loss_exceedance` | combined loss above USD 80m |
| `stop_loss` | expected combined loss above the stop-loss threshold |
| `both_exhausted` | both bonds wiped out (the demo's question) |

**Relative RMSE** is the root-mean-square error divided by the exact value, over seeds.
