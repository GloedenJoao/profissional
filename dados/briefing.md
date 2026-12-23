# Briefing · fechamento de 2026-12-22

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-23.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.048692 · PL R$ 326,145,399 · dia -0.07% · 21d +0.31% vs CDI +1.07% · desde o início +4.87% vs CDI +4.48%
- Fluxo de cotistas no dia: R$ 152,148 · caixa da gestora R$ 2,079,153
- Alocação (atual → alvo): caixa 35.1%→35%, prefixado 15.0%→15%, inflacao 25.1%→25%, dolar 10.0%→10%, bolsa 14.8%→15%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%
- Congelados (sem número confiável): bolsa

## Extração
- Dívida técnica 19.4/100 · equipe 4 · orçamento R$ 1,200/dia
- **INC-0028** yahoo `falha_real` há 2 dia(s), ação `corrigir_conector` — série bova11 parada em 2026-12-17 (esperado 2026-12-18)
- **INC-0027** bcb_focus `falha_real` há 3 dia(s), ação `corrigir_conector` — série focus_selic parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 79% · confiança média 72%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-22 | 0 | — | 100% |
| selic | 13.75 | 2026-12-22 | 0 | — | 100% |
| dolar | 5.6635 | 2026-12-22 | 0 | — | 100% |
| ipca_12m | 4.82 | 2026-11-01 | 0 | — | 100% |
| focus_ipca | 5.2 | 2026-12-11 | 2 | usar_ontem | 60% |
| focus_selic | 13.75 | 2026-12-09 | 4 | usar_ontem | 20% |
| ibov | 165026.0 | 2026-12-17 | 3 | usar_ontem | 40% |
| bova11 | — | 2026-12-17 | 3 | suspender | 0% |
| taxa_pre | 13.55 | 2026-12-22 | 0 | — | 100% |
| taxa_ipca | 7.43 | 2026-12-22 | 0 | — | 100% |

## Alertas ativos
- [media] DEFAS-bova11 — Painel: BOVA11 (R$) defasado
- [media] DEFAS-focus_selic — Painel: Focus Selic fim do ano (%) defasado
- [media] DEFAS-ibov — Painel: Ibovespa (pts) defasado
- [media] ESCALA-INC-0027 — Extração pede reforço para INC-0027 (BCB · Focus (Olinda))
- [alta] INC-0027 — INC-0027 · BCB · Focus (Olinda): o conector falhou de verdade nesta extração
- [alta] INC-0028 — INC-0028 · Yahoo Finance: o conector falhou de verdade nesta extração

## Decisões dos times no último dia
- 08:04 · Téo (engenheiro de plantão): INC-0027 · BCB · Focus (Olinda) (o conector falhou de verdade nesta extração, aberto há 2 dias): `corrigir_conector` — falha real no conector: só resolve mexendo no código.
- 09:02 · Caio (líder de Dashboards): Focus IPCA do ano (%) (2 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:04 · Caio (líder de Dashboards): Focus Selic fim do ano (%) (4 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:06 · Caio (líder de Dashboards): Ibovespa (pts) (3 dia(s) atrasado): `usar_ontem` — repito o último valor com aviso de defasagem.
- 09:08 · Caio (líder de Dashboards): BOVA11 (R$) (3 dia(s) atrasado): `suspender` — 3 dias sem dado: prefiro não publicar a induzir o comitê ao erro.
- 10:16 · Rafael (CIO): Carteira coerente com os números. Mantemos o alvo.

## Últimos eventos
- 2026-12-21 · fundo · Rebalanceamento: giro R$ 18,1 mi, custo R$ 9.067
- 2026-12-18 · extracao · INC-0028: falha real em Yahoo Finance
- 2026-12-17 · extracao · INC-0027: falha real em BCB · Focus (Olinda)
- 2026-12-16 · extracao · INC-0025 resolvido: BCB · SGS voltou após 4 dia(s) (corrigir_conector)
- 2026-12-16 · extracao · INC-0026 resolvido: Yahoo Finance voltou após 4 dia(s) (fonte_alternativa)
