# Métricas de Performance para Modelos de Classificação

## Introdução

As métricas de performance são essenciais para avaliar a eficácia de modelos de classificação. Vamos explorar as principais métricas utilizadas.

## Matriz de Confusão

A matriz de confusão é a base para várias métricas de classificação.

```python
from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_true, y_pred)
```

A matriz de confusão contém:
- Verdadeiros Positivos (VP)
- Falsos Positivos (FP)
- Falsos Negativos (FN)
- Verdadeiros Negativos (VN)

## Acurácia

A acurácia mede a proporção de previsões corretas.

```python
from sklearn.metrics import accuracy_score

accuracy = accuracy_score(y_true, y_pred)
```

**Quando usar:** Em datasets balanceados.

```python
# Exemplo com classificação de emails (spam/não spam)
y_true = ['spam', 'não spam', 'spam', 'não spam', 'spam']
y_pred = ['spam', 'não spam', 'não spam', 'não spam', 'spam']

Cálculo manual
acertos = sum([1 for true, pred in zip(y_true, y_pred) if true == pred])
acuracia = acertos / len(y_true)  # 0.8 ou 80% de acurácia
```

## Precisão

A precisão mede a proporção de verdadeiros positivos entre todos os resultados positivos previstos.

```python
from sklearn.metrics import precision_score

precision = precision_score(y_true, y_pred)
```

**Quando usar:** Quando o custo de falsos positivos é alto.

```python
# Exemplo com detecção de fraude
y_true = [1, 0, 1, 0, 1]  # 1: fraude, 0: não fraude
y_pred = [1, 0, 0, 0, 1]
```

## Recall (Sensibilidade)

O recall mede a proporção de verdadeiros positivos identificados corretamente.

```python
from sklearn.metrics import recall_score

recall = recall_score(y_true, y_pred)
```

**Quando usar:** Quando o custo de falsos negativos é alto.

```python
# Exemplo com diagnóstico médico
y_true = [1, 1, 0, 1, 0]  # 1: doente, 0: saudável
y_pred = [1, 0, 0, 1, 0]
```

## F1-Score

O F1-Score é a média harmônica entre precisão e recall.

```python
from sklearn.metrics import f1_score

f1 = f1_score(y_true, y_pred)
```

**Quando usar:** Quando se busca um equilíbrio entre precisão e recall.

```python
# Usando precisão e recall do exemplo anterior
f1 = 2 * (precisao * recall) / (precisao + recall)

# Exemplo completo
precisao = 0.8  # 80% de precisão
recall = 0.67   # 67% de recall
f1 = 2 * (0.8 * 0.67) / (0.8 + 0.67)
# F1 = 0.73 (média harmônica entre precisão e recall)

# Cálculo manual
verdadeiros_positivos = sum([1 for t, p in zip(y_true, y_pred) if t == 1 and p == 1])
falsos_positivos = sum([1 for t, p in zip(y_true, y_pred) if t == 0 and p == 1])

precisao = verdadeiros_positivos / (verdadeiros_positivos + falsos_positivos)
# Precisão = 1.0 (100% das fraudes detectadas eram realmente fraudes)

# Cálculo manual
verdadeiros_positivos = sum([1 for t, p in zip(y_true, y_pred) if t == 1 and p == 1])
falsos_negativos = sum([1 for t, p in zip(y_true, y_pred) if t == 1 and p == 0])

recall = verdadeiros_positivos / (verdadeiros_positivos + falsos_negativos)
# Recall = 0.67 (67% dos pacientes doentes foram corretamente identificados)
```


## ROC AUC

A área sob a curva ROC (Receiver Operating Characteristic) mede a capacidade do modelo de distinguir entre classes.

```python
from sklearn.metrics import roc_auc_score

roc_auc = roc_auc_score(y_true, y_pred_proba)
```

## ROC AUC
```python
# Exemplo com classificação binária
y_true = [1, 0, 1, 0, 1]
y_pred_proba = [0.9, 0.1, 0.8, 0.3, 0.7]  # probabilidades previstas

# Usando sklearn
from sklearn.metrics import roc_auc_score
roc_auc = roc_auc_score(y_true, y_pred_proba)
# ROC AUC = 0.83 (83% de chance do modelo distinguir corretamente entre as classes)
```

**Quando usar:** Para avaliar o desempenho geral do modelo, especialmente em datasets desbalanceados.

## Considerações Finais

- Escolha as métricas adequadas ao seu problema específico
- Considere o contexto do negócio ao interpretar as métricas
- Use múltiplas métricas para uma avaliação mais completa
- Lembre-se de que diferentes métricas podem levar a diferentes conclusões sobre o desempenho do modelo

Cada métrica tem sua importância dependendo do contexto do problema:
- Acurácia: boa para datasets balanceados
- Precisão: importante quando falsos positivos são custosos
- Recall: crucial quando falsos negativos são perigosos
- F1-Score: útil quando precisamos equilibrar precisão e recall
- ROC AUC: excelente para avaliar o modelo independente do threshold escolhido
