# 🤖 Previsão de Score de Crédito de Clientes

Este projeto utiliza **aprendizado de máquina em Python** para prever o **score de crédito** de clientes com base em informações cadastrais e comportamento financeiro.  
O objetivo é classificar os clientes em **Boa (Good)**, **Regular (Standard)** ou **Ruim (Poor)**, permitindo tomadas de decisão mais estratégicas por parte das empresas.

Este projeto foi desenvolvido durante o curso **Jornada Python** da [Hashtag Treinamentos](https://www.hashtagtreinamentos.com/), como forma de aplicar conceitos de **Python, Machile Learning, pré-processamento de dados, treinamento de modelos e avaliação de desempenho**.

---

## 📌 Sobre o Projeto

O sistema realiza automaticamente:

- 📂 **Importação da base de dados** a partir de `clientes.csv`  
- 🧹 **Pré-processamento de dados**  
  - Codificação de variáveis categóricas com LabelEncoder  
  - Separação entre variáveis independentes (X) e dependente (y)  
  - Divisão em conjuntos de treino e teste  
- 🏗️ **Treinamento de modelos de aprendizado de máquina**  
  - RandomForestClassifier (Árvore de Decisão)  
  - KNeighborsClassifier (KNN)  
- 📊 **Avaliação de modelos** usando acurácia  
- 🔮 **Previsão de score de crédito para novos clientes** a partir de `novos_clientes.csv`  
- 💡 **Geração de resultados** para tomada de decisão e análise de risco

---

## 🚀 Tecnologias Utilizadas

- **Python**  
- **Pandas** – manipulação e análise de dados  
- **scikit-learn** – aprendizado de máquina, pré-processamento e avaliação de modelos  

---

## 📂 Estrutura do Projeto

- `inicial.ipynb` – Notebook principal com todo o fluxo de análise e previsão  
- `clientes.csv` – Base de dados dos clientes históricos  
- `novos_clientes.csv` – Base de dados dos novos clientes a serem avaliados  

---

## ▶️ Como Usar

1. Clone o repositório e instale as dependências: pip install pandas scikit-learn
2. Abra o notebook inicial.ipynb em um ambiente Jupyter (Jupyter Notebook, Jupyter Lab ou VS Code).
3. Execute as células do notebook passo a passo para:
- Pré-processar e codificar os dados
- Treinar e avaliar os modelos de machine learning
- Prever o score de crédito de novos clientes

--- 

  ## Contato

- Linkedin: [Neil Lopes](https://www.linkedin.com/in/neil-lopes-4a33a5383)
- E-mail: **neillopes237@gmail.com**
- Instagram: **neilzsz**

---

> Este projeto foi desenvolvido como parte do meu aprendizado em Python e Machine Learning, aplicando pré-processamento de dados, treinamento de modelos e avaliação de desempenho, contribuindo para a construção do meu portfólio profissional.
