# 🏙️ Urban Analytics: Caminhabilidade e Valor Imobiliário em Pinheiros (SP)

**Status do Projeto:** 🚧 Em Desenvolvimento (Fase de Estudos)

## 📌 Sobre o Projeto
Este projeto une **Arquitetura/Urbanismo** e **Ciência de Dados** para analisar como a infraestrutura da cidade impacta o mercado imobiliário. O objetivo central é quantificar o conceito de *Caminhabilidade* (Walkability) e entender se a proximidade a parques e estações de transporte de alta capacidade (Metrô) dita as regras de precificação no bairro de Pinheiros, em São Paulo.

Em vez de focar apenas nas características internas dos imóveis (área, quartos), este estudo aplica **Feature Engineering Espacial** para transformar o território em variáveis matemáticas, cruzando dados imobiliários com o esqueleto urbano real (ruas, áreas verdes e mobilidade).

## 🎯 Principais Objetivos (Atuais e Futuros)
- **Engenharia de Dados (Bronze para Silver):** Limpeza de dados georreferenciados e tratamento de nulos estruturais.
- **Análise Espacial:** Cálculo de distância real via malha de ruas (não apenas em linha reta) usando redes urbanas.
- **Visualização Geográfica:** Mapeamento em camadas e clusterização de preços utilizando hexbins e mapas interativos.
- **Modelagem (Futuro):** Criação de um modelo preditivo que considere a conveniência urbana (Transit-Oriented Development - TOD) na composição do preço do imóvel.

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Python** (Linguagem base)
* **Pandas / NumPy** (Manipulação de dados e engenharia de features)
* **GeoPandas / Shapely** (Processamento de geometrias espaciais e projeções de coordenadas)
* **OSMnx** (Extração de grafos de ruas e pontos de interesse do OpenStreetMap)
* **Matplotlib / Seaborn** (Análise exploratória e detecção de outliers)
* **Folium** (Geração de mapas web interativos)

---
*Este é um projeto em constante evolução, desenvolvido com foco nas melhores práticas de engenharia de dados e análise urbana.*
