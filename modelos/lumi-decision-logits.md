# Lumi Decision por logits

Perfil de inferência do LumiLab que pontua alternativas e seleciona uma delas sem gerar texto. Reutiliza os pesos do [Lumi-4B GGUF](lumi-4b-gguf.md) e não executa ferramentas. Não é o mesmo artefato que um Lumi Decision treinado.

- **Código e carga:** [guia do avaliador](../benchmark/runner/README.md) e [implementação local de logits](../benchmark/runner/adapters/native/README.md). Fixe a revisão do código, o GGUF e o template na execução.
- **Treino:** não se aplica.
- **Avaliação:** não use o [placar Ollama direct](../benchmark/results/lumibench-direct-ollama/README.md) como resultado deste perfil. O baseline usa geração.
