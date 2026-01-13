# 📈 Motor de Otimização de Preços para Varejo

### **Visão Geral do Projeto**
Este projeto foca na otimização de estratégias de precificação no varejo utilizando Python e Machine Learning. Analisando dados históricos de vendas de uma rede varejista, construí um algoritmo para medir a **elasticidade de preço** e determinar o ponto ótimo de preço que maximiza o **Lucro Total** (e não apenas a Receita).

A análise piloto em um produto de alto volume identificou um potencial de aumento de **16,8% no lucro semanal**, o que se traduz em um ganho adicional de **$6.400 por semana** apenas corrigindo a subprecificação.

### **O Problema de Negócio**
Varejistas frequentemente lutam para encontrar o "ponto ideal" de preço.
* **Preço muito alto:** A demanda cai, perde-se volume.
* **Preço muito baixo:** O volume é alto, mas as margens são esmagadas (deixando dinheiro na mesa).

O objetivo deste projeto foi ir além da tentativa e erro ("chute") e usar regressão estatística para encontrar matematicamente o preço que maximiza a diferença entre Receita e o CMV (Custo da Mercadoria Vendida).

### **Metodologia**
1.  **Auditoria e Limpeza de Dados:** Agregação de dados transacionais (+1.700 produtos) em resumos semanais para tratar ruídos e outliers.
2.  **Scanner de Elasticidade:** Desenvolvimento de um script em Python para varrer automaticamente todas as combinações de Loja/Item e identificar produtos com alta sensibilidade a preço (Correlação < -0,7).
3.  **Modelagem de Demanda (Regressão OLS):** Uso da biblioteca `statsmodels` para quantificar a relação entre Preço e Quantidade.
    * *Modelo Resultante:* $Quantidade = 765 - 1,68(Preço)$
    * *Ajuste do Modelo ($R^2$):* 0,99 (Poder preditivo extremamente forte).
4.  **Otimização de Lucro:** Integração de uma premissa de CMV (Custo da Mercadoria Vendida) para projetar a curva de lucro e calcular o máximo matemático.

### **Resultados Chave**
A análise focou no **Item 391** na **Loja 30** (um caso de alta variância de preço).

| Métrica | Performance Atual | Modelo Otimizado | Impacto |
| :--- | :--- | :--- | :--- |
| **Preço Unitário** | $230,09 | **$291,69** | Preço ajustado para capturar margem |
| **Vendas Projetadas** | 380 unidades | 275 unidades | Volume reduzido estrategicamente |
| **Lucro Semanal** | $38.295 | **$44.742** | **+$6.447 (+16,8%)** |

*> **Insight:** Os dados revelaram que a loja estava priorizando volume em detrimento do valor. Ao aumentar o preço, a queda no volume de vendas foi compensada pelo aumento massivo na margem de contribuição unitária.*

### **Visualizando a Oportunidade**
<img width="989" height="588" alt="chart_otimizacao" src="https://github.com/user-attachments/assets/0aa510cd-fc8e-4372-b41a-fdc7ee242e1b" />

*A linha verde representa o lucro projetado em diferentes faixas de preço. O ponto vermelho é o status atual; o ponto azul é o alvo otimizado.*

### **Tech Stack**
* **Python:** Lógica core e manipulação de dados.
* **Pandas:** Agregação e limpeza de dados (ETL).
* **Statsmodels:** Regressão Linear (OLS) para previsão de demanda.
* **Matplotlib/Seaborn:** Visualização de curvas de demanda e cenários de lucro.
* **Jupyter Notebook:** Ambiente de desenvolvimento interativo.

