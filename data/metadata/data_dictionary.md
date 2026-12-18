# Data Dictionary — Koller Evaluation Set 13

This document describes the structure, provenance, and column semantics of
`data/raw/koller_eval_set_13_anonymized.xlsx`, the mother file for the
Hyperparameter Rigidity Gradient (HRG) study.

- **File:** `data/raw/koller_eval_set_13_anonymized.xlsx`
- **Sheets:** `00_Metadata` (experiment provenance), `01_Translations` (the 100 items)
- **Items:** 100 = 20 × 5 equivalence types (Denotative, Connotative, Text-Normative, Pragmatic, Formal-Aesthetic)
- **Source language:** Sorani Kurdish (ckb / ku); **Target language:** English (en)
- **Model:** TranslateGemma 4B (Gemma3ForConditionalGeneration), BF16, CPU-only, seed 42
- **Privacy:** rater and expert names were anonymized before release (Rater X / Y / Z; "French Expert Approved"; "Persian Approved"). The master file with real names is kept privately by the authors.

---

## Sheet 1 — `00_Metadata`

A two-column `Key | Value` table recording the experiment provenance (model,
framework versions, hardware, seed, run files, known issues). Notable keys:

| Key | Meaning |
|---|---|
| `Experiment` | Run identifier |
| `Model` | `TranslateGemma 4B (Gemma3ForConditionalGeneration)` |
| `Framework` / `PyTorch` / `Python` | Software versions used |
| `Device` / `CPU_Capability` / `Model_Dtype` | Hardware and precision |
| `Experiment_Seed` | Fixed random seed (42) |
| `Source_Language` / `Target_Language` | ckb→en |
| `Dataset` / `Dataset_Balance` | Koller Evaluation Set 13; 20×5 |
| `Run3_*` / `Run4_*` | Run-level status and caveats |
| `eos_token_id_used` / `pad_token_id_used` | Tokenizer settings |
| `Decoding_Note` | Custom penalty processor used in Run 3 |
| `CAUSE-06_Resolution` | Truncation falsified (0/100 at cap) |

---

## Sheet 2 — `01_Translations`

One row per item (100 rows). Columns are grouped below.

### Item definition

| Column | Name | Description |
|---|---|---|
| A | `ID` | Item identifier, e.g. `DEN-001` (prefix = equivalence type: DEN, CON, TXT, PRG, FOR) |
| B | `Equivalence_Type` | Koller type: Denotative, Connotative, Text-Normative, Pragmatic, Formal-Aesthetic |
| C | `Sorani_Source` | Source sentence in Sorani Kurdish |
| D | `Primary_Gold_Reference` | Primary human English reference |
| E | `Alternative_Valid_Reference` | Second valid English reference |

### Kurdish output conditions and ratings

| Column | Name | Description |
|---|---|---|
| F | `TranslateGemma_Native_HF_Default_Output` | Kurdish → English, default decoding |
| G–I | `Rater X/Y/Z Comparing_Native Default_ToGold_Reference` | Human ratings of F vs. gold reference (scale below) |
| J | `Translation_Output_Run1_Revesed_Above_Default` | Run 1 (reversed-order upward shift) output |
| K–M | `Rater X/Y/Z Comparing_Reversed_Above_ToNative_Default` | Ratings of J vs. default |
| N | `Translation_Output_Run2_Revesed_Below_Default` | Run 2 (reversed-order downward shift) output |
| O–Q | `Rater X/Y/Z Comparing_Reversed_Below_ToNative_Default` | Ratings of N vs. default |
| R | `Run3_Optimized_Kurdish_EN` | Equivalence-optimized Kurdish output (Run 3) |
| S–U | `Rater X/Y/Z Comparing_Optimized Kurdish_ToNativeHF_Default` | Ratings of R vs. default |

### French (high-resource) conditions

| Column | Name | Description |
|---|---|---|
| V | `French_Translation_High-resource` | Human French translation (reference) |
| W | `French Expert Approved` | Anonymized expert approval label |
| X | `Run3_Native_Default_EN_French_Translation` | Model output for French→English, default |
| Y–AA | `Rater X/Y/Z Comparing_Default_Translation_OfFrench_ToKurdish` | Ratings of X vs. Kurdish default |
| AB | `Run1_Optimized_French_Translation` | Optimized French→English output |
| AC–AE | `Rater X/Y/Z Comparing_Optimized_Translation_OfFrench_ToFrenchDefault` | Ratings of AB vs. French default |

### Persian (medium-resource) conditions

| Column | Name | Description |
|---|---|---|
| AF | `Persian_Translation_Medium-resource` | Human Persian translation (reference) |
| AG | `Persian Approved` | Anonymized expert approval label |
| AH | `Persian_Native_Default_Translation` | Model output for Persian→English, default |
| AI–AK | `Rater X/Y/Z Comparing_Persian_Default_Translation_ToKurdishD` | Ratings of AH vs. Kurdish default |
| AL | `Persian_Optimized_Translation` | Optimized Persian→English output |
| AM–AO | `Rater X/Y/Z Comparing_Persian_Optimized_Translation_ToPersian_Default` | Ratings of AL vs. Persian default |

---

## Rating scale (all `Rater *` columns)

Ordinal, five levels:

| Label | Value |
|---|---|
| Significant Degradation | −2 |
| Slight Degradation | −1 |
| No Change | 0 |
| Slight Improvement | +1 |
| Significant Improvement | +2 |

Inter-rater reliability is reported in the paper: at-least-two-rater agreement ≥ 99% of items; Krippendorff's α 0.664–0.848; Gwet's AC1 0.666–0.952. Two comparisons flagged LOW on α (C1, C6) were diagnosed as prevalence artifacts.

---

## Evaluation conditions (paper Section 3.4)

| ID | Comparison |
|---|---|
| C1 | Native default output vs Sorani source (baseline fidelity) |
| C2 | Run 1 (reversed-order upward shift) vs native default |
| C3 | Run 2 (reversed-order downward shift) vs native default |
| C4 | Optimized Kurdish output vs native default |
| C5 | French default output vs native Kurdish default |
| C6 | French optimized output vs French default |
| C7 | Persian default output vs native Kurdish default |
| C8 | Persian optimized output vs Persian default |

---

## Automatic metrics (paper Section 3.5)

Computed per output against the gold reference: SacreBLEU (sentence-level),
chrF, TER (reported quality-oriented, higher = better), BERTScore-F1
(roberta-large, layer 17). Designated primary metric per type:
Denotative → SacreBLEU; Connotative → BERTScore-F1; Text-Normative → chrF;
Pragmatic → BERTScore-F1; Formal-Aesthetic → chrF.

## Drift / token-shift measures (paper Section 3.6)

Character-level Levenshtein ratio, token-level Levenshtein ratio, token-set
Jaccard similarity, byte-identical flag, and a six-way drift classifier
(number substitution, entity renaming, content addition, content omission,
register/style shift, no substantive change).

---

## Notes and caveats

- `Run3_Known_Issue`: Run 3 is retained as evidence of parameter-induced hallucination (stacked truncation, custom penalties, beam-search multinomial sampling with `do_sample=True`). See `00_Metadata`.
- Column names in the mother file retain their original spelling (e.g. `Revesed`), which is preserved verbatim for provenance.
- The mother file is the authoritative source; derived, analysis-ready tables are added under `data/processed/` and `results/`.