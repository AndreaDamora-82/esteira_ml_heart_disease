# 🫀 Esteira de Aprendizado de Máquina — Heart Disease Classification

Projeto desenvolvido para a disciplina de Aprendizado de Máquina.  
Implementa uma esteira completa de ML para **classificação binária de doença cardíaca**, usando o [Heart Disease Dataset da UCI](https://archive.ics.uci.edu/dataset/45/heart+disease).

---

## 📌 Descrição do Projeto

O objetivo é construir um pipeline de ML end-to-end com todas as etapas necessárias:

| Etapa | Detalhe |
|-------|---------|
| **Dataset** | Heart Disease — UCI (303 amostras, 13 features) |
| **Problema** | Classificação binária (0 = sem doença, 1 = com doença) |
| **EDA** | Estatísticas descritivas, distribuições, correlações |
| **Transform. Colunas** | Z-score nas features contínuas + feature engineering (`age_group`) |
| **Transform. Linhas** | Remoção de duplicatas e outliers extremos (|z| > 3 no colesterol) |
| **Divisão** | 70% Treino / 15% Validação / 15% Teste (estratificado) |
| **Modelo** | Random Forest Classifier (200 árvores) |
| **Avaliação** | Acurácia, Precision, Recall, F1, Matriz de Confusão |
| **Predição** | Inferência para novo paciente simulado |

---

## 🚀 Como Reproduzir

### Pré-requisitos

- Python 3.8+
- Jupyter Notebook ou JupyterLab

### Passo a Passo

**1. Clone o repositório**
```bash
git clone https://github.com/SEU_USUARIO/esteira-ml-heart-disease.git
cd esteira-ml-heart-disease
```

**2. Crie um ambiente virtual (recomendado)**
```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
```

**3. Instale as dependências**
```bash
pip install -r requirements.txt
```

**4. Inicie o Jupyter**
```bash
jupyter notebook
```

**5. Abra e execute o notebook**
- Clique em `esteira_ml_heart_disease.ipynb`
- Execute célula por célula com `Shift+Enter`  
  **ou** vá em `Kernel → Restart & Run All`

---

## 📦 Dependências (`requirements.txt`)

```
ucimlrepo>=0.0.3
pandas>=1.5.0
numpy>=1.23.0
scikit-learn>=1.2.0
matplotlib>=3.6.0
seaborn>=0.12.0
jupyter>=1.0.0
```

---

## 📊 Resultados Esperados

- **Acurácia no teste:** ~83–88%
- **Matriz de Confusão:** exibida com `ConfusionMatrixDisplay`
- **Predição de exemplo:** paciente com alto risco cardíaco

---

## ⚠️ Disclaimer

Este projeto tem finalidade **exclusivamente educacional**.  
Os resultados do modelo **não substituem** diagnóstico médico profissional.
