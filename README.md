# Processamento de Dados e Fine-Tuning de Modelos

Material de estudo e protótipos da pós-graduação, organizado por **Marcelo Araujo**.

## Estrutura

| Pasta | Exemplos |
| --- | --- |
| `decision-framework/` | Decisão sobre fine-tuning |
| `preparacao-datasets/` | Extração, limpeza e balanceamento |
| `fine-tuning-via-api/` | Treinamento e acompanhamento via Vertex AI |
| `modulo-04-lora-e-peft/` | Treinamento local LoRA e adaptadores |
| `avaliacao-modelos/` | Avaliação e testes de estresse |
| `projeto-final/` | Assistente demonstrativo e dados |

Os PDFs e textos são material de estudo. Arquivos `.js`, `.py` e `.ipynb` incluem exemplos executáveis. Amplitude Seguros é um caso didático.

## Como executar

Requisitos básicos: Node.js 20+ e Python 3.10+. Entre na pasta do módulo e execute o exemplo escolhido:

```powershell
python decision-framework/decision_framework_tool.py
node decision-framework/decision-framework-tool.js
```

Os scripts de Vertex AI exigem projeto Google Cloud próprio, faturamento habilitado e autenticação. Consulte `fine-tuning-via-api/gcp-setup-companion.md` e configure as variáveis solicitadas pelo script, como `GCP_PROJECT_ID`, `TUNING_JOB_NAME` e `ENDPOINT_MODULO32`. Verifique custos e modelos disponíveis antes de iniciar jobs.

MLX exige Apple Silicon. Os notebooks Colab oferecem uma rota alternativa com GPU. Pesos `.safetensors` e ambientes locais não entram no versionamento.

## Autoria

Organização e documentação deste repositório: **Marcelo Araujo**.
