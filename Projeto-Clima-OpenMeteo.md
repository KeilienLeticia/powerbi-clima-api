# Projeto Power BI — Clima com API Open-Meteo

API gratuita, sem chave: https://open-meteo.com
Resultado: painel com temperatura máxima e mínima, chuva e vento por cidade, com histórico diário e previsão para 7 dias.

---

## 1. Parâmetros (Página Inicial > Gerenciar Parâmetros > Novo)

| Nome        | Tipo | Valor       |
|-------------|------|-------------|
| DataInicio  | Data | 01/01/2024  |
| DataFim     | Data | (ontem)     |

---

## 2. Consulta `dCidades` (Consulta Nula > Editor Avançado)

```powerquery
let
    Fonte = #table(
        type table [Cidade = text, UF = text, Latitude = number, Longitude = number],
        {
            {"São Paulo",       "SP", -23.55, -46.63},
            {"Rio de Janeiro",  "RJ", -22.91, -43.17},
            {"Belo Horizonte",  "MG", -19.92, -43.94},
            {"Curitiba",        "PR", -25.43, -49.27},
            {"Porto Alegre",    "RS", -30.03, -51.23},
            {"Salvador",        "BA", -12.97, -38.50},
            {"Recife",          "PE",  -8.05, -34.88},
            {"Manaus",          "AM",  -3.12, -60.02},
            {"Brasília",        "DF", -15.79, -47.88}
        }
    )
in
    Fonte
```

Para adicionar cidades, basta incluir linhas nessa lista. As coordenadas estão no Google Maps: clique com o botão direito no local.

---

## 3. Função `fnClima` (Consulta Nula > Editor Avançado)

```powerquery
(lat as number, lon as number, inicio as date, fim as date, historico as logical) as table =>
let
    Host = if historico
           then "https://archive-api.open-meteo.com"
           else "https://api.open-meteo.com",
    Caminho = if historico then "v1/archive" else "v1/forecast",
    Txt = (n as number) => Number.ToText(n, "0.0000", "en-US"),

    Opcoes = [
        latitude  = Txt(lat),
        longitude = Txt(lon),
        daily     = "temperature_2m_max,temperature_2m_min,temperature_2m_mean,precipitation_sum,wind_speed_10m_max",
        timezone  = "America/Sao_Paulo"
    ],
    OpcoesData = if historico
        then Opcoes & [start_date = Date.ToText(inicio, "yyyy-MM-dd"),
                       end_date   = Date.ToText(fim,    "yyyy-MM-dd")]
        else Opcoes & [forecast_days = "7"],

    // RelativePath + Query: permite atualização agendada no Power BI Service
    Json  = Json.Document(Web.Contents(Host, [RelativePath = Caminho, Query = OpcoesData])),
    D     = Json[daily],
    Tabela = Table.FromColumns(
        { D[time], D[temperature_2m_max], D[temperature_2m_min], D[temperature_2m_mean],
          D[precipitation_sum], D[wind_speed_10m_max] },
        {"Data", "TempMax", "TempMin", "TempMedia", "ChuvaMM", "VentoMaxKmh"}
    ),
    Tipos = Table.TransformColumnTypes(Tabela, {
        {"Data", type date}, {"TempMax", type number}, {"TempMin", type number},
        {"TempMedia", type number}, {"ChuvaMM", type number}, {"VentoMaxKmh", type number}
    }, "en-US")
in
    Tipos
```

---

## 4. Consulta `fClima` (histórico + previsão)

```powerquery
let
    Cidades = dCidades,
    Hist = Table.AddColumn(Cidades, "Dados",
        each fnClima([Latitude], [Longitude], DataInicio, DataFim, true)),
    Prev = Table.AddColumn(Cidades, "Dados",
        each fnClima([Latitude], [Longitude], null, null, false)),

    HistExp = Table.AddColumn(
        Table.ExpandTableColumn(Table.SelectColumns(Hist, {"Cidade", "Dados"}), "Dados",
            {"Data","TempMax","TempMin","TempMedia","ChuvaMM","VentoMaxKmh"}),
        "Tipo", each "Histórico", type text),
    PrevExp = Table.AddColumn(
        Table.ExpandTableColumn(Table.SelectColumns(Prev, {"Cidade", "Dados"}), "Dados",
            {"Data","TempMax","TempMin","TempMedia","ChuvaMM","VentoMaxKmh"}),
        "Tipo", each "Previsão", type text),

    // remove da previsão os dias que já existem no histórico
    PrevFiltrada = Table.SelectRows(PrevExp, each [Data] > DataFim),
    Uniao = Table.Combine({HistExp, PrevFiltrada}),
    Tipos = Table.TransformColumnTypes(Uniao, {
        {"Data", type date}, {"TempMax", type number}, {"TempMin", type number},
        {"TempMedia", type number}, {"ChuvaMM", type number}, {"VentoMaxKmh", type number}
    })
in
    Tipos
```

> Na primeira vez, o Power BI pede credencial: escolha **Anônimo** e nível de privacidade **Público** para os dois endereços (archive-api e api.open-meteo.com).

---

## 5. Tabela calendário (Modelagem > Nova Tabela, DAX)

```dax
dCalendario =
ADDCOLUMNS(
    CALENDAR(MIN(fClima[Data]), MAX(fClima[Data])),
    "Ano", YEAR([Date]),
    "MesNum", MONTH([Date]),
    "Mes", FORMAT([Date], "mmm"),
    "AnoMes", FORMAT([Date], "yyyy-mm")
)
```

Relacionamentos (um para muitos):
- `dCalendario[Date]` → `fClima[Data]`
- `dCidades[Cidade]` → `fClima[Cidade]`

Ordene `dCalendario[Mes]` pela coluna `MesNum`.

---

## 6. Medidas DAX

```dax
Temp Máx Média = AVERAGE(fClima[TempMax])
Temp Mín Média = AVERAGE(fClima[TempMin])
Temp Média     = AVERAGE(fClima[TempMedia])
Maior Temp     = MAX(fClima[TempMax])
Menor Temp     = MIN(fClima[TempMin])
Chuva Total mm = SUM(fClima[ChuvaMM])

Dias com Chuva =
CALCULATE(COUNTROWS(fClima), fClima[ChuvaMM] >= 1)

% Dias com Chuva =
DIVIDE([Dias com Chuva], COUNTROWS(fClima))

Amplitude Térmica = [Temp Máx Média] - [Temp Mín Média]

Chuva Ano Anterior =
CALCULATE([Chuva Total mm], SAMEPERIODLASTYEAR(dCalendario[Date]))

Var Chuva vs AA % =
DIVIDE([Chuva Total mm] - [Chuva Ano Anterior], [Chuva Ano Anterior])

Dia Mais Quente =
VAR t = TOPN(1, fClima, fClima[TempMax], DESC)
RETURN MAXX(t, FORMAT(fClima[Data], "dd/mm/yyyy") & " – " & fClima[Cidade])
```

---

## 7. Sugestão de páginas

**Página 1 – Visão Geral**
- Cartões: Temp Média, Maior Temp, Menor Temp, Chuva Total mm, % Dias com Chuva
- Mapa (Latitude/Longitude de dCidades) com bolha = Chuva Total mm
- Segmentações: Cidade, Ano, Tipo

**Página 2 – Tendência**
- Gráfico de linhas: Data × Temp Máx Média e Temp Mín Média
- Colunas: AnoMes × Chuva Total mm, com linha de Chuva Ano Anterior

**Página 3 – Previsão 7 dias**
- Filtro de página: Tipo = "Previsão"
- Matriz: Cidade nas linhas, Data nas colunas, TempMax / ChuvaMM nos valores,
  com formatação condicional (escala de cores)

**Página 4 – Comparativo**
- Barras: Cidade × Amplitude Térmica
- Dispersão: Temp Média × Chuva Total mm por Cidade

---

## Observações

- Limite gratuito: 10.000 chamadas por dia. Este projeto faz 2 por cidade por atualização.
- Para atualizar sempre até ontem, troque o parâmetro `DataFim` por uma consulta:
  `= Date.AddDays(Date.From(DateTime.LocalNow()), -1)`
- O histórico (archive) tem cerca de 5 dias de atraso; a previsão cobre esse intervalo.
