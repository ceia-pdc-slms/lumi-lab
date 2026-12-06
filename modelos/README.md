# Catálogo de modelos Lumi

Comece pela ficha para encontrar pesos ou adaptadores, base, instruções e resultados. Um link para pesos não significa que o treinamento original foi reproduzido. Resultados de protocolos diferentes não formam um placar único.

## Base e variantes treinadas

| Ficha | O que muda | Artefato |
|---|---|---|
| [Lumi-4B](lumi-4b.md) | Modelo-base do CEIA/UFG para texto em português | Pesos no Hugging Face |
| [Lumi-Contexto-4B](lumi-contexto-4b.md) | Adaptação para recuperar informação em contexto longo | GGUF no Hugging Face |
| [Lumi-Think-4B](lumi-think-4b.md) | Adaptação para raciocínio explícito | Referência GGUF. Acesso direto a confirmar |
| [T6-Lumi-4B](t6-lumi-4b.md) | Treino para raciocínio em português e redução de repetições | Pesos no Hugging Face e receita externa |
| [Lumi Cold-start GRPO QLoRA](lumi-coldstart-grpo-qlora.md) | SFT seguido de GRPO para raciocínio estruturado | Referência PEFT. Acesso direto a confirmar |

## Conversões e perfis sem novo treino

| Ficha | O que muda |
|---|---|
| [Lumi-4B GGUF](lumi-4b-gguf.md) | Formato e quantização. É o artefato usado pelo LumiBench v1 no Ollama. |
| [Lumi Decision por logits](lumi-decision-logits.md) | Forma de inferência. Seleciona uma opção por scores sem gerar uma resposta. |

## Outros experimentos documentados

- [Decision com LoRA e heads](https://github.com/Palharess/lumi-decision/tree/6db8e0b31550b7bcefec7ff8f63a47ed317f3fae) tem código público. Não há checkpoint público confirmado nesta ficha de referência.
- [Compressão e serving](https://github.com/beatrizalmeidaf/lumi_exps/tree/9048d845ea458a9b79a55e0dc424bf53d4057472) tem código público. Não há pesos próprios confirmados aqui.

Este catálogo inicial não lista todo run ou checkpoint privado. Para registrar uma variante reutilizável, copie o [modelo de ficha](_template.md). Uma alteração de seed, limite de tokens ou quantização pode ser registrada na ficha da variante ou no manifesto da execução, sem criar outro modelo treinado.
