# 🔐 Sistema Inteligente de Detecção de Fraudes Bancárias com Machine Learning

## 📌 Visão Geral do Projeto

Este projeto apresenta o desenvolvimento de um modelo de **Machine Learning supervisionado** aplicado à **detecção de fraudes bancárias**, utilizando técnicas de análise de dados e classificação preditiva.

O objetivo é criar um sistema capaz de analisar padrões em transações financeiras e identificar operações com comportamento suspeito, auxiliando instituições financeiras na redução de riscos, prevenção de perdas e aumento da segurança dos clientes.

A solução utiliza algoritmos de aprendizado de máquina para aprender com dados históricos de transações, identificando características que diferenciam operações legítimas de possíveis fraudes.

---

# 🎯 Objetivo

O principal objetivo do projeto é demonstrar como a Inteligência Artificial pode ser aplicada no setor financeiro para:

- Detectar transações potencialmente fraudulentas;
- Reduzir análises manuais;
- Apoiar sistemas antifraude em tempo real;
- Identificar padrões ocultos em grandes volumes de dados;
- Auxiliar equipes de segurança e risco financeiro.

---

# 🧠 Abordagem de Machine Learning

O projeto utiliza um modelo de **aprendizado supervisionado**, onde o algoritmo recebe exemplos históricos classificados e aprende a identificar padrões.

O fluxo desenvolvido:

1. Carregamento e preparação dos dados;
2. Análise exploratória do conjunto de dados;
3. Tratamento e separação das variáveis;
4. Divisão dos dados em treinamento e teste;
5. Treinamento do modelo;
6. Avaliação dos resultados;
7. Análise da capacidade de identificação de fraudes.

---

# 🌳 Modelo Utilizado

## Random Forest Classifier

O modelo principal utilizado foi o **Random Forest**, um algoritmo baseado em múltiplas árvores de decisão.

Ele foi escolhido por apresentar bons resultados em problemas de classificação, principalmente em cenários onde existem:

- Muitas variáveis de entrada;
- Relações complexas entre os dados;
- Necessidade de maior robustez contra overfitting.

Configuração utilizada:

```python
RandomForestClassifier(
    n_estimators=50,
    max_depth=10,
    random_state=42
)
