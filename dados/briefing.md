# Briefing · fechamento de 2026-12-30

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2027-01-04.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.054520 · PL R$ 328,059,206 · dia +0.11% · 21d +1.12% vs CDI +1.07% · desde o início +5.45% vs CDI +4.69%
- Fluxo de cotistas no dia: R$ 136,260 · caixa da gestora R$ 2,078,349
- Alocação (atual → alvo): caixa 35.0%→35%, prefixado 15.0%→15%, inflacao 25.0%→25%, dolar 5.0%→5%, bolsa 20.0%→20%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 22.0/100 · equipe 4 · orçamento R$ 1,200/dia
- **INC-0029** yahoo `fora_do_ar` há 3 dia(s), ação `fonte_alternativa` — a fonte saiu do ar
- **INC-0027** bcb_focus `falha_real` há 7 dia(s), ação `corrigir_conector` — série focus_selic parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 78% · confiança média 75%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-30 | 0 | — | 100% |
| selic | 13.75 | 2026-12-30 | 0 | — | 100% |
| dolar | 5.6768 | 2026-12-30 | 0 | — | 100% |
| ipca_12m | 4.82 | 2026-11-01 | 0 | — | 100% |
| focus_ipca | 5.2 | 2026-12-11 | 6 | usar_ontem | 20% |
| focus_selic | 13.75 | 2026-12-09 | 8 | usar_ontem | 20% |
| ibov | 165026.0 | 2026-12-17 | 7 | usar_ontem | 20% |
| bova11 | 165.75 | 2026-12-30 | 0 | — | 90% |
| taxa_pre | 13.35 | 2026-12-30 | 0 | — | 100% |
| taxa_ipca | 7.41 | 2026-12-30 | 0 | — | 100% |

## Alertas ativos
- [media] DEFAS-focus_ipca — Painel: Focus IPCA do ano (%) defasado
- [media] DEFAS-focus_selic — Painel: Focus Selic fim do ano (%) defasado
- [media] DEFAS-ibov — Painel: Ibovespa (pts) defasado
- [media] ESCALA-INC-0027 — Extração pede reforço para INC-0027 (BCB · Focus (Olinda))
- [alta] INC-0027 — INC-0027 · BCB · Focus (Olinda): o conector falhou de verdade nesta extração
- [alta] INC-0029 — INC-0029 · Yahoo Finance: a fonte saiu do ar

## Decisões dos times no último dia
- 09:02 · Caio (líder de Dashboards): Focus IPCA do ano (%) (6 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:04 · Caio (líder de Dashboards): Focus Selic fim do ano (%) (8 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:06 · Caio (líder de Dashboards): Ibovespa (pts) (7 dia(s) atrasado): `usar_ontem` — repito o último valor com aviso de defasagem.
- 10:12 · Rafael (CIO): Carteira coerente com os números. Mantemos o alvo.

## Últimos eventos
- 2026-12-29 · fundo · Rebalanceamento: giro R$ 17,0 mi, custo R$ 8.489
- 2026-12-28 · fundo · Rebalanceamento: giro R$ 16,9 mi, custo R$ 8.456
- 2026-12-23 · extracao · INC-0028 resolvido: Yahoo Finance voltou após 3 dia(s) (corrigir_conector)
- 2026-12-23 · extracao · INC-0029: Yahoo Finance — a fonte saiu do ar
