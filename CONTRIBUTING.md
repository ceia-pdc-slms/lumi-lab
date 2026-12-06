# Como contribuir

Abra um PR para `main` com uma mudança pequena e verificável. Diga o que mudou, como executar, o que já foi testado e o que ainda não foi reproduzido. Não é necessário ter uma issue, usar uma stack específica ou rodar um benchmark comum para registrar um experimento.

- **Modelo ou variante:** copie o [modelo de ficha](modelos/_template.md) e adicione uma linha ao [catálogo](modelos/README.md).
- **Treino:** inclua ou referencie um comando, o código no commit usado, a versão dos dados, a configuração e o ambiente. Veja [treinamento](training/README.md).
- **Benchmark:** preserve fontes, splits, versão do protocolo e regras de pontuação. Mudanças no código devem ter testes adequados.
- **Resultado:** registre modelo, dataset, protocolo e revisões. Preserve predições e manifestos para recálculo. Resultados negativos são úteis quando a execução e as limitações estão claras.

Use treino para ajustar pesos, desenvolvimento para escolher abordagens e teste para avaliação. Não altere resultados históricos silenciosamente. Para mudanças que afetam um placar, publique a nova revisão e explique o impacto.

Não envie credenciais, caches, grandes binários ou dados sem autorização. Consulte o [guia de publicação](docs/huggingface.md).
