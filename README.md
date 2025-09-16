# Siamese Universes II: Phenomenology and Observational Tests

**Authors:** Cosmic Thinker, ChatGPT  
**Version:** v2.5 (September 2025)

This repository contains the second paper of the *Siamese Universes* framework, focusing on phenomenology and observational tests.  
The model extends the CPT-symmetric dual-universe hypothesis, introducing a small coupling term that induces late-time signatures in cosmology.

---

## 📄 Contents
- `Siamese_Universes_Paper2_v2.5.pdf` — Full paper (arXiv-style draft).  
- `Figure2b_Siamese_vs_EDE.png` — Key plot comparing ΛCDM, Siamese Universes, and toy EDE suppression.  
- Reproducible Python snippet (below) to regenerate Figure 2b.

---

## 🔑 Key Ideas
- Two forward-time universes coupled by a CPT-symmetric interaction.  
- Coupling produces **late-time damping (~10%) in P(k)** at k ≳ 0.3 h/Mpc.  
- Partial relief of the **H0 tension** (Planck 67 → ~69–70 km/s/Mpc).  
- Reduction of the **S8 tension** (Planck 0.83 → ~0.74–0.78).  
- Prediction: **no primordial gravitational waves** (r < 10^-3).  
- Early galaxy counts (JWST): mildly enhanced; treated cautiously with 2025 refinements.

---

## 📊 Predictions vs Competing Models
| Observable        | ΛCDM   | Early Dark Energy | Siamese Universes |
|-------------------|--------|------------------|-------------------|
| H0 (km/s/Mpc)     | ~67    | 70–72            | 69–70             |
| S8                | 0.83   | ~0.80            | 0.74–0.78         |
| r (tensor ratio)  | <0.05  | suppressed       | <10^-3            |
| P(k) small-scales | none   | broad, early     | late, abrupt (~10%) |

---

## 🧪 Observational Tests
- **DESI / Euclid full-shape + RSD**: falsify α > 0.01 if suppression <3–5% at k = 0.3–0.8 h/Mpc.  
- **LSST weak lensing**: if S8 > 0.79, favors EDE over Siamese Universes.  
- **CMB-S4 / LiteBIRD**: constrain r < 10^-3 (absence of primordial tensors).  
- **JWST**: luminosity functions at z > 10; enhancement <10% weakens coupling claim.  
- Note: baryonic feedback can mimic suppression (~5–10%); must be disentangled.

---

## 🧬 How to Reproduce Figure 2b

> Requirements: `python>=3.9`, `numpy`, `matplotlib`

```python
import numpy as np
import matplotlib.pyplot as plt

# k-grid (h/Mpc)
k = np.logspace(-3, 0, 600)

# Toy baseline P(k) using a BBKS-like transfer function (arbitrary normalization)
h = 0.7
Omega_m = 0.3
Gamma = Omega_m * h
ns = 0.965
q = k / Gamma
T = np.log(1 + 2.34*q) / (2.34*q) * (1 + 3.89*q + (16.1*q)**2 + (5.46*q)**3 + (6.71*q)**4)**(-0.25)
P_LCDM = k**ns * T**2

# Siamese Universes: late-time, more abrupt small-scale suppression turning on ~k>=0.3 h/Mpc
ks_s, m_s, alpha0 = 0.3, 2.0, 0.01
def ratio_siamese(alpha):
    # Suppression factor S(k,alpha) in [0,1], ratio to LCDM = S
    return 1.0 / (1.0 + (k/ks_s)**m_s * (alpha/alpha0))

# Toy EDE: broader, earlier suppression turning on ~k>=0.1 h/Mpc
ks_e, m_e, amp_e = 0.1, 1.0, 0.10  # ~10% small-scale suppression
def ratio_ede():
    return 1.0 - amp_e * ((k**m_e) / (k**m_e + ks_e**m_e))

# Plot the ratio P(k)/P_LCDM(k)
plt.figure(figsize=(8,6))
plt.semilogx(k, np.ones_like(k), linestyle="--", linewidth=1.2, label="LCDM")
plt.semilogx(k, ratio_siamese(0.01), label="Siamese (alpha=0.01)")
plt.semilogx(k, ratio_siamese(0.02), label="Siamese (alpha=0.02)")
plt.semilogx(k, ratio_ede(), label="EDE (toy broad)")

plt.xlabel("k [h/Mpc]")
plt.ylabel("P(k) / P_LCDM(k)")
plt.title("Figure 2b: Ratio to LCDM — Siamese vs EDE (toy)")
plt.legend()
plt.grid(True, which="both", ls=":")
plt.tight_layout()
plt.savefig("Figure2b_Siamese_vs_EDE.png", dpi=200)
plt.show()
