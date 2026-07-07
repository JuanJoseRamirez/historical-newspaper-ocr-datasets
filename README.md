# Historical Newspaper OCR Datasets

Repositorio con los subconjuntos usados en la tesis para evaluar OCR y post-OCR sobre prensa historica. El objetivo es facilitar la reproducibilidad de los experimentos realizados con imagenes, ground truth, salidas OCR y correcciones con LLM.

## Estructura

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

| Dataset | Descripcion | Idioma | Unidad | Imagenes | Ground truth |
|---|---|---|---|---:|---|
| `prima_full` | Subconjunto de PRImA/ENP usado para pruebas sobre pagina completa | Frances | Pagina | 50 | `datasets/prima_full/gt_full_page_clean.json` |
| `prima_regions` | Regiones textuales extraidas del subconjunto PRImA/ENP | Frances | Region textual | 6911 | `datasets/prima_regions/gt_regions_clean.json` |
| `spanish_regions` | Subconjunto LatamXIX manual | Español historico | Region textual | 100 | `datasets/spanish_regions/gt_regions_clean.json` |

Cada carpeta de dataset contiene:

- `imagenes/`: imagenes usadas en los experimentos.
- `gt_*.json`: ground truth limpio, indexado por nombre de imagen.

## Resultados OCR

Los experimentos OCR principales se realizaron sobre los datasets `prima_regions` y `spanish_regions`.

| Motor OCR | `prima_regions` | `spanish_regions` |
|---|---:|---:|
| DeepSeek2 | 6909 | 96 |
| GLM | 6911 | 100 |
| Tesseract | 6911 | 100 |

Archivos:

```text
ocrs/deepseek2/prima_regions.json
ocrs/deepseek2/spanish_regions.json
ocrs/glm/prima_regions.json
ocrs/glm/spanish_regions.json
ocrs/tesseract/prima_regions.json
ocrs/tesseract/spanish_regions.json
```

Las diferencias de conteo en DeepSeek2 corresponden a la cobertura procesada/disponible para ese motor en estos experimentos. No indican ausencia de imagenes ni de ground truth en los datasets base.

## Prueba De Impacto Del Layout

Adicionalmente, se usaron salidas de GLM sobre PRImA/ENP para analizar el impacto del layout antes del OCR:

| Archivo | Entradas | Uso |
|---|---:|---|
| `ocrs/glm/prima_full.json` | 50 | OCR directo sobre pagina completa |
| `ocrs/glm/prima_full_regions.json` | 235 | OCR sobre regiones extraidas de las paginas completas |

Estos archivos no forman parte de la comparacion principal de OCR entre motores para `prima_regions` y `spanish_regions`.

## Correccion Post-OCR Con LLM

La etapa de correccion con LLM se trabajo unicamente sobre `spanish_regions`.

| Modelo | Archivo | Entradas |
|---|---|---:|
| Llama | `llms/llama/spanish_regions_corrected.json` | 100 |
| Mistral | `llms/mistral/spanish_regions_corrected.json` | 100 |
| Qwen | `llms/qwen/spanish_regions_corrected.json` | 100 |

## Formato De Los JSON

Los archivos JSON usan un objeto clave-valor:

```json
{
  "nombre_de_imagen.jpg": "texto asociado"
}
```

La clave corresponde al nombre del archivo de imagen y el valor corresponde al texto de ground truth, OCR o correccion, segun la carpeta donde se encuentre.

## Nota De Reproducibilidad

Este repositorio contiene los subconjuntos efectivamente usados en los experimentos de la tesis, no los datasets originales completos. PRImA/ENP corresponde a un subconjunto en frances, mientras que LatamXIX manual corresponde al subconjunto de regiones en español historico disponible localmente para los experimentos.
