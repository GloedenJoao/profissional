# Briefing · fechamento de 2026-12-17

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-18.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.047751 · PL R$ 325,997,929 · dia +0.20% · 21d +0.29% vs CDI +1.07% · desde o início +4.78% vs CDI +4.32%
- Fluxo de cotistas no dia: R$ -406,320 · caixa da gestora R$ 2,078,434
- Alocação (atual → alvo): caixa 29.5%→30%, prefixado 15.1%→15%, inflacao 25.0%→25%, dolar 15.3%→15%, bolsa 15.1%→15%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 17.4/100 · equipe 3 · orçamento R$ 1,200/dia
- **INC-0027** bcb_focus `falha_real` há 0 dia(s), ação `corrigir_conector` — série focus_selic parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 80% · confiança média 98%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-17 | 0 | — | 100% |
| selic | 13.75 | 2026-12-17 | 0 | — | 100% |
| dolar | 5.7256 | 2026-12-17 | 0 | — | 100% |
| ipca_12m | 4.82 | 2026-11-01 | 0 | — | 100% |
| focus_ipca | 5.2 | 2026-12-11 | 0 | — | 100% |
| focus_selic | 13.75 | 2026-12-09 | 1 | usar_ontem | 80% |
| ibov | 165026.0 | 2026-12-17 | 0 | — | 100% |
| bova11 | 162.69 | 2026-12-17 | 0 | — | 100% |
| taxa_pre | 13.66 | 2026-12-17 | 0 | — | 100% |
| taxa_ipca | 7.46 | 2026-12-17 | 0 | — | 100% |

## Alertas ativos
- [alta] INC-0027 — INC-0027 · BCB · Focus (Olinda): o conector falhou de verdade nesta extração

## Decisões dos times no último dia
- 09:02 · Caio (líder de Dashboards): Focus Selic fim do ano (%) (1 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.

## Últimos eventos
- 2026-12-17 · extracao · INC-0027: falha real em BCB · Focus (Olinda)
- 2026-12-16 · extracao · INC-0025 resolvido: BCB · SGS voltou após 4 dia(s) (corrigir_conector)
- 2026-12-16 · extracao · INC-0026 resolvido: Yahoo Finance voltou após 4 dia(s) (fonte_alternativa)
- 2026-12-14 · fundo · Rebalanceamento: giro R$ 16,7 mi, custo R$ 8.367
