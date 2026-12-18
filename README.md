# HRG — Hyperparameter Rigidity Gradient

Data and reproducibility package for the paper:

> **From Translation Equivalence Types to Decoding Parameters: The Hyperparameter Rigidity Gradient in Low, Medium, and High Resource Languages**
> H. Shariati (University of Isfahan), M. Mohammadamini (Avignon University)

---

## What this repository is

This repository contains the dataset, human ratings, model outputs, and
documentation for a controlled experiment on **TranslateGemma 4B** translating
100 items from Sorani Kurdish (low-resource), Persian (medium-resource), and
French (high-resource) into English under five equivalence-specific
hyperparameter settings.

The central finding is the **Hyperparameter Rigidity Gradient (HRG)**: a model's
sensitivity to decoding-hyperparameter change is conditioned by the language's
composite resource-and-training-exposure level. Kurdish output shifts 6–10× more
than Persian or French under an identical parameter change (median token-level
Levenshtein ratio 0.271 vs 0.043 and 0.027; KU vs FA p = 1.1×10⁻⁹; KU vs FR
p = 1.5×10⁻¹⁰; FA vs FR n.s.), while 44–45% of medium- and high-resource
language outputs are byte-identical to their defaults.

A second finding is the **type-conditioned tradeoff**: optimization is not a
monotonic improvement. Denotative fidelity degrades in all three languages,
Connotative BERTScore improves for Kurdish, and the one substantive
clean-baseline degradation is French Text-Normative (chrF −3.66 on
acceptable-baseline items).

---

## Repository structure

```text
HRG/
├── README.md
├── data/
│   ├── raw/
│   │   └── koller_eval_set_13_anonymized.xlsx   # mother file (100 items, 2 sheets)
│   ├── processed/                               # analysis-ready exports (added later)
│   └── metadata/
│       └── data_dictionary.md                   # column-by-column documentation
├── code/                                        # reproducibility scripts
├── results/
│   ├── tables/
│   └── figures/
└── docs/