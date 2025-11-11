# 🎯 Dashboard Interativo de Predição de Cancelamentos Hoteleiros

#### Aluno: Tiago Alves dos Santos Neto
##
Este projeto é um dashboard interativo construído com HTML, CSS e JavaScript puro (Vanilla JS), utilizando a biblioteca Chart.js para visualização de dados e PapaParse para o carregamento do arquivo CSV. O objetivo é permitir a comparação rápida e visual de três algoritmos de Machine Learning (Regressão Logística, KNN e SVM) na tarefa de predição de cancelamentos de reservas hoteleiras.

## 🚀 Funcionalidades Principais

O dashboard simula o fluxo de trabalho de Machine Learning, desde o carregamento dos dados até a otimização e comparação de modelos.

### 1. Carregamento de Dados
* **`hotel_bookings.csv`**: Simula o carregamento e a análise inicial do dataset, exibindo o total de registros e a taxa de cancelamento.

### 2. Escolha e Configuração do Algoritmo
O usuário pode selecionar e configurar hiperparâmetros para três modelos distintos:
* **📈 Regressão Logística (LR)**: Configuração de seleção de features e uso de RFE (Recursive Feature Elimination).
* **🎯 K-Nearest Neighbors (KNN)**: Definição do número de vizinhos (`K`) e da métrica de distância (Euclidiana ou Manhattan).
* **⚡ Support Vector Machine (SVM)**: Escolha do tipo de Kernel (Linear ou RBF) e definição do valor de Regularização (`C`).

### 3. Pré-processamento
Opções para simular etapas cruciais de pré-processamento:
* **⚖️ Usar SMOTE**: Simula o balanceamento de classes para tratar o desequilíbrio (visando aumentar o **Recall**).
* **📊 Aplicar Normalização**: Simula o escalonamento dos dados, essencial para algoritmos baseados em distância (KNN, SVM).

### 4. Modos de Treinamento
* **🚀 Modo Rápido**: Para experimentação e testes rápidos (~1 segundo).
* **🎯 Modo Completo**: Para simular resultados mais precisos e estáveis (~3 segundos).

### 5. Visualização e Análise de Resultados
Após o treinamento, o dashboard exibe:
* **Métricas de Performance**: AUC Score, Acurácia, Precisão, Recall e F1-Score.
* **Gráficos**:
    * **Curva ROC**: Visualiza a capacidade discriminatória do modelo.
    * **Matriz de Confusão**: Mostra o desempenho em termos de Verdadeiros Positivos/Negativos e Falsos Positivos/Negativos.
* **Interpretação do Modelo**:
    * Análise de coeficientes (para LR) ou comportamento do algoritmo (KNN, SVM).
    * **🎯 Importância das Variáveis**: Gráfico de barras simulado que destaca os preditores mais influentes.
* **Comparação Rápida**: Exibe o resumo dos últimos modelos treinados.

### 6. Ações de Comparação e Melhoria
* **📊 Comparar Todos os Algoritmos**: Treina e compara LR, KNN e SVM simultaneamente no modo rápido, fornecendo uma **Recomendação Final** do melhor modelo com base nas métricas.
* **🔄 Melhorar Modelo Atual**: Simula a aplicação de Feature Engineering e Otimização de Hiperparâmetros (Grid Search), mostrando a análise detalhada do ganho em performance.

## 🛠️ Tecnologias Utilizadas

* **HTML5 e CSS3**: Estrutura e estilização do Dashboard.
* **Vanilla JavaScript**: Lógica de controle, manipulação do DOM e simulação dos modelos de Machine Learning.
* **Chart.js**: Biblioteca utilizada para renderizar dinamicamente os gráficos (Curva ROC e Matriz de Confusão).
* **PapaParse**: Biblioteca para carregar e analisar o arquivo CSV de dados.

## ⚙️ Como Executar

1.  **Clone o repositório** ou baixe os arquivos `index.html` e `script.js`.
2.  Crie um arquivo chamado `hotel_bookings.csv` (o sistema simula o carregamento, mas a presença do arquivo é ideal).
3.  Abra o arquivo `index.html` em qualquer navegador moderno.
4.  Clique em **"📥 Carregar hotel_bookings.csv"** para iniciar a simulação.

## 👨‍💻 Estrutura do Código (`script.js`)

A lógica principal reside em simular os resultados do ML de forma realista e didática, utilizando as configurações do usuário:

* **`generateModelResults()`**: Função que simula o treinamento do modelo, ajustando as métricas (AUC, Acurácia, etc.) com base no algoritmo selecionado, modo de treinamento (rápido/completo) e opções de pré-processamento (SMOTE/Scaling).
* **`updateROCChart()`**: Cria a visualização da Curva ROC utilizando uma fórmula simples para garantir que a curva seja realisticamente convexa e reflita o AUC simulado.
* **`showImprovementAnalysis()`**: Cálcula e exibe o ganho percentual nas métricas após a simulação de melhoria.
* **`showFinalRecommendation()`**: Analisa os resultados de todos os modelos comparados e oferece uma recomendação embasada.