# Lumi Agêntico (Time A)

- **Artefato e autoria:** Gustavo Barros, João Guilherme, Antonio Henrique e Alex Carrijo (Time A do Desafio Lumi Agêntico). [Checkpoint mesclado](https://huggingface.co/ceia-pdc-slms/lumi-4b-time-a/tree/eval-final), tag `eval-final` (commit `e34d768`, o mesmo da `eval-v7`), safetensors BF16, num repositório privado da organização no Hugging Face. Licença não declarada, como no Lumi-4B.
- **Base e mudança:** [T6-Lumi-4B](t6-lumi-4b.md), treinado para tool calling no agente oficial da VAKRA (capacidades 1 e 2) em quatro etapas: SFT de tool calling, DPO on-policy, SFT com o gpt-oss-120b como professor e um DPO final com cópias dos pares da cap. 2 em que os nomes das tools são trocados por nomes aleatórios. Todas as etapas usam LoRA juntado ao modelo, com thinking ligado.
- **Como carregar ou executar:** vLLM com tool calling e thinking ligado (padrão do chat template), como no eval oficial:

  ```bash
  vllm serve ceia-pdc-slms/lumi-4b-time-a --revision eval-final --trust-remote-code \
    --max-model-len 65536 --enable-auto-tool-choice \
    --tool-call-parser qwen3_coder --reasoning-parser deepseek_r1
  ```

  Testado no vLLM 0.34, com temperatura 0.
- **Como treinar:** código no [repositório do time](https://github.com/ceia-pdc-slms/desafio-lumi-agentico-time-a/tree/af13ef2) (privado; branch `rl-h100-grpo-gspo`, commit `af13ef2`), em `local/sft`, `local/dpo` e `local/h4`. A configuração de cada etapa está no `eval.yaml` da tag correspondente (`eval-v2` a `eval-v7`). Os dados são o treino público da [VAKRA](https://huggingface.co/datasets/ibm-research/VAKRA), sem os 9 domínios reservados e sem BFCL, mais as trajetórias do professor e do próprio modelo; a lista completa de dados e fontes está na [entrega do time](https://github.com/ceia-pdc-slms/capacitacao-corpus-postreino/issues/17#issuecomment-7540823732). O treino e os rollouts rodaram em DGX H100 com Slurm.
- **Avaliação:**
  - Eval oficial do PDC na VAKRA (285 perguntas na cap. 1 e 359 na cap. 2, juiz gpt-oss-120b): resultado da `eval-final` pendente em [vakra-eval#35](https://github.com/ceia-pdc-slms/vakra-eval/issues/35). A melhor versão já avaliada do time, a `eval-v4`, acertou 101 e 196 (297 no total; o Lumi-4B acertou 33). [Placar](https://ceia-pdc-slms.github.io/vakra-eval/placar/).
  - Validação do time, nas perguntas públicas dos domínios reservados, com o mesmo juiz: cap. 1 44,1% e 46,3% em 136; cap. 2 46,8% e 48,4% em 62 (duas medidas).
- **O que falta:** resultado oficial da `eval-final`, pesos e código públicos, dados processados (trajetórias e pares de DPO) e licença. Colocaremos em breve.
