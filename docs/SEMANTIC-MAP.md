# Mapa Semântico — `forma.agent.harness` v0.3.0

## English

**Semantic Map — `forma.agent.harness` v0.3.0**

This document maps the **semantic plan** (`.fsl`): what each module governs, where theories,
laws and tool families live, and which invariants an auditor should be able to locate in the
source text. All numbers below are recomputable from this repository (`wc -l src/*.fsl`,
`theory` count, etc.).

## The model in one sentence

The agent is described as a **semantic world governed by theories isolated by domain**, where
sessions, turns, reversible mentions, evolving referents, qualified N-ary relations, structured
documents (`FDOC`, `FSheet`) and works in corpora (`BookWork`) exist under coverage regimes
(`TotalCoverage` / `BoundedCoverage`), with **all action authority conditioned on attested
receipts** — no hollow `admit: true`; `0` `<open>` symbols in the sealed IR.

## The 9 production modules (`src/`, `20.173` lines, `784` relations)

| Module | Lines | Relations | What it governs |
|---|---:|---:|---|
| [`world.fsl`](../src/world.fsl) | 2.568 | 213 (`7` `$consequence_only`, `203` `issuer_required`, `3` pure bearers) | Unified ontology: the **10 theories**, the **13 `CapabilityTool` families**, closed bearers (`content`), **4-valued Belnap lattice**, counterfactual receipts and local `Attested*Complete` receipts under `BoundedCoverage`. Imports `std::world::{party, communication, dynamics, information, observation, normative, reference, security, time, classification}` and `std::forma::environment`. |
| [`transduction.fsl`](../src/transduction.fsl) | 1.837 | 89 `$consequence_only` | Bilateral semantic membrane (NL ingress ⇄ Response/Turn egress), reversible identity in **2 hops** (`Turn → Mention → ResolvesTo → Referent`, `TurnVerifiedAliasChain` chain), polarized homonym collision, causal barrier (`CausalSessionFenceReady`), Belnap guard shared with `cognition`, cumulative Phase-B eligibility (`EgressAssimilationEligible`) blocked by open/`CancelledUncertain` subagents. |
| [`context.fsl`](../src/context.fsl) | 2.883 | 32 `$consequence_only` | Deterministic context curation **without RAG and without replay**: completeness accounting of the structural stage, requirement of a complete negative horizon before `naf`/`not exists`/`not`, `R2` eligibility by epistemic validity, symmetric isolation `AP07`/`AP10`, blocking of `UntrustedDirectivePattern`, preservation of `ActiveDimensionConflict` and canonical `1..3`-hop neighborhood with multi-surface parity (`SelectBoundedNeighborhood`). |
| [`cognition.fsl`](../src/cognition.fsl) | 1.647 | 47 `$consequence_only` | Scoped cognitive regimes: full document symmetry (`AgentPrivate`/`UserShared`/`ExplicitlyShared`, granting, revocation, retraction) in `AuthorizeOriginSpanOpen`/`AuthorizeCorpusNavigation`, `fail-closed` closure of `SemanticRealm`, hardened `iWSP` operators, `transform` bound to target+scope, isolated `SimulateCounterfactualWorld` and **Law 2** via `AuthorizeBelnapEpistemicClosure`. |
| [`governance.fsl`](../src/governance.fsl) | 2.163 | 80 (`79` `$consequence_only`, `1` `issuer_required`) | Deterministic governance: atomic `(turn, agent, principal)` binding in `EffectiveAgentToolScope` and in all `Autonomy*` rules (anti cross-escalation), **Law 1** of mandatory counterfactual preflight (`CounterfactualPreflight`), `AuthorizeToolExecution`, situated action (`AuthorizeSituatedUiAction`, `CP11`/`CP12`), protected artifact delivery with scrub (`AuthorizeProtectedArtifactDelivery`, `CP01`/`CP02`), lossless document interoperability (`AuthorizeLosslessDocumentInterop`, `FD-ARCH-03`) and parent-turn closure guard (`TurnHasUnsettledChildDelegation`). |
| [`skills.fsl`](../src/skills.fsl) | 960 | 33 `$consequence_only` | Deterministic triage of skill learning and publication: `TurnEligibleForLearning`, safe reactive invalidation in 2 hops, uniqueness of `PublishedSkill`/`ExplicitSkillGrant`, and `AuthorizeSkillPublication` with **dual Separation of Duties (SoD)** + positive proof of temporal order (`std::world::time::Before`) in an atomic rolling `(turn, candidate)` window. |
| [`investigation.fsl`](../src/investigation.fsl) | 4.666 | 176 `$consequence_only` | Four sovereign investigative regimes: Reverse Engineering `RE01–RE12` (coupled to Belnap `RE06` and preflight `RE10`), R&D `RD01–RD12` (causal `Before` order protocol→confirmation `RD02`, independent oracle `RD08`, preserved denominator `RD09`), experimental Variants `IM01–IM11` (envelope `max_variants`/`max_rounds`, triple SoD in `AuthorizeRdProductionIntegration`) and citable Deep Research `RS01–RS11` (exact reconciliation of `max_reads`/`remote_reads_done` via `aggregate COUNT`). |
| [`coordination.fsl`](../src/coordination.fsl) | 2.768 | 94 `$consequence_only` | Cooperation and delegation: Responsibilities vs. Mandates (`CO10`/`CO12` — holding a responsibility never grants authority; `PROHIBITION_OVERRIDES`; auditable post-revocation persistence), Subagents `CO01–CO09` with `CancelledUncertain` reconciliation, Swarms `SW01–SW09` (multi-parcel reservation protection via `aggregate SUM`) and Scheduled Automations (`AS04`, `COUNT` reconciliation of uncommitted backlog). |
| [`workflow.fsl`](../src/workflow.fsl) | 681 | 20 `$consequence_only` | Turn orchestration: `ExecuteCognitiveTurn` with **11 stages** cumulatively chained (`preflight → ingress → seed_context → operation_gate → criterion_gate → … → phase_a_delivery → phase_b_egress → learning_triage`), uniqueness of `ActiveTurnFocus`, deterministic propagation of precondition failure, `CoupledTwoPhaseEgress` (Phases A/B as a joint barrier) and `ExecuteCounterfactualMutatingDispatch`. |

Test-only auxiliary module — [`fixtures/witnesses/src/witnesses.fsl`](../fixtures/witnesses/src/witnesses.fsl)
(`378` lines, `forma_harness::witnesses` v0.2.0): simultaneous multi-document witnesses
(`3 FDOC`, `3 FSheet`, `3 BookWork`), `adopt`/`retract`/`supersede` lifecycle, isolated
counterfactual `scenario` and paraconsistent Belnap `GNN` propagation. It is a test-only
dependency (`[test-dependencies]` in the root `forma.toml`) — it does not enter the sealed
production artifact.

## The 10 theories (isolation by domain)

Declared in [`src/world.fsl`](../src/world.fsl) and used as jurisdiction by the rules of the
other modules:

`HarnessWorldTheory` · `SkillPublicationTheory` · `ArtifactInteropTheory` ·
`ReInvestigationTheory` · `InvestigationTheory` · `RdProbeTheory` · `ResearchTheory` ·
`CoordinationTheory` · `SwarmTheory` · `AutomationTheory`

An application may only invoke relations of its own theory; crossings require explicit
receipts — the mechanism that prevents authority leakage between domains.

## The 13 tool families (`CapabilityTool`, Amendment v0.3.0)

Enumerated in [`src/world.fsl`](../src/world.fsl) and governed by
`AuthorizeToolExecution`/`EffectiveAgentToolScope` in [`src/governance.fsl`](../src/governance.fsl):

`terminal` · `browser` · `desktop` · `filesystem` · `web` · `mcp` · `application` · `archive` ·
`data` · `document/spreadsheet` · `presentation` · `media` · `artifact`

## The two laws of Amendment v0.2.1

- **Law 1 — Mandatory counterfactual preflight** (`CounterfactualPreflight`,
  [`src/governance.fsl`](../src/governance.fsl) + [`src/workflow.fsl`](../src/workflow.fsl)): every
  mutating dispatch requires a counterfactual receipt (`SimulateCounterfactualWorld`) *before*
  execution; proven by cases `cf01..cf17` in
  [`tests/world_model_and_belnap_v021.test.toml`](../tests/world_model_and_belnap_v021.test.toml).
- **Law 2 — Belnap Epistemic Trigger** (`AuthorizeBelnapEpistemicClosure`,
  [`src/cognition.fsl`](../src/cognition.fsl)): epistemic closure over the 4-valued lattice
  (`T`/`F`/`⊥`/`⊤`), with blocking of open/uncertain subagents at egress; proven by
  `bn01..bn31`, including the scale `64` assertions × `32` mutating calls under `200k` gas.

## Cross-cutting security regime: `BoundedCoverage`

All `784` relations were sealed **safe under `BoundedCoverage`**: when the fact horizon is
incomplete, the system requires `AssertionNegativeHorizonComplete` before any inference by
negation (`naf`/`not`/`not exists`), and never treats absence of evidence as proof. It is the
invariant proven by the adversarial suite
[`tests/bounded_coverage_naf_safety.test.toml`](../tests/bounded_coverage_naf_safety.test.toml)
(`25` cases). For the auditor: look for `coverage`/`naf`/`horizon` in the modules and verify
that every negation rule is conditioned on a horizon receipt — not on convenience.

---

## Português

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
