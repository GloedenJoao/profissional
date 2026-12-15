# Briefing · fechamento de 2026-12-14

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-15.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.046081 · PL R$ 327,062,618 · dia +0.01% · 21d +0.46% vs CDI +1.07% · desde o início +4.61% vs CDI +4.16%
- Fluxo de cotistas no dia: R$ -49,967 · caixa da gestora R$ 2,074,656
- Alocação (atual → alvo): caixa 29.9%→30%, prefixado 14.9%→15%, inflacao 24.9%→25%, dolar 15.3%→15%, bolsa 14.9%→15%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%
- Congelados (sem número confiável): dolar

## Extração
- Dívida técnica 17.6/100 · equipe 3 · orçamento R$ 1,200/dia
- **INC-0026** yahoo `falha_real` há 2 dia(s), ação `fonte_alternativa` — série bova11 parada em 2026-12-09 (esperado 2026-12-10)
- **INC-0025** bcb_sgs `falha_real` há 2 dia(s), ação `corrigir_conector` — série cdi parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 76% · confiança média 73%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-09 | 3 | estimar | 60% |
| selic | 13.75 | 2026-12-09 | 3 | usar_ontem | 40% |
| dolar | — | 2026-12-09 | 3 | suspender | 0% |
| ipca_12m | 4.63 | 2026-10-01 | 0 | — | 100% |
| focus_ipca | 5.2 | 2026-12-11 | 0 | — | 100% |
| focus_selic | 13.75 | 2026-12-09 | 0 | — | 100% |
| ibov | 168112.0 | 2026-12-09 | 3 | usar_ontem | 40% |
| bova11 | 161.5 | 2026-12-14 | 0 | — | 90% |
| taxa_pre | 13.83 | 2026-12-11 | 0 | — | 100% |
| taxa_ipca | 7.46 | 2026-12-11 | 0 | — | 100% |

## Alertas ativos
- [media] DEFAS-cdi — Painel: CDI (% a.a.) defasado
- [media] DEFAS-dolar — Painel: Dólar PTAX (R$) defasado
- [media] DEFAS-ibov — Painel: Ibovespa (pts) defasado
- [media] DEFAS-selic — Painel: Selic meta (% a.a.) defasado
- [alta] INC-0025 — INC-0025 · BCB · SGS: o conector falhou de verdade nesta extração
- [alta] INC-0026 — INC-0026 · Yahoo Finance: o conector falhou de verdade nesta extração

## Decisões dos times no último dia
- 09:02 · Lia (analista de dados): CDI (% a.a.) (3 dia(s) atrasado): `estimar` — o CDI acompanha a Selic, dá para estimar com folga.
- 09:04 · Caio (líder de Dashboards): Selic meta (% a.a.) (3 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:06 · Caio (líder de Dashboards): Dólar PTAX (R$) (3 dia(s) atrasado): `suspender` — 3 dias sem dado: prefiro não publicar a induzir o comitê ao erro.
- 09:08 · Caio (líder de Dashboards): Ibovespa (pts) (3 dia(s) atrasado): `usar_ontem` — errei a estimativa disso há pouco, vou de último valor.
- 10:16 · Rafael (CIO): Decidido: Ações (BOVA11) -5 p.p. (tendência de -4,6% em 20 pregões). Caixa fica em 30%.

## Últimos eventos
- 2026-12-14 · fundo · Rebalanceamento: giro R$ 16,7 mi, custo R$ 8.367
- 2026-12-10 · extracao · INC-0025: falha real em BCB · SGS
- 2026-12-10 · extracao · INC-0026: falha real em Yahoo Finance
