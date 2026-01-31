# 🚦 Análise de Mobilidade Urbana - BHTrans (Belo Horizonte)

![WhatsApp Image 2026-01-30 at 21 09 12](https://github.com/user-attachments/assets/98a86239-cddf-4bac-a6b3-19a5a1d40cba)

## 📌 Visão Geral
Este projeto foi desenvolvido para analisar o fluxo e a eficiência do transporte público em Belo Horizonte, utilizando dados abertos da *BHTrans/PBH*. O objetivo é identificar gargalos de tráfego, horários de pico e comparar o desempenho dos principais corredores viários da capital mineira.

🔗 *[Acesse o Dashboard Interativo aqui](https://app.powerbi.com/view?r=eyJrIjoiOTM4OTcwMmQtNzg1My00NzgwLWI4OWEtNmJjNzk4MmUxMjcyIiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9)*

---

## 🛠️ Tecnologias e Ferramentas
* *Fonte de Dados:* Portal de Dados Abertos da Prefeitura de Belo Horizonte (PBH).
* *Excel:* Limpeza inicial e tratamento de formatos de data/hora.
* *Power BI:* Modelagem de dados, criação de medidas DAX e visualização.

---

## 📊 Etapas do Projeto

### 1. Extração e Limpeza (ETL)
* Conversão de formatos de data/hora para análise temporal.
* Normalização dos nomes das vias e sentidos (Bairro/Centro e Centro/Bairro).
* Filtragem de registros inconsistentes para garantir a integridade da análise.

### 2. Análise de Dados
* Criação de colunas calculadas para agrupar registros por *Hora Cheia*.
* Desenvolvimento de métricas de contagem para mensurar o volume de tráfego.

### 3. Visualização de Dados
* *Gráfico de Área:* Evolução do fluxo ao longo do dia (identificação do Rush).
* *Gráfico de Barras:* Ranking das avenidas com maior volume de registros.
* *Filtros Dinâmicos:* Segmentação por sentido e período.

---

## 👨‍💻 Como visualizar o projeto
1. Acesse o link da versão web no topo deste arquivo.

---
*Contato:*
[Cristiane] - [LinkedIn](www.linkedin.com/in/cristiane-teixeira-de-castro-de-sá-999803152)

Link para o dashboard interativo: https://app.powerbi.com/view?r=eyJrIjoiOTM4OTcwMmQtNzg1My00NzgwLWI4OWEtNmJjNzk4MmUxMjcyIiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9
