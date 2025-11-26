Dashboard de Vendas
---

📌**Descrição**

Este projeto entrega um Dashboard de Análise de Vendas desenvolvido em Power BI, utilizando uma base de dados inspirada no dataset público Superstore.

O objetivo é demonstrar:

- Boas práticas de BI corporativo
- Construção de KPIs
- Análise de clientes, produtos e regiões
- Uso avançado de DAX, parâmetros e formatação condicional
- Visuals profissionais e alinhados ao mercado

🧠 **Habilidades Utilizadas**

- Power BI (DAX, Power Query, Modelagem de Dados)
- Visualização de Dados & UX
- Limpeza e Transformação de Dados (ETL)
- Análise de Negócios
- Storytelling com Dados

---

📦 **Detalhes do Conjunto de Dados Utilizado**

O conjunto de dados utilizado neste projeto é baseado no Superstore Dataset, um dataset público amplamente usado para análises de vendas, demonstrações de BI e projetos de portfólio. Ele contém informações detalhadas sobre pedidos, clientes, produtos, regiões e performance financeira.

📁 **Descrição Geral do Dataset**

O arquivo utilizado possui dados transacionais de vendas contendo:

- Informações de pedidos
- Dados de clientes
- Detalhes de produtos
- Informações de envio (shipping)
- Indicadores financeiros de vendas, lucro, desconto e quantidade

🔍 **Habilidade: Power Query (ETL)**

📥 **Extrato**

- Primeiro, utilizei o Power Query para extrair os dados originais e criar consultas:

<img src="imagens/Dims.PNG" width="300"> 


🔄 **Transformar**

- Em seguida, transformei cada consulta alterando os tipos de coluna, removendo colunas desnecessárias, limpando o texto para eliminar palavras específicas.

<img src="imagens/Powerquery.PNG" width="800"> 

🔗 **Carregar**

- Por fim, carreguei as consultas transformadas na planilha, estabelecendo a base para minha análise subsequente.

🛠️ **Transformações Feitas no Power Query**

- Remoção de duplicatas por Order ID
- Ajuste de tipos de dados (datas, textos, números)
- Criação de coluna de Ano e Mês
- Padronização de nomes de campos
- Tratamento de valores nulos
- Limpeza de inconsistências de região e estados

---

📊 **Principais Análises Criadas**

1️⃣ **Análise de Vendas**

- Total de Vendas
- Margem Bruta
- Margem (%)
- Total de Pedidos
- Vendas por categoria
- Vendas por ano
- Filtros por estado e sub-categoria

<img src="imagens/analisevendas.PNG" width="800"> 

2️⃣ **Análise de Clientes**

- Top 10 Clientes por Vendas com parâmetro para alternar:
- Vendas
- Lucro
- Filtro para exibir apenas clientes com lucro positivo
- Distribuição de clientes por segmento e categoria

<img src="imagens/analisecliente.PNG" width="800"> 

3️⃣ **Vendas X Produtos**

- Comparação Vendas vs Lucro por Produto (gráfico de dispersão)
- Agrupamento
- Tabela de produtos com formato condicional
- Lucro negativo = vermelho
- Lucro alto = verde
- Barra de valores
- Análise de categorias e subcategorias
- Filtros por categoria, segmento e ano

<img src="imagens/vendasxproduto.PNG" width="800"> 

--- 

🧠 **Principais Medidas DAX**

Algumas das medidas utilizadas no projeto:

````python
Total Vendas = SUM(SalesFact[Sales])

Total Discount = SUM(SalesFact[Discount]) 

Quantidade Total = SUM(SalesFact[Quantity])

Lucro Total = SUM(SalesFact[Profit])

Margem = DIVIDE([Lucro Total], [Total Vendas])

% Participação de Vendas = 
DIVIDE([Total Vendas], CALCULATE([Total Vendas], All(DimProduct)))

Ranking por Vendas = 
RANKX(
    ALL(DimProduct[Product Name]),
    [Total Vendas],
    ,
    DESC
)
````
**Conclusão**
---
Este projeto foi fundamental para consolidar conhecimentos em Power BI, DAX, modelagem de dados e boas práticas de visualização. Além de gerar insights relevantes, o processo reforçou técnicas de ETL, organização de projetos e storytelling com dados. O repositório reflete minha evolução na área de análise de dados e servirá como base para estudos e projetos futuros.