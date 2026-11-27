# UWine — Projeto de Data Science (Partes 1 e 2)

**Autora:** Jessica Matos Vieira
**Curso:** Ciência de Dados — UVV

Projeto de Aprendizado de Máquina aplicado à base fictícia UWine, o clube de vinhos da UVV.

## Conteúdo

| Arquivo | Descrição |
|---|---|
| `WORKFLOW_JESSICAMATOS_PARTE_2.pdf` | Workflow completo da Parte 2, com o código e as saídas do Colab |
| `Apresentacao_UWine_Parte_1.pdf` | Apresentação da Parte 1 (tamanho ideal da amostra) |
| `Apresentacao_UWine_Parte_2.pptx` | Apresentação da Parte 2 (editável no PowerPoint) |

## Etapas

1. **Parte 1 — Amostragem:** análise estatística e definição do tamanho ideal da amostra, gerando os conjuntos TRAIN (92.717), VALIDATION (30.919) e TEST (30.864).
2. **Parte 2 — Aprendizado de Máquina:**
   - **A1 — Regressão:** estimar o valor TOTAL (R$). Melhor modelo: Gradient Boosting, R² de 0,9250 na validação.
   - **A2 — Clusterização:** K-Means com 5 clusters, silhueta de 0,0462.
   - **A3 — Classificação:** prever a categoria de satisfação. Melhor F1 Macro: Nearest Neighbors, 0,2399.

## Links

- **Colab:** [PREENCHER]
- **Vídeo no YouTube:** [PREENCHER]

## Resultados principais

- A regressão foi o resultado mais consistente: R² de 0,9253 no treino, 0,9250 na validação e 0,9238 no teste.
- Os clusters mantêm proporções estáveis nos três conjuntos, mas a silhueta baixa indica separação fraca entre os grupos.
- A classificação tem acurácia de 71,94% no teste, porém F1 Macro de 0,2378: o modelo reconhece bem só a classe *Satisfeito*, por causa do desbalanceamento dos dados.

## Como executar

Os notebooks foram desenvolvidos no Google Colab. Para reproduzir:

1. Abra o notebook no Colab pelo link acima.
2. Faça o upload dos arquivos `df_train.csv`, `df_validation.csv` e `df_test.csv` quando solicitado.
3. Execute as células na ordem.
