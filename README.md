# F1 Data Analysis — GP Bahrain 2023

Projeto de análise exploratória de dados da temporada 2023 de Fórmula 1, utilizando a API oficial via biblioteca **fastf1**. O objetivo é transformar dados brutos de telemetria em insights sobre performance, estratégia de pneus e impacto de eventos de corrida.

---

## Objetivo

Desenvolver habilidades práticas de análise de dados aplicadas a um domínio real e rico em informações: a Fórmula 1. Cada notebook aborda uma dimensão diferente da corrida, construindo progressivamente um entendimento completo do GP do Bahrain 2023.

---

## Estrutura do Projeto

```
F1 Data Analysis/
│
├── F1_laptime_explorer.ipynb       # Notebook 01 — Coleta e exploração de dados
├── 02_tire_degradation.ipynb       # Notebook 02 — Análise de degradação de pneus
│
├── outputs/
│   └── figures/                    # Gráficos gerados pelos notebooks
│
├── requirements.txt                # Dependências do projeto
├── CHARTS.md                       # Galeria de gráficos em ordem cronológica
└── DATA_SUMMARY.md                 # Tabela resumo dos dados analisados
```

---

## Notebooks

### 01 — F1 Lap Time Explorer
Coleta e estruturação dos dados do GP do Bahrain 2023. Explora a estrutura do dataset fornecido pelo fastf1, realiza limpeza e filtragem das voltas, e produz as primeiras visualizações de distribuição de tempos e velocidade por setor.

**Análises:**
- Distribuição de tempos de volta por piloto
- Velocidade média por setor (Top 4 pilotos)
- Comparação de tempos entre pilotos ao longo da corrida

### 02 — Tire Degradation Analysis
Análise aprofundada do comportamento dos compostos de pneu ao longo da corrida. Utiliza regressão linear para quantificar a taxa de degradação de cada composto e compara estratégias de stint entre os pilotos.

**Análises:**
- Distribuição de tempos por composto (Box Plot)
- Curvas de degradação com regressão linear e R²
- Comparativo quantitativo SOFT vs MEDIUM vs HARD
- Evolução dos stints por piloto
- Heatmap de tempo médio por piloto e composto

---

## Principais Resultados

| Composto | Degradação (s/volta) | Perda em 20 voltas |
|----------|---------------------|--------------------|
| HARD     | ~0.006s             | ~0.13s             |
| SOFT     | ~0.015s             | ~0.30s             |

> O composto HARD apresentou degradação ~2.3x menor que o SOFT, explicando a estratégia dominante de stint longo com HARD adotada pela maioria dos pilotos no Bahrain 2023.

---

## Tecnologias

| Biblioteca     | Uso                                      |
|----------------|------------------------------------------|
| `fastf1`       | Acesso à API oficial de dados da F1      |
| `pandas`       | Manipulação e filtragem de DataFrames    |
| `numpy`        | Cálculos numéricos e regressão linear    |
| `matplotlib`   | Visualizações e gráficos customizados    |
| `seaborn`      | Gráficos estatísticos (boxplot, heatmap) |

---

## Como Executar

```bash
# 1. Instalar dependências
pip install -r requirements.txt

# 2. Executar os notebooks na ordem
# Notebook 01: F1_laptime_explorer.ipynb
# Notebook 02: 02_tire_degradation.ipynb
```

O fastf1 faz cache dos dados automaticamente na pasta `data/raw/` após o primeiro download.

---

## Fonte dos Dados

API oficial da Fórmula 1 acessada via [fastf1](https://github.com/theOehrly/Fast-F1) — biblioteca Python open source que fornece dados de telemetria, tempos de volta, compostos de pneu e muito mais de todas as corridas da F1.
