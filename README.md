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

### Resultados dos modelos

| Modelo | Precisão (fraude) | Recall (fraude) | F1-score (fraude) | ROC-AUC | Average Precision |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 0.0603 | 0.9184 | 0.1131 | 0.9711 | 0.7113 |
| Random Forest | 0.9487 | 0.7551 | 0.8409 | 0.9467 | 0.8607 |
| XGBoost | 0.7391 | 0.8673 | 0.7981 | 0.9820 | 0.8682 |
| Random Forest otimizado | 0.8404 | 0.8061 | 0.8229 | 0.9772 | 0.8432 |

### Ajuste do limiar de decisão

Foram testados os limiares 0.50, 0.40, 0.30, 0.20 e 0.10 no modelo XGBoost.

O limiar 0.50 apresentou o maior F1-score (0.7981) entre os valores testados. Com a redução do limiar, o recall aumentou, mas a precisão diminuiu.

### Otimização com GridSearchCV

Melhores parâmetros encontrados para o Random Forest:

- max_depth: 12
- min_samples_leaf: 2
- n_estimators: 150

Melhor recall médio na validação cruzada: 0.7792.

### Resultado do Random Forest otimizado

- Precisão para fraude: 0.8404
- Recall para fraude: 0.8061
- F1-score para fraude: 0.8229
- ROC-AUC: 0.9772
- Average Precision: 0.8432

### Conclusão

O projeto demonstrou a aplicação de técnicas de Machine Learning para detecção de fraudes em cartões de crédito. Foram comparados três modelos e realizada a otimização de hiperparâmetros do Random Forest.

Os resultados mostram que a avaliação deve considerar diferentes métricas, principalmente precisão e recall, devido ao desequilíbrio entre transações legítimas e fraudulentas.

### Resultados dos modelos

| Modelo | Precisão (fraude) | Recall (fraude) | F1-score (fraude) | ROC-AUC | Average Precision |
| Regressão Logística | 0.0603 | 0.9184 | 0.1131 | 0.9711 | 0.7113 |
| Random Forest | 0.9487 | 0.7551 | 0.8409 | 0.9467 | 0.8607 |
| XGBoost | 0.7391 | 0.8673 | 0.7981 | 0.9820 | 0.8682 |
| Random Forest otimizado | 0.8404 | 0.8061 | 0.8229 | 0.9772 | 0.8432 |

### Ajuste do limiar de decisão

Foram testados os limiares 0.50, 0.40, 0.30, 0.20 e 0.10 no modelo XGBoost.

O limiar 0.50 apresentou o maior F1-score (0.7981) entre os valores testados. Com a redução do limiar, o recall aumentou, mas a precisão diminuiu.

### Otimização com GridSearchCV

Melhores parâmetros encontrados para o Random Forest:

- max_depth: 12
- min_samples_leaf: 2
- n_estimators: 150

Melhor recall médio na validação cruzada: 0.7792.

### Resultado do Random Forest otimizado

- Precisão para fraude: 0.8404
- Recall para fraude: 0.8061
- F1-score para fraude: 0.8229
- ROC-AUC: 0.9772
- Average Precision: 0.8432

### Conclusão

O projeto demonstrou a aplicação de técnicas de Machine Learning para detecção de fraudes em cartões de crédito. Foram comparados três modelos e realizada a otimização de hiperparâmetros do Random Forest.

Os resultados mostram que a avaliação deve considerar diferentes métricas, principalmente precisão e recall, devido ao desequilíbrio entre transações legítimas e fraudulentas.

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
