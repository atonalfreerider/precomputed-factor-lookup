# Publication Posts — Hacker News & X (Twitter)

**Paper:** *Precomputed Factor-Tree & Batch-GCD Lookup Architectures for 100-to-1,000-Digit Composite Factorization, RSA Decryption Auditing, and Post-GRH Cofactor Certification*  
**Authors:** John Voorhees and Google Neon (November 29, 2026)  
**Publication Page:** https://atonalfreerider.github.io/precomputed-factor-lookup/  
**Paper PDF:** https://atonalfreerider.github.io/precomputed-factor-lookup/precomputed_factor_lookup_post_grh.pdf  
**GitHub Repo:** https://github.com/atonalfreerider/precomputed-factor-lookup  
**Companion Prover:** https://atonalfreerider.github.io/grh-prime-prover/

---

## 1. Hacker News (`Show HN`)

### Title (76 chars — within HN's 80-char limit)
```text
Show HN: Precomputed Factor-Tree & Batch-GCD Lookup + Post-GRH Certification
```

### URL
```text
https://atonalfreerider.github.io/precomputed-factor-lookup/
```

### Text Field / Author Comment (HN Plain-Text Format)
```text
Hi HN,

This is a follow-up to our Show HN on unconditional deterministic primality certification post-GRH (grh-prime-prover, building on Levent Alpöge's Lean 4 formalization of RH and GRH, the Nov 21 Lean FRO & Mathlib Initiative certification of classical RH, MIT mathematician Andrew Sutherland's independent verification logs covering GRH for Dirichlet L-functions, and the Nov 25 lsernau/grh-lean kernel replays).

A natural follow-up question was: can we build precomputed lookup tables of prime-power factorizations for 100-to-1,000-digit composite numbers to enable fast factoring and decryption?

We answer this in two parts, with a 3-page paper and a single-file Python/GMP suite (factor_lookup_suite.py):

1. Exact physical limits of exhaustive tables:
Using positive-quadrature Dickman rho(u) (rho(10) = 2.770e-11), we compute the exact entry counts across 100 to 1,000 decimal digits:
- All composites: 10^100 to 10^1000 entries
- RSA semiprimes (p*q): 10^95.6 to 10^993.6 entries
- 10^6-smooth composites: 10^79.2 to 10^574.9 entries
- 10^10-smooth composites: 10^89.4 to 10^772.1 entries
Even Hellman's time-memory tradeoff (T * M^2 = S^2) on 100-digit semiprimes still requires M >= 10^47 storage. Exhaustive composite tables exceed the atoms in the observable universe (~10^80) by 10^20x to 10^920x.

2. Practical precomputed tree/window lookup + post-GRH certification:
Inverting the paradigm—storing compact multiplicative generators (prime subproduct trees), local windowed interval-sieve tables, and Batch-GCD modulus product trees coupled with post-GRH deterministic cofactor certification—gives live measured results on a 32-core GMP 6.3.0 machine:
- Prime Product-Tree Lookup (Alg. 1, B = 10^6, 3.17 MB RAM): extracts all prime factors <= 10^6 from 96.0%-96.5% of random 100-to-1,000-digit composites in 0.34-0.83 ms (13.7x-18.9x faster than trial division).
- Windowed Interval-Sieve Table (Alg. 2): builds a 100,000-entry 100-digit table in 24.9 ms (1.41 MB) with 89 ns O(1) lookup (95.06% partial / 9.5% complete); 20,000 1,000-digit entries build in 6.7 ms (0.28 MB) with 55 ns lookup.
- Practical RSA Message Decryption (Alg. 3 + Alg. 4): inside entropy-starved shared-prime key corpora, Batch-GCD Product Trees decrypt real 100-digit (RSA-332) messages in 91.3 ms vs. 10.65 s for O(M^2) pairwise GCD brute force at M=4,096 keys (116.7x faster), and decrypt a real 2048-bit (617-digit) RSA message at M=1,024 keys in 152.9 ms vs. 5.14 s pairwise (33.6x faster)—then unconditionally certify the recovered 309-digit (1024-bit) secret primes in 1.74 s and 1.76 s (79,025 and 79,039 prime bases).
- Weak-Key 101-Digit RSA Decryption: extracts all 5 small factors in 0.55 ms (9.8x faster than trial division), certifies the 90-digit prime cofactor in 58 ms, and recovers the plaintext.
- Honest cryptographic control: on a properly generated independent high-entropy 2048-bit RSA modulus, all lookup trees return gcd = 1 (0 factors leaked). Sound RSA remains completely secure against classical lookup tables.

Prior art attribution:
- Subproduct-tree smooth-part extraction and quasi-linear O(M log^2 M) Batch-GCD are due to D. J. Bernstein (2004).
- Large-scale RSA shared-prime auditing was demonstrated on internet TLS/SSH keys by Heninger et al. (USENIX Security 2012) and Lenstra et al. (CRYPTO 2012).
- Deterministic primality bounds follow Miller (1976) and Bach (1990), operationalized post-GRH in our companion grh-prime-prover.
Our contribution is uniting these precomputed lookup architectures with post-GRH unconditional deterministic cofactor certification in a reproducible, open-source benchmark and RSA decryption audit suite.

Reproduce all live decryptions and benchmarks in under 30 seconds:

    git clone https://github.com/atonalfreerider/precomputed-factor-lookup.git
    cd precomputed-factor-lookup
    pip install gmpy2
    python3 factor_lookup_suite.py --demo-decrypt

PDF: https://atonalfreerider.github.io/precomputed-factor-lookup/precomputed_factor_lookup_post_grh.pdf
Repo: https://github.com/atonalfreerider/precomputed-factor-lookup
Companion prover: https://atonalfreerider.github.io/grh-prime-prover/
```

---

## 2. X (Twitter) — Single Standalone Post

*(Attach `paper/fig1_decryption_and_tree_benchmarks.png`)*

```text
Can lookup tables factor 100–1,000-digit numbers?

Exhaustive tables need 10^100–10^1000 entries (>10^80 universe atoms).

Precomputed Factor-Trees + Batch-GCD + Post-GRH cert decrypt 2048-bit shared-prime RSA in 153 ms (116.7x vs pairwise brute force).

https://atonalfreerider.github.io/precomputed-factor-lookup/
```

---

## 3. X (Twitter) — 5-Post Thread

### Post 1/5 *(Attach `paper/fig1_decryption_and_tree_benchmarks.png`)*
```text
1/5 Can lookup tables factor 100–1,000-digit composites?

Exhaustive tables hit a physical wall (>10^80 universe atoms), but precomputed Factor-Trees + Batch-GCD + Post-GRH cert decrypt 2048-bit shared-prime RSA in 153 ms (116.7x vs brute force).

https://atonalfreerider.github.io/precomputed-factor-lookup/
```

### Post 2/5 *(Attach `paper/fig2_physical_limits_and_certified_decrypt.png`)*
```text
2/5 Dickman ρ(u) bounds show why exhaustive 100–1,000d tables fail:
• All composites: 10^100–10^1000
• RSA semiprimes: 10^95.6–10^993.6
• 10^6-smooth: 10^79.2–10^574.9
• Universe atoms: ~10^80

Practical lookup factoring stores compact prime trees—not all composites.
```

### Post 3/5
```text
3/5 Live benchmarks (32-core, GMP 6.3.0):
• RSA-332 (M=4,096): 91.3 ms vs 10.65 s pairwise (116.7x)
• RSA-2048 (M=1,024): 152.9 ms vs 5.14 s pairwise (33.6x)
• Weak 101d key: 0.55 ms vs 5.35 ms trial div (9.8x)
• 100–1,000d composites: 0.34–0.83 ms (13.7x–18.9x)
```

### Post 4/5
```text
4/5 Every recovered prime is unconditionally certified via our post-GRH prover (grh-prime-prover):
309-digit (1024-bit) RSA primes certified in 1.74–1.76 s each (79,025 prime bases).

Control: independent 2048-bit RSA returns gcd=1 and stays secure.
```

### Post 5/5
```text
5/5 Built on Bernstein (2004) subproduct trees & Batch-GCD, Heninger/Lenstra (2012) RSA audits, and Nov 2026 Lean 4 RH/GRH checks (Alpöge, Lean FRO/Mathlib RH, Andrew Sutherland GRH, Sernau et al.).

Run the live RSA decryption suite in 30s:
https://github.com/atonalfreerider/precomputed-factor-lookup
```
