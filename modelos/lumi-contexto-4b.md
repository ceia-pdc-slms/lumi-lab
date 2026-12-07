# Lumi-Contexto-4B

- **Artefato e autoria:** Mateus Nery (`Mateus-Nery`). [Pesos convertidos para GGUF](https://huggingface.co/Mateus-Nery/lumi-contexto-4b-GGUF).
- **Base e mudança:** [Lumi-4B v0.2](lumi-4b.md) adaptado para recuperar informação em contexto longo, até 128 mil tokens. O treino e o protocolo de referência usam thinking desligado.
- **Como carregar ou executar:** [Instruções do card para llama.cpp](https://huggingface.co/Mateus-Nery/lumi-contexto-4b-GGUF#como-rodar), com `enable_thinking=false`.
- **Como treinar:**
- **Avaliação:** [Resultados do card](https://huggingface.co/Mateus-Nery/lumi-contexto-4b-GGUF#resultados), incluindo RULER-PT e tarefas sintéticas de contexto longo. O protocolo de contexto longo usou Q8_0 com LoRA por cima. Não é um resultado do LumiBench.
- **O que falta:** Receita executável e revisão exata do checkpoint avaliado.
