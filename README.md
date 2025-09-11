# 💳 Projeto de Detecção de Fraude de Cartão de Crédito

## 📋 Sobre o Projeto

Este projeto tem como objetivo identificar transações fraudulentas em um dataset de cartões de crédito. É um problema clássico de aprendizado de máquina com classes desbalanceadas, onde apenas 0.17% das transações são fraudulentas.

**Dataset utilizado:** [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)

**Por que escolhi este projeto?**
- É um problema do mundo real com aplicação prática
- Me permite explorar técnicas para lidar com dados desbalanceados
- Me desafia a pensar nas métricas mais adequadas para avaliação

## 🚀 Como Executar o Projeto

### Pré-requisitos
- Python 3.7 ou superior
- Pip (gerenciador de pacotes do Python)

### Passo a Passo

1. **Clone o repositório**:
   ```bash
   git clone https://github.com/seu-usuario/projeto-fraude.git
   cd projeto-fraude
   ```

2. **Crie um ambiente virtual** (recomendado):
   ```bash
   # No Windows
   python -m venv venv
   venv\Scripts\activate
   
   # No macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Instale as dependências**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Baixe o dataset**:
   - Acesse [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)
   - Faça o download do arquivo `creditcard.csv`
   - Coloque o arquivo na pasta do projeto

5. **Execute o Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```
   - Abra o arquivo `main.ipynb`
   - Execute as células sequencialmente

## 🔍 Meu Processo de Aprendizagem

### 1. Análise Exploratória (EDA)
Observações:
- O dataset é extremamente desbalanceado (apenas 492 fraudes em 284.807 transações)
- As features V1-V28 já estão anonimizadas e normalizadas
- A feature 'Amount' precisa ser escalonada

### 2. Pré-processamento
Primeiro desafio: **lidar com dados desbalanceados**
- Podemos usar o parâmetro `class_weight='balanced'` nos modelos
- Existem técnicas como SMOTE, mas optei por começar com a abordagem mais simples

### 3. Escolha dos Modelos

**Por que escolhi Regressão Logística e Random Forest?**

| Modelo | Por que escolhi? | O que esperava aprender |
|--------|------------------|-------------------------|
| **Regressão Logística** | Modelo linear simples, bom para baseline | Como modelos lineares performam em problemas complexos |
| **Random Forest** | Modelo ensemble mais complexo | Como árvores de decisão lidam com relações não-lineares |

Queria comparar um modelo mais simples com um mais complexo para entender as vantagens e desvantagens de cada um.

### 4. Avaliação dos Modelos

**Uma lição:** Nem sempre a acurácia é a métrica mais importante!

Neste caso de detecção de fraudes:
- **Recall** é crucial: queremos capturar o máximo de fraudes possíveis
- **Precision** é importante, mas menos: melhor ter alguns falsos positivos do que perder fraudes reais
- **F1-Score** balanceia ambas as métricas

## 📊 Resultados e Insights

O Random Forest performou significativamente melhor:

| Métrica | Regressão Logística | Random Forest |
|---------|---------------------|---------------|
| Recall | 0.878378 | 0.702703 |
| F1-Score | 0.124521 | 0.815686 |

**O que isso me ensinou?**
- Modelos mais complexos podem capturar melhor padrões não-lineares em dados desbalanceados
- O trade-off entre precision e recall varia conforme o problema
- Contexto é tudo: em fraudes, recall alto é mais importante que precision alta


## 💭 Considerações Finais

Este projeto me ajudou a exercitar:
- Entendendimento do problema de negócio
- Avaliação das métricas certas para cada contexto
- Interpretação de resultados

---

*Este projeto foi desenvolvido como case de aprendizado em ciência de dados. Feedback e sugestões são muito bem-vindos!* 😊