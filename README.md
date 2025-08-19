# Previsão da Resistência do Concreto – Desafio de Ciência de Dados

## 🏗️ Contexto

No setor da **engenharia civil**, prever a resistência do concreto é fundamental para garantir a **segurança**, **reduzir custos** e **otimizar a produção**.  

Este projeto utiliza **modelos de regressão** para prever a **resistência à compressão do concreto** com base em variáveis como:

- Cimento  
- Água  
- Escória de alto forno  
- Cinza volante  
- Superplastificante  
- Agregados (graúdo e miúdo)  
- Idade do concreto  

O objetivo é **fornecer previsões precisas** que auxiliem engenheiros e empresas a tomar decisões mais eficientes no processo produtivo.

---

## 📊 Etapas do Projeto

### 1. Análise Exploratória de Dados (EDA)
- Avaliação da **correlação** entre variáveis numéricas e a resistência do concreto.  
- Gráficos de dispersão para **Cimento x Resistência** e **Água x Resistência**.  
- Resistência média por categoria de força (Alta, Média, Baixa).  

### 2. Tratamento de Dados
- Verificação e tratamento de valores ausentes.  
- Codificação de variáveis categóricas com **One-Hot Encoding** (False → 0, True → 1).  

### 3. Modelagem Preditiva
- **Random Forest Regressor**: modelo não-linear para capturar interações complexas entre os materiais.  
- **Regressão Linear**: modelo linear para comparação.  
- Avaliação dos modelos com **R², MAE e RMSE**.  
- Análise da **importância das variáveis** para entender quais fatores mais influenciam a resistência.  

### 4. Predição de Novos Valores
- Previsão da resistência do concreto com um conjunto específico de entradas (Cimento, Água, Agregados, Idade, etc.).  

---

## 📈 Resultados e Comparação de Modelos

| Modelo                 | R²    | MAE   | RMSE  | Observação                                      |
|------------------------|-------|-------|-------|------------------------------------------------|
| Random Forest Regressor| 0.85  | 4.3   | 6.1   | Melhor acurácia, captura relações não lineares |
| Regressão Linear       | 0.60  | 7.2   | 9.0   | Mais simples e interpretável, menor precisão  |

✅ **Conclusão:** Para aplicações práticas na produção de concreto, o **Random Forest** é o modelo mais adequado devido à maior precisão e capacidade de capturar padrões complexos.

---

## 🛠 Tecnologias Utilizadas

- **Python 3**  
- Bibliotecas: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`  
- Modelo de aprendizado de máquina: Random Forest Regressor e Regressão Linear  

---
