# <h1>E-COMMERCE: PAINEL DE PERFORMANCE E ESTRATÉGIA DE VENDAS (PYTHON/SQL & POWER BI)
## <h2>Este projeto demonstra um fluxo de trabalho completo em Ciência de Dados e Business Intelligence (BI), começando com a engenharia e unificação de dados em Python/SQLite e culminando na criação de um Dashboard Estratégico interativo no Power BI.

*1. Stack Tecnológico*
#Engenharia de Dados (ETL): Python (Pandas) e SQLite

#Modelagem de Dados: DAX

#Visualização e BI: Microsoft Power BI Desktop

#2. Fluxo de Trabalho e Engenharia de Dados
#O objetivo inicial foi consolidar dados de transações e clientes, garantindo a integridade dos tipos de dados para o consumo no Power BI.

#2.1 Código Python (Limpeza e Unificação)
#O script Python (script_etl.py) resolveu dois problemas críticos:

#Formatação Numérica: Corrigiu a notação decimal (72,93 para 72.93) na coluna Price, essencial para evitar erros de cálculo no SQL e DAX.

#Unificação: Utilizou o INNER JOIN do SQLite para cruzar TB_TRANSACOES_PROJETO_ECOMM com TB_CLIENTES_PROJETO_ECOMM pela chave id_client, gerando a tabela final dados_ecommerce_final.csv.
import sqlite3
import pandas as pd

# **CAMINHO COMPLETO DOS ARQUIVOS**
path_base = r"C:\Users\emerson.melo\Downloads" # O 'r' antes da string garante que as barras sejam lidas corretamente
file_transacoes = path_base + r"\TB_TRANSACOES_PROJETO_ECOMM.csv"
file_clientes = path_base + r"\TB_CLIENTES_PROJETO_ECOMM.csv"


# 2. Carregar os DataFrames
df_transacoes = pd.read_csv(file_transacoes, sep=';')
df_clientes = pd.read_csv(file_clientes, sep=';')

# **TRATAMENTO ESSENCIAL:
df_transacoes['Price'] = df_transacoes['Price'].astype(str).str.replace(',', '.', regex=False)
df_transacoes['Price'] = pd.to_numeric(df_transacoes['Price'], errors='coerce')

# 3. Conectar ao banco de dados SQLite
conn = sqlite3.connect(':memory:')

# 4. Carregar os DataFrames para o SQLite
df_transacoes.to_sql('TB_TRANSACOES_PROJETO_ECOMM', conn, index=False, if_exists='replace')
df_clientes.to_sql('TB_CLIENTES_PROJETO_ECOMM', conn, index=False, if_exists='replace')

# 5. Definir e executar a consulta SQL (INNER JOIN)
sql_query = """
SELECT
    t1.id_client,
    t2.First_name,
    t2.Gender,
    t2.Job_Title,
    t2.state_name,
    t1.Category,
    t1.Price,
    t1."Card Type"
FROM
    TB_TRANSACOES_PROJETO_ECOMM AS t1
INNER JOIN
    TB_CLIENTES_PROJETO_ECOMM AS t2
ON
    t1.id_client = t2.Id_client;
"""

# Executa o SQL e atribui o resultado à variável 'result_df'
result_df = pd.read_sql_query(sql_query, conn)

# 6. Exportar o DataFrame 'result_df' para CSV
output_file = path_base + r"\dados_ecommerce_final.csv"
result_df.to_csv(output_file, index=False, sep=';', encoding='utf-8')

print(f"✅ Sucesso! Dados unificados (JOIN SQL) e exportados para o arquivo:")
print(f"-> {output_file}")
print(f"Total de registros exportados: {len(result_df)}")

conn.close()

3. Modelagem de Dados e DAX
No Power BI, foi criada uma Tabela de Medidas (_Métricas) para organização. As seguintes métricas de desempenho (KPIs) foram implementadas usando DAX:

Métricas Criadas:
Total Vendas: Receita total gerada.
Total Vendas = SUM('dados_ecommerce_final'[Preco])
Num. Transações: Volume total de vendas
Num. Transações = COUNTROWS('dados_ecommerce_final')
Ticket Médio: Gasto médio por transação.
Ticket Médio = DIVIDE([Total Vendas], [Num. Transações])
Clientes Únicos: Tamanho da base de clientes ativos.
Clientes Únicos = DISTINCTCOUNT('dados_ecommerce_final'[ID_Cliente])
Preco Medio: Valor médio dos produtos.
Preco Medio = AVERAGE('dados_ecommerce_final'[Preco])

4. Visualização e Análise Estratégica
O dashboard utiliza 5 visuais distintos para maximizar a extração de insights e abordar diferentes áreas de negócio.

📊 Estrutura dos Gráficos:
Estratégia de Produto (Gráfico de Dispersão):

Título: ESTRATÉGIA DE PRODUTO: VOLUME VS. VALOR

Função: Classificar categorias em quadrantes estratégicos (Nicho, Massa, Estrela).

Ranking de Receita (Gráfico de Colunas):

Título: RANKING DE RECEITA POR CATEGORIA

Função: Mostrar onde o faturamento total está concentrado.

Concentração por Gênero (Gráfico de Árvore):

Título: CONCENTRAÇÃO DE RECEITA POR GÊNERO

Função: Visualizar a proporção de vendas por grupo demográfico.

Distribuição Geográfica (Mapa Coroplético):

Título: DISTRIBUIÇÃO GEOGRÁFICA DO FATURAMENTO

Função: Identificar os mercados regionais de maior impacto.

Clientes VIPs (Gráfico de Barras - Top 10):

Título: TOP 10 CLIENTES POR RECEITA

Função: Análise de Pareto para identificar os clientes de maior valor.
