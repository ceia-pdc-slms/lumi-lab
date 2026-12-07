# Lumi Decision por logits

- **Artefato e autoria:** Lucca Pineli Simões (`@luccae11235`), responsável pela implementação no [commit original](https://github.com/ceia-pdc-slms/lumi-lab/commit/5efa986acd00de654b85d4c10f1ff6ad9e29746b). O artefato é o [código nativo de inferência](../benchmark/runner/adapters/native/README.md).
- **Base e mudança:** Reutiliza o [Lumi-4B GGUF](lumi-4b-gguf.md) e pontua alternativas por logits sem gerar uma resposta textual. Não treina pesos nem executa ferramentas.
- **Como carregar ou executar:** [Configuração do avaliador integrado](../benchmark/runner/README.md#múltipla-escolha-em-uma-passada) e [instruções de compilação e execução](../benchmark/runner/adapters/native/README.md).
- **Como treinar:**
- **Avaliação:**
- **O que falta:** Resultado versionado deste perfil no LumiLab. O placar `direct` do LumiBench usa geração, não logits.
