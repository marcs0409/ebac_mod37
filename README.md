# Previsão de Intenção de Compra de Clientes em Loja Web

Este projeto de Data Science tem como objetivo criar um modelo preditivo para antecipar a intenção de compra de clientes em um site de e-commerce. A análise é baseada em dados demográficos e históricos de consumo multicanal.

## 📌 Etapas do Projeto

O desenvolvimento completo está documentado no notebook `Profissao Cientista de Dados M37 Projeto.ipynb` e foi dividido em 4 etapas principais:

1. **Preparação e Exploração dos Dados:**
   - Limpeza e remoção de valores nulos.
   - Tratamento de outliers nas variáveis de Renda e Idade utilizando o método IQR.
   - Análise exploratória focada em extração de *insights* e *storytelling* visual.

2. **Pré-processamento:**
   - Análise de correlação matemática para seleção de features úteis.
   - Codificação de variáveis categóricas (Label Encoding para Escolaridade e One-Hot Encoding para Estado Civil).
   - Divisão dos dados em treino (80%) e teste (20%) com estratificação.
   - Padronização das escalas das variáveis numéricas com `StandardScaler`.

3. **Modelagem de Machine Learning:**
   - Treinamento de dois algoritmos para o problema de classificação binária (Comprou na Web vs Não Comprou):
     - Regressão Logística
     - Random Forest (Floresta Aleatória)

4. **Avaliação e Resultados:**
   - Os resultados foram avaliados com base no `Classification Report` (Acurácia, F1-Score) e pela Matriz de Confusão.
   - **Conclusão:** O modelo de **Random Forest** demonstrou capacidade superior na identificação de padrões complexos, sendo o algoritmo recomendado para direcionar as futuras campanhas de marketing da empresa.

## 🛠 Tecnologias Utilizadas
- Python
- Pandas, NumPy
- Matplotlib
- Scikit-Learn