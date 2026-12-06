# LumiLab

Catálogo de modelos Lumi e repositório de experimentos reproduzíveis do PDC no CEIA/UFG. Contribuições podem usar dados, métodos e stacks diferentes. O que fica em comum é o registro do que foi executado e de como reproduzir.

| Quero | Onde começar |
|---|---|
| Encontrar uma versão do Lumi, seus pesos e o que foi avaliado | [Modelos](modelos/README.md) |
| Executar um benchmark ou conferir predições e métricas | [Benchmark](benchmark/README.md) · [Resultados publicados](benchmark/results/README.md) |
| Reproduzir ou registrar um treinamento | [Treinamento](training/README.md) |
| Conferir metodologia ou contribuir | [Documentação técnica](docs/README.md) · [Guia de contribuição](CONTRIBUTING.md) |

O [LumiBench v1](benchmark/catalog/lumibench/v1/README.md) tem 1.000 itens em português, com 800 questões de conhecimento e 200 casos de decisão sobre ferramentas. O protocolo avalia a chamada produzida, sem executar a ferramenta. O primeiro resultado publicado compara Lumi-4B v0.2 e Qwen3-4B com o mesmo protocolo.

Para testar o avaliador sem baixar pesos ou dados, execute na raiz:

```bash
python3 -m benchmark run --suite demo --out benchmark/results/local/demo
python3 -m unittest discover -s benchmark/tests
```

Para reproduzir um resultado, fixe a revisão dos pesos, do dataset e do código, além da configuração, do ambiente e do protocolo. Os pesos podem ficar no Hugging Face ou em outro local autorizado. O LumiLab reúne as referências e as instruções, sem duplicar os arquivos.
