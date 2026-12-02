# Briefing · fechamento de 2026-12-01

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-02.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.052755 · PL R$ 328,716,942 · dia -0.53% · 21d +2.36% vs CDI +1.07% · desde o início +5.28% vs CDI +3.69%
- Fluxo de cotistas no dia: R$ 1,636,418 · caixa da gestora R$ 2,062,821
- Alocação (atual → alvo): caixa 20.5%→20%, prefixado 15.0%→15%, inflacao 25.0%→25%, dolar 15.1%→15%, bolsa 24.4%→25%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 20.1/100 · equipe 3 · orçamento R$ 1,200/dia
- **INC-0024** yahoo `falha_real` há 0 dia(s), ação `corrigir_conector` — série bova11 parada em 2026-11-30 (esperado 2026-12-01)
- **INC-0023** bcb_sgs `falha_real` há 0 dia(s), ação `corrigir_conector` — série cdi parada em 2026-11-30 (esperado 2026-12-01)

## Dashboards
- Credibilidade 90% · confiança média 82%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-11-30 | 1 | estimar | 60% |
| selic | 13.75 | 2026-11-30 | 1 | usar_ontem | 80% |
| dolar | 5.4696 | 2026-11-30 | 1 | estimar | 60% |
| ipca_12m | 4.63 | 2026-10-01 | 0 | — | 100% |
| focus_ipca | 5.1715 | 2026-11-27 | 0 | — | 100% |
| focus_selic | 13.75 | 2026-11-27 | 0 | — | 100% |
| ibov | 181189.3049 | 2026-11-30 | 1 | estimar | 60% |
| bova11 | 178.8282 | 2026-11-30 | 1 | estimar | 60% |
| taxa_pre | 13.72 | 2026-11-30 | 0 | — | 100% |
| taxa_ipca | 7.44 | 2026-11-30 | 0 | — | 100% |

## Alertas ativos
- [alta] INC-0023 — INC-0023 · BCB · SGS: o conector falhou de verdade nesta extração
- [alta] INC-0024 — INC-0024 · Yahoo Finance: o conector falhou de verdade nesta extração

## Decisões dos times no último dia
- 09:02 · Lia (analista de dados): CDI (% a.a.) (1 dia(s) atrasado): `estimar` — o CDI acompanha a Selic, dá para estimar com folga.
- 09:04 · Caio (líder de Dashboards): Selic meta (% a.a.) (1 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:06 · Lia (analista de dados): Dólar PTAX (R$) (1 dia(s) atrasado): `estimar` — só um dia de atraso; estimo pela tendência da última semana.
- 09:08 · Lia (analista de dados): Ibovespa (pts) (1 dia(s) atrasado): `estimar` — só um dia de atraso; estimo pela tendência da última semana.
- 09:10 · Lia (analista de dados): BOVA11 (R$) (1 dia(s) atrasado): `estimar` — só um dia de atraso; estimo pela tendência da última semana.

## Últimos eventos
- 2026-12-01 · extracao · INC-0023: falha real em BCB · SGS
- 2026-12-01 · extracao · INC-0024: falha real em Yahoo Finance
- 2026-11-30 · extracao · INC-0021 resolvido: Tesouro Direto (CSV) voltou após 2 dia(s) (corrigir_conector)
- 2026-11-30 · extracao · INC-0022 resolvido: B3 · COTAHIST voltou após 2 dia(s) (aguardar)
- 2026-11-30 · fundo · Rebalanceamento: giro R$ 17,6 mi, custo R$ 8.817
- 2026-11-27 · fundo · Rebalanceamento: giro R$ 17,8 mi, custo R$ 8.915
- 2026-11-26 · extracao · INC-0021: falha real em Tesouro Direto (CSV)
- 2026-11-26 · extracao · INC-0022: B3 · COTAHIST — a fonte saiu do ar
- 2026-11-26 · fundo · Rebalanceamento: giro R$ 14,9 mi, custo R$ 7.474
- 2026-11-25 · extracao · INC-0020 resolvido: Tesouro Direto (CSV) voltou após 2 dia(s) (corrigir_conector)
