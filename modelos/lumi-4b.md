# Lumi-4B

- **Artefato e autoria:** [Equipe de NLP do CEIA/UFG](https://huggingface.co/ceia-research/lumi-4b#authors). [Pesos BF16 no Hugging Face](https://huggingface.co/ceia-research/lumi-4b) e [revisão v0.2](https://huggingface.co/ceia-research/lumi-4b/tree/27b30f40b930fd05cee5e1c1f8790f70fa5b816d).
- **Base e mudança:** Parte do Nemotron 3 Nano 4B. Pré-treino continuado com destilação e SFT para produzir um modelo instruct com foco em português brasileiro.
- **Como carregar ou executar:** [Exemplo de inferência em vLLM no card oficial](https://huggingface.co/ceia-research/lumi-4b#usage). A referência instruct usa thinking desligado.
- **Como treinar:** [Método e dados descritos no card oficial](https://huggingface.co/ceia-research/lumi-4b).
- **Avaliação:** [Resultados do card oficial](https://huggingface.co/ceia-research/lumi-4b#model-performance). O [LumiBench v1](../benchmark/results/lumibench-direct-ollama/README.md) usou a [conversão GGUF](lumi-4b-gguf.md), não a distribuição BF16 original.
- **O que falta:** Receita executável e snapshot completo do treino não estão registrados no LumiLab.
