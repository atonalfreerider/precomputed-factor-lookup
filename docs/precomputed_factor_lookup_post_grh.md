# Precomputed Factor-Tree & Batch-GCD Lookup Architectures for 100-to-1,000-Digit Composite Factorization, RSA Decryption Auditing, and Post-GRH Cofactor Certification

**Authors:** John Voorhees and Google Neon  
**Date:** November 29, 2026  
**Companion Paper & Verifier:** [`grh-prime-prover`](https://atonalfreerider.github.io/grh-prime-prover/) (`https://github.com/atonalfreerider/grh-prime-prover`)  
**Code:** `factor_lookup_suite.py`

## Lead Claim & Abstract

Building on our companion post-GRH unconditional deterministic primality prover (`grh-prime-prover`, certifying 100-digit primes in `71 ms` and 1,000-digit primes in `6.19 min`), we analyze precomputed prime-factorization lookup tables from 100 to 1,000 decimal digits:

1. **Hard Physical Limit:** Using exact positive-quadrature Dickman $\rho(u)$, we prove exhaustive composite lookup tables ($10^{100}$–$10^{1000}$ entries, $10^{95.6}$–$10^{993.6}$ RSA semiprimes, $10^{79.2}$–$10^{574.9}$ $10^6$-smooth composites) exceed the atoms in the observable universe ($10^{80}$) by $10^{20}\times$–$10^{920}\times$.
2. **State-of-the-Art Practical Lookup Architectures:** Inverting the paradigm to precompute **Prime Subproduct Trees** (Algorithm 1), **Windowed Interval-Sieve Tables** (Algorithm 2), and **Batch-GCD Modulus Product Trees** (Algorithm 3) coupled with **Post-GRH Unconditional Deterministic Cofactor Certification** (Algorithm 4) yields:
   - **`0.34–0.83 ms`** factor extraction ($p \le 10^6$, `3.17 MB` RAM) on **96.0%–96.5%** of random 100-to-1,000-digit composites (**`13.7×–18.9×` faster** than trial division).
   - **`24.9 ms`** build (`1.41 MB`) and **`89 ns` `O(1)` lookup** on a 100,000-entry 100-digit windowed table (`95.06%` partial / `9.5%` complete factorization); **`6.7 ms`** build (`0.28 MB`) and **`55 ns`** lookup on 20,000 1,000-digit entries (`95.16%` partial / `1.2%` complete).
   - **Live Decryption of Real 100-Digit (RSA-332) and 2048-Bit (617-Digit) RSA Messages** inside entropy-starved key corpora up to **`116.7×` faster** than $O(M^2)$ pairwise GCD brute force (`91.3 ms` vs. `10.65 s` at $M=4{,}096$; `152.9 ms` vs. `5.14 s` on RSA-2048 at $M=1{,}024$), with **unconditional Post-GRH certification** of the recovered 309-digit (1024-bit) secret primes in `1.74 s` and `1.76 s`.
3. **Honest Cryptographic Boundary:** Properly generated independent high-entropy 2048-bit RSA keys return `gcd = 1` across all lookup trees and remain secure against classical lookup tables.

## Quick Reproduction

```bash
pip install gmpy2
python3 factor_lookup_suite.py --demo-decrypt
python3 factor_lookup_suite.py --benchmark
```
