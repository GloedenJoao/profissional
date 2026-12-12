# Briefing · fechamento de 2026-12-11

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-14.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.045992 · PL R$ 327,084,847 · dia +0.04% · 21d +0.54% vs CDI +1.07% · desde o início +4.60% vs CDI +4.11%
- Fluxo de cotistas no dia: R$ -940,382 · caixa da gestora R$ 2,073,375
- Alocação (atual → alvo): caixa 24.8%→25%, prefixado 15.1%→15%, inflacao 25.2%→25%, dolar 15.3%→15%, bolsa 19.6%→20%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 16.9/100 · equipe 3 · orçamento R$ 1,200/dia
- **INC-0026** yahoo `falha_real` há 1 dia(s), ação `fonte_alternativa` — série bova11 parada em 2026-12-09 (esperado 2026-12-10)
- **INC-0025** bcb_sgs `falha_real` há 1 dia(s), ação `corrigir_conector` — série cdi parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 76% · confiança média 83%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-09 | 2 | estimar | 60% |
| selic | 13.75 | 2026-12-09 | 2 | usar_ontem | 60% |
| dolar | 5.6853 | 2026-12-09 | 2 | usar_ontem | 60% |
| ipca_12m | 4.63 | 2026-10-01 | 0 | — | 100% |
| focus_ipca | 5.1822 | 2026-12-04 | 0 | — | 100% |
| focus_selic | 13.75 | 2026-12-04 | 0 | — | 100% |
| ibov | 168112.0 | 2026-12-09 | 2 | usar_ontem | 60% |
| bova11 | 162.67 | 2026-12-11 | 0 | — | 90% |
| taxa_pre | 13.86 | 2026-12-10 | 0 | — | 100% |
| taxa_ipca | 7.48 | 2026-12-10 | 0 | — | 100% |

## Alertas ativos
- [alta] INC-0025 — INC-0025 · BCB · SGS: o conector falhou de verdade nesta extração
- [alta] INC-0026 — INC-0026 · Yahoo Finance: o conector falhou de verdade nesta extração

## Decisões dos times no último dia
- 08:02 · Téo (engenheiro de plantão): INC-0025 · BCB · SGS (o conector falhou de verdade nesta extração, aberto ontem): `corrigir_conector` — falha real no conector: só resolve mexendo no código.
- 08:04 · Bia (líder de Extração): INC-0026 · Yahoo Finance (o conector falhou de verdade nesta extração, aberto ontem): `fonte_alternativa` — não tenho gente para corrigir agora; seguro com a alternativa.
- 09:02 · Lia (analista de dados): CDI (% a.a.) (2 dia(s) atrasado): `estimar` — o CDI acompanha a Selic, dá para estimar com folga.
- 09:04 · Caio (líder de Dashboards): Selic meta (% a.a.) (2 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:06 · Caio (líder de Dashboards): Dólar PTAX (R$) (2 dia(s) atrasado): `usar_ontem` — errei a estimativa disso há pouco, vou de último valor.
- 09:08 · Caio (líder de Dashboards): Ibovespa (pts) (2 dia(s) atrasado): `usar_ontem` — errei a estimativa disso há pouco, vou de último valor.

## Últimos eventos
- 2026-12-10 · extracao · INC-0025: falha real em BCB · SGS
- 2026-12-10 · extracao · INC-0026: falha real em Yahoo Finance
- 2026-12-07 · fundo · Rebalanceamento: giro R$ 17,7 mi, custo R$ 8.850
