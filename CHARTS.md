# Galeria de Gráficos — F1 Data Analysis

Todos os gráficos gerados pelo projeto em ordem cronológica de criação.

---

## 01 — Distribuição de Tempos de Volta
**Notebook:** F1_laptime_explorer.ipynb

Histograma com a distribuição dos tempos de volta de todas as voltas válidas da corrida, incluindo linha de média como referência visual.

![Distribuição de Tempos](outputs/figures/01_lap_time_distribution.png)

---

## 02a — Box Plot por Composto
**Notebook:** 02_tire_degradation.ipynb

Distribuição estatística dos tempos de volta separada por composto de pneu. Mostra mediana, intervalo interquartil e outliers para SOFT, MEDIUM e HARD.

![Box Plot por Composto](outputs/figures/02a_boxplot_compostos.png)

---

## 02b — Curvas de Degradação com Regressão Linear
**Notebook:** 02_tire_degradation.ipynb

Scatter plot de TyreLife × LapTime para cada composto, com linha de tendência calculada via regressão linear (np.polyfit). Inclui taxa de degradação em s/volta e coeficiente R².

![Curvas de Degradação](outputs/figures/02b_degradation_curves.png)

---

## 02c — Comparativo Quantitativo de Degradação
**Notebook:** 02_tire_degradation.ipynb

Gráfico de barras duplo comparando a taxa de degradação por volta e a perda acumulada em 20 voltas para cada composto.

![Comparativo de Degradação](outputs/figures/02c_degradation_comparison.png)

---

## 02d — Evolução dos Stints por Piloto
**Notebook:** 02_tire_degradation.ipynb

Linhas de evolução do tempo de volta ao longo da vida do pneu para os 6 pilotos com mais voltas válidas. Cada stint é colorido pelo composto utilizado.

![Evolução dos Stints](outputs/figures/02d_stint_evolution.png)

---

## 02e — Heatmap de Tempo Médio
**Notebook:** 02_tire_degradation.ipynb

Mapa de calor cruzando piloto × composto, mostrando o tempo médio de volta. Verde = mais rápido, vermelho = mais lento. Células pretas indicam combinações não utilizadas na corrida.

![Heatmap](outputs/figures/02e_heatmap.png)
