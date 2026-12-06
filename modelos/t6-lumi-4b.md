# T6-Lumi-4B

Adaptação de Gustavo Barros e João Andrade sobre o [Lumi-4B v0.2](lumi-4b.md). Usa SFT em raciocínio em português e uma etapa de preferência para reduzir loops. Os adaptadores foram mesclados ao checkpoint.

- **Pesos e carga:** [card e pesos no Hugging Face](https://huggingface.co/gustavobarrosss/t6-lumi-4b). O card mostra inferência em vLLM com thinking ligado.
- **Treino:** [receita com código e ambiente de referência](../training/receitas/t6-lumi.md). O Git do experimento não inclui os dados processados da rodada.
- **Avaliação:** resultados do protocolo dos autores no card. Não há execução publicada no LumiBench. Não trate os números dos dois protocolos como equivalentes.
