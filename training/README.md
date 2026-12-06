# Treinamento e adaptação

A receita pode morar aqui ou apontar para o repositório do experimento. Não há stack, hardware ou método obrigatório. O mínimo é registrar o que foi usado e como executar de novo.

| Receita | O que dá para reproduzir |
|---|---|
| [T6-Lumi](receitas/t6-lumi.md) | Código de treino fixado, entradas do SFT e caminho para a etapa anti-loop. A reprodução exata depende dos dados processados da rodada. |

Para registrar um treino, inclua o checkpoint-base e sua revisão, os dados e o preparo, a referência imutável do código, o comando ou configuração, as versões e hardware usados, e como encontrar o artefato. Quando um item faltar, diga qual. Se o método gerar um modelo reutilizável, vincule a receita na [ficha](../modelos/README.md).

Use [dados de treino](data/README.md) para verificar separação dos splits. Resultados de avaliação ficam em [benchmark](../benchmark/README.md). Não use o teste para selecionar hiperparâmetros.
