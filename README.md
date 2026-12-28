# Detecção de Fraudes em Cartões de Crédito

Projeto de Machine Learning para identificar transações fraudulentas em cartões de crédito utilizando uma base de dados altamente desbalanceada.

## Problema

A classe `1` representa uma transação fraudulenta e a classe `0` representa uma transação legítima.

Como a quantidade de fraudes é muito pequena (aproximadamente 0,17% da base), a acurácia pode ser uma métrica enganosa. Um modelo pode apresentar alta acurácia e ainda assim não identificar adequadamente as fraudes.

Por isso, a avaliação prioriza métricas como precisão, recall e F1-score da classe fraude, além de ROC-AUC e Average Precision.

## Dados e preparação

O notebook carrega os dados diretamente da seguinte URL:

https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

O arquivo CSV não deve ser enviado ao repositório.

O projeto realiza as seguintes etapas:

- Análise da distribuição da variável `Class`;
- Aplicação de `np.log1p` à variável `Amount`;
- Separação dos dados em treino e teste com `stratify=y`;
- Padronização dos atributos dentro de Pipelines, ajustando o scaler somente nos dados de treino;
- Utilização das variáveis `V1` a `V28`, que são componentes PCA anonimizados.

## Modelos utilizados

Foram comparados os seguintes modelos:

- Regressão Logística com `class_weight='balanced'`;
- Random Forest com `class_weight='balanced_subsample'`;
- XGBoost com `scale_pos_weight`;
- Random Forest otimizado com GridSearchCV, utilizando recall como métrica de seleção.

## Resultados dos modelos

Os modelos foram avaliados utilizando limiar de decisão de 0.50.

| Modelo | Precisão (fraude) | Recall (fraude) | F1-score (fraude) | ROC-AUC | Average Precision |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 0.0603 | 0.9184 | 0.1131 | 0.9711 | 0.7113 |
| Random Forest | 0.9487 | 0.7551 | 0.8409 | 0.9467 | 0.8607 |
| XGBoost | 0.7391 | 0.8673 | 0.7981 | 0.9820 | 0.8682 |
| Random Forest otimizado | 0.8404 | 0.8061 | 0.8229 | 0.9772 | 0.8432 |

## Ajuste do limiar de decisão

Foram testados diferentes limiares de decisão no modelo XGBoost: 0.50, 0.40, 0.30, 0.20 e 0.10.

| Limiar | Precisão (fraude) | Recall (fraude) | F1-score (fraude) |
|---:|---:|---:|---:|
| 0.50 | 0.7391 | 0.8673 | 0.7981 |
| 0.40 | 0.6565 | 0.8776 | 0.7511 |
| 0.30 | 0.5584 | 0.8776 | 0.6825 |
| 0.20 | 0.4889 | 0.8980 | 0.6331 |
| 0.10 | 0.3247 | 0.8980 | 0.4770 |

O limiar 0.50 apresentou o maior F1-score (0.7981) entre os valores testados.

A redução do limiar aumentou o recall, permitindo identificar uma quantidade maior de fraudes, mas também reduziu a precisão, aumentando a possibilidade de falsos positivos.

## Otimização de hiperparâmetros com GridSearchCV

Foi utilizado GridSearchCV com validação cruzada de 3 folds para otimizar o modelo Random Forest, utilizando recall como métrica de seleção.

**Melhores parâmetros encontrados:**

- `max_depth`: 12
- `min_samples_leaf`: 2
- `n_estimators`: 150

**Melhor recall médio na validação cruzada:** 0.7792.

### Resultado do Random Forest otimizado

Avaliação com limiar de decisão de 0.50:

| Métrica | Resultado |
|---|---:|
| Precisão (fraude) | 0.8404 |
| Recall (fraude) | 0.8061 | 
| F1-score (fraude) | 0.8229 |
| ROC-AUC | 0.9772 |
| Average Precision | 0.8432 |

## Explicabilidade com SHAP

As cinco variáveis que apresentaram maior importância na análise foram V14, V12, V4, V10 e V3. Esses atributos tiveram maior influência nas previsões realizadas pelo modelo Random Forest, conforme a análise de importância SHAP. A análise SHAP permite compreender a contribuição das variáveis para as previsões do modelo, sem estabelecer relações de causalidade.

**Principais observações SHAP:** As cinco variáveis que apresentaram maior importância na análise foram V14, V12, V4, V10 e V3. Esses atributos tiveram maior influência nas previsões realizadas pelo modelo Random Forest, conforme a análise de importância SHAP. A análise SHAP permite compreender a contribuição das variáveis para as previsões do modelo, sem estabelecer relações de causalidade.
 
## Conclusão

O projeto demonstrou a aplicação de técnicas de Machine Learning para detecção de fraudes em cartões de crédito.

Foram comparados três modelos de classificação e realizada a otimização de hiperparâmetros do Random Forest.

Os resultados demonstram a importância de avaliar diferentes métricas em problemas com classes desbalanceadas, principalmente precisão e recall, pois a acurácia isoladamente não representa adequadamente o desempenho na identificação de fraudes.

## O que foi implementado

- Análise exploratória dos dados;
- Tratamento e preparação das variáveis;
- Pipelines para padronização dos atributos;
- Comparação entre três modelos de Machine Learning;
- Ajuste do limiar de decisão;
- Otimização de hiperparâmetros com GridSearchCV;
- Avaliação com métricas de classificação;
- Visualização de resultados;
- Explicabilidade com SHAP.

## Como executar

1. Abra o Google Colab.
2. Faça upload do arquivo `deteccao_fraudes_cartao.ipynb`.
3. Execute as células em ordem.
4. Aguarde a instalação das bibliotecas e o carregamento dos dados pela URL.
5. Aguarde o treinamento e a avaliação dos modelos.

## Estrutura do repositório

```text
deteccao-fraudes-cartao/
├── deteccao_fraudes_cartao.ipynb
└── README.md
```

## Referências

- Conjunto de dados: https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
- Scikit-learn: https://scikit-learn.org/stable/
- XGBoost: https://xgboost.readthedocs.io/
- SHAP: https://shap.readthedocs.io/
