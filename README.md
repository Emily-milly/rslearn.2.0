# 🚀 rslearn

Uma biblioteca de machine learning amigável para iniciantes, que automatiza pré-processamento, treinamento e avaliação.

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![License](https://img.shields.io/badge/license-GPL--3.0-green)
![Status](https://img.shields.io/badge/status-ativo-brightgreen)
![Contribuições](https://img.shields.io/badge/contribuições-bem--vindas-orange)

---

## 📑 Índice

- [Por que rslearn?](#-por-que-rslearn)
- [Novidades da versão](#-novidades-da-versão)
- [Modelos lineares](#-modelos-lineares)
- [Métricas](#-métricas)
- [Pré-processamento](#-pré-processamento)
- [Seleção de modelo](#-seleção-de-modelo)
- [Detalhes de otimização](#️-detalhes-de-otimização)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Instalação](#️-instalação)
- [Exemplo rápido](#-exemplo-rápido)
- [Documentação](#-documentação)
- [Objetivos do projeto](#-objetivos-do-projeto)
- [Autor](#-autor)
- [Licença](#-licença)

---

## ✨ Por que rslearn?

- ⚡ **Configuração mínima** — sem setup complexo
- 🤖 **Pipeline automático** (escalonamento, divisão, avaliação)
- 📊 **Métricas integradas** para regressão e classificação
- 🧠 **Pensado para iniciantes** aprenderem conceitos de ML na prática
- 🧩 **API limpa e simples**, inspirada no scikit-learn

---

## 🆕 Novidades da versão

**Versão atual:** `1.0.7` (anterior: `1.0.6`)
**Data de lançamento:** 03/05/2026

### 🚀 Features

- Novo módulo **`Pipeline`**, com método de análise embutido e suporte a classes de regularização
- Suporte ao método `evaluate()` em todas as classes de modelo
- Mais detalhes de parâmetros em `Pipeline` e `linear_model`: veja o [CHANGELOG](#) e o [README](#) de cada módulo
- Consulte as *docstrings* de cada classe para informações completas sobre parâmetros

### 🐛 Correções

- Verificação de *shape* incorreta em `linear_model`
- Comportamento incorreto do `AutoScaler`

### 🔄 Alterações

- Licença alterada de MIT para **GNU GPL v3**
- Método `analysis()` renomeado para `evaluate()` no `Pipeline`

### 🗂️ Novos arquivos e pastas

| Tipo   | Caminho                     |
|--------|------------------------------|
| Pasta  | `Pipeline/`                  |
| Arquivo | `Pipeline/_pipeline.py`     |

🔗 [Baixar versão específica do módulo](#) · [Histórico de downloads](#)

---

## 📊 Modelos lineares

- Regressão Linear (simples e múltipla)
- Regressão Logística (binária e multiclasse)
- Ridge Regression (regularização L2)
- Lasso Regression (regularização L1)
- Elastic Net (L1 + L2)

## 📏 Métricas

- Erro Quadrático Médio (MSE)
- Erro Absoluto Médio (MAE)
- Raiz do Erro Quadrático Médio (RMSE)
- R² Score
- Acurácia (classificação)

> ✔️ Suporta tarefas de saída única e múltiplas saídas.

## 🔧 Pré-processamento

- `StandardScaler`
- `MinMaxScaler`

## 🧪 Seleção de modelo

- `train_test_split`, com suporte a `stratify` para amostragem balanceada

---

## ⚙️ Detalhes de otimização

Todos os modelos do rslearn são implementados usando **Gradient Descent**.

> ⚠️ **Importante:** o escalonamento de features é altamente recomendado para uma convergência estável e mais rápida. Use `StandardScaler` (recomendado) ou `MinMaxScaler`.

### 🤖 Escalonamento automático

Os modelos `LinearRegression`, `LogisticRegression`, `Ridge`, `Lasso` e `ElasticNet` já incluem escalonamento automático no método `fit()`:

```python
model.fit(X, y, scale=True)  # padrão
```

Isso aplica o `StandardScaler` internamente e ajuda a evitar instabilidade numérica.

---

## 📁 Estrutura do projeto

```
rslearn/
│
├── linear_model/
│   ├── _linear_regression.py
│   ├── _logistic_regression.py
│   ├── _ridge.py
│   ├── _lasso.py
│   └── _elastic_net.py
│
├── preprocessing/
│   └── _scaler.py
│
├── metrics/
│   └── _regression.py
│
├── model_selection/
│   └── _split.py
│
└── README.md
```

📌 Cada módulo tem seu próprio `README.md`, com exemplos de uso e explicações detalhadas.

---

## 🛠️ Instalação

**Instalar a versão estável mais recente:**

```bash
pip install rslearn-ML
```

**Instalar a partir do código-fonte:**

```bash
git clone https://github.com/Emily-milly/rslearn.2.0
cd rslearn
pip install -r requirements.txt
```

🔗 [Baixar uma versão específica da biblioteca](#)

---

## 📌 Exemplo rápido

```python
from rslearn.linear_model import LinearRegression
from rslearn.preprocessing import StandardScaler
import numpy as np

X = np.array([10, 20, 30]).reshape(-1, 1)
y = np.array([5, 10, 15])

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

model = LinearRegression()
model.fit(X_scaled, y)

print(model.predict([[40]]))
```

---

## 📚 Documentação

Cada pasta do projeto inclui seu próprio `README.md`, cobrindo:

- Uso
- Parâmetros
- Exemplos
- Funcionamento interno

---

## 🎯 Objetivos do projeto

- Entender algoritmos de ML do zero
- Construir uma API no estilo scikit-learn
- Criar componentes de ML reutilizáveis e modulares
- Aprender design de sistemas de ML do mundo real
- Testar e evoluir a própria habilidade técnica

---

## 🧑‍💻 Autor

Rustam Singh Bhadouriya · Guilherme Augusto · Will

## 📜 Licença

Este projeto está licenciado sob a **GNU GPL v3**.
