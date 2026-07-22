# Dashboard de Cobertura Vacinal

Projeto completo em HTML, CSS, Bootstrap e D3.js.

## Incluído

- Sem filtro de município.
- Filtros de vacina, estado e período.
- Mapa nacional.
- Evolução da cobertura por Brasil ou estado.
- Ranking nacional.
- Heatmap de cobertura por ano e estado.
- Redução automática dos rótulos de anos quando há muitos anos.

## Executar

Na pasta do projeto:

```bash
python3 -m http.server 8000
```

Depois abra:

```text
http://localhost:8000
```

O arquivo `dados/vacinacao.json` contém dados de demonstração.
Substitua pelo seu JSON real.

O campo `id_municipio` pode existir no JSON, mas não é utilizado.
