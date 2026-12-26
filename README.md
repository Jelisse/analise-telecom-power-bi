# Análise de clientes de um operador móvel pré-pago (Power BI)

Relatório em Power BI sobre receita, recargas e abandono de clientes num operador móvel pré-pago.

*Power BI report on revenue, recharges and customer churn at a prepaid mobile operator. [English summary below](#english-summary).*

## Pergunta

Que clientes estão em risco de deixar a rede, e que sinal aparece primeiro?

## Dados

- **Fonte:** [Telecom Customer Churn Dataset, Kaggle](https://www.kaggle.com/datasets/shivam131019/telecom-churn-dataset)
- **Conteúdo:** 99.999 clientes pré-pagos, de Junho a Setembro de 2014, com 226 colunas
- Os dados não estão neste repositório e devem ser descarregados do Kaggle

## O que fiz

1. **Power Query:** seleccionei as 22 colunas necessárias, substituí o número de telefone por um código e criei colunas de antiguidade, variação da recarga e abandono
2. **Transformação:** passei os meses de colunas para linhas (unpivot), para analisar por mês
3. **Modelo:** três tabelas, `Clientes`, `Uso` e `Meses`, ligadas por relações de um para muitos
4. **DAX:** medidas de receita, recargas, recarga média, taxa de abandono e peso nas perdas
5. **Relatório:** três páginas, com filtro por antiguidade

Definição de abandono: cliente com chamadas ou dados em Agosto e sem nenhum uso em Setembro.

## Resultados

- **4,4%** dos clientes activos em Agosto (4.020 de 92.091) deixaram de usar a rede em Setembro
- **A queda nas recargas é o sinal mais forte.** Quem recarregou metade ou menos do habitual em Agosto abandonou em 10,8% dos casos, contra 2,3% dos clientes estáveis
- **O risco está concentrado:** esse grupo é 18,7% da base, mas 46,3% das perdas
- **Os clientes novos saem mais:** 7,2% até 1 ano de rede, contra 1,9% acima de 5 anos

**Recomendação:** criar um alerta mensal para clientes cuja recarga caia 50% ou mais, com prioridade para os que têm menos de 2 anos de rede.

## Qualidade dos dados

- 2.191 registos de receita negativa em 399.996 (0,5%). Foram mantidos e assinalados, porque só a área financeira pode confirmar se são estornos ou ajustes
- A antiguidade (`aon`) foi retirada da tabela de uso mensal, porque não é um valor mensal, e ficou na tabela de clientes

## Relatório

### Visão geral, filtrada por antiguidade

Cada quadro mostra um grupo de antiguidade seleccionado no filtro. A soma da receita dos quatro grupos dá o total de 110,2 milhões.

![Visão geral por antiguidade](imagens/01_visao_geral_por_antiguidade.png)

### Risco de abandono

![Risco de abandono](imagens/02_risco_de_abandono.png)

### Qualidade dos dados

![Qualidade dos dados](imagens/03_qualidade_dos_dados.png)

## Limitações

- São só quatro meses, por isso não é possível separar tendência de sazonalidade
- A queda nas recargas está associada ao abandono, mas estes dados não provam que seja a causa
- Os dados são de 2014 e de outro mercado: o método aplica-se a outros operadores, os valores não

## English summary

Power BI analysis of 99,999 prepaid mobile customers over four months, built with Power Query, a three-table model and DAX measures. Customers whose recharges fell by 50% or more in August churned at 10.8% in September, against 2.3% for stable customers. That group was 18.7% of active customers but 46.3% of those lost.

## Autora

Jelisse Langa · [LinkedIn](https://www.linkedin.com/in/jelisselanga) · [GitHub](https://github.com/Jelisse)
