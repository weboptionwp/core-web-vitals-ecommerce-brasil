# Core Web Vitals do e-commerce brasileiro

*[English below](#core-web-vitals-of-brazilian-e-commerce)*

Série semanal de como as grandes lojas online do Brasil carregam no celular, medida por usuários reais do Chrome. São 47 lojas em 7 segmentos, de 4 de julho a 19 de dezembro de 2026.

Página com o resultado do mês: https://webvyze.com/pt/benchmark-ecommerce

## O que os dados mostram

| Mediana das lojas | 4 jul 2026 | 19 dez 2026 | Limite "bom" do Google |
|---|---|---|---|
| LCP (carregamento) | 2.741 ms | 2.341 ms | 2.500 ms |
| INP (resposta ao toque) | 348 ms | 413 ms | 200 ms |
| CLS (estabilidade) | 0,08 | 0,08 | 0,1 |
| Lojas que passam nas três | 5% | 7% | |

O carregamento melhorou e entrou na faixa boa. A resposta ao toque piorou e está em mais que o dobro do limite.

## Arquivo

[`core-web-vitals-ecommerce-brasil.csv`](core-web-vitals-ecommerce-brasil.csv), uma linha por semana e segmento. A versão mais recente fica em https://webvyze.com/api/public/benchmark.csv

| Coluna | Significado |
|---|---|
| `period_end` | Último dia do período de 28 dias |
| `device` | Sempre `phone` |
| `segment` | `overall` (todas) ou o segmento da loja |
| `stores_with_data` | Lojas com dados no período |
| `lcp_p75_median_ms` | Mediana, entre as lojas, do percentil 75 do LCP |
| `inp_p75_median_ms` | O mesmo para o INP |
| `cls_p75_median` | O mesmo para o CLS |
| `stores_passing_cwv_pct` | Das lojas com as três métricas, quantas (%) têm as três na faixa boa |

Os períodos de 28 dias se sobrepõem de uma semana para a outra, então uma mudança aparece aos poucos. Segmento com menos de 3 lojas com dados sai sem números. A lista de lojas está na página; o resultado de cada uma não é publicado.

É uma lista escolhida de lojas grandes, não uma amostra de todo o e-commerce brasileiro.

## Licença

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use à vontade, com crédito: "WebVyze, com dados do Chrome UX Report", e link para https://webvyze.com/pt/benchmark-ecommerce

Os dados de origem são do [Chrome UX Report](https://developer.chrome.com/docs/crux), do Google, também em CC BY 4.0. Calculamos as medianas e a porcentagem. O Google não participa deste trabalho.

---

# Core Web Vitals of Brazilian e-commerce

Weekly series of how large Brazilian online stores load on phones, measured by real Chrome users. It covers 47 stores in 7 segments, from July 4 to December 19, 2026.

Page with this month's result: https://webvyze.com/brazil-ecommerce-benchmark

## What the data shows

| Store median | Jul 4, 2026 | Dec 19, 2026 | Google's "good" limit |
|---|---|---|---|
| LCP (loading) | 2,741 ms | 2,341 ms | 2,500 ms |
| INP (response to taps) | 348 ms | 413 ms | 200 ms |
| CLS (layout stability) | 0.08 | 0.08 | 0.1 |
| Stores passing all three | 5% | 7% | |

Loading improved and is now in the good range. Response to taps got worse and is more than twice the limit.

## File

[`core-web-vitals-ecommerce-brasil.csv`](core-web-vitals-ecommerce-brasil.csv), one row per week and segment. The latest version is at https://webvyze.com/api/public/benchmark.csv

| Column | Meaning |
|---|---|
| `period_end` | Last day of the 28-day period |
| `device` | Always `phone` |
| `segment` | `overall` (all stores) or the store's segment |
| `stores_with_data` | Stores with data in the period |
| `lcp_p75_median_ms` | Median across stores of the 75th percentile LCP |
| `inp_p75_median_ms` | The same for INP |
| `cls_p75_median` | The same for CLS |
| `stores_passing_cwv_pct` | Of the stores with all three metrics, the share (%) with all three in the good range |

The 28-day periods overlap from one week to the next, so a change shows up gradually. Segments with fewer than 3 stores with data have no figures. The list of stores is on the page; individual results are not published.

This is a chosen list of large stores, not a sample of all Brazilian e-commerce.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it freely with credit: "WebVyze, with data from the Chrome UX Report", and a link to https://webvyze.com/brazil-ecommerce-benchmark

The source data comes from Google's [Chrome UX Report](https://developer.chrome.com/docs/crux), also under CC BY 4.0. We calculated the medians and the percentage. Google has no part in this work.
