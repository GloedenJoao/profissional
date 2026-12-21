# Briefing · fechamento de 2026-12-18

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-21.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.047441 · PL R$ 325,686,888 · dia -0.03% · 21d +0.35% vs CDI +1.07% · desde o início +4.74% vs CDI +4.38%
- Fluxo de cotistas no dia: R$ -214,385 · caixa da gestora R$ 2,079,667
- Alocação (atual → alvo): caixa 29.5%→30%, prefixado 15.1%→15%, inflacao 25.2%→25%, dolar 15.2%→15%, bolsa 15.1%→15%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 18.1/100 · equipe 3 · orçamento R$ 1,200/dia
- **INC-0028** yahoo `falha_real` há 0 dia(s), ação `corrigir_conector` — série bova11 parada em 2026-12-17 (esperado 2026-12-18)
- **INC-0027** bcb_focus `falha_real` há 1 dia(s), ação `corrigir_conector` — série focus_selic parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 80% · confiança média 88%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-18 | 0 | — | 100% |
| selic | 13.75 | 2026-12-18 | 0 | — | 100% |
| dolar | 5.6807 | 2026-12-18 | 0 | — | 100% |
| ipca_12m | 4.82 | 2026-11-01 | 0 | — | 100% |
| focus_ipca | 5.2 | 2026-12-11 | 0 | — | 100% |
| focus_selic | 13.75 | 2026-12-09 | 2 | usar_ontem | 60% |
| ibov | 164918.2115 | 2026-12-17 | 1 | estimar | 60% |
| bova11 | 162.64 | 2026-12-17 | 1 | estimar | 60% |
| taxa_pre | 13.6 | 2026-12-18 | 0 | — | 100% |
| taxa_ipca | 7.42 | 2026-12-18 | 0 | — | 100% |

## Alertas ativos
- [alta] INC-0027 — INC-0027 · BCB · Focus (Olinda): o conector falhou de verdade nesta extração
- [alta] INC-0028 — INC-0028 · Yahoo Finance: o conector falhou de verdade nesta extração

## Decisões dos times no último dia
- 08:02 · Téo (engenheiro de plantão): INC-0027 · BCB · Focus (Olinda) (o conector falhou de verdade nesta extração, aberto ontem): `corrigir_conector` — falha real no conector: só resolve mexendo no código.
- 09:02 · Caio (líder de Dashboards): Focus Selic fim do ano (%) (2 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:04 · Lia (analista de dados): Ibovespa (pts) (1 dia(s) atrasado): `estimar` — só um dia de atraso; estimo pela tendência da última semana.
- 09:06 · Lia (analista de dados): BOVA11 (R$) (1 dia(s) atrasado): `estimar` — só um dia de atraso; estimo pela tendência da última semana.

## Últimos eventos
- 2026-12-18 · extracao · INC-0028: falha real em Yahoo Finance
- 2026-12-17 · extracao · INC-0027: falha real em BCB · Focus (Olinda)
- 2026-12-16 · extracao · INC-0025 resolvido: BCB · SGS voltou após 4 dia(s) (corrigir_conector)
- 2026-12-16 · extracao · INC-0026 resolvido: Yahoo Finance voltou após 4 dia(s) (fonte_alternativa)
- 2026-12-14 · fundo · Rebalanceamento: giro R$ 16,7 mi, custo R$ 8.367
