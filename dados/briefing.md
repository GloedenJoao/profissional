# Briefing · fechamento de 2026-12-02

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-03.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.052271 · PL R$ 329,346,433 · dia -0.05% · 21d +2.44% vs CDI +1.07% · desde o início +5.23% vs CDI +3.74%
- Fluxo de cotistas no dia: R$ 780,504 · caixa da gestora R$ 2,064,160
- Alocação (atual → alvo): caixa 30.0%→30%, prefixado 15.0%→15%, inflacao 25.0%→25%, dolar 10.0%→10%, bolsa 20.0%→20%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 19.4/100 · equipe 3 · orçamento R$ 1,200/dia
- Nenhum incidente aberto.

## Dashboards
- Credibilidade 76% · confiança média 100%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-02 | 0 | — | 100% |
| selic | 13.75 | 2026-12-02 | 0 | — | 100% |
| dolar | 5.5912 | 2026-12-02 | 0 | — | 100% |
| ipca_12m | 4.63 | 2026-10-01 | 0 | — | 100% |
| focus_ipca | 5.1715 | 2026-11-27 | 0 | — | 100% |
| focus_selic | 13.75 | 2026-11-27 | 0 | — | 100% |
| ibov | 172625.0 | 2026-12-02 | 0 | — | 100% |
| bova11 | 170.17 | 2026-12-02 | 0 | — | 100% |
| taxa_pre | 13.65 | 2026-12-02 | 0 | — | 100% |
| taxa_ipca | 7.4 | 2026-12-02 | 0 | — | 100% |

## Alertas ativos
- [media] ERRO-bova11-2026-12-01 — Painel errou BOVA11 (R$) de 2026-12-01
- [media] ERRO-dolar-2026-12-01 — Painel errou Dólar PTAX (R$) de 2026-12-01
- [media] ERRO-ibov-2026-12-01 — Painel errou Ibovespa (pts) de 2026-12-01

## Decisões dos times no último dia
- 08:02 · Téo (engenheiro de plantão): INC-0023 · BCB · SGS (o conector falhou de verdade nesta extração, aberto ontem): `corrigir_conector` — falha real no conector: só resolve mexendo no código.
- 08:04 · Bia (líder de Extração): INC-0024 · Yahoo Finance (o conector falhou de verdade nesta extração, aberto ontem): `fonte_alternativa` — não tenho gente para corrigir agora; seguro com a alternativa.
- 10:12 · Rafael (CIO): Decidido: Ações (BOVA11) -5 p.p. (tendência de +2,9% em 20 pregões); Dólar -5 p.p. (dólar +1,6% em 20 pregões). Caixa fica em 30%.

## Últimos eventos
- 2026-12-02 · extracao · INC-0023 resolvido: BCB · SGS voltou após 1 dia(s) (corrigir_conector)
- 2026-12-02 · extracao · INC-0024 resolvido: Yahoo Finance voltou após 1 dia(s) (fonte_alternativa)
- 2026-12-02 · dashboards · Estimativa errada de dolar em 2026-12-01: 5.4696 vs real 5.5686
- 2026-12-02 · dashboards · Estimativa errada de ibov em 2026-12-01: 181189.3049 vs real 174631.0
- 2026-12-02 · dashboards · Estimativa errada de bova11 em 2026-12-01: 178.8282 vs real 171.87
- 2026-12-02 · fundo · Rebalanceamento: giro R$ 30,6 mi, custo R$ 15.294
- 2026-12-01 · extracao · INC-0023: falha real em BCB · SGS
- 2026-12-01 · extracao · INC-0024: falha real em Yahoo Finance
- 2026-11-30 · extracao · INC-0021 resolvido: Tesouro Direto (CSV) voltou após 2 dia(s) (corrigir_conector)
- 2026-11-30 · extracao · INC-0022 resolvido: B3 · COTAHIST voltou após 2 dia(s) (aguardar)
- 2026-11-30 · fundo · Rebalanceamento: giro R$ 17,6 mi, custo R$ 8.817
- 2026-11-27 · fundo · Rebalanceamento: giro R$ 17,8 mi, custo R$ 8.915
