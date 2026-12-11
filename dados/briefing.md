# Briefing · fechamento de 2026-12-10

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-11.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.045567 · PL R$ 327,891,811 · dia -0.22% · 21d +0.49% vs CDI +1.07% · desde o início +4.56% vs CDI +4.06%
- Fluxo de cotistas no dia: R$ 254,449 · caixa da gestora R$ 2,072,057
- Alocação (atual → alvo): caixa 25.0%→25%, prefixado 15.0%→15%, inflacao 25.1%→25%, dolar 15.2%→15%, bolsa 19.6%→20%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 16.3/100 · equipe 3 · orçamento R$ 1,200/dia
- **INC-0026** yahoo `falha_real` há 0 dia(s), ação `corrigir_conector` — série bova11 parada em 2026-12-09 (esperado 2026-12-10)
- **INC-0025** bcb_sgs `falha_real` há 0 dia(s), ação `corrigir_conector` — série cdi parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 77% · confiança média 88%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-09 | 1 | estimar | 60% |
| selic | 13.75 | 2026-12-09 | 1 | usar_ontem | 80% |
| dolar | 5.6853 | 2026-12-09 | 1 | usar_ontem | 80% |
| ipca_12m | 4.63 | 2026-10-01 | 0 | — | 100% |
| focus_ipca | 5.1822 | 2026-12-04 | 0 | — | 100% |
| focus_selic | 13.75 | 2026-12-04 | 0 | — | 100% |
| ibov | 168112.0 | 2026-12-09 | 1 | usar_ontem | 80% |
| bova11 | 165.88 | 2026-12-09 | 1 | usar_ontem | 80% |
| taxa_pre | 13.97 | 2026-12-09 | 0 | — | 100% |
| taxa_ipca | 7.48 | 2026-12-09 | 0 | — | 100% |

## Alertas ativos
- [alta] INC-0025 — INC-0025 · BCB · SGS: o conector falhou de verdade nesta extração
- [alta] INC-0026 — INC-0026 · Yahoo Finance: o conector falhou de verdade nesta extração

## Decisões dos times no último dia
- 09:02 · Lia (analista de dados): CDI (% a.a.) (1 dia(s) atrasado): `estimar` — o CDI acompanha a Selic, dá para estimar com folga.
- 09:04 · Caio (líder de Dashboards): Selic meta (% a.a.) (1 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:06 · Caio (líder de Dashboards): Dólar PTAX (R$) (1 dia(s) atrasado): `usar_ontem` — errei a estimativa disso há pouco, vou de último valor.
- 09:08 · Caio (líder de Dashboards): Ibovespa (pts) (1 dia(s) atrasado): `usar_ontem` — errei a estimativa disso há pouco, vou de último valor.
- 09:10 · Caio (líder de Dashboards): BOVA11 (R$) (1 dia(s) atrasado): `usar_ontem` — errei a estimativa disso há pouco, vou de último valor.

## Últimos eventos
- 2026-12-10 · extracao · INC-0025: falha real em BCB · SGS
- 2026-12-10 · extracao · INC-0026: falha real em Yahoo Finance
- 2026-12-07 · fundo · Rebalanceamento: giro R$ 17,7 mi, custo R$ 8.850
