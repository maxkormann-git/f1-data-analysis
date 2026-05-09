# Resumo dos Dados Analisados — GP Bahrain 2023

**Fonte:** API oficial F1 via fastf1 v3.8.3  
**Corrida:** Bahrain Grand Prix — 05/03/2023  
**Circuito:** Sakhir, Bahrain  
**Pilotos na corrida:** 20

---

## Dados Brutos

| Métrica                  | Valor     |
|--------------------------|-----------|
| Total de voltas brutas   | 1.056     |
| Voltas após filtros      | 826       |
| Pilotos com dados        | 20        |
| Voltas descartadas       | 230       |
| Motivo do descarte       | Pit stops, Safety Car, outlaps |

---

## Distribuição por Composto

| Composto | Voltas Válidas | % do Total |
|----------|---------------|------------|
| HARD     | 503           | 60.9%      |
| SOFT     | 314           | 38.0%      |
| MEDIUM   | 9             | 1.1%       |

> O HARD foi amplamente dominante — estratégia de stint longo adotada pela maioria dos pilotos para o Bahrain, circuito de alta degradação.

---

## Tempos de Volta

| Métrica         | Valor (s) |
|-----------------|-----------|
| Tempo mínimo    | ~96.4s    |
| Tempo médio     | ~98.1s    |
| Tempo máximo    | ~120s (incluindo SC) |
| Desvio padrão   | ~1.2s     |

---

## Degradação de Pneus — Regressão Linear

| Composto | Taxa (s/volta) | Perda em 20 voltas | Múltiplo vs HARD | Confiabilidade |
|----------|---------------|-------------------|------------------|----------------|
| HARD     | 0.006s        | 0.13s             | 1.0x (base)      | Alta (N=503)   |
| SOFT     | 0.015s        | 0.30s             | 2.3x             | Alta (N=314)   |
| MEDIUM   | 0.311s        | 6.22s             | 48.3x*           | Baixa (N=9)    |

> *Resultado do MEDIUM estatisticamente não confiável devido à amostra insuficiente (apenas 9 voltas).

---

## Top 6 Pilotos por Voltas Válidas

| Posição | Piloto | Voltas Válidas |
|---------|--------|---------------|
| 1       | VER    | ~57           |
| 2       | PER    | ~55           |
| 3       | HAM    | ~54           |
| 4       | ALO    | ~53           |
| 5       | SAI    | ~52           |
| 6       | RUS    | ~51           |

---

## Velocidade por Setor — Top 4 Pilotos

| Piloto | Setor 1 (km/h) | Setor 2 (km/h) | Setor 3 (km/h) |
|--------|---------------|---------------|---------------|
| VER    | ~260          | ~245          | ~255          |
| PER    | ~259          | ~244          | ~254          |
| LEC    | ~258          | ~243          | ~253          |
| SAI    | ~257          | ~242          | ~252          |

> Valores aproximados baseados nos speed traps registrados pelo fastf1.

---

## Notebooks

| Notebook                      | Análises                              | Gráficos |
|-------------------------------|---------------------------------------|----------|
| F1_laptime_explorer.ipynb     | Exploração, tempos, velocidade        | 1        |
| 02_tire_degradation.ipynb     | Degradação, stints, heatmap           | 5        |
| 03_safety_car_impact.ipynb    | Impacto do Safety Car *(em breve)*    | —        |
