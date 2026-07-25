# Fixed-Income-Bond-Risk-Analysis
Excel-based bond pricing and interest rate risk analysis using Duration, Convexity, DV01 and yield stress testing.
# Bond Pricing & Interest Rate Risk Analysis

## Overview

This project develops an Excel-based fixed-income model to value a bond and analyze its sensitivity to changes in yield.

The analysis covers:

- Bond pricing using discounted cash flows
- Yield to Maturity (YTM)
- Macaulay Duration
- Modified Duration
- Convexity
- DV01 / PVBP
- Yield stress testing
- Comparison between exact bond prices and Duration / Convexity approximations

---

## Bond Characteristics

| Parameter | Value |
|---|---:|
| Face Value | €100 |
| Coupon Rate | 4.00% |
| Annual Coupon | €4 |
| Maturity | 10 years |
| Initial YTM | 5.00% |
| Bond Price | €92.28 |

The bond trades below par because its coupon rate is lower than its yield to maturity.

---

## 1. Bond Pricing

The bond price is calculated as the present value of all future cash flows:

P = Σ CFₜ / (1 + YTM)ᵗ

Each coupon and the final principal repayment are discounted using the bond's YTM.

Initial bond price:

**€92.28**

The fundamental price-yield relationship is:

**YTM ↑ → Bond Price ↓**

**YTM ↓ → Bond Price ↑**

---

## 2. Macaulay Duration

Macaulay Duration measures the weighted average timing of the bond's discounted cash flows.

D_Mac = Σ[t × PV(CFₜ)] / P

Result:

**Macaulay Duration ≈ 8.36 years**

---

## 3. Modified Duration

Modified Duration measures the first-order sensitivity of the bond price to changes in yield.

D_Mod = D_Mac / (1 + YTM)

Result:

**Modified Duration ≈ 7.96**

Price sensitivity approximation:

ΔP / P ≈ −D_Mod × ΔYTM

A +100 bps increase in yield therefore produces an approximate price decline of 7.96% using Duration alone.

---

## 4. Convexity

Duration provides a local linear approximation of the price-yield relationship.

However, the actual relationship is convex.

Convexity introduces a second-order correction:

ΔP / P ≈ −D_Mod × Δy + 0.5 × Convexity × (Δy)²

Result:

**Convexity ≈ 78.29**

This improves the estimated bond price when yield changes become larger.

---

## 5. DV01

DV01 measures the approximate monetary impact of a 1 basis point change in yield.

1 bp = 0.01% = 0.0001

DV01 ≈ Price × Modified Duration × 0.0001

DV01 ≈ 92.28 × 7.96 × 0.0001

**DV01 ≈ €0.073 per €100 face value**

---

## 6. Yield Stress Testing

The model evaluates the bond under several yield scenarios.

| Rate Shock | YTM | Exact Bond Price |
|---:|---:|---:|
| -100 bps | 4.00% | €100.00 |
| -50 bps | 4.50% | €96.04 |
| -25 bps | 4.75% | €94.13 |
| 0 bp | 5.00% | €92.28 |
| +25 bps | 5.25% | €90.47 |
| +50 bps | 5.50% | €88.71 |
| +100 bps | 6.00% | €85.28 |

For each scenario, the project compares:

1. Exact Bond Price
2. Duration Estimate
3. Duration + Convexity Estimate

The comparison illustrates why Convexity improves the approximation for larger yield movements.

---

## Key Takeaways

- Bond prices and yields move inversely.
- Macaulay Duration measures the weighted timing of cash flows.
- Modified Duration measures first-order interest-rate sensitivity.
- Convexity captures the curvature of the price-yield relationship.
- DV01 translates yield sensitivity into a monetary risk measure.
- Stress testing evaluates the impact of different yield scenarios.

---

## Tools

- Microsoft Excel
- VBA (if implemented)
- Fixed Income Analytics
- Interest Rate Risk Analysis

---

## Disclaimer

This project was developed for educational and portfolio purposes and does not constitute investment advice.
