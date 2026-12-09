# Catálogo de modelos Lumi

Cada ficha segue o [mesmo template](_template.md). Ela identifica o artefato e a autoria, a base, o que mudou e as instruções ou resultados disponíveis. Campos sem informação verificada ficam em branco.

## Base e variantes treinadas

| Ficha | Autoria | O que muda | Artefato |
|---|---|---|---|
| [Lumi-4B](lumi-4b.md) | Equipe de NLP do CEIA/UFG | Modelo-base para texto em português | Pesos no Hugging Face |
| [Lumi-Contexto-4B](lumi-contexto-4b.md) | Mateus Nery | Recuperação em contexto longo | GGUF no Hugging Face |
| [Lumi-Think-4B](lumi-think-4b.md) | Mateus Nery | Raciocínio explícito | GGUF referenciado, acesso direto não reconfirmado |
| [T6-Lumi-4B](t6-lumi-4b.md) | Gustavo Barros e João Andrade | Raciocínio em português e redução de repetições | Pesos no Hugging Face e receita externa |
| [Lumi Agêntico (Time A)](lumi-agentico-time-a.md) | Time A do Desafio Lumi Agêntico | Tool calling no agente da VAKRA (caps 1 e 2) | Pesos no Hugging Face, repositório privado |
| [Lumi Cold-start GRPO QLoRA](lumi-coldstart-grpo-qlora.md) | Jolie Pavan (levantamento original) | SFT seguido de GRPO | Adaptador PEFT referenciado, acesso direto não reconfirmado |

## Conversões e perfis sem novo treino

| Ficha | Autoria da conversão ou implementação | O que muda |
|---|---|---|
| [Lumi-4B GGUF](lumi-4b-gguf.md) | Mateus Nery | Formato e quantização usados no LumiBench v1 |
| [Lumi Decision por logits](lumi-decision-logits.md) | Lucca Pineli Simões | Seleção por logits sem geração de texto |

## Outros experimentos documentados

- [Decision com LoRA e heads](https://github.com/Palharess/lumi-decision/tree/6db8e0b31550b7bcefec7ff8f63a47ed317f3fae), de Gabriel Palhares, tem código público, sem checkpoint público confirmado neste catálogo.
- [Compressão e serving](https://github.com/beatrizalmeidaf/lumi_exps/tree/9048d845ea458a9b79a55e0dc424bf53d4057472), de Beatriz Almeida Felício, tem código público, sem pesos próprios confirmados neste catálogo.

O número de fichas não é o número de execuções ou checkpoints de pesquisa. Seeds, configurações de inferência e quantizações não contam como novos modelos treinados. Projetos com código público, mas sem pesos confirmados, aparecem como referências separadas. Para registrar uma variante reutilizável, copie o [_template.md](_template.md).
