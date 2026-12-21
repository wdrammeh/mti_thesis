# Retrieval-Augmented Generation Using Qwen3-4B for Biomedical Question Answering Under Knowledge Updates

Code, notebooks and data identifiers for my master's thesis of Information Technology (MTI) Program, Faculty of Computer Science, Universitas Pembangunan Nasional "Veteran" Jawa Timur.

## What this research is about

Teams that build domain-specific question-answering systems must choose between adapting a language model with fine-tuning (here QLoRA) and giving a frozen model retrieved documents (Retrieval-Augmented Generation, RAG). The thesis compares the two under small-model, resource-constrained conditions on the biomedical benchmark **PubMedQA**, and asks three questions:

1. Which approach answers more accurately (macro-F1, accuracy)?
2. What do they cost (indexing and training time, latency, GPU memory), in the first build and in an update?
3. How do they handle facts that are added or altered after the system was built (knowledge staleness), and do they keep answering the original questions?

## Repository layout

```
.
├── README.md
├── .gitignore
└── pilot/                  Pilot study (completed)
    ├── MTI_Pilot_QLoRA_RAG: primary evaluation notebook (.ipynb)
    ├── MTI_Pilot_Rescore: calibrated re-score notebook (.ipynb)
    ├── TODO: split identifiers (e.g. split_ids.csv)
    └── TODO: output files (results tables, predictions, logs)
```

## Pilot study

The pilot chose the main algorithm for the thesis. It compared RAG, a QLoRA-fine-tuned baseline, the unmodified model, an oracle reference and a majority-class reference on the 150 development questions of PubMedQA.

| Setting | Value |
|---|---|
| Language model | Qwen3-4B |
| Embedding model | bge-small-en-v1.5 |
| Retrieval | top-3 abstracts |
| Fine-tuning | QLoRA, rank 16, two epochs |
| Data | PubMedQA expert-labeled subset (PQA-L) plus unlabeled abstracts as distractors |
| Split | Stratified by label, seed 42 (500 test, 350 training, 150 development) |
| Corpus | 2,000 abstracts (1,000 expert-labeled, 1,000 unlabeled) |
| Hardware | Single Google Colab NVIDIA T4 GPU |

**Headline result (macro-F1 on the 150 development questions, re-score run):** RAG 0.382 versus 0.313 for the fine-tuned baseline raw, and 0.523 versus 0.340 after calibration. Full results, the primary run and the re-score run are described in Appendix 1 of the thesis proposal.

The main study uses a **different split and corpus** (350 test, 150 held-out added-fact, 350 training, 150 development; a corpus of about 1,850 abstracts at Stage 1), so pilot figures are not directly comparable with main-study results.

### Running the notebooks

1. Open a notebook in Google Colab and select a GPU runtime (T4 or equivalent).
2. Install the dependencies listed in the first cell (Python, PyTorch, Transformers, PEFT, bitsandbytes, sentence-transformers, FAISS).
3. Run all cells. The dataset is downloaded from the Hugging Face Hub at run time and is not stored in this repository.
4. 3. Provide a Hugging Face token only if a model download requires it, through Colab secrets. Never paste a token into a notebook cell.
5. The calibrated re-score notebook reads the prediction files from the primary run, so run the primary notebook first, or use the output files provided in this folder.

## Data and licences

- **Dataset:** PubMedQA (Jin et al., 2019), Hugging Face dataset `qiaojin/PubMedQA`, MIT licence. The data are public, de-identified research abstracts. The raw data are **not** redistributed here; the split identifiers allow the splits to be reconstructed exactly
- **Models:** Qwen3-4B and bge-small-en-v1.5 are used under their own licences
- **Code and notebooks:** MIT Licence

## Reproducibility

Splits are fixed by seed 42. Notebooks record library versions and configuration in their first cells, and the output files contain the predictions behind every reported number. Seeds, hyperparameters and environment details for the main study will be listed here when it is run.

## Use of generative AI

Generative AI tools were used for code development and debugging, and for drafting and editing parts of the thesis text, in line with the MTI Program's disclosure requirements. All code, results and claims were checked by the author.

## Citation

TODO: add a citation or DOI after the thesis and the associated article are accepted.

```
Drammeh, M. W. (2026). Retrieval-Augmented Generation Using Qwen3-4B for Biomedical Question Answering Under Knowledge Updates [Master's thesis]. Universitas
Pembangunan Nasional "Veteran" Jawa Timur.
```

## Contact

Muhammed W. Drammeh, MTI Program, UPN "Veteran" Jawa Timur.