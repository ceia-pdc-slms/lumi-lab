# Receita de treinamento do T6-Lumi

O T6-Lumi parte do [Lumi-4B v0.2](../../modelos/lumi-4b.md). O treino publicado tem duas etapas: SFT com LoRA em exemplos de raciocínio em português e preferência anti-loop com Antidoom/FTPO. O [card do checkpoint](https://huggingface.co/gustavobarrosss/t6-lumi-4b#training-procedure) documenta hiperparâmetros, hardware e origens dos dados.

## Código e ambiente

Use a revisão abaixo do repositório dos autores. O ambiente documentado usa Linux x86_64 e GPU NVIDIA. Confira as [instruções de ambiente](https://github.com/Pires-De-Andrade/lumi4b_lora/blob/2189378b49f0ba3e1f21956b1688ace644ad6569/README.md#reproducing-the-numbers) e o [índice de scripts](https://github.com/Pires-De-Andrade/lumi4b_lora/blob/2189378b49f0ba3e1f21956b1688ace644ad6569/scripts/README.md) antes de rodar.

```bash
git clone https://github.com/Pires-De-Andrade/lumi4b_lora.git
cd lumi4b_lora
git checkout --detach 2189378b49f0ba3e1f21956b1688ace644ad6569
```

## Rodar um SFT da mesma família

Depois de provisionar o ambiente e os Parquet compatíveis de treino e validação, o comando abaixo inicia um treino novo. Os nomes dos arquivos são exemplos. Não é um comando de reconstrução do checkpoint oficial.

```bash
source env.sh
PYTHONPATH=src python scripts/train_sft.py \
  --arm lora --r 16 --alpha 32 --lr 1e-4 --epochs 1 --eff-batch 32 \
  --data data/treino.parquet --valid data/validacao.parquet \
  --out runs/train/lumi-sft
```

Para reproduzir a segunda etapa, siga o [relato da rodada `thor_pt_antidoom_of`](https://github.com/Pires-De-Andrade/lumi4b_lora/blob/2189378b49f0ba3e1f21956b1688ace644ad6569/discovery.md) e a configuração registrada pelos autores. O Git do experimento não contém todos os dados processados nem as saídas originais. A reprodução ponta a ponta desse checkpoint não foi executada pelo LumiLab. Para uso imediato, carregue os [pesos publicados](../../modelos/t6-lumi-4b.md).
