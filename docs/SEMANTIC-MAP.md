# Mapa Semântico — `forma.agent.harness` v0.3.0

Este documento mapeia o **plano semântico** (`.fsl`): o que cada módulo governa, onde vivem as
teorias, leis e famílias de ferramentas, e quais invariantes um auditor deve conseguir localizar
no texto-fonte. Todos os números abaixo são recomputáveis a partir deste repositório
(`wc -l src/*.fsl`, contagem de `theory`, etc.).

## O modelo em uma frase

O agente é descrito como um **mundo semântico governado por teorias isoladas por domínio**, onde
sessões, turnos, menções reversíveis, referentes evolutivos, relações N-árias qualificadas,
documentos estruturados (`FDOC`, `FSheet`) e obras em corpus (`BookWork`) existem sob regimes de
cobertura (`TotalCoverage` / `BoundedCoverage`), com **toda autoridade de ação condicionada a
recibos atestáveis** — nada de `admit: true` oco; `0` símbolos `<open>` no IR selado.

## Os 9 módulos de produção (`src/`, `20.173` linhas, `784` relações)

| Módulo | Linhas | Relações | O que governa |
|---|---:|---:|---|
| [`world.fsl`](../src/world.fsl) | 2.568 | 213 (`7` `$consequence_only`, `203` `issuer_required`, `3` portadores puros) | Ontologia unificada: as **10 teorias**, as **13 famílias de `CapabilityTool`**, portadores fechados (`content`), reticulado **Belnap de 4 valores**, recibos contrafactuais e recibos locais `Attested*Complete` sob `BoundedCoverage`. Importa `std::world::{party, communication, dynamics, information, observation, normative, reference, security, time, classification}` e `std::forma::environment`. |
| [`transduction.fsl`](../src/transduction.fsl) | 1.837 | 89 `$consequence_only` | Membrana semântica bilateral (ingresso NL ⇄ egresso Resposta/Turno), identidade reversível em **2 saltos** (`Turn → Mention → ResolvesTo → Referent`, cadeia `TurnVerifiedAliasChain`), colisão homônima polarizada, barreira causal (`CausalSessionFenceReady`), guarda Belnap compartilhada com `cognition`, elegibilidade cumulativa de Fase B (`EgressAssimilationEligible`) bloqueada por subagentes abertos/`CancelledUncertain`. |
| [`context.fsl`](../src/context.fsl) | 2.883 | 32 `$consequence_only` | Curadoria determinística de contexto **sem RAG e sem replay**: contabilidade de completude do estágio estrutural, exigência de horizonte negativo completo antes de `naf`/`not exists`/`not`, elegibilidade `R2` por validade epistêmica, isolamento simétrico `AP07`/`AP10`, bloqueio de `UntrustedDirectivePattern`, preservação de `ActiveDimensionConflict` e vizinhança canônica `1..3` saltos com paridade multi-superfície (`SelectBoundedNeighborhood`). |
| [`cognition.fsl`](../src/cognition.fsl) | 1.647 | 47 `$consequence_only` | Regimes cognitivos escopados: simetria documental completa (`AgentPrivate`/`UserShared`/`ExplicitlyShared`, concessão, revogação, retratação) em `AuthorizeOriginSpanOpen`/`AuthorizeCorpusNavigation`, fechamento `fail-closed` de `SemanticRealm`, operadores `iWSP` blindados, `transform` vinculado a alvo+escopo, `SimulateCounterfactualWorld` isolado e a **Lei 2** via `AuthorizeBelnapEpistemicClosure`. |
| [`governance.fsl`](../src/governance.fsl) | 2.163 | 80 (`79` `$consequence_only`, `1` `issuer_required`) | Governança determinística: vínculo atômico `(turn, agent, principal)` em `EffectiveAgentToolScope` e em todas as regras `Autonomy*` (anti-escalonamento cruzado), **Lei 1** de pré-voo contrafactual obrigatório (`CounterfactualPreflight`), `AuthorizeToolExecution`, ação situada (`AuthorizeSituatedUiAction`, `CP11`/`CP12`), entrega de artefato protegido com scrub (`AuthorizeProtectedArtifactDelivery`, `CP01`/`CP02`), interoperabilidade documental sem perda (`AuthorizeLosslessDocumentInterop`, `FD-ARCH-03`) e guarda de fechamento de turno pai (`TurnHasUnsettledChildDelegation`). |
| [`skills.fsl`](../src/skills.fsl) | 960 | 33 `$consequence_only` | Triagem determinística de aprendizado e publicação de skills: `TurnEligibleForLearning`, invalidação reativa segura em 2 saltos, unicidade de `PublishedSkill`/`ExplicitSkillGrant`, e `AuthorizeSkillPublication` com **dupla Separação de Deveres (SoD)** + prova positiva de ordem temporal (`std::world::time::Before`) em janela móvel atômica `(turn, candidate)`. |
| [`investigation.fsl`](../src/investigation.fsl) | 4.666 | 176 `$consequence_only` | Quatro regimes investigativos soberanos: Engenharia Reversa `RE01–RE12` (acoplada a Belnap `RE06` e pré-voo `RE10`), P&D `RD01–RD12` (ordem causal `Before` protocolo→confirmação `RD02`, oráculo independente `RD08`, denominador preservado `RD09`), Variantes experimentais `IM01–IM11` (envelope `max_variants`/`max_rounds`, triplo SoD em `AuthorizeRdProductionIntegration`) e Deep Research citável `RS01–RS11` (reconciliação exata de `max_reads`/`remote_reads_done` via `aggregate COUNT`). |
| [`coordination.fsl`](../src/coordination.fsl) | 2.768 | 94 `$consequence_only` | Cooperação e delegação: Responsabilidades vs. Mandatos (`CO10`/`CO12` — deter responsabilidade jamais concede autoridade; `PROHIBITION_OVERRIDES`; persistência auditável pós-revogação), Subagentes `CO01–CO09` com reconciliação `CancelledUncertain`, Enxames `SW01–SW09` (proteção de reserva multi-parcela via `aggregate SUM`) e Automações agendadas (`AS04`, reconciliação `COUNT` de backlog não comprometido). |
| [`workflow.fsl`](../src/workflow.fsl) | 681 | 20 `$consequence_only` | Orquestração do turno: `ExecuteCognitiveTurn` com **11 estágios** cumulativamente encadeados (`preflight → ingress → seed_context → operation_gate → criterion_gate → … → phase_a_delivery → phase_b_egress → learning_triage`), unicidade de `ActiveTurnFocus`, propagação determinística de falha de pré-condição, `CoupledTwoPhaseEgress` (Fases A/B como barreira conjunta) e `ExecuteCounterfactualMutatingDispatch`. |

Módulo auxiliar de teste — [`fixtures/witnesses/src/witnesses.fsl`](../fixtures/witnesses/src/witnesses.fsl)
(`378` linhas, `forma_harness::witnesses` v0.2.0): testemunhas multi-documento simultâneas
(`3 FDOC`, `3 FSheet`, `3 BookWork`), ciclo de vida `adopt`/`retract`/`supersede`, `scenario`
contrafactual isolado e propagação paraconsistente Belnap `GNN`. É dependência apenas de testes
(`[test-dependencies]` no `forma.toml` raiz) — não integra o artefato selado de produção.

## As 10 teorias (isolamento por domínio)

Declaradas em [`src/world.fsl`](../src/world.fsl) e utilizadas como jurisdição pelas regras dos
demais módulos:

`HarnessWorldTheory` · `SkillPublicationTheory` · `ArtifactInteropTheory` ·
`ReInvestigationTheory` · `InvestigationTheory` · `RdProbeTheory` · `ResearchTheory` ·
`CoordinationTheory` · `SwarmTheory` · `AutomationTheory`

Uma aplicação só pode invocar relações da sua teoria; cruzamentos exigem recibos explícitos — o
mecanismo que impede vazamento de autoridade entre domínios.

## As 13 famílias de ferramentas (`CapabilityTool`, Emenda v0.3.0)

Enumeradas em [`src/world.fsl`](../src/world.fsl) e governadas por
`AuthorizeToolExecution`/`EffectiveAgentToolScope` em [`src/governance.fsl`](../src/governance.fsl):

`terminal` · `browser` · `desktop` · `filesystem` · `web` · `mcp` · `application` · `archive` ·
`data` · `document/spreadsheet` · `presentation` · `media` · `artifact`

## As duas leis da Emenda v0.2.1

- **Lei 1 — Pré-voo contrafactual obrigatório** (`CounterfactualPreflight`,
  [`src/governance.fsl`](../src/governance.fsl) + [`src/workflow.fsl`](../src/workflow.fsl)): toda
  despacho mutante exige recibo contrafactual (`SimulateCounterfactualWorld`) *antes* da execução;
  provado pelos casos `cf01..cf17` em
  [`tests/world_model_and_belnap_v021.test.toml`](../tests/world_model_and_belnap_v021.test.toml).
- **Lei 2 — Gatilho Epistêmico Belnap** (`AuthorizeBelnapEpistemicClosure`,
  [`src/cognition.fsl`](../src/cognition.fsl)): fechamento epistêmico sobre o reticulado de 4
  valores (`T`/`F`/`⊥`/`⊤`), com bloqueio de subagentes abertos/incertos na egresso; provado por
  `bn01..bn31`, incluindo a escala `64` afirmações × `32` chamadas mutantes sob `200k` gás.

## Regime de segurança transversal: `BoundedCoverage`

Todas as `784` relações foram seladas **seguras sob `BoundedCoverage`**: quando o horizonte de
fatos é incompleto, o sistema exige `AssertionNegativeHorizonComplete` antes de qualquer
inferência por negação (`naf`/`not`/`not exists`), e jamais trata ausência de evidência como
prova. É a invariante provada pela suíte adversarial
[`tests/bounded_coverage_naf_safety.test.toml`](../tests/bounded_coverage_naf_safety.test.toml)
(`25` casos). Para o auditor: procure `coverage`/`naf`/`horizon` nos módulos e verifique que toda
regra de negação está condicionada a um recibo de horizonte — não a conveniência.
