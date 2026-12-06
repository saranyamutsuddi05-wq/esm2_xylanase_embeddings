# ESM-2 embeddings of xylanases (GH10 vs GH11)

Do protein language-model embeddings separate the two main xylanase families, GH10 and GH11, and the kingdoms they come from, without any sequence alignment?

## Motivation

My B.Tech minor thesis worked on xylanase immobilization on iron oxide nanoparticles for lignocellulose hydrolysis, and I have written a review on the topic (https://doi.org/10.22207/JPAM.20.3.08). This project explores xylanase sequence diversity using protein language models, as a first step toward connecting enzyme sequence to function.

## Data

- Source: UniProt (Swiss-Prot reviewed entries only), retrieved on 27/11/26.
- GH10: Pfam PF00331 (Glyco_hydro_10). GH11: Pfam PF00457 (Glyco_hydro_11).
- 187 sequences retrieved. Entries annotated in both families and identical sequences were removed, leaving **169 sequences** (83 GH10, 86 GH11).
- Kingdom composition: 112 fungal, 50 bacterial, 6 plant, 1 metazoan.

## Method

1. Sequences were embedded with ESM-2 (`facebook/esm2_t12_35M_UR50D`, 35M parameters), truncated to 1022 residues.
2. Per-sequence embeddings are the mean over residue embeddings (special tokens excluded), giving a 480-dimensional vector.
3. Embeddings were projected to 2D with UMAP (n_neighbors=15, min_dist=0.1, random_state=42).
4. A logistic regression (standardised features) was trained to predict family, evaluated with 5-fold stratified cross-validation.
5. As a harder test, the classifier was trained on one kingdom and tested on the other.

## Results

![UMAP of xylanase embeddings](xylanase_umap.png)

- **Family separation:** GH10 and GH11 occupy largely distinct regions of the UMAP projection.
- **Kingdom structure within GH10:** fungal and bacterial sequences form separate clusters, and the six plant sequences group near the bacterial cluster. The model was not given taxonomy.
- **Classification:** 0.994 ± 0.012 accuracy (5-fold cross-validation); 1 of 169 sequences was misclassified.
- **Cross-kingdom test:** training on bacteria and testing on fungi gave 1.00 accuracy, and training on fungi and testing on bacteria also gave 1.00. Plant and metazoan sequences were excluded from this test.
- **Misclassified sequence:** Q02290 (*Neocallimastix patriciarum*, annotated GH10) was predicted as GH11. At 860 residues it is much longer than the median GH10 entry (376 residues) and is annotated with additional domains, so mean-pooling over all residues likely dilutes the catalytic-domain signal.

## Limitations

- GH10 and GH11 are structurally very different families, so separating them is an easy task and the accuracy numbers are not a strong test of the model.
- Related sequences can fall in both training and test folds, so the cross-validated accuracy is optimistic. The cross-kingdom split reduces this but is not a sequence-identity split.
- UMAP distorts distances, so cluster positions and gaps are qualitative only.
- The dataset is limited to reviewed UniProt entries and is dominated by fungal sequences. The plant and metazoan groups have very few sequences.
- Only one model size (35M parameters) was tested.

## Reproduce

1. Open `1_esm2_xylanase_embeddings.ipynb` in Google Colab (a CPU runtime is enough).
2. Run all cells. Sequences are downloaded from UniProt and the model from Hugging Face.
3. Outputs: `xylanase_embeddings.csv`, `xylanase_umap.png`.

Note: UniProt contents change over time, so counts may differ slightly if you rerun it later.

## Files

- `1_esm2_xylanase_embeddings.ipynb`: full analysis
- `xylanase_embeddings.csv`: per-sequence embeddings, family and kingdom
- `xylanase_umap.png`: figure

## Possible extensions

- Compare larger ESM-2 models (150M, 650M).
- Add a simple k-mer baseline to show what the language model adds.
- Test on a sequence-identity-clustered split.
- Highlight the xylanase used in my thesis on the plot.

## Author

Saranya Mutsuddi LinkedIn: [www.linkedin.com/in/saranya-mutsuddi05]
