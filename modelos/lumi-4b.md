# Lumi-4B

Modelo-base instruct do CEIA/UFG para geração de texto em português. Use o modo sem thinking no protocolo oficial de referência.

- **Pesos e carga:** [card e arquivos no Hugging Face](https://huggingface.co/ceia-research/lumi-4b). Para usar a base de referência do LumiLab, fixe [v0.2, revisão `27b30f40`](https://huggingface.co/ceia-research/lumi-4b/tree/27b30f40b930fd05cee5e1c1f8790f70fa5b816d).
- **Treinamento:** o card descreve a origem do modelo e as fontes. O LumiLab não contém uma execução do treinamento da base.
- **Avaliação:** [LumiBench v1](../benchmark/results/lumibench-direct-ollama/README.md) usa a [conversão GGUF](lumi-4b-gguf.md), não os pesos originais em precisão cheia.
