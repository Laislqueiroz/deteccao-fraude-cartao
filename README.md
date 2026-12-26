# Detecção de Fraude em Cartão de Crédito

## O problema
✍️ Este projeto usa machine learning para identificar transações fraudulentas de cartão de crédito, buscando encontrar o máximo de fraudes sem bloquear muitas compras legítimas.

O objetivo é treinar e comparar modelos que reconheçam fraudes em cartão de crédito, um evento raro que exige métricas além da acurácia.

Apenas 0,17% das transações são fraude (492 de 284.807). Um modelo que responde "não é fraude" para tudo teria 99,83% de acurácia e não encontraria nenhuma. Por isso, avaliei recall, precisão e F1 da classe de fraude.

Base de dados (lida direto pelo link): https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

## Preparação dos dados
- Verificação de valores ausentes (nenhum encontrado)
- Log do valor da transação com `np.log1p`
- Divisão de 80% para treino e 20% para teste, com `stratify`
- Padronização de `Time` e `Amount_log`, ajustada somente no treino

## Comparação dos modelos (teste, limiar 0,5)
| Modelo | Recall | Precisão | F1 |
|---|---|---|---|
| Regressão logística | 0,918 | 0,060 | 0,113 |
| Random Forest | 0,745 | 0,961 | 0,839 |
| XGBoost | 0,827 | 0,871 | 0,848 |
| **XGBoost ajustado (final)** | **0,847** | **0,874** | **0,860** |

A curva Precisão-Recall diferenciou melhor os modelos (AP de 0,71, 0,85 e 0,88) do que a curva ROC.

## Limiar de decisão
Testei 0,5 e 0,3 usando validação cruzada no treino. Com 0,3, o recall subiu pouco (87% para 89%) e a precisão caiu pela metade (26% para 12%). Mantive **0,5**.

## O que o SHAP mostrou
As variáveis que mais pesaram foram **V14, V4 e V12**. Em uma fraude detectada, V14 e V10 foram as que mais aumentaram a suspeita. Como as variáveis passaram por PCA, não é possível saber o que representam.

## O que mudei em relação à Expert
- Comparei o GridSearchCV por recall e por AP. Só com recall, o modelo gerou muitos alarmes falsos (1.018 com limiar 0,3, contra 12 no modelo final).
- Comparei os limiares com validação cruzada no treino, em vez de escolher olhando apenas o resultado do teste.

## Como executar
Abra `deteccao_fraude_cartao.ipynb` no Google Colab e execute todas as células.
