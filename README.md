# Lumi Lab

Repositório público do PDC no CEIA/UFG para desenvolver, adaptar e avaliar o Lumi e suas variantes. Reúne benchmarks em português, receitas de treinamento e resultados reproduzíveis para contribuições de todas as equipes do projeto.

## Benchmarks

O [catálogo de benchmarks](benchmark/catalog/README.md) apresenta as versões publicadas. O LumiBench reúne **1.000 itens versionados** em português. São 800 questões de conhecimento e 200 de decisão sobre ferramentas, com 313 itens em desenvolvimento e 687 em teste.

| Quero | Onde começar |
|---|---|
| Obter os dados e conferir os splits | [LumiBench v1](benchmark/catalog/lumibench/v1/README.md#dados-protocolo-e-resultados) |
| Reproduzir Lumi e Qwen3 no Ollama | [Guia de reprodução](benchmark/catalog/lumibench/v1/README.md#executar-e-comparar) |
| Conferir números e predições | [Resultados do LumiBench](benchmark/results/README.md) |
| Integrar modelos e variantes | [Guia do avaliador](benchmark/runner/README.md) · [Contrato de avaliação](docs/contrato-avaliacao.md) |

## Comece aqui

- Para rodar ou adicionar uma avaliação, veja o [guia de benchmark](benchmark/README.md).
- Para treinar ou adaptar uma variante, veja [treinamento](training/README.md).
- Para contribuir, siga o [guia de contribuição](CONTRIBUTING.md) e use as issues para alinhar o trabalho.

## O que vamos comparar

| Trilha | O que mede | Limite desta etapa |
|---|---|---|
| Conhecimento por setor | Respostas objetivas em datasets de setores selecionados | Não comprova tomada de decisão operacional |
| Decisão sobre ferramentas | Escolha da ferramenta/ação, validade da resposta e argumentos | Avalia a chamada produzida; não executa ferramentas nem mede sucesso agêntico completo |

Os resultados são separados por trilha, dataset, setor e tarefa. Uma variante pode suportar somente parte das tarefas: a cobertura precisa aparecer no relatório. O compromisso é implementar, executar e comparar; superar o Lumi original não é requisito.

## Como o repositório está organizado

| Área | O que fica aqui |
|---|---|
| [`benchmark/`](benchmark/README.md) | Tudo que mede a qualidade dos modelos. Reúne os testes versionados, os dados de avaliação, o código que roda a avaliação, os perfis e os resultados. |
| [`training/`](training/README.md) | Código, dados, configurações e testes para treinamento e adaptação de modelos. |
| [`docs/`](docs/README.md) | Planejamento, decisões, metodologia e orientações comuns a treinamento e avaliação. |

## Público e reproduzível

- Código, datasets, resultados e modelos serão públicos. Pesos abertos e datasets serão disponibilizados no Hugging Face; os IDs definitivos entram no [registro de publicação](docs/huggingface.md).
- O teste pode ser público e deve permanecer fixado e reservado metodologicamente à avaliação: não usá-lo para treino, escolha de prompts ou seleção de abordagens.
- Toda execução identifica código, checkpoint/revisão do modelo, versão dos dados, prompts, parâmetros, hardware e quantização. Consulte a [metodologia](docs/experimentos.md).
- Binários de modelos e grandes volumes de dados ficam no Hugging Face; aqui entram seus identificadores, revisões e instruções de reprodução.

## Conexões com o projeto

- [Fase 1 — acervo de nivelamento](https://github.com/ceia-pdc-slms/fase-1-nivelamento).
- [Hub público do PDC](https://ceia-pdc-slms.github.io/): receberá a página Lumi e os resultados desta etapa.
- [Código do hub](https://github.com/ceia-pdc-slms/ceia-pdc-slms.github.io): a publicação da página está organizada como tarefa, ainda não executada.
