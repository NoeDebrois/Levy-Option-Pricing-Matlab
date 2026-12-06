# Lévy Option Pricing (MATLAB)

A MATLAB library for pricing European, barrier and American options when the underlying follows a
**Lévy process**, with four families of numerical methods: **Fourier (Carr–Madan FFT)**, **convolution (CONV)**,
**Monte Carlo** and **finite differences (PDE/PIDE)**.

Built during the *Computational Finance* course of my MSc in Mathematical Engineering (Quantitative Finance),
Politecnico di Milano, academic year 2024/2025. My course notes and exercises are in
[Computational_Mathematics](https://github.com/NoeDebrois/Computational_Mathematics).

## Models

Every model is defined by its characteristic exponent under the risk-neutral measure (`CHAR_EXP_*.m`), with the
martingale drift correction built in.

| Model | Type | Parameters |
|:--|:--|:--|
| Black–Scholes | Gaussian | σ |
| Merton | Jump diffusion, Gaussian jumps | σ, λ (jump intensity), μ (mean jump), δ (jump volatility) |
| Kou | Jump diffusion, double-exponential jumps | σ, λ, p (probability of an up jump), λ₊, λ₋ |
| Normal Inverse Gaussian (NIG) | Pure jump, subordinated Brownian motion | σ, θ, κ |
| Variance Gamma (VG) | Pure jump, subordinated Brownian motion | σ, θ, κ |

## Methods

| Folder | Method | Products |
|:--|:--|:--|
| [`CARR-MADAN METHOD`](CARR-MADAN%20METHOD) | Carr–Madan: FFT of the damped call price, one transform prices a whole strike grid | European calls, all 5 models |
| [`CONV-FFT METHOD`](CONV-FFT%20METHOD) | CONV method (Lord et al.): backward induction by convolution with the transition density, computed by FFT | Discretely monitored barrier options, all 5 models |
| [`MC METHOD`](MC%20METHOD) | Path simulation of each model, with antithetic and control variates; Longstaff–Schwartz least-squares regression | European calls (Merton, Kou, NIG, VG); Bermudan puts (Longstaff–Schwartz on Black–Scholes paths) |
| [`PDE-PIDE METHOD`](PDE-PIDE%20METHOD) | Finite differences on the log-price: explicit Euler, implicit Euler, θ-method (Crank–Nicolson); SOR/PSOR for early exercise; PIDE with operator splitting for jumps | European and barrier calls (BS), American puts (BS), European calls under Merton and Kou |

Each folder has a `MAIN_*` or self-contained script to run, with the option and model parameters at the top.

## Validation

Prices from the library compared with independent references (run with GNU Octave):

| Test | Library | Reference |
|:--|--:|:--|
| Carr–Madan, Black–Scholes call (S₀ = K = 100, T = 2, r = 2%, σ = 20%) | 13.0963 | 13.0957, closed form |
| Carr–Madan, Merton call (σ = 20%, λ = 2, μ = 1%, δ = 20%) | 20.9245 | 20.9238, Merton series |
| Carr–Madan vs Monte Carlo, Variance Gamma call | 37.90 | 37.84, 95% CI [36.60, 39.07] |
| Carr–Madan vs Monte Carlo, Kou call | 24.45 | 25.06, 95% CI [24.10, 26.02] |
| Carr–Madan vs Monte Carlo, Merton call | 20.92 | 21.52, 95% CI [20.52, 22.52] |
| CONV, Black–Scholes call with a vanishing barrier | 11.9385 | 11.9385, closed form |
| CONV, monthly down-and-out call (B = 80, K = 95) | 11.8683 | 11.860 ± 0.047, Monte Carlo (400,000 paths) |
| θ-method PDE, Black–Scholes call (S₀ = 1, K = 0.95, σ = 50%) | 0.2189 | 0.2189, closed form |
| PSOR, American put (same parameters) | 0.1680 | 0.16798, binomial tree (20,000 steps) |

## Running it

```matlab
cd("CARR-MADAN METHOD")
MAIN_PRICING_CARR_MADAN   % set distr = 1..5 to choose the model
```

Requirements: MATLAB with the Statistics and Machine Learning Toolbox, used for random draws and `normfit` in the
Monte Carlo part, and the Financial Toolbox, used for `blsprice` in some PDE checks. The Fourier, CONV and PDE codes
also run in GNU Octave (apart from the final `blsprice` comparison).

## References

- P. Carr, D. Madan (1999). *Option valuation using the fast Fourier transform.* Journal of Computational Finance.
- R. Lord, F. Fang, F. Bervoets, C. W. Oosterlee (2008). *A fast and accurate FFT-based method for pricing
  early-exercise options under Lévy processes.* SIAM Journal on Scientific Computing.
- F. Longstaff, E. Schwartz (2001). *Valuing American options by simulation: a simple least-squares approach.*
  Review of Financial Studies.
- R. Cont, P. Tankov (2004). *Financial Modelling with Jump Processes.* Chapman & Hall.
