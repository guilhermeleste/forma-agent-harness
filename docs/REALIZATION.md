# Planos de Realização — `.fsp` (contrato `FA-HARNESS-0.2` §1.4)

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
