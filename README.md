# Depression Detection

Multimodal depression detection using the DAIC-WOZ dataset.

## Notebooks

| Notebook | Description |
|---|---|
| `block0_daicwoz_download.ipynb` | Dataset download and preparation |
| `block1_clinicalbert_rerun.ipynb` | ClinicalBERT text baseline |
| `block2_covarep_baseline.ipynb` | COVAREP audio baseline |
| `block3b_wav2vec_unfrozen.ipynb` | wav2vec2 audio model (unfrozen) |
| `block4_fusion.ipynb` | Text + audio fusion |
| `block4b_fusion_unfrozen.ipynb` | Fusion with unfrozen encoder |
| `block5_gpt4_test_split.ipynb` | GPT-4 zero-shot baseline |
| `block6_gemini_baseline.ipynb` | Gemini zero-shot baseline |
| `block7_threshold_tuning.ipynb` | Decision threshold tuning |
| `block8_figure_generation.ipynb` | Result figures |
| `block8b_additional_figures.ipynb` | Additional figures |
| `block9_exact_confusion_matrices.ipynb` | Confusion matrices |
