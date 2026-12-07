# Lumi-4B GGUF

- **Artefato e autoria:** Mateus Nery (`Mateus-Nery`), responsável pela [conversão e quantizações GGUF](https://huggingface.co/Mateus-Nery/lumi-4b-GGUF). A autoria do modelo-base está na [ficha do Lumi-4B](lumi-4b.md).
- **Base e mudança:** [Lumi-4B v0.2](lumi-4b.md) convertido para GGUF e distribuído em várias quantizações. Sem fine-tuning adicional.
- **Como carregar ou executar:** [Comandos do Ollama](../benchmark/catalog/lumibench/v1/README.md#preparar-os-modelos) e [perfil fixado de Q4_K_XL](../benchmark/catalog/lumibench/v1/profiles/ollama-direct/models.json).
- **Como treinar:**
- **Avaliação:** [Resultados do LumiBench v1 em dev e test](../benchmark/results/lumibench-direct-ollama/README.md), no perfil `direct` com thinking desligado. O [card GGUF](https://huggingface.co/Mateus-Nery/lumi-4b-GGUF) também compara as quantizações contra BF16.
- **O que falta:**
