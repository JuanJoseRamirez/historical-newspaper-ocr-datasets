# Historical Newspaper OCR Datasets

Repository with the subsets used in the thesis to evaluate OCR and post-OCR on historical newspapers. The goal is to support reproducibility of the experiments carried out with images, ground truth, OCR outputs, and LLM corrections.

## Structure

```text
datasets/
  prima_full/
  prima_regions/
  spanish_regions/
ocrs/
  deepseek2/
  glm/
  tesseract/
llms/
  llama/
  mistral/
  qwen/
```

## Datasets

| Dataset | Description | Language | Unit | Images | Ground truth |
|---|---|---|---|---:|---|
| `prima_full` | PRImA/ENP subset used for full-page experiments | French | Page | 50 | `datasets/prima_full/gt_full_page_clean.json` |
| `prima_regions` | Textual regions extracted from the PRImA/ENP subset | French | Textual region | 6911 | `datasets/prima_regions/gt_regions_clean.json` |
| `spanish_regions` | Manual LatamXIX subset | Historical Spanish | Textual region | 100 | `datasets/spanish_regions/gt_regions_clean.json` |

Each dataset folder contains:

- `imagenes/`: images used in the experiments.
- `gt_*.json`: clean ground truth, indexed by image name.

## OCR Results

The main OCR experiments were carried out on the `prima_regions` and `spanish_regions` datasets.

| OCR Engine | `prima_regions` | `spanish_regions` |
|---|---:|---:|
| DeepSeek2 | 6909 | 96 |
| GLM | 6911 | 100 |
| Tesseract | 6911 | 100 |

Files:

```text
ocrs/deepseek2/prima_regions.json
ocrs/deepseek2/spanish_regions.json
ocrs/glm/prima_regions.json
ocrs/glm/spanish_regions.json
ocrs/tesseract/prima_regions.json
ocrs/tesseract/spanish_regions.json
```

The count differences in DeepSeek2 correspond to the processed/available coverage for that engine in these experiments. They do not indicate missing images or missing ground truth in the base datasets.

## Layout Impact Test

Additionally, GLM outputs on PRImA/ENP were used to analyze the impact of layout before OCR:

| File | Entries | Use |
|---|---:|---|
| `ocrs/glm/prima_full.json` | 50 | Direct OCR on full pages |
| `ocrs/glm/prima_full_regions.json` | 235 | OCR on regions extracted from the full pages |

These files are not part of the main OCR comparison between engines for `prima_regions` and `spanish_regions`.

## Post-OCR Correction With LLM

The LLM correction stage was carried out only on `spanish_regions`.

| Model | File | Entries |
|---|---|---:|
| Llama | `llms/llama/spanish_regions_corrected.json` | 100 |
| Mistral | `llms/mistral/spanish_regions_corrected.json` | 100 |
| Qwen | `llms/qwen/spanish_regions_corrected.json` | 100 |

## JSON Format

The JSON files use a key-value object:

```json
{
  "image_name.jpg": "associated text"
}
```

The key corresponds to the image file name, and the value corresponds to the ground truth, OCR, or correction text, depending on the folder where the file is located.

## Reproducibility Note

This repository contains the subsets actually used in the thesis experiments, not the complete original datasets. PRImA/ENP corresponds to a French subset, while manual LatamXIX corresponds to the historical Spanish region subset available locally for the experiments.
