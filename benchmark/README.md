# Avaliação de modelos

Da definição do teste até as predições e métricas publicadas.

| Pasta | Conteúdo |
|---|---|
| [`catalog/`](catalog/README.md) | Benchmarks versionados com fontes de dados, protocolo e perfis publicados. |
| [`runner/`](runner/README.md) | Código que executa e pontua, incluindo adaptadores de inferência, métricas e validação de entradas e saídas. |
| [`data/`](data/README.md) | Curadoria, exemplos e diretório local dos dados instalados. |
| [`configs/`](configs/README.md) | Configurações reutilizáveis para rodar o avaliador. |
| [`results/`](results/README.md) | Resultados, manifestos e predições. Use `results/local/` dentro desta pasta para execuções de trabalho. |
| [`notebooks/`](notebooks/README.md) | Demonstrações do avaliador. |
| [`tests/`](tests/) | Testes automatizados do código de avaliação. |

Da raiz do repositório, use `python3 -m benchmark --help` para ver os comandos e `python3 -m unittest discover -s benchmark/tests` para rodar os testes. Para começar pelo benchmark publicado, veja o [LumiBench v1](catalog/lumibench/v1/README.md).
