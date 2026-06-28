# quantum-threat-timeline-simulator

**An open, parameterized model for estimating when a cryptographically
relevant quantum computer becomes feasible — built to make the
assumptions behind "Q-Day" predictions explicit and falsifiable.**

## What this is

Public predictions about when quantum computers will break RSA-2048
range from "5 years" to "never." Almost none of these predictions show
their assumptions. This project builds an open, parameterized simulation
that takes published hardware roadmaps (IBM, Google, IonQ, Microsoft,
PsiQuantum, Quantinuum) and error-correction research, and projects
forward under explicit, adjustable assumptions — so that instead of one
black-box number, you get a distribution of outcomes conditioned on
exactly which assumptions you believe.

## Why this matters

"Harvest now, decrypt later" threat assessments depend entirely on the
quantum threat timeline. Organizations deciding how urgently to migrate
to post-quantum cryptography are implicitly betting on some timeline
estimate. If that estimate is wrong by even a few years in either
direction, the cost is either wasted urgency or a catastrophic security
failure. This project exists to make the actual basis for those
estimates inspectable and arguable, rather than received wisdom from a
single source.

## How it works

The model takes three independent input tracks and combines them:

1. **Physical qubit scaling** — published roadmaps fit to historical
   qubit-count growth curves (logistic, not exponential, past a certain
   point — most companies' own roadmaps show this)
2. **Error rate improvement** — gate fidelity trends from published
   benchmarks (randomized benchmarking, cross-entropy benchmarking
   results from papers)
3. **Error correction overhead** — surface code / qLDPC overhead
   estimates from the error correction literature, translated into
   "physical qubits needed for N logical qubits at error rate ε"

These combine into a Monte Carlo simulation: sample plausible parameter
combinations, propagate forward, get a distribution over "year RSA-2048
becomes breakable in under 24 hours," rather than a single point
estimate.

## What's in the repo

```
src/
  qubit_scaling_model.py     — fits and projects physical qubit counts
  error_correction_model.py  — translates physical->logical qubit
                                requirements using current QEC research
  monte_carlo_sim.py          — combines both into a timeline distribution
data/
  published_roadmaps.csv      — sourced, dated hardware roadmap claims
  qec_overhead_estimates.csv  — surface code / qLDPC overhead numbers
                                from cited papers
notebooks/
  sensitivity_analysis.ipynb  — which assumptions matter most for the
                                final timeline distribution
report.md                     — full methodology writeup + results
```

## What this is NOT

This is not a confident prediction of when quantum computers will break
encryption. It is a tool for seeing how sensitive that prediction is to
specific, citable assumptions — and for updating the model as new
hardware results are published. The honest output is a distribution with
wide uncertainty bands, not a single year.

## Why I'm building this

My main research project works on accelerating one specific piece of the
quantum hardware pipeline (topological qubit phase boundary detection).
This project is where I situate that kind of technical progress within
the broader timeline question that actually matters for policy —
quantifying how much a given hardware advance moves the needle on the
overall threat timeline, rather than treating every quantum computing
headline as equally significant.

## Status

🚧 Early stage. Qubit scaling model implemented and fit to 2020-2026
public roadmap data. Error correction model and Monte Carlo integration
in progress.

## License

MIT
