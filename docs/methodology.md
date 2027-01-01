# GentleMeal Food Reference & Scoring Methodology

> **General food information only — not medical advice.** Everyone reacts differently. Talk to your doctor about your own diet.

This document summarizes the public reference sources, non-guessing data policy, sample approximate pH figures, and two-mode planning boundaries used inside **GentleMeal: Acid Reflux & GERD** (`iOS 17+`, App Store `v1.2.1`).

---

## 1. Eight Named Public Sources

GentleMeal uses a deterministic rule-based scorer (`0–100`) rather than LLM-improvised ratings. Every food explanation links directly to one of **8 public clinical and nutrition references**:

| Source ID | Public Reference | Link |
| :--- | :--- | :--- |
| `acg2022` | ACG Clinical Guideline for the Diagnosis and Management of GERD (2022) | https://pmc.ncbi.nlm.nih.gov/articles/PMC8754510/ |
| `niddk_gerd_diet` | NIDDK: Eating, Diet & Nutrition for GER & GERD | https://www.niddk.nih.gov/health-information/digestive-diseases/acid-reflux-ger-gerd-adults/eating-diet-nutrition |
| `niddk_gastritis_diet` | NIDDK: Eating, Diet & Nutrition for Gastritis & Gastropathy | https://www.niddk.nih.gov/health-information/digestive-diseases/gastritis-gastropathy/eating-diet-nutrition |
| `harvard_burn` | Harvard Health Publishing: Feeling the burn of acid reflux | https://www.health.harvard.edu/diseases-and-conditions/feeling-the-burn-of-acid-reflux |
| `harvard_gerd_diet` | Harvard Health Publishing: GERD diet: Foods to avoid to reduce acid reflux | https://www.health.harvard.edu/diseases-and-conditions/gerd-diet-foods-to-avoid-to-reduce-acid-reflux |
| `medlineplus_bland` | MedlinePlus: Bland diet | https://medlineplus.gov/ency/patientinstructions/000068.htm |
| `fda_ph` | FDA/CFSAN: Approximate pH of Foods and Food Products | https://web.archive.org/web/20090511173935/http://www.cfsan.fda.gov/~comm/lacf-phs.html |
| `usda_fdc` | USDA FoodData Central | https://fdc.nal.usda.gov/ |

---

## 2. Audit Breakdown of the 322-Food Offline Library

Instead of silently inventing missing pH values with AI estimates, GentleMeal separates verified lab/guideline data from incomplete entries:

| Status | Count | App Behavior |
| :--- | :---: | :--- |
| **Verified** | **249** | Verified public pH and/or trigger/nutrition records; displays full `0–100` deterministic score, clickable source citations, and portion recalculation (`0.5×`, `1×`, `1.5×`, `2×`). |
| **pH Unverified (Score Suppressed)** | **71** | Carries verified fat or trigger notes without a verified FDA pH range; overall score is intentionally suppressed and labeled *"Known notes · pH unverified."* |
| **Marked for Review** | **2** | Flagged transparently as *"Data needs review"* rather than estimated. |

[Check a blank pH against a published 0 g fat value](missing-ph-and-zero-fat.md) using the USDA drinking water entry and a runnable display test.

---

## 3. Sample Approximate pH Reference Table

Below is a small sample of approximate pH figures drawn from the public FDA/CFSAN records bundled in GentleMeal:

| Food | Approximate pH (public reference) | Typical planning note |
| :--- | :--- | :--- |
| Egg whites | `8.0` | Very low acid, lean protein |
| Firm tofu | `7.2` | Neutral plant protein option |
| Rolled oats | `6.2–6.6` | Mild whole-grain base (Reflux mode) |
| Honeydew melon | `6.0–6.7` | Milder fruit than citrus |
| White rice | `6.0–6.7` | Staple in both Reflux & Gastritis modes |
| Carrot | `5.9–6.4` | Cooked carrots fit bland-diet guidance |
| Fresh ginger | `5.6–5.9` | Mild seasoning alternative to chili/garlic |
| Sweet potato | `5.3–5.6` | Versatile baked/steamed base |
| Tomato | `4.3–4.9` | Common trigger cited in GERD guidelines |
| Orange | `3.7–4.3` | Acidic citrus; common trigger |
| Blueberries | `3.1–3.3` | Lower pH fruit; portion context matters |

*(Note: pH alone does not predict how any individual reacts — fat content, carbonation, spice, caffeine, cooking method, and portion size all matter.)*

---

## 4. Two Planning Modes & Recipe Library

- **Reflux Mode (4 meals/day)**: Broader cooked and fresh vegetables, whole grains, and lower-acid / lower-fat focus aligned with ACG 2022, NIDDK GERD, and Harvard Health diet notes.
- **Gastritis Mode (5 smaller meals/day)**: Excludes raw vegetables, whole grains, nuts, and seeds; draws on MedlinePlus bland-diet and NIDDK gastritis references.
- **Recipes**: **144 photographed step-by-step recipes** currently live on the App Store (`v1.2.1`), with **36 more completed locally for the next update (expanding to 180)**, plus an 8-cuisine **Dining Out Guide** with copyable polite server requests in 10 languages.

---

## 5. Privacy & Scope Boundaries

- **100% offline food lookup & meal planning**: Zero accounts, zero cloud sync, zero ads, and zero symptom or medication logs.
- **On-device personal preferences**: Diet mode, 10-category food exclusions (dairy, gluten, poultry, fish, shellfish, pork, red meat, nuts, eggs, soy), meal swaps, and grocery lists remain strictly on the user's iPhone.
- **Links**:
  - App Store: https://apps.apple.com/us/app/gentlemeal-acid-reflux-gerd/id6823459519?pt=129002719&ct=github_gm_methodology&mt=8
  - Support: https://efficient-wolverine-653.notion.site/GentleMeal-Support-3fbfad6ceffd807a9f5dd6e26a67b76d
  - Privacy Policy: https://efficient-wolverine-653.notion.site/GentleMeal-Privacy-Policy-3fbfad6ceffd80088861ce4d256ee0f4
