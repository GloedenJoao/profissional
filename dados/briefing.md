# Briefing · fechamento de 2026-12-28

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-29.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.052567 · PL R$ 327,656,704 · dia +0.07% · 21d +0.68% vs CDI +1.07% · desde o início +5.26% vs CDI +4.59%
- Fluxo de cotistas no dia: R$ 346,114 · caixa da gestora R$ 2,078,724
- Alocação (atual → alvo): caixa 30.0%→30%, prefixado 15.0%→15%, inflacao 25.0%→25%, dolar 10.0%→10%, bolsa 20.0%→20%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 20.7/100 · equipe 4 · orçamento R$ 1,200/dia
- **INC-0029** yahoo `fora_do_ar` há 1 dia(s), ação `fonte_alternativa` — a fonte saiu do ar
- **INC-0027** bcb_focus `falha_real` há 5 dia(s), ação `corrigir_conector` — série focus_selic parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 79% · confiança média 75%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-28 | 0 | — | 100% |
| selic | 13.75 | 2026-12-28 | 0 | — | 100% |
| dolar | 5.6691 | 2026-12-28 | 0 | — | 100% |
| ipca_12m | 4.82 | 2026-11-01 | 0 | — | 100% |
| focus_ipca | 5.2 | 2026-12-11 | 4 | usar_ontem | 20% |
| focus_selic | 13.75 | 2026-12-09 | 6 | usar_ontem | 20% |
| ibov | 165026.0 | 2026-12-17 | 5 | usar_ontem | 20% |
| bova11 | 164.58 | 2026-12-28 | 0 | — | 90% |
| taxa_pre | 13.43 | 2026-12-28 | 0 | — | 100% |
| taxa_ipca | 7.38 | 2026-12-28 | 0 | — | 100% |

## Alertas ativos
- [media] DEFAS-focus_ipca — Painel: Focus IPCA do ano (%) defasado
- [media] DEFAS-focus_selic — Painel: Focus Selic fim do ano (%) defasado
- [media] DEFAS-ibov — Painel: Ibovespa (pts) defasado
- [media] ESCALA-INC-0027 — Extração pede reforço para INC-0027 (BCB · Focus (Olinda))
- [alta] INC-0027 — INC-0027 · BCB · Focus (Olinda): o conector falhou de verdade nesta extração
- [media] INC-0029 — INC-0029 · Yahoo Finance: a fonte saiu do ar

## Decisões dos times no último dia
- 08:04 · Bia (líder de Extração): INC-0029 · Yahoo Finance (a fonte saiu do ar, aberto ontem): `fonte_alternativa` — tem fonte alternativa: o painel segue com número enquanto a fonte volta.
- 09:02 · Caio (líder de Dashboards): Focus IPCA do ano (%) (4 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:04 · Caio (líder de Dashboards): Focus Selic fim do ano (%) (6 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:06 · Caio (líder de Dashboards): Ibovespa (pts) (5 dia(s) atrasado): `usar_ontem` — repito o último valor com aviso de defasagem.
- 10:12 · Rafael (CIO): Decidido: Ações (BOVA11) +5 p.p. (tendência de +0,1% em 20 pregões). Caixa fica em 30%.

## Últimos eventos
- 2026-12-28 · fundo · Rebalanceamento: giro R$ 16,9 mi, custo R$ 8.456
- 2026-12-23 · extracao · INC-0028 resolvido: Yahoo Finance voltou após 3 dia(s) (corrigir_conector)
- 2026-12-23 · extracao · INC-0029: Yahoo Finance — a fonte saiu do ar
- 2026-12-21 · fundo · Rebalanceamento: giro R$ 18,1 mi, custo R$ 9.067
- 2026-12-18 · extracao · INC-0028: falha real em Yahoo Finance
