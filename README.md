# Portfólio de Dados

Projetos de análise de dados e Business Intelligence, da pergunta de negócio ao dashboard e
ao case escrito.

## Projetos

| Projeto | Pergunta | Ferramentas | Status |
|---|---|---|---|
| [Análise de Campanhas de Marketing](projetos/analise-campanhas-marketing/) | Quem responde às campanhas e o que diferencia quem compra? | Power BI, Power Query, DAX | concluído |

## Como cada projeto é feito

```
Pergunta de negócio → dados → modelo → validação → dashboard → case
```

Antes de qualquer número ir para o painel, a base passa por validação: tipos, valores fora do
padrão, campos em branco e datas improváveis. Os indicadores são conferidos contra a base, e
cada projeto documenta os tratamentos e as decisões tomadas.

## Estrutura

```
portfolio-dados/
├── projetos/
│   └── <projeto>/       um projeto por pasta, com README, docs, prints e arquivos do Power BI
├── pyproject.toml       bibliotecas Python
└── uv.lock
```
