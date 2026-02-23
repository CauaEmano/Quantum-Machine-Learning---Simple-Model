# ⚛️ Classificador Quântico Variacional (VQC) - Abordagem NISQ

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PennyLane](https://img.shields.io/badge/PennyLane-Quantum_Machine_Learning-purple)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-Machine_Learning-orange)

Este repositório contém a implementação completa de um pipeline de **Quantum Machine Learning (QML)** para classificação binária em espaços bidimensionais. O projeto foi desenvolvido como submissão para o processo seletivo da **LACIQ (Liga Acadêmica de Computação e Informação Quântica)**.

## 🎯 Objetivo do Projeto

O objetivo principal é construir e avaliar um Classificador Quântico Variacional utilizando o framework PennyLane. O modelo atua em simuladores quânticos da era NISQ (*Noisy Intermediate-Scale Quantum*) para aprender e separar dados em espaços geométricos com diferentes níveis de complexidade.

## 📂 Estrutura do Repositório

O projeto foi dividido em dois notebooks para isolar a avaliação do *baseline* da avaliação de expressividade, garantindo clareza e reprodutibilidade:

* `1_VQC_Baseline_Linear.ipynb`: Validação da arquitetura usando um conjunto de dados perfeitamente linear (`make_blobs`).
* `2_VQC_Expressividade_NonLinear.ipynb`: Avaliação da expressividade do modelo frente a um conjunto de dados complexo e ruidoso (`make_moons`).

## 🧠 Arquitetura Quântica

A solução foi modelada sob um pipeline híbrido (clássico-quântico):

1. **Pré-processamento Clássico:** Normalização dos dados de entrada utilizando `MinMaxScaler` do Scikit-Learn (intervalo de 0 a 1) para mapeamento unívoco nos ângulos da Esfera de Bloch. As classes da variável alvo foram mapeadas para `+1` e `-1`.
2. **Encoding Quântico:** Utilização do `AngleEmbedding` para injetar as *features* clássicas nos ângulos de rotação de 2 qubits físicos simulados (`default.qubit`).
3. **Ansatz Variacional:** * *Baseline:* `BasicEntanglerLayers`.
   * *Modelo Final (Não-Linear):* `StronglyEntanglingLayers`, aplicando rotações em múltiplos eixos (X, Y, Z) e emaranhamento denso para maximizar a expressividade geométrica.
4. **Medição:** Extração do valor esperado do observável `PauliZ` no qubit 0.
5. **Otimização Clássica:** Atualização dos pesos matemáticos através do `GradientDescentOptimizer`, minimizando a função de custo *Mean Squared Error* (MSE).

## 🚀 Como Executar

### Pré-requisitos
Instale as bibliotecas necessárias utilizando o `pip`:

```bash
pip install pennylane pennylane-lightning scikit-learn matplotlib numpy
```

### Execução
Basta abrir os notebooks Jupyter em sua IDE de preferência (Jupyter Lab, VSCode, Google Colab...) e executar as células sequencialmente. Todos os hiperparâmetros já estão configurados para a convergência ideal.

## 📊 Principais Resultados e Discussões

### 1. Convergência do Baseline Linear

O modelo base atingiu 100% de acurácia em menos de 10 épocas. A função de custo apresentou queda suave e contínua, validando matematicamente o pipeline híbrido de ponta a ponta.

### 2. Expressividade e Grid Search (Dataset Non-Linear)

Para o dataset make_moons (com ruído de 0.2), o Ansatz inicial sofreu de underfitting (estagnado em 68%). Após a transição para o StronglyEntanglingLayers, foi realizado um Grid Search para investigar a sensibilidade dos hiperparâmetros.

A descoberta analítica: A configuração ideal não foi a mais profunda. Um circuito com 4 camadas, 100 épocas e step size de 0.2 alcançou 88% de acurácia. Circuitos com 6 camadas tenderam ao overfitting ou instabilidade no gradiente, demonstrando que uma parametrização excessiva em dados ruidosos prejudica a generalização do modelo.

### 3. Limite de Decisão

![alt text](image.png)
A fronteira de decisão gerada comprova visualmente a capacidade do circuito em aprender distribuições não-lineares, "curvando" o espaço e ignorando pontos ruidosos isolados de forma generalista.

Desenvolvido por CauaEmano