# Customer Churn Analysis

Análise de cancelamento e retenção de clientes (**Churn**) em planos **Basic**, **Standard** e **Premium**, com limpeza de dados em Python (Pandas) no Google Colab.

## Tratamento dos Dados
* Preenchimento de valores nulos em `support_tickets` (`C010` e `C020`) com `0`.
* Padronização da coluna `churn` (corrigindo `"no"` em `C030` para `"No"`) e criação de coluna numérica para cálculo da taxa de cancelamento.

## Principais Resultados
* A maior concentração de cancelamentos está nos planos **Basic** e **Standard**, especialmente entre clientes com menor tempo de casa e mais chamados no suporte.
* O plano **Premium** apresenta menor taxa proporcional de cancelamento e maior permanência.

## Recomendações de Negócio
* **Leve upgrade nos planos Basic e Standard:** melhorar benefícios/acompanhamento inicial para reter quem está mais propenso a sair sem cortar o preço mensal.
* **Condição mais acessível para o plano Premium:** facilitar a migração (por exemplo, com oferta ou condição promocional) para aproveitar a maior retenção do plano.
