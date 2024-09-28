# Projeto de Clusterização de Produtos - Netshoes

## Introdução
Este projeto foi desenvolvido com o objetivo de segmentar os preços dos produtos disponíveis na página da Netshoes. Utilizando técnicas de web scraping, os dados foram extraídos diretamente do site, proporcionando uma base de dados realista para a análise. A ideia principal foi aplicar algoritmos de clustering para identificar diferentes grupos de produtos com base em suas faixas de preços. O trabalho foi realizado para fins de aprendizado e aprimoramento das habilidades em ciência de dados e técnicas de mineração de dados.

## Metodologia
**1. Carregar dados:**<br> 
Os dados utilizados neste projeto foram extraídos diretamente do site da Netshoes utilizando a técnica de web scraping. A coleta concentrou-se em tênis masculinos, resultando em uma base de dados que contém dois campos principais: a descrição dos tênis e o preço. O código para extração dos dados foi escrito em Python, aproveitando a flexibilidade dessa linguagem para automação de tarefas. No entanto, todos os scripts de análise e processamento subsequentes foram desenvolvidos em R, explorando suas capacidades para manipulação de dados e visualização.

**Instalação de pacotes utlizadados**
```bash
install.packages("tidyverse")
install.packages("stringr")
install.packages("readxl")
install.packages("factoextra") # utilizado para modelo de cluster
```

**Utilização das bibliotecas**
```bash
library(tidyverse)
library(stringr)
library(readxl)
library(factoextra)
```

**Carregamento dos dados**
```bash
dados <- read_excel("netshoes_dados_import.xlsx")
```

**2. Limpeza dos dados:** <br> 
Para limpeza de dados foi necessário criar scripts em python para excluir linhas com dados sujos, por exemplo: na coluna nome veio linha com 
aspas duplas, também veio nomes de forma de pagamentos da descrição do produto. Sendo assim, foi necessário excluir essas linhas. O arquivo de script pode ser encontrado na raiz do projeto com o nome: _script_remover_linhas_em_branco_

**3. Análise exploratória dos dados:** <br> 
Para entender melhor os dados a primeira função a ser usada será: str(dados) para verificar os tipos dos dados. 

```bash
str(dados)
```

![Informações dos dados](https://github.com/GislaineMartins/Projeto_Netshoes/blob/master/Netshoes/img/str.png)

Como essa função é possível verificar que os dados são: **numéricos** e **caracteres**

**3.1 Visualização das distribuições** <br> 
Como os dados são continuos podemos utilizar um histograma para a verificação da distribuição dos dados

```bash
ggplot(data = dados) +
  geom_histogram(mapping = aes(x = Valor), binwidth = 100, fill = "blue", color = "black") +
  labs(title = "Histograma dos Valores dos Tênis", x = "Preço (R$)", y = "Contagem") +
  theme_minimal()
```
![Histograma](https://github.com/GislaineMartins/Projeto_Netshoes/blob/master/Netshoes/img/histograma.png)

Através do gráfico é possível perceber que a maioria dos ténis estão e uma faixa de ZERO a 500 reais.Outra alternativa para exibir a distribuição de uma variável contínua é usando o boxplot.

```bash
ggplot(data = dados, mapping = aes(y = Valor)) +
  geom_boxplot()
```
![Boxplot](https://github.com/GislaineMartins/Projeto_Netshoes/blob/master/Netshoes/img/boxplot.png)

É possível observar que existe uma grande quantidade de valores zero. A quantidade de valores zero observados nos dados pode ser atribuída a duas causas 
principais. Primeiramente, durante o processo de raspagem de dados utilizando a técnica de web scraping, o script pode não ter concedido tempo suficiente para que a barra de rolagem carregasse todos os produtos na página. Isso pode resultar na captura de informações incompletas, levando a registos com valores nulos ou zero. Em segundo lugar, algumas descrições de tênis podem simplesmente não ter informações de preço disponíveis, o que também contribuiria para a presença de zeros nos dados. Esses fatores destacam a importância de garantir uma coleta de dados robusta e a necessidade de verificar a integridade das informações obtidas durante o processo de raspagem. Como o objetivo do trabalho é fazer uma segmentação utilizando os preços, vamos excluir as informações que contém preços com valor ZERO.

**3.2 Excluindo linhas com valores ZERO** <br> 
```bash
dados <- dados %>%
  filter(Valor != 0)
```
**4. Preparação para Clustering:** <br>
**4.1) Seleção de variáveis** <br>
Como vamos focar apenas no preço, selecionamos essa variável para o clustering.

```bash
# Selecionar a variável de preço
dados_num <- dados %>%
  select(Valor)
```
**4.2) Normalização dos Dados** <br>
A normalização é importante para que a variável de preço contribua de maneira adequada para o clustering.

```bash
# Normalizar os dados
dados_norm <- scale(dados_num)
```
**4.3) Determinação do Número de Clusters** <br>
Foi utilizadado os métodos como o Elbow Method ou a Silhouette Analysis para determinar o número ideal de clusters.

**4.3.1) Calculo de número de clusters usando o Elbow Method** <br>

```bash
fviz_nbclust(dados_norm, kmeans, method = "wss") +
  geom_vline(xintercept = 3, linetype = 2) +  # Ajuste conforme o gráfico
  labs(title = "Elbow Method para Determinação do Número de Clusters", x = "Número de Cluster", y= "Total dentro do quadro")
```
![Elbow Method](https://github.com/GislaineMartins/Projeto_Netshoes/blob/master/Netshoes/img/Elbow_Method.png)

O Elbow Method sugere que 3 é o número ideal de clusters porque após esse ponto, a diminuição na WSS começa a se estabilizar (formando um "cotovelo" no gráfico). A linha vertical tracejada ajuda a visualizar exatamente onde esse ponto ocorre.

**4.3.2) Calcular o número de clusters usando Silhouette Analysis** <br>

```bash
fviz_nbclust(dados_norm, kmeans, method = "silhouette") +
  labs(title = "Silhouette Analysis para Determinação do Número de Clusters", x = "Numero de cluster", y = "Largura média da silhueta")
```
![Silhouette Analysis](https://github.com/GislaineMartins/Projeto_Netshoes/blob/master/Netshoes/img/Silhouette_Analysis.png)

O número ideal de clusters geralmente corresponde ao valor de k que maximiza a média do coeficiente de silhueta. Este valor indica o agrupamento que, em média, tem os pontos mais bem ajustados ao seu próprio cluster e mais mal ajustados aos outros clusters.

**5. Aplicação do Algoritmo de Clustering:** <br> 
Vamos definir o número de clusters como 3 e adicionar uma coluna de cluster na base de dados.

```bash
set.seed(123)  # Para reprodutibilidade
kmeans_result <- kmeans(dados_norm, centers = 3, nstart = 25)

# Adicionar os clusters aos dados originais
dados$Cluster <- kmeans_result$cluster
```

**6. Análise e Interpretação dos Clusters:** <br>
**6.1) Resumo dos clusters** <br>

```bash
dados %>%
  group_by(Cluster) %>%
  summarise(
    Quantidade = n(),
    Media_Preco = mean(Valor),
    Min_Preco = min(Valor),
    Max_Preco = max(Valor)
  )
```

![Resumo_clusters](https://github.com/GislaineMartins/Projeto_Netshoes/blob/master/Netshoes/img/Resumo_clusters.png)

**6.2) Visualização dos Clusters** <br>
Visualização dos clusters nos dados.

![Visualização_clusters_dados](https://github.com/GislaineMartins/Projeto_Netshoes/blob/master/Netshoes/img/tabela_cluster.png)

**6.3) Visualização dos clusters com Boxplot**

```bash
ggplot(dados, aes(x = factor(Cluster), y = Valor, fill = factor(Cluster))) +
  geom_boxplot() +
  labs(title = "Boxplot dos Clusters de Preço dos Tênis",
       x = "Cluster",
       y = "Preço (R$)") +
  theme_minimal()
```
![Visualização_clusters](https://github.com/GislaineMartins/Projeto_Netshoes/blob/master/Netshoes/img/Visualizacao_clusters.png)

**6.4) histogramas separados para cada cluster**

```bash
ggplot(data = dados, aes(x = Valor)) +
  geom_histogram(binwidth = 100, fill = "skyblue", color = "black") +
  facet_wrap(~ Cluster, ncol = 1) +  # Cria uma coluna de histogramas, um para cada cluster
  labs(title = "Distribuição de Preços dos Tênis por Cluster",
       x = "Preço (R$)",
       y = "Contagem") +
  theme_minimal() 
```
![histograma_por_cluster](https://github.com/GislaineMartins/Projeto_Netshoes/blob/master/Netshoes/img/histograma_por_cluster.png)

**7. Segmentação dos Produtos:** <br>
Exportação dos dados segmentados para análises futuras

**7.1) Segmentação dos produtos(tênis):** <br>
Baseado nas estatísticas dos clusters, pode-se definir: <br>
**Cluster 1:** Preços mais baixos (Acessível) <br>
**Cluster 2:** Preços intermediários <br>
**Cluster 3:** Preços mais altos (Premium) <br>

**7.2) Exportar os Resultados:** <br>
 Exportação dos dados segmentados para análises futuras
```bash
# Exportar para um arquivo CSV
write.csv(dados, "clustered_tenis.csv", row.names = FALSE)
```

**8. Conclusão:** <br>
Neste estudo, foi realizado uma análise de clustering para segmentar produtos de tênis masculinos com base em suas características de preço. Identificou-se três clusters distintos, representando segmentos de mercado premium, intermediário e acessível. Essa segmentação não apenas fornece insights sobre as preferências dos consumidores, mas também oferece oportunidades para personalizar estratégias de marketing e recomendações de produtos.

Embora tenhamos obtido resultados significativos, é importante considerar as limitações da análise, como a dependência dos dados disponíveis e a possibilidade de variação em futuros conjuntos de dados. Recomenda-se que estudos futuros explorem técnicas de clustering adicionais e incluam variáveis como marca e tipo de calçado para um entendimento mais completo.

Em suma, a segmentação de mercado através de clustering é uma ferramenta poderosa que pode ajudar empresas a tomar decisões mais estratégicas e direcionadas, melhorando a experiência do cliente e potencializando as vendas.
