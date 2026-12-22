# Briefing · fechamento de 2026-12-21

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-12-22.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.049383 · PL R$ 326,207,964 · dia +0.19% · 21d +0.55% vs CDI +1.07% · desde o início +4.94% vs CDI +4.43%
- Fluxo de cotistas no dia: R$ -82,858 · caixa da gestora R$ 2,079,416
- Alocação (atual → alvo): caixa 35.0%→35%, prefixado 15.0%→15%, inflacao 25.0%→25%, dolar 10.0%→10%, bolsa 15.0%→15%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 18.8/100 · equipe 4 · orçamento R$ 1,200/dia
- **INC-0028** yahoo `falha_real` há 1 dia(s), ação `corrigir_conector` — série bova11 parada em 2026-12-17 (esperado 2026-12-18)
- **INC-0027** bcb_focus `falha_real` há 2 dia(s), ação `escalar` — série focus_selic parada em 2026-12-09 (esperado 2026-12-10)

## Dashboards
- Credibilidade 80% · confiança média 84%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-12-21 | 0 | — | 100% |
| selic | 13.75 | 2026-12-21 | 0 | — | 100% |
| dolar | 5.6759 | 2026-12-21 | 0 | — | 100% |
| ipca_12m | 4.82 | 2026-11-01 | 0 | — | 100% |
| focus_ipca | 5.2 | 2026-12-11 | 1 | usar_ontem | 80% |
| focus_selic | 13.75 | 2026-12-09 | 3 | usar_ontem | 40% |
| ibov | 165026.0 | 2026-12-17 | 2 | usar_ontem | 60% |
| bova11 | 162.69 | 2026-12-17 | 2 | usar_ontem | 60% |
| taxa_pre | 13.59 | 2026-12-21 | 0 | — | 100% |
| taxa_ipca | 7.47 | 2026-12-21 | 0 | — | 100% |

## Alertas ativos
- [media] DEFAS-focus_selic — Painel: Focus Selic fim do ano (%) defasado
- [media] ESCALA-INC-0027 — Extração pede reforço para INC-0027 (BCB · Focus (Olinda))
- [alta] INC-0027 — INC-0027 · BCB · Focus (Olinda): o conector falhou de verdade nesta extração
- [alta] INC-0028 — INC-0028 · Yahoo Finance: o conector falhou de verdade nesta extração

## Decisões dos times no último dia
- 08:02 · Téo (engenheiro de plantão): INC-0028 · Yahoo Finance (o conector falhou de verdade nesta extração, aberto ontem): `corrigir_conector` — falha real no conector: só resolve mexendo no código.
- 08:06 · Bia (líder de Extração): INC-0027 · BCB · Focus (Olinda) (o conector falhou de verdade nesta extração, aberto ontem): `escalar` — falta equipe.
- 09:02 · Caio (líder de Dashboards): Focus IPCA do ano (%) (1 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:04 · Caio (líder de Dashboards): Focus Selic fim do ano (%) (3 dia(s) atrasado): `usar_ontem` — número que muda devagar; repetir o último é seguro.
- 09:06 · Caio (líder de Dashboards): Ibovespa (pts) (2 dia(s) atrasado): `usar_ontem` — repito o último valor com aviso de defasagem.
- 09:08 · Caio (líder de Dashboards): BOVA11 (R$) (2 dia(s) atrasado): `usar_ontem` — repito o último valor com aviso de defasagem.
- 10:12 · Rafael (CIO): Decidido: Dólar -5 p.p. (dólar +1,1% em 20 pregões). Caixa fica em 35%.
- 10:14 · Helena (CEO): Aprovado: +1 pessoa na Extração (a Extração pediu reforço). Equipe vai para 4.

## Últimos eventos
- 2026-12-21 · fundo · Rebalanceamento: giro R$ 18,1 mi, custo R$ 9.067
- 2026-12-18 · extracao · INC-0028: falha real em Yahoo Finance
- 2026-12-17 · extracao · INC-0027: falha real em BCB · Focus (Olinda)
- 2026-12-16 · extracao · INC-0025 resolvido: BCB · SGS voltou após 4 dia(s) (corrigir_conector)
- 2026-12-16 · extracao · INC-0026 resolvido: Yahoo Finance voltou após 4 dia(s) (fonte_alternativa)
