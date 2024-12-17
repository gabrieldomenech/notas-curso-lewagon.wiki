Explicação das Métricas de Avaliação em Machine Learning
--------------------------------------------------------

R² (R-quadrado)
---------------

*   É como uma "nota" que damos ao modelo, de 0 a 1
    
*   **Exemplo prático**:
    
    *   R² = 0.8 significa que seu modelo explica 80% dos dados
        
    *   R² = 0.2 significa que explica apenas 20% (modelo fraco)
        

MSE (Mean Squared Error)
------------------------

*   Mede o "tamanho do erro" ao quadrado
    
*   **Exemplo prático**:
    
    *   Previsão de preço de casa: R$ 200.000
        
    *   Preço real: R$ 220.000
        
    *   Erro: 20.000² = 400.000.000
        
*   Penaliza erros grandes mais fortemente
    

RMSE (Root Mean Squared Error)
------------------------------

*   É a raiz quadrada do MSE
    
*   **Exemplo prático**:
    
    *   Usando o exemplo anterior: √400.000.000 = 20.000
        
    *   Mais fácil de interpretar pois está na mesma unidade dos dados originais
        
    *   "Em média, erramos R$ 20.000 nas previsões"
        

MAE (Mean Absolute Error)
-------------------------

*   Média dos erros em valor absoluto
    
*   **Exemplo prático**:
    
    *   Previsão: R$ 200.000
        
    *   Real: R$ 220.000
        
    *   Erro absoluto: |200.000 - 220.000| = 20.000
        
*   Todos os erros têm o mesmo peso
    

Max Error
---------

*   O maior erro encontrado
    
*   **Exemplo prático**:
    
    *   Entre todos os erros, qual foi o maior?
        
    *   Útil quando você precisa garantir que nunca erra mais que um valor X
        

Quando Usar Cada Um?
--------------------

1.  **Use R²**: Para comparar modelos diferentes
    
2.  **Use MSE**: Quando erros grandes são muito problemáticos
    
3.  **Use RMSE**: Quando quer ver o erro na mesma unidade dos dados
    
4.  **Use MAE**: Quando todos os erros têm a mesma importância
    
5.  **Use Max Error**: Quando precisa garantir um limite máximo de erro