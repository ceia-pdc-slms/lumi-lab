# T6-Lumi-4B

- **Artefato e autoria:** Gustavo Barros e João Andrade ([créditos no card](https://huggingface.co/gustavobarrosss/t6-lumi-4b#authors), `@gustavobarrosss` e `@Pires-De-Andrade`). [Checkpoint mesclado](https://huggingface.co/gustavobarrosss/t6-lumi-4b).
- **Base e mudança:** [Lumi-4B v0.2](lumi-4b.md) com LoRA em duas etapas, SFT em exemplos de raciocínio em português e preferência anti-loop com Antidoom/FTPO.
- **Como carregar ou executar:** [Exemplos do card para vLLM](https://huggingface.co/gustavobarrosss/t6-lumi-4b#usage), com thinking ligado.
- **Como treinar:** [Receita do LumiLab](../training/receitas/t6-lumi.md), com código externo fixado, dados esperados e comando para iniciar um SFT da mesma família.
- **Avaliação:** [Resultados dos autores](https://huggingface.co/gustavobarrosss/t6-lumi-4b#model-performance) em exames e matemática em português. Não há rodada publicada do T6-Lumi no LumiBench.
- **O que falta:** Dados processados da rodada final para reproduzir o checkpoint exato.
