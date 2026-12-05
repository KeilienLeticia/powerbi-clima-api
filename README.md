# 🌦️ Clima BR — Power BI + API Open-Meteo

Painel em Power BI com dados climáticos diários das 9 principais capitais brasileiras, consumidos direto de uma **API pública** (sem chave), com histórico desde 2024 e **previsão para 7 dias**.

![Painel](imagens/painel.jpg)

## O que o painel mostra
- Temperatura média, chuva total e dias com chuva (cartões)
- Ranking de chuva por capital
- Sazonalidade: temperatura média por mês
- Temperatura diária: máxima, média e mínima
- Filtros por cidade, ano e histórico/previsão

## 🌐 Versão web interativa
Acesse: **https://keilienleticia.github.io/powerbi-clima-api/**

Protótipo em HTML/CSS/JavaScript que consome a mesma API ao vivo, com três abas:

**Clima:** mapa com temperatura média ou chuva por capital, cartões e gráficos da cidade selecionada
![Aba Clima](imagens/web-clima.png)

**Comparação:** ranking das capitais em temperatura e chuva, com tabela resumo
([abrir](https://keilienleticia.github.io/powerbi-clima-api/#comparacao))
![Aba Comparação](imagens/web-comparacao.png)

**Previsão:** próximos 7 dias de todas as capitais, com máxima, mínima e chuva prevista
([abrir](https://keilienleticia.github.io/powerbi-clima-api/#previsao))
![Aba Previsão](imagens/web-previsao.png)

## Como foi feito

**1. Coleta (Power Query / M)**
- Função `fnClima(lat, lon, inicio, fim, historico)` que chama a API Open-Meteo:
  - histórico: `archive-api.open-meteo.com/v1/archive`
  - previsão: `api.open-meteo.com/v1/forecast` (7 dias + 10 dias passados para cobrir o atraso do histórico)
- `Web.Contents` com `RelativePath` + `Query` → permite **atualização agendada** no Power BI Service
- Cabeçalho `Accept-Encoding: identity` para evitar erro de descompactação da resposta
- Tabela `dCidades` com latitude/longitude; a função é aplicada linha a linha e as tabelas aninhadas são expandidas em `fClima`

**2. Modelagem**
- Esquema estrela: `fClima` (fato) → `dCidades` e `dCalendario` (dimensões)
- `dCalendario` em DAX, marcada como tabela de datas

**3. Medidas DAX**
`Temp Média`, `Temp Máx Média`, `Temp Mín Média`, `Maior Temp`, `Menor Temp`, `Chuva Total mm`, `Dias com Chuva`, `% Dias com Chuva`, `Amplitude Térmica`, `Chuva Ano Anterior` (com `SAMEPERIODLASTYEAR`)

**4. Visual**
- Tema próprio (`tema-clima.json`) e layout com menu lateral
- Protótipo em HTML/CSS/JS (`painel-clima.html`) usado como referência de design

## Como abrir
1. Clone o repositório
2. Abra `Clima.pbip` no Power BI Desktop
3. Em **Configurações da fonte de dados**, use acesso **Anônimo** para os endereços da Open-Meteo
4. Clique em **Atualizar**

## Tecnologias
Power BI · Power Query (M) · DAX · API REST/JSON · HTML/CSS/JavaScript

Dados: [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0)
