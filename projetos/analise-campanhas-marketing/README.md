# Análise de Campanhas de Marketing — Power BI

![Performance das Campanhas](assets/03-campanhas.png)

## Sobre o projeto

Análise de seis campanhas de marketing feitas com a mesma base de 2.000 clientes. A
pergunta é: **quem responde às campanhas, e o que diferencia quem compra de quem não compra?**

Antes de olhar os resultados, validei a base: tipos, valores fora do padrão, campos em
branco e datas improváveis. Depois montei o modelo, as medidas e o painel.

O painel tem 4 páginas (Visão do Cliente, Comportamento de Gasto, Performance das
Campanhas e Países e Canais), com um filtro de país que vale para todas. Cada página
está descrita mais abaixo, em [Páginas](#páginas).

## Principais resultados

| Indicador | Valor |
|---|---|
| Clientes | 1.999 |
| Conversão da última campanha | 16,0% (320 clientes) |
| Gasto total | 1.204.809 |
| Gasto médio por cliente | 603 |
| Total de compras | 25.009 |
| Ticket médio por compra | 48,2 |

## O que os dados mostram

- **A última campanha foi a melhor:** 16% de conversão. As campanhas 1 a 4 ficaram entre
  6,7% e 7,4%, e a campanha 5 quase não teve resposta (1,3%).
- **O histórico pesa muito:** quem já tinha aceitado alguma campanha antes converteu
  **43,1%**. Quem nunca aceitou, **9,0%**. Dos 320 compradores, 178 já tinham aceitado antes.
- **Quem compra gasta mais e volta antes:** gasto médio de 969 contra 533 de quem não
  comprou, salário médio de 59.490 contra 50.538, e 32,8 dias desde a última compra contra 45,8.
- **Filhos em casa reduzem a resposta:** sem filhos, 18,2% de conversão e gasto médio de 903.
  Com um filho, 13,5% e 203. Com dois, 5,1% e 153.
- **A conversão sobe com a escolaridade:** de 4,1% no Primeiro Grau a 21,3% no Doutorado.
  O melhor grupo é o de divorciados com doutorado, com 32,9%.
- **Os países compram de forma parecida:** a loja física concentra 46% das compras e
  eletrônicos são metade do gasto (50,5%). O que muda é a resposta às campanhas:

| País | Clientes | Conversão | Gasto médio |
|---|---:|---:|---:|
| EUA | 977 | 17,5% | 609 |
| Espanha | 302 | 16,6% | 615 |
| Brasil | 145 | 15,9% | 560 |
| Alemanha | 104 | 15,4% | 582 |
| Portugal | 93 | 14,0% | 646 |
| Chile | 245 | 13,9% | 614 |
| Argentina | 133 | 9,8% | 542 |

**Recomendação:** priorizar quem já respondeu a campanhas anteriores e clientes sem filhos,
e revisar o que foi feito na campanha 5 antes de repetir o formato.

## Ferramentas

Power BI Desktop · Power Query · DAX · formato PBIP (relatório e modelo em texto,
versionáveis no Git) · tema personalizado em JSON

## Como os dados foram tratados

```
CSV (2.000 clientes) → Power Query → modelo (1 tabela) → 35 medidas DAX → 4 páginas
```

- Removi o cliente com o maior salário, um valor fora da realidade da base.
- A coluna `Comprou` (1/0) virou `sim`/`não` para ficar legível nos visuais.
- Criei uma coluna de ordem para a escolaridade aparecer do Primeiro Grau ao Doutorado,
  e não em ordem alfabética.
- **Problemas que encontrei e deixei documentados:** 19 clientes sem salário e 2 clientes
  nascidos antes de 1940 (um deles em 1893).

Detalhes em [`docs/decisoes.md`](docs/decisoes.md), medidas em
[`docs/medidas_dax.md`](docs/medidas_dax.md) e colunas em
[`docs/modelo_dados.md`](docs/modelo_dados.md).

## Páginas

### Visão do Cliente
Quem são os clientes e por onde eles compram: salário, escolaridade, estado civil, país,
filhos e adolescentes em casa.

![Visão do Cliente](assets/01-visao-cliente.png)

### Comportamento de Gasto
Quanto, em quê e como os clientes gastam: gasto por categoria, salário × gasto de cada
cliente, compras com desconto e dias desde a última compra.

![Comportamento de Gasto](assets/02-comportamento-gasto.png)

### Performance das Campanhas
Quem respondeu às campanhas e o que diferencia os compradores: taxa de cada campanha,
histórico de aceite, filhos, escolaridade × estado civil, salário e gasto.

![Performance das Campanhas](assets/03-campanhas.png)

### Países e Canais
Onde e por qual canal os clientes compram: conversão e gasto médio por país, mix de
canais e de categorias.

![Países e Canais](assets/04-paises-canais.png)

## Como abrir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop) (gratuito).
2. Salve a base `dados_marketing.csv` onde preferir. Ela não está no repositório
   (veja Créditos).
3. Abra `powerbi/AnaliseCampanhasMarketing.pbip`.
4. O caminho do arquivo fica no parâmetro `CaminhoDados` (padrão:
   `C:\dados\dados_marketing.csv`). Se salvou em outro lugar, mude em
   **Transformar dados > Editar parâmetros** e clique em **Atualizar**.

## Estrutura

```
analise-campanhas-marketing/
├── README.md
├── assets/       prints das páginas
├── docs/         medidas, modelo de dados e decisões
└── powerbi/      projeto PBIP (relatório + modelo semântico)
```

## Créditos

Base de dados fictícia, disponibilizada pela
[Data Science Academy](https://www.datascienceacademy.com.br). Análise, medidas e painel
desenvolvidos por mim.
