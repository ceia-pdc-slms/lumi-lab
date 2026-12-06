# Lumi-4B GGUF

Conversão e quantização do [Lumi-4B](lumi-4b.md) por Mateus Nery. Não houve fine-tuning adicional.

- **Arquivos:** [GGUF no Hugging Face](https://huggingface.co/Mateus-Nery/lumi-4b-GGUF).
- **Como rodar:** o [guia do LumiBench](../benchmark/catalog/lumibench/v1/README.md#preparar-os-modelos) contém comandos do Ollama. O [perfil publicado](../benchmark/catalog/lumibench/v1/profiles/ollama-direct/models.json) fixa a identidade dos pesos Q4_K_XL e do template.
- **Avaliação:** [predições, manifestos e resultados](../benchmark/results/lumibench-direct-ollama/README.md). O perfil publicado mantém thinking desligado.
