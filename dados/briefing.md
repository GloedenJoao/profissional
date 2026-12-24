# Briefing · fechamento de 2026-12-23

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-28.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.051845 · PL R$ 327,086,205 · dia +0.30% · 21d +0.94% vs CDI +1.07% · desde o início +5.18% vs CDI +4.53%
- Fluxo de cotistas no dia: R$ -39,831 · caixa da gestora R$ 2,078,934
- Alocação (atual → alvo): caixa 35.0%→35%, prefixado 15.0%→15%, inflacao 25.2%→25%, dolar 9.9%→10%, bolsa 14.9%→15%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 20.1/100 · equipe 4 · orçamento R$ 1,200/dia
- **INC-0029** yahoo `fora_do_ar` há 0 dia(s), ação `fonte_alternativa` — a fonte saiu do ar
- **INC-0027** bcb_focus `falha_real` há 4 dia(s), ação `corrigir_conector` — série focus_selic parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 80% · confiança média 77%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-23 | 0 | — | 100% |
| selic | 13.75 | 2026-12-23 | 0 | — | 100% |
| dolar | 5.6568 | 2026-12-23 | 0 | — | 100% |
| ipca_12m | 4.82 | 2026-11-01 | 0 | — | 100% |
| focus_ipca | 5.2 | 2026-12-11 | 3 | usar_ontem | 40% |
| focus_selic | 13.75 | 2026-12-09 | 5 | usar_ontem | 20% |
| ibov | 165026.0 | 2026-12-17 | 4 | usar_ontem | 20% |
| bova11 | 164.69 | 2026-12-23 | 0 | — | 90% |
| taxa_pre | 13.47 | 2026-12-23 | 0 | — | 100% |
| taxa_ipca | 7.37 | 2026-12-23 | 0 | — | 100% |

## Alertas ativos
- [media] DEFAS-focus_ipca — Painel: Focus IPCA do ano (%) defasado
- [media] DEFAS-focus_selic — Painel: Focus Selic fim do ano (%) defasado
- [media] DEFAS-ibov — Painel: Ibovespa (pts) defasado
- [media] ESCALA-INC-0027 — Extração pede reforço para INC-0027 (BCB · Focus (Olinda))
- [alta] INC-0027 — INC-0027 · BCB · Focus (Olinda): o conector falhou de verdade nesta extração
- [media] INC-0029 — INC-0029 · Yahoo Finance: a fonte saiu do ar

## Decisões dos times no último dia
- 09:02 · Caio (líder de Dashboards): Focus IPCA do ano (%) (3 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:04 · Caio (líder de Dashboards): Focus Selic fim do ano (%) (5 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:06 · Caio (líder de Dashboards): Ibovespa (pts) (4 dia(s) atrasado): `usar_ontem` — repito o último valor com aviso de defasagem.
- 10:12 · Rafael (CIO): Carteira coerente com os números. Mantemos o alvo.

## Últimos eventos
- 2026-12-23 · extracao · INC-0028 resolvido: Yahoo Finance voltou após 3 dia(s) (corrigir_conector)
- 2026-12-23 · extracao · INC-0029: Yahoo Finance — a fonte saiu do ar
- 2026-12-21 · fundo · Rebalanceamento: giro R$ 18,1 mi, custo R$ 9.067
- 2026-12-18 · extracao · INC-0028: falha real em Yahoo Finance
- 2026-12-17 · extracao · INC-0027: falha real em BCB · Focus (Olinda)
