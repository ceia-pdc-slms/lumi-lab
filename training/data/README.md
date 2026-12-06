# Dados de treino

No [LumiBench v1](../../benchmark/catalog/lumibench/v1/README.md), `dev` serve para desenvolvimento, validação e calibração. `test` é reservado para a avaliação. A versão importada tem zero itens de treino.

Prepare treino em uma fonte ou recorte separado com procedência, licença e revisão registradas. Forneça os candidatos em JSONL com `split: "train"` e os [campos canônicos](../../benchmark/runner/schemas/). Preserve a identidade da origem e dos grupos no campo `dataset` e em `group_id` ao aproveitar itens dos mesmos datasets.

```bash
python3 -m benchmark prepare
mkdir -p training/runs
python3 -m benchmark audit-train --candidates training/data/raw/candidatos.jsonl > training/runs/auditoria-treino.json
```

A auditoria compara com todo `dev` e `test`, registrando IDs e grupos compartilhados no recorte ou na fonte original, Jaccard de 5-gramas ≥ 0,8 e ferramentas de nome exato reservadas ao teste. Sai com código 1 se houver colisão e 2 se a entrada for inválida. Use o relatório para revisão humana de duplicatas e procedência. A heurística textual tem alcance limitado para traduções, paráfrases e grupos com nomes diferentes.
