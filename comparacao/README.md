# Comparação com BERTimbau, NLI Zero-Shot e Qwen2.5-3B — Eleições brasileiras de 2022

Comparação controlada entre o baseline **`jev-1.14.0`** e quatro modelos gratuitos já pré-treinados/ajustados disponíveis no Hugging Face (**sem fine-tuning** adicional) sobre as 1.000 entradas do [corpus-noticias-2022](https://github.com/oscarhtb/corpus-noticias-2022) (500 `falsa` e 500 `verdadeira`).

## Modelos incluídos

| Slug | Modelo | Abordagem |
|---|---|---|
| `jev-1.14.0` | `jev-1.14.0` | Baseline original do experimento (modo Choice) |
| `qwen2.5-3b-instruct-zeroshot-choice` | `Qwen/Qwen2.5-3B-Instruct` | LLM open-weights zero-shot em modo Choice (`F` vs `V`) via log-probabilidades |
| `bertimbau-large-urnas-desinformacao` | `saleonhard/bertimbau-urnas-desinformacao` | BERTimbau Large ajustado em textos curtos/tweets sobre urnas (2022) |
| `bertimbau-base-fake-br` | `vzani/portuguese-fake-news-classifier-bertimbau-fake-br` | BERTimbau Base ajustado no Fake.Br (2016–2018, sem sobreposição temporal) |
| `mdeberta-v3-xnli-2mil7-alegacao` | `MoritzLaurer/mDeBERTa-v3-base-xnli-multilingual-nli-2mil7` | Classificador NLI multilíngue zero-shot para alegações curtas |

> **Nota metodológica:** Modelos ajustados apenas em notícias completas com título + subtítulo + corpo (como variantes baseadas no FakeRecogna 2.0 extrativo) colapsaram para uma única classe ao avaliar textos curtos de ~12 palavras e foram omitidos desta seleção enxuta.

## Resultados principais (`n = 1.000`)

| Modelo | Acurácia | F1 Macro | ROC AUC (falsa) | Brier (falsa) | Revocação Falsa | Revocação Verdadeira | p-valor McNemar vs JEV | Kappa vs JEV |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`jev-1.14.0`** | **83,30%** | **83,28%** | **0,919416** | **0,132660** | **80,2%** | **86,4%** | — | — |
| `qwen2.5-3b-instruct-zeroshot-choice` | 69,50% | 67,08% | 0,867750 | 0,266303 | 96,6% | 42,4% | 5,85e-14 | 0,3382 |
| `bertimbau-large-urnas-desinformacao` | 66,10% | 64,08% | 0,775026 | 0,304564 | 42,4% | 89,8% | 5,64e-21 | 0,2870 |
| `bertimbau-base-fake-br` | 64,90% | 63,87% | 0,714220 | 0,276649 | 48,0% | 81,8% | 1,58e-21 | 0,2156 |
| `mdeberta-v3-xnli-2mil7-alegacao` | 59,20% | 57,77% | 0,633518 | 0,246518 | 77,6% | 40,8% | 2,16e-31 | 0,1259 |

## Recortes de controle

### Subconjunto pareado sem FakeRecogna 2.0 (`n = 882`: 441 falsa + 441 verdadeira)
| Modelo | Acurácia | F1 Macro | ROC AUC | Brier |
|---|---:|---:|---:|---:|
| **`jev-1.14.0`** | **82,09%** | **82,06%** | **0,913292** | **0,135776** |
| `qwen2.5-3b-instruct-zeroshot-choice` | 69,50% | 67,08% | 0,867511 | 0,264718 |
| `bertimbau-large-urnas-desinformacao` | 65,99% | 64,02% | 0,773675 | 0,305448 |
| `bertimbau-base-fake-br` | 64,63% | 63,48% | 0,712712 | 0,279304 |
| `mdeberta-v3-xnli-2mil7-alegacao` | 58,50% | 57,13% | 0,629378 | 0,247098 |

### Tema `urnas_e_integridade` (`n = 213`: 127 falsa + 86 verdadeira)
| Modelo | Acurácia | F1 Macro | ROC AUC | Brier |
|---|---:|---:|---:|---:|
| **`jev-1.14.0`** | **84,98%** | **84,73%** | **0,950055** | **0,110503** |
| `bertimbau-large-urnas-desinformacao` | 79,34% | 79,01% | 0,854697 | 0,191609 |
| `qwen2.5-3b-instruct-zeroshot-choice` | 80,28% | 77,66% | 0,930736 | 0,164506 |
| `mdeberta-v3-xnli-2mil7-alegacao` | 69,01% | 64,36% | 0,749222 | 0,199413 |
| `bertimbau-base-fake-br` | 55,40% | 53,59% | 0,742630 | 0,366407 |

## Gráficos

![Comparação de métricas](grafico_metricas.png)

![Curvas ROC](curvas_roc.png)

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [comparacao_geral.csv](comparacao_geral.csv) | Métricas completas dos 5 modelos em `n = 1.000`, McNemar e Kappa contra o JEV. |
| [comparacao_sem_fakerecogna2.csv](comparacao_sem_fakerecogna2.csv) | Métricas no subconjunto pareado balanceado sem FakeRecogna 2.0 (`n = 882`). |
| [comparacao_urnas_e_integridade.csv](comparacao_urnas_e_integridade.csv) | Métricas no tema `urnas_e_integridade` (`n = 213`). |
| [experimento_colab.ipynb](experimento_colab.ipynb) | Notebook reproduzível configurado com os modelos desta seleção. |
| `saidas/<slug>/` | `predicoes.csv` e `resultados.json` individuais no mesmo formato do repositório principal. |
