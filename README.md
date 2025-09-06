# Nivelamento - Bootcamp de Machine Learning

Respostas para as questões de nivelamento do bootcamp, baseadas nos meus conhecimentos prévios em Ciência de Dados.

## 1. O que é Machine Learning?

Machine Learning é uma área da IA que ensina computadores a aprenderem a partir de dados. Em vez de programarmos regras explícitas, nós fornecemos um grande volume de dados para um algoritmo, que identifica padrões e aprende a fazer previsões ou tomar decisões sobre novos dados.

## 2. Conceitos: Conjunto de Treinamento, Validação e Teste

A divisão de dados é fundamental para criar um bom modelo:

- **Conjunto de Treinamento:** A maior parte dos dados, usada para ensinar o modelo.
- **Conjunto de Validação:** Usado para ajustar os hiperparâmetros do modelo e evitar *overfitting*.
- **Conjunto de Teste:** Usado no final para uma avaliação imparcial do desempenho do modelo em dados que ele nunca viu.

## 3. Como Lidar com Dados Ausentes

Minha abordagem para tratar dados ausentes seria:
1.  **Investigar:** Entender por que os dados estão faltando.
2.  **Remover:** Se forem poucas as linhas com dados faltantes, a remoção pode ser uma opção.
3.  **Imputar:** Preencher os valores ausentes com a média, mediana (para dados numéricos) ou moda (para dados categóricos).
4.  **Prever:** Usar outro modelo de machine learning para estimar os valores faltantes.

## 4. Matriz de Confusão

É uma tabela usada para avaliar modelos de classificação. Ela compara os valores reais com as previsões do modelo e nos mostra os acertos e os tipos de erros cometidos:
- **Verdadeiros Positivos (VP)**
- **Verdadeiros Negativos (VN)**
- **Falsos Positivos (FP)**
- **Falsos Negativos (FN)**

Com ela, calculamos métricas importantes como acurácia, precisão e recall para entender a performance real do modelo.

## 5. Área de Interesse para Aplicação de Machine Learning

Como faço estágio em **Recursos Humanos (RH)**, vejo um potencial enorme nessa área. Algumas aplicações interessantes são:

- **Análise Preditiva de *Turnover*:** Criar modelos para prever quais colaboradores têm maior chance de deixar a empresa.
- **Otimização do Recrutamento:** Utilizar algoritmos para triagem automática de currículos, identificando os candidatos mais compatíveis.
- ***People Analytics*:** Recomendar planos de desenvolvimento e treinamentos personalizados com base na análise de dados de desempenho.
