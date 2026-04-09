Aqui está o seu README traduzido para o Português (Brasil), mantendo os termos técnicos essenciais em inglês para preservar o padrão da área de ML.

-----

# 🛠️ Manutenção Preditiva Industrial: Pipeline de ML End-to-End

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md) 

### **Impacto de Negócio: Reduzindo Downtime via Predição Inteligente de Falhas**

O **downtime** não planejado custa bilhões anualmente à indústria de manufatura. Este projeto entrega um sistema de manutenção preditiva de alta precisão utilizando o [**AI4i 2020 Predictive Maintenance Dataset**](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset), alcançando um equilíbrio robusto entre a detecção precoce de falhas e a confiabilidade dos alarmes.

-----

## 🚀 Resultados Chave

|**Métrica**|**Score**|**Impacto**|
|---|---|---|
|**ROC AUC**|**0.9860**|Capacidade excepcional de distinguir entre estados saudáveis e de falha.|
|**Recall Otimizado**|**85%**|Captura com sucesso 8,5 de cada 10 falhas antes que elas ocorram.|
|**Precision**|**\~75.4%**|Minimiza "Alarmes Falsos", garantindo que as equipes foquem em ameaças reais.|
|**Calibration**|**Isotonic**|Probabilidades alinhadas com a frequência real para tomadas de decisão confiáveis.|

-----

## 🧠 Explainable AI (XAI) & Insights

Para garantir que o modelo seja confiável para engenheiros de fábrica, implementei **SHAP** para explicar o "porquê" por trás de cada predição.

> ![SHAP Summary Plot](./images/shap-model-insights.png)
>
> *Legenda: Valores SHAP destacando Torque e Process Temperature como os principais drivers de falha mecânica.*

-----

## 📊 Análise de Performance

> ![Final confusion matrix](./images/final-confusion-matrix.png)
>
> *Legenda: Confusion Matrix demonstrando o trade-off estratégico entre sensibilidade e precisão.*

-----

## 🧠 Destaques Técnicos

  - **Model Tournament:** Avaliação de múltiplas arquiteturas (Logistic Regression, RF, SVM, XGBoost). O **LightGBM** emergiu como vencedor devido à sua superior relação velocidade/acurácia.

  - **Tratamento de Desbalanceamento:** Implementação de **SMOTE** dentro de um pipeline especializado para lidar com eventos raros de falha sem induzir **Data Leakage**.

  - **Explainable AI (XAI):** Integração de **SHAP** (Shapley Additive Explanations) para fornecer transparência, permitindo que engenheiros entendam *por que* uma máquina foi sinalizada com risco.

  - **Production Packaging:** O modelo final é serializado em um **Production Package** usando `joblib`, incluindo o estimador calibrado, o **Decision Threshold** otimizado e o esquema de features validado.

-----

## 🧪 Feature Selection Benchmarking

Para garantir que o modelo permanecesse leve para deploy em **Edge Computing** sem sacrificar a acurácia, realizei um "Torneio de Métodos de Seleção de Features":

  - **Filter Methods:** Análise de Correlação e Variance Thresholding para remover sinais redundantes.
  - **Wrapper Methods:** Recursive Feature Elimination (RFE) para encontrar a contagem ideal de variáveis.
  - **Embedded Methods:** Importância baseada em "Gain" do LightGBM e Random Forest.
  - **O Vencedor (Boruta):** Selecionei o **Boruta** como método campeão. Ele superou os demais ao identificar as "**Shadow Features**", garantindo que apenas sensores com poder preditivo estatisticamente significante (as **Champion Features**) fossem incluídos.

-----

## 🛠️ Tech Stack

  - **Data Science:** Pandas, NumPy, Scikit-Learn
  - **Feature Selection:** Boruta-Py, RFE
  - **Imbalanced Data:** Imbalanced-Learn (SMOTE)
  - **Gradient Boosting:** LightGBM, XGBoost
  - **Interpretability:** SHAP
  - **Deployment Tools:** Joblib (Serialization)

-----

## 📂 Estrutura do Projeto

1.   **`01_data_ingestion_and_eda.ipynb`**: **Ingestão de Dados e EDA.** Consumo automatizado do dataset via API, seguido de um "check-up" da saúde dos dados, identificando desbalanceamento de classes e padrões de sinais de sensores.

2.   **`02_feature_engineering_and_selection.ipynb`**: **O Torneio de Features.** Criação de features específicas do domínio e benchmarking de métodos de seleção (**Correlation, RFE e Boruta**). Define o conjunto de "**Champion Features**".

3.   **`03_model_tournament.ipynb`**: **Benchmarking Arquitetural.** Competição direta entre algoritmos baseline (**LightGBM, XGBoost, Random Forest e SVC**) usando **Stratified Cross-Validation**.

4.   **`04_model_refinement_and_business_impact.ipynb`**: **Otimização e Impacto de Negócio.** Refinamento de hiperparâmetros, **Isotonic Calibration** e análise de explicabilidade com **SHAP**. Conclui com a análise de **ROI** baseada em custos de manutenção e quebras evitadas.

-----

## 🔧 Instalação e Uso

### **1. Configuração do Ambiente**

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/ML-Industrial-Predictive-Maintenance-Pipeline.git
cd ML-Industrial-Predictive-Maintenance-Pipeline

# Crie um ambiente virtual e instale as dependências
pip install -r requirements.txt
```

### **2. Executando o Pipeline**

O projeto é modularizado para garantir um workflow limpo. Execute os notebooks sequencialmente de **01 a 04** para garantir a integridade do pipeline.

**Ordem do Pipeline:**  
`01 (Ingestion)` → `02 (Selection)` → `03 (Tournament)` → `04 (Impact / Refinement)`

> **Importante:** Siga esta ordem estritamente para evitar erros de dependência de arquivos. Cada etapa gera artefatos específicos (arquivos Parquet), configurações (JSON) e binários de modelos necessários para os passos seguintes.

### **3. Usando o Modelo Pré-treinado**

Você pode carregar o modelo final calibrado para predições em tempo real:

```python
import joblib

# Carrega o pacote pronto para produção
model_package = joblib.load('models/lgbm_calibrated_v1.joblib')

# Prediz a probabilidade de falha
# O input deve seguir o esquema das 'champion_features'
prediction = model_package.predict_proba(new_sensor_data)
```