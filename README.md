# Detecção de Fraudes em Cartões de Crédito

Projeto de aprendizado de máquina para identificar transações fraudulentas em cartões de crédito usando uma base altamente desbalanceada.

## Problema

A classe `1` representa fraude e a classe `0` representa transação normal. Como a quantidade de fraudes é muito pequena (aproximadamente 0,17% na base), a acurácia pode ser enganosa: um modelo que prevê quase tudo como normal pode parecer excelente e não detectar fraudes.

Por isso, a avaliação prioriza **recall, precisão e F1 da classe fraude**, além da curva Precision-Recall e ROC-AUC.

## Dados e preparação

O notebook carrega os dados diretamente da URL:

`https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`

O CSV não deve ser versionado neste repositório. O notebook:
- examina a distribuição da variável `Class`;
- aplica `np.log1p` à variável `Amount`;
- separa treino e teste com `stratify=y`;
- padroniza os atributos dentro de Pipelines, ajustando o scaler somente nos dados de treino.

As variáveis `V1` a `V28` são componentes PCA anonimizados.

## Modelos

São comparados:
- Regressão Logística com `class_weight='balanced'`;
- Random Forest com `class_weight='balanced_subsample'`;
- XGBoost com `scale_pos_weight`;
- Random Forest ajustado com `GridSearchCV`, usando recall como métrica de seleção.

As métricas finais devem ser preenchidas após executar o notebook:

| Modelo | Precisão (fraude) | Recall (fraude) | F1 (fraude) |
|---|---:|---:|---:|
| Regressão Logística | preencher | preencher | preencher |
| Random Forest | preencher | preencher | preencher |
| XGBoost | preencher | preencher | preencher |
| Random Forest tunado | preencher | preencher | preencher |

## Limiar de decisão

O notebook compara limiares de 0,50 a 0,10. Um limiar menor tende a encontrar mais fraudes (maior recall), mas pode gerar mais falsos positivos. O limiar escolhido deve ser registrado aqui após avaliar os resultados e considerar o custo operacional dos alertas.

**Limiar escolhido:** preencher após executar.

## Explicabilidade

O projeto apresenta a importância das variáveis e usa SHAP para interpretar a influência dos atributos nas previsões do Random Forest. Registre aqui as principais variáveis observadas nos gráficos SHAP após a execução.

**Principais observações SHAP:** preencher após executar.

SHAP explica o comportamento do modelo, mas não demonstra causalidade. Como `V1` a `V28` são componentes PCA, sua interpretação direta é limitada.

## O que foi implementado / diferenças e extensões

- Pipelines para manter a padronização dentro do fluxo de treino;
- comparação entre três famílias de modelos;
- ajuste do limiar de decisão;
- busca de hiperparâmetros com `GridSearchCV` selecionando pelo recall;
- explicabilidade global com SHAP.

## Como executar

1. Abra [Google Colab](https://colab.research.google.com/).
2. Faça upload de `deteccao_fraudes_cartao.ipynb`.
3. Execute as células em ordem. A primeira célula instala XGBoost e SHAP.
4. Aguarde o download dos dados pela URL e o treinamento dos modelos.
5. Salve o notebook com as saídas e atualize os campos de resultados deste README.
6. Publique o notebook e este README em um repositório público no GitHub.

## Estrutura

```text
deteccao-fraudes-cartao/
├── deteccao_fraudes_cartao.ipynb
└── README.md
```

## Referências

- Dataset: https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
- Scikit-learn: https://scikit-learn.org/stable/
- XGBoost: https://xgboost.readthedocs.io/
- SHAP: https://shap.readthedocs.io/
