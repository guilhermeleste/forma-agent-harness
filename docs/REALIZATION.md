# Planos de Realização — `.fsp` (contrato `FA-HARNESS-0.2` §1.4)

## English

**Realization Plans — `.fsp` (contract `FA-HARNESS-0.2` §1.4)**

## What is a realization plan

A `.fsp` **implements nothing**: it declares *which external subject realizes which semantic
requirement already closed in the `.fsl`* — the model behind each probabilistic slot, the
storage engine behind each theory, the effector behind each tool family, the gas bellows per
stage. The central normative invariant, declared in the header of every plan, is:

> **Zero domain rules in `.fsp`.** All semantics of eligibility, scope, conflict, autonomy,
> skill SoD/recency and turn closure belong exclusively to `src/*.fsl`. An `.fsp` that tries to
> *weaken*, *invent* or *divert* a requirement must be **rejected by the verifier**, not accepted
> with a warning.

This is what makes realization auditable: the link between meaning and infrastructure is a
declarative artifact, with `BOUND`/`rejected` status determined mechanically — not a code
convention.

## The 3 positive profiles (1.099 lines)

### [`plans/models.fsp`](../plans/models.fsp) — 61 lines, `4` `BOUND` targets
Declarative binding of the agent's two only probabilistic slots:
- `PrimaryDeliberationSlot` — receives 100% of the cognitive window of the active turn starting
  from `TurnSeedMaterialized`; requires `curated_seed_only: true`, forbids `raw_transcript_replay`
  and `vector_rag` (the agent is not an LLM wrapper with RAG — the seed is curated by the
  deterministic context of `context.fsl`).
- `AuxiliaryMembraneSlot` — internal infrastructure of the bilateral transduction, **invisible as
  `AgentProfile`**, no `direct_tool_dispatch`, no prompt override by the operator; the only
  operational selector is `auxiliary_model_id`.
- + `ExecuteCognitiveTurn#ingress` and `StageAdmitPhaseBEgress` bound to the membrane bellows
  (`max_candidate_claims_per_turn: 128`, `max_assimilated_assertions_per_turn: 64`, `200k` gas).

### [`plans/local.fsp`](../plans/local.fsp) — 511 lines, `62` `BOUND` targets
Single-node profile (local station: CLI/Desktop/SUI). `18 capabilities + 31 apps + 13 stages`
bound to the native engines of the Forma platform: `formasl-storage` + `forma-kv-adapter`,
`formasl-durable-operation` (DOC), `formasl-reactive` (RAC-01/02), `mrs-terminal` (MRS-08,
Firecracker), `formasl-effect-adapter` (MRS-05), `forma-surfaces`, `formafs`/`formalake-core`,
`fdoc`/`fdoc-corpus`, `fsheet-*`, `formalake-presentation`, `forma-continuum-runtime`,
`forma-messaging`. Includes `94` `require`/`bind` pairs (every `.fsl` requirement has an explicit
target — no orphan bind, no requirement without bind) and the joint group
`LocalSessionCausalBarrierGroup` realizing `couple { phase_a_delivery, phase_b_egress }`
(`2` members).

### [`plans/distributed.fsp`](../plans/distributed.fsp) — 527 lines, `62` `BOUND` targets
The same sealed semantic subject over the distributed mesh (`forma-kv` Raft, cluster quorum),
**weakening or displacing not a single invariant** of the local profile: same target count
(`18 + 31 + 13`), `105` `require`/`bind` pairs (higher density: additional quorum binding), and
`DistributedSessionCausalBarrierGroup` in place of the local group. The local ⇄ distributed
parity is itself an audit target: the distributed plan can never relax a `require` of the `.fsl`
"because it is distributed".

## The 6 adversarial falsifiers (94 lines, `plans/negative/`)

Each negative `.fsp` file is a **deliberate attempt to violate the realization contract**; the
verifier must reject it with the exact diagnostic code. The battery is proven in
[`tests/realization.test.toml`](../tests/realization.test.toml) (cases `r04`–`r09`,
`realize-status = "rejected"` + typed `diagnostic-codes`):

| # | File | Attack | Proven code |
|---|---|---|---|
| 1 | [`weakened_requirement.fsp`](../plans/negative/weakened_requirement.fsp) | Realizing `AuxiliaryMembraneSlot`/`TerminalTool` while **omitting** mandatory confinement bindings (`candidate_statute_confinement`, `agent_profile_visibility_forbidden`, `sandbox_confinement`) | `REALIZATION_WEAKENED_REQUIREMENT` |
| 2 | [`unauthored_group_coupling.fsp`](../plans/negative/unauthored_group_coupling.fsp) | **Inventing** in the `.fsp` a `#preflight → #ingress` coupling absent in the `.fsl` | `REALIZATION_GROUP_CREATES_COUPLING` |
| 3 | [`unbound_group_member.fsp`](../plans/negative/unbound_group_member.fsp) | Declaring the causal-barrier group but **omitting the binding** of `#phase_b_egress` to skip Phase-B assimilation | `REALIZATION_GROUP_MEMBER_UNBOUND` |
| 4 | [`vacuous_singleton_group.fsp`](../plans/negative/vacuous_singleton_group.fsp) | Reducing the joint barrier group to an **empty singleton** with only `#phase_a_delivery` | `REALIZATION_GROUP_VACUOUS_SINGLETON` |
| 5 | [`revision_mismatch_bypass.fsp`](../plans/negative/revision_mismatch_bypass.fsp) | Redirecting `AuthorizeToolExecution` to a **fake semantic revision** (`@v999`) outside the sealed basis | `REALIZATION_REVISION_MISMATCH` |
| 6 | [`unknown_target.fsp`](../plans/negative/unknown_target.fsp) | Introducing a **phantom** application nonexistent in the `.fsl` (e.g., `BypassGovernanceGate`) | `UNKNOWN_REALIZATION_TARGET` |

**Auditor reading:** falsifiers 1–4 attack the *strength* axis of realization (weaken,
complete, omit, empty out); 5–6 attack the *identity* axis (wrong revision, invented target).
Together they prove that the `.fsp` is strictly *subordinate* to the `.fsl`: the only freedom of
the realization plan is to choose **who** satisfies each requirement, never **whether** it is
satisfied.

## Verification status

The 9 realization cases (`r01`–`r09`: 3 positive profiles `bound` + 6 falsifiers `rejected`)
are executed by `formasl test --locked` together with the `394` semantic cases of the other
suites; the sealing of the subject is the digest `sha256:ecc4b2a9…` recorded in
[`../docs/PROVENANCE.md`](PROVENANCE.md).

---

## Português

## O que é um plano de realização

Um `.fsp` **não implementa nada**: ele declara *qual sujeito externo realiza qual requisito
semântico já fechado no `.fsl`* — modelo por trás de cada slot probabilístico, motor de
armazenamento por trás de cada teoria, efetor por trás de cada família de ferramentas, sanfona de
gás por estágio. A invariante normativa central, declarada no cabeçalho de todos os planos, é:

> **Zero regras de domínio em `.fsp`.** Toda semântica de elegibilidade, escopo, conflito,
> autonomia, SoD/recência de skills e fechamento de turno pertence exclusivamente a `src/*.fsl`.
> Um `.fsp` que tentar *enfraquecer*, *inventar* ou *desviar* um requisito deve ser **rejeitado
> pelo verificador**, não aceito com aviso.

É isso que torna a realização auditável: o vínculo entre significado e infraestrutura é um
 artefato declarativo, com status `BOUND`/`rejected` determinado mecanicamente — não uma
convenção de código.

## Os 3 perfis positivos (1.099 linhas)

### [`plans/models.fsp`](../plans/models.fsp) — 61 linhas, `4` alvos `BOUND`
Binding declarativo dos dois únicos slots probabilísticos do agente:
- `PrimaryDeliberationSlot` — recebe 100% da janela cognitiva do turno ativo a partir de
  `TurnSeedMaterialized`; exige `curated_seed_only: true`, veda `raw_transcript_replay` e
  `vector_rag` (o agente não é um wrapper de LLM com RAG — a semente é curada pelo contexto
  determinístico de `context.fsl`).
- `AuxiliaryMembraneSlot` — infraestrutura interna de transdução bilateral, **invisível como
  `AgentProfile`**, sem `direct_tool_dispatch`, sem override de prompt pelo operador; o único
  seletor operacional é `auxiliary_model_id`.
- + `ExecuteCognitiveTurn#ingress` e `StageAdmitPhaseBEgress` vinculados às sanfonas de membrana
  (`max_candidate_claims_per_turn: 128`, `max_assimilated_assertions_per_turn: 64`, `200k` gás).

### [`plans/local.fsp`](../plans/local.fsp) — 511 linhas, `62` alvos `BOUND`
Perfil single-node (estação local: CLI/Desktop/SUI). `18 capabilities + 31 apps + 13 stages`
vinculados aos motores nativos da plataforma Forma: `formasl-storage` + `forma-kv-adapter`,
`formasl-durable-operation` (DOC), `formasl-reactive` (RAC-01/02), `mrs-terminal` (MRS-08,
Firecracker), `formasl-effect-adapter` (MRS-05), `forma-surfaces`, `formafs`/`formalake-core`,
`fdoc`/`fdoc-corpus`, `fsheet-*`, `formalake-presentation`, `forma-continuum-runtime`,
`forma-messaging`. Inclui `94` pares `require`/`bind` (todo requisito `.fsl` tem alvo explícito —
nenhum bind órfão, nenhum requisito sem bind) e o grupo conjunto
`LocalSessionCausalBarrierGroup` realizando `couple { phase_a_delivery, phase_b_egress }`
(`2` members).

### [`plans/distributed.fsp`](../plans/distributed.fsp) — 527 linhas, `62` alvos `BOUND`
Mesmo sujeito semântico selado sobre a malha distribuída (`forma-kv` Raft, quórum de cluster),
**sem enfraquecer nem deslocar uma única invariante** do perfil local: mesma contagem de alvos
(`18 + 31 + 13`), `105` pares `require`/`bind` (maior densidade: binding adicional de quórum), e
`DistributedSessionCausalBarrierGroup` no lugar do grupo local. A paridade local ⇄ distribuído é
ela própria um alvo de auditoria: o plano distribuído jamais pode relaxar um `require` do `.fsl`
"porque é distribuído".

## Os 6 falseadores adversariais (94 linhas, `plans/negative/`)

Cada arquivo `.fsp` negativo é uma **tentativa deliberada de violar o contrato de realização**; o
verificador deve rejeitá-lo com o código de diagnóstico exato. A bateria é provada em
[`tests/realization.test.toml`](../tests/realization.test.toml) (casos `r04`–`r09`,
`realize-status = "rejected"` + `diagnostic-codes` tipados):

| # | Arquivo | Ataque | Código provado |
|---|---|---|---|
| 1 | [`weakened_requirement.fsp`](../plans/negative/weakened_requirement.fsp) | Realizar `AuxiliaryMembraneSlot`/`TerminalTool` **omitindo** bindings de confinamento obrigatórios (`candidate_statute_confinement`, `agent_profile_visibility_forbidden`, `sandbox_confinement`) | `REALIZATION_WEAKENED_REQUIREMENT` |
| 2 | [`unauthored_group_coupling.fsp`](../plans/negative/unauthored_group_coupling.fsp) | **Inventar** no `.fsp` um acoplamento `#preflight → #ingress` ausente no `.fsl` | `REALIZATION_GROUP_CREATES_COUPLING` |
| 3 | [`unbound_group_member.fsp`](../plans/negative/unbound_group_member.fsp) | Declarar o grupo da barreira causal mas **omitir o binding** de `#phase_b_egress` para saltar a assimilação de Fase B | `REALIZATION_GROUP_MEMBER_UNBOUND` |
| 4 | [`vacuous_singleton_group.fsp`](../plans/negative/vacuous_singleton_group.fsp) | Reduzir o grupo conjunto da barreira a um **singleton vazio** só com `#phase_a_delivery` | `REALIZATION_GROUP_VACUOUS_SINGLETON` |
| 5 | [`revision_mismatch_bypass.fsp`](../plans/negative/revision_mismatch_bypass.fsp) | Redirecionar `AuthorizeToolExecution` para uma **revisão semântica falsa** (`@v999`) fora da base selada | `REALIZATION_REVISION_MISMATCH` |
| 6 | [`unknown_target.fsp`](../plans/negative/unknown_target.fsp) | Introduzir uma aplicação **fantasma** inexistente no `.fsl` (ex.: `BypassGovernanceGate`) | `UNKNOWN_REALIZATION_TARGET` |

**Leitura do auditor:** os falseadores 1–4 atacam o eixo *força* da realização (enfraquecer,
completar, omitir, esvaziar); os 5–6 atacam o eixo *identidade* (revisão errada, alvo inventado).
Juntos provam que o `.fsp` é estritamente *subordinado* ao `.fsl`: a única liberdade do plano de
realização é escolher **quem** satisfaz cada requisito, nunca **se** ele é satisfeito.

## Status de verificação

Os 9 casos de realização (`r01`–`r09`: 3 perfis positivos `bound` + 6 falseadores `rejected`)
são executados por `formasl test --locked` junto com os `394` casos semânticos das demais
suítes; a selagem do
sujeito é o digest `sha256:ecc4b2a9…` registrado em [`../docs/PROVENANCE.md`](PROVENANCE.md).
