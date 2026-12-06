# Dados e curadoria

O [catálogo](catalogo-fontes.csv) aponta as cinco fontes e revisões do LumiBench. O [manifesto do recorte](../catalog/lumibench/v1/dataset.json) fixa os arquivos, os SHA-256 e as contagens por split. Obtenha os dados e o avaliador fixado com `python3 -m benchmark prepare`. Consulte o [guia de execução](../catalog/lumibench/v1/README.md) para uso com checkout local e reprodução offline.

| Dataset | Desenvolvimento | Teste | Total |
|---|---:|---:|---:|
| OAB Exams | 64 | 136 | 200 |
| DrBodeBench · INEP | 64 | 136 | 200 |
| BLUEX | 65 | 135 | 200 |
| MATH-PT · múltipla escolha | 60 | 140 | 200 |
| BFCL pt-PT | 60 | 140 | 200 |
| **Total** | **313** | **687** | **1.000** |

Para selecionar e auditar candidatos sem contaminar esses splits, veja os [dados de treino](../../training/data/README.md).

`raw/` é uma área de trabalho local. A publicação dos dados requer confirmação das licenças e registro da revisão no [índice do Hugging Face](../../docs/huggingface.md).
