# Briefing · fechamento de 2026-11-27

Os times decidem sozinhos. Diretriz do conselho (opcional): `empresa/decisoes/2026-11-30.json` vale por cima deles nesse dia.

## Fundo
- Cota 1.042848 · PL R$ 323,155,054 · dia -0.56% · 21d +1.45% vs CDI +1.07% · desde o início +4.28% vs CDI +3.58%
- Fluxo de cotistas no dia: R$ 1,248,248 · caixa da gestora R$ 2,060,226
- Alocação (atual → alvo): caixa 25.0%→25%, prefixado 15.0%→15%, inflacao 25.0%→25%, dolar 15.0%→15%, bolsa 20.0%→20%
- Limites: caixa 10%–100%, prefixado 0%–40%, inflacao 0%–40%, dolar 0%–20%, bolsa 0%–30%

## Extração
- Dívida técnica 20.2/100 · equipe 3 · orçamento R$ 1,200/dia
- **INC-0022** b3 `fora_do_ar` há 1 dia(s), ação `aguardar` — a fonte saiu do ar
- **INC-0021** tesouro `falha_real` há 1 dia(s), ação `corrigir_conector` — FonteIndisponivel: https://www.tesourotransparente.gov.br/ckan/dataset/df56aa42-484a-4a59-8184-7676580c81e3/resource/796d2059-14e9-44e3-80c: <urlopen error [Errno 104] Connection reset by peer>
- ⚠️ Falha REAL no conector `tesouro`: FonteIndisponivel: https://www.tesourotransparente.gov.br/ckan/dataset/df56aa42-484a-4a59-8184-7676580c81e3/resource/796d2059-14e9-44e3-80c: <urlopen error [Errno 104] Connection reset by peer> (corrigir em `gestora/fontes.py`)

## Dashboards
- Credibilidade 90% · confiança média 96%

| indicador | valor | ref | defasagem | estratégia | confiança |
|---|---|---|---|---|---|
| cdi | 13.65 | 2026-11-27 | 0 | — | 100% |
| selic | 13.75 | 2026-11-27 | 0 | — | 100% |
| dolar | 5.543 | 2026-11-27 | 0 | — | 100% |
| ipca_12m | 4.63 | 2026-10-01 | 0 | — | 100% |
| focus_ipca | 5.1715 | 2026-11-27 | 0 | — | 100% |
| focus_selic | 13.75 | 2026-11-27 | 0 | — | 100% |
| ibov | 176573.0 | 2026-11-27 | 0 | — | 100% |
| bova11 | 174.01 | 2026-11-27 | 0 | — | 100% |
| taxa_pre | 14.89 | 2026-11-25 | 1 | usar_ontem | 80% |
| taxa_ipca | 7.87 | 2026-11-25 | 1 | usar_ontem | 80% |

## Alertas ativos
- [alta] INC-0021 — INC-0021 · Tesouro Direto (CSV): o conector falhou de verdade nesta extração
- [media] INC-0022 — INC-0022 · B3 · COTAHIST: a fonte saiu do ar

## Decisões dos times no último dia
- 08:02 · Téo (engenheiro de plantão): INC-0021 · Tesouro Direto (CSV) (o conector falhou de verdade nesta extração, aberto ontem): `corrigir_conector` — falha real no conector: só resolve mexendo no código.
- 08:04 · Bia (líder de Extração): INC-0022 · B3 · COTAHIST (a fonte saiu do ar, aberto ontem): `aguardar` — sem alternativa; quedas assim costumam voltar em um ou dois dias.
- 09:02 · Caio (líder de Dashboards): Tesouro Prefixado (% a.a.) (1 dia(s) atrasado): `usar_ontem` — repito o último valor com aviso de defasagem.
- 09:04 · Caio (líder de Dashboards): Tesouro IPCA+ (% a.a. real) (1 dia(s) atrasado): `usar_ontem` — repito o último valor com aviso de defasagem.
- 10:12 · Rafael (CIO): Decidido: Ações (BOVA11) +5 p.p. (tendência de +3,3% em 20 pregões). Caixa fica em 25%.

## Últimos eventos
- 2026-11-27 · fundo · Rebalanceamento: giro R$ 17,8 mi, custo R$ 8.915
- 2026-11-26 · extracao · INC-0021: falha real em Tesouro Direto (CSV)
- 2026-11-26 · extracao · INC-0022: B3 · COTAHIST — a fonte saiu do ar
- 2026-11-26 · fundo · Rebalanceamento: giro R$ 14,9 mi, custo R$ 7.474
- 2026-11-25 · extracao · INC-0020 resolvido: Tesouro Direto (CSV) voltou após 2 dia(s) (corrigir_conector)
- 2026-11-23 · extracao · INC-0020: falha real em Tesouro Direto (CSV)
- 2026-11-23 · fundo · Rebalanceamento: giro R$ 17,2 mi, custo R$ 8.620
