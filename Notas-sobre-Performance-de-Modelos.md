Explicação das Métricas de Avaliação em Machine Learning
--------------------------------------------------------

R² (R-quadrado)
---------------

*   É como uma "nota" que damos ao modelo, de 0 a 1
    
**Exemplo prático**:
    
    *   R² = 0.8 significa que seu modelo explica 80% dos dados
        
    *   R² = 0.2 significa que explica apenas 20% (modelo fraco)

Como Calcular o R² em Python

Método 1: Usando scikit-learn
```python
from sklearn.metrics import r2_score

Calcular R²
r2 = r2_score(y_true, y_pred)
print(f"R² = {r2}")
```

**Exemplo Prático**:

Digamos que temos um modelo que prevê preços de casas:

```python
# Valores reais
y_true = [200000, 180000, 220000, 250000]

Valores previstos pelo modelo
y_pred = [195000, 185000, 210000, 260000]

Calcular R²
r2 = r2_score(y_true, y_pred)
# Resultado: 0.89 significa que o modelo explica 89% da variabilidade dos dados
```

Como é Calculado
1. O modelo faz suas previsões
2. Compara-se as previsões com os valores reais
3. Calcula a proporção da variância que foi explicada:
   - R² = 1.0: modelo perfeito (explica 100% dos dados)
   - R² = 0.8: modelo bom (explica 80% dos dados)
   - R² = 0.2: modelo fraco (explica apenas 20% dos dados)
   - R² = 0.0: modelo inútil (não explica nada dos dados)

Método 2: Verificação em Cross-Validation
```python
from sklearn.model_selection import cross_val_score

Calcular R² em várias partições dos dados
scores = cross_val_score(model, X, y, scoring='r2', cv=5)
r2_medio = scores.mean()
```

Esta métrica ajuda a entender o quanto seu modelo está realmente aprendendo dos dados, sendo uma "nota" objetiva de sua performance.
        

MSE (Mean Squared Error)
------------------------

*   Mede o "tamanho do erro" ao quadrado
    
**Exemplo prático**:
    
    *   Previsão de preço de casa: R$ 200.000
        
    *   Preço real: R$ 220.000
        
    *   Erro: 20.000² = 400.000.000
        
*   Penaliza erros grandes mais fortemente

Passo a passo de como o MSE é calculado na prática:

Para cada predição:
- Calcula a diferença entre valor real e valor previsto
- Eleva essa diferença ao quadrado

Exemplo com 3 predições:
```python
## Predição 1
Real: R$220.000 | Previsto: R$200.000
Erro¹ = (220.000 - 200.000)² = 20.000² = 400.000.000

## Predição 2
Real: R$180.000 | Previsto: R$190.000
Erro² = (180.000 - 190.000)² = (-10.000)² = 100.000.000

## Predição 3
Real: R$250.000 | Previsto: R$245.000
Erro³ = (250.000 - 245.000)² = 5.000² = 25.000.000
```

Cálculo final:
```python
MSE = (Erro¹ + Erro² + Erro³) / 3
MSE = (400.000.000 + 100.000.000 + 25.000.000) / 3
MSE = 175.000.000
```

**Por que elevar ao quadrado?**
- Elimina erros negativos
- Penaliza erros grandes mais fortemente
- Um erro de 20.000 contribui muito mais para o MSE que dois erros de 10.000

Por isso o MSE = 31208571.22 indica que, em média, os erros ao quadrado das previsões são dessa magnitude, o que torna difícil a interpretação direta do desempenho do modelo.


RMSE (Root Mean Squared Error)
------------------------------

*   É a raiz quadrada do MSE
    
**Exemplo prático**:
    
    *   Usando o exemplo anterior: √400.000.000 = 20.000
        
    *   Mais fácil de interpretar pois está na mesma unidade dos dados originais
        
    *   "Em média, erramos R$ 20.000 nas previsões"

Como é calculado na prática:
1. Calcula o MSE (como vimos anteriormente)
2. Tira a raiz quadrada do resultado

Exemplo Prático com 3 Previsões:
```python
# Predição 1
Real: R$220.000 | Previsto: R$200.000
Erro¹ = (220.000 - 200.000)² = 400.000.000

# Predição 2
Real: R$180.000 | Previsto: R$190.000
Erro² = (180.000 - 190.000)² = 100.000.000

# Predição 3
Real: R$250.000 | Previsto: R$245.000
Erro³ = (250.000 - 245.000)² = 25.000.000

# Cálculo MSE
MSE = (400.000.000 + 100.000.000 + 25.000.000) / 3 = 175.000.000

# Cálculo RMSE
RMSE = √175.000.000 = 13.228,75
```

Vantagens do RMSE:
- Está na mesma unidade dos dados originais (R$)
- Mais fácil de interpretar que o MSE
- Penaliza erros grandes (por causa do quadrado)

Interpretação:
RMSE = 13.228,75 significa que, em média, as previsões do modelo erram por R$13.228,75 para mais ou para menos.

MAE (Mean Absolute Error)
-------------------------

*   Média dos erros em valor absoluto
    
*   **Exemplo prático**:
    
    *   Previsão: R$ 200.000
        
    *   Real: R$ 220.000
        
    *   Erro absoluto: |200.000 - 220.000| = 20.000
        
*   Todos os erros têm o mesmo peso

MAE (Mean Absolute Error) = 4017.24

Como é calculado na prática:
1. Para cada predição:
   - Calcula a diferença entre valor real e previsto
   - Pega o valor absoluto dessa diferença (ignora o sinal)
2. Calcula a média de todos os erros absolutos

Exemplo com 3 predições:
```python
# Predição 1
Real: R$220.000 | Previsto: R$200.000
Erro¹ = |220.000 - 200.000| = 20.000

# Predição 2
Real: R$180.000 | Previsto: R$190.000
Erro² = |180.000 - 190.000| = 10.000

# Predição 3
Real: R$250.000 | Previsto: R$245.000
Erro³ = |250.000 - 245.000| = 5.000

# Cálculo MAE
MAE = (20.000 + 10.000 + 5.000) / 3 = 11.667
```

Vantagens do MAE:
- Fácil interpretação (está na mesma unidade dos dados)
- Todos os erros têm o mesmo peso
- Menos sensível a outliers que MSE/RMSE
- Interpretação direta: em média, o modelo erra por R$4.017,24 independente da direção

O MAE = 4017.24 significa que, em média, as previsões do modelo desviam R$4.017,24 do valor real, seja para mais ou para menos.    

Max Error
---------

*   O maior erro encontrado
    
**Exemplo prático**:
    
    *   Entre todos os erros, qual foi o maior?
        
    *   Útil quando você precisa garantir que nunca erra mais que um valor X

Como é calculado:
Para cada previsão, calcula a diferença absoluta entre valor real e previsto
Seleciona o maior valor entre todas essas diferenças
Exemplo Prático:
```python
# Predição 1
Real: R$220.000 | Previsto: R$200.000
Erro¹ = |220.000 - 200.000| = 20.000

# Predição 2
Real: R$180.000 | Previsto: R$190.000
Erro² = |180.000 - 190.000| = 10.000

# Predição 3
Real: R$250.000 | Previsto: R$245.000
Erro³ = |250.000 - 245.000| = 5.000

# Max Error = max(20.000, 10.000, 5.000) = 20.000
```
Utilidade:
- Identifica o pior cenário possível
- Útil quando há limites críticos de erro
- Ajuda a estabelecer garantias de performance
- Importante em aplicações onde erros grandes são inaceitáveis

No caso do nosso modelo, o maior erro encontrado foi de R$23.469,48, significando que essa foi a maior diferença entre uma previsão e o valor real
        

Quando Usar Cada Um?
--------------------

1.  **Use R²**: Para comparar modelos diferentes
    
2.  **Use MSE**: Quando erros grandes são muito problemáticos
    
3.  **Use RMSE**: Quando quer ver o erro na mesma unidade dos dados
    
4.  **Use MAE**: Quando todos os erros têm a mesma importância
    
5.  **Use Max Error**: Quando precisa garantir um limite máximo de erro