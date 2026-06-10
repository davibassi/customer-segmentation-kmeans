# Customer Segmentation using K-Means

Projeto de segmentação de clientes utilizando técnicas de clusterização para identificar diferentes perfis de comportamento de consumidores em um shopping center.

## Objetivo

O objetivo deste projeto é aplicar técnicas de Machine Learning não supervisionado para segmentar clientes com base em características como:

* Idade
* Renda Anual
* Pontuação de Gastos

Através da clusterização, buscamos identificar padrões de comportamento que possam auxiliar estratégias de marketing e tomada de decisão orientada por dados.

---

## Dataset

Os dados utilizados foram obtidos através do Kaggle:

* Mall Customers Dataset

A base contém informações de clientes cadastrados em programas de fidelidade de um shopping center.

### Variáveis presentes:

* CustomerID
* Gender
* Age
* Annual Income (k$)
* Spending Score (1-100)

---

## Técnicas Utilizadas

### K-Means Clustering

O algoritmo K-Means foi utilizado para realizar a segmentação dos clientes em grupos com características semelhantes.

---

### Elbow Method

O método Elbow foi aplicado para auxiliar na definição do número ideal de clusters.

---

### Dendrograma (Hierarchical Clustering)

Também foi utilizada clusterização hierárquica com complete linkage para visualizar a proximidade entre os grupos e analisar possíveis segmentações.

---

## Bibliotecas Utilizadas

```python
pandas
matplotlib
seaborn
scikit-learn
scipy
pingouin
```

---

## Resultados

A clusterização permitiu identificar diferentes perfis de clientes, incluindo:

* Conservadores
* Jovens impulsivos
* Clientes Ideais
* Autocontidos

Os resultados demonstram como técnicas de segmentação podem ser utilizadas para compreender padrões de comportamento e apoiar estratégias comerciais.

## Conclusão

A aplicação do algoritmo K-Means demonstrou a eficiência da clusterização na identificação de padrões de comportamento entre clientes.

Além disso, o uso combinado de Elbow Method, Dendrograma e PCA permitiu uma análise mais completa da segmentação, tornando possível interpretar os diferentes perfis de consumidores presentes na base de dados.

