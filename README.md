# Marathi Handwritten OCR

Reading handwritten Marathi (Devanagari) shop ledgers with very little labelled data, using a data engine of synthetic text, pseudo-labels and VLM-assisted cleanup.

> **Status:** 🚧 In progress (research project, early stage). Targeting a research paper.

## Problem
Small kirana shops record credit sales in handwritten Marathi ledgers. Entries get lost, reminders are never sent, and the shop has no digital record. Handwritten Devanagari OCR is hard, and there is very little labelled data for it.

## Research question
**Can a data engine (synthetic handwriting, consensus pseudo-labels and VLM-assisted cleanup) make up for scarce labelled data in handwritten Marathi OCR?**

## Approach
```
Small labelled seed set
        │
        ▼
Synthetic Devanagari text  ──►  Train TrOCR  ──►  Pseudo-label unlabelled pages
(fonts, augmentation,                │                     │
 handwriting styles)                 │          Consensus across several models
                                     │                     │
                                     │          VLM-assisted cleanup of disagreements
                                     │                     │
                                     └──────◄── Retrain on the grown dataset
```
Then extract structured records (customer, amount, date) from the recognised text.

## Experiments (planned)
- Accuracy vs. dataset size at each round of the data engine
- Ablation: synthetic only / + pseudo-labels / + VLM cleanup
- Comparison against a general-purpose VLM baseline
- Metrics: character error rate (CER), word error rate (WER), field-extraction accuracy

## Tech stack
PyTorch · Hugging Face Transformers (TrOCR) · Vision-Language Models · OpenCV · Python

## Roadmap
- [ ] Collect and label a seed set of ledger pages (with permission)
- [ ] Synthetic Devanagari text generator
- [ ] TrOCR baseline
- [ ] Pseudo-labelling with multi-model consensus
- [ ] VLM-assisted cleanup
- [ ] Field extraction (customer, amount, date)
- [ ] VLM baseline comparison
- [ ] Paper draft

## Results
_To be added._

## Data and privacy
Ledger pages are used only with the shop owner's permission. Names and phone numbers are anonymised before any data or examples are published.

## Author
**Yashraj Chaudhari** · [LinkedIn](https://www.linkedin.com/in/yashraj-b-chaudhari-/) · [GitHub](https://github.com/Yashraj-Chaudhari)
