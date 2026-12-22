# Guia de Auditoria Externa — `forma.agent.harness` v0.3.0

Este guia permite a qualquer pessoa **auditar a aplicação semântica do Forma Agent** em três
fases progressivas: (1) sem nenhuma ferramenta além de `sha256sum`/`wc`/`grep`; (2) com o
compilador `formasl`; (3) por leitura dirigida dos invariantes. Todos os números esperados
abaixo foram **recomputados nesta árvore** no momento da extração.

---

## Fase 1 — Auditoria estática (reprodutível hoje, sem toolchain)

### 1.1 Autenticidade da extração

```bash
sha256sum src/world.fsl plans/local.fsp forma.lock   # e demais 30 arquivos
```

Compare com a tabela completa de [`PROVENANCE.md`](PROVENANCE.md). A tabela foi gerada a partir
desta árvore e cada arquivo foi verificado **byte-idêntico** ao blob correspondente no commit de
origem `3a5bded53c91b1eb8986cc19a7479001335c105e` (repo privado `guilhermeleste/forma-agent`,
branch `feat/forma-agent-harness-fsl`, tree `c632d77952ef9c7370da4046f852a4fa9f3b7d4f`).

### 1.2 Identidade do pacote

| Verificação | Comando | Resultado esperado |
|---|---|---|
| Roots declaradas = 9 módulos reais | `grep -A10 'roots = ' forma.toml` + `ls src/` | os 9 módulos `forma_harness::{world, transduction, context, cognition, governance, skills, investigation, coordination, workflow}` |
| Testemunhas fora da produção | `grep 'test-dependencies' forma.toml` | `witnesses` declarado **somente** como `[test-dependencies]` e workspace member |
| Versões seladas | `grep -E 'reference|version' forma.lock` | `forma.agent.harness 0.3.0` + `forma.agent.harness.witnesses 0.2.0` |
| Base semântica do lock | `grep semantic-basis forma.lock` | `f5caea8468abd391f2a6736d8c639b30d1f908a2` |
| Ledger de fontes (insumo do selo) | `sha256sum .forma/source-ledger.json` | `63a24642407a5de04e6d73bc728e006216cda4ca3b784d72d528e759b0ded55c` — sem este arquivo, `package seal` digere outro valor (ver Fase 2) |
| Provider da stdlib | `grep stdlib-provider forma.lock` | `sha256:7c086881d332d57a94136af6c326b1383189d6531c38d700740e78f2ca24e4cc` |

### 1.3 Contagens estruturais

```bash
wc -l src/*.fsl | tail -1                          # 20173
wc -l fixtures/witnesses/src/witnesses.fsl         # 378
wc -l plans/*.fsp | tail -1                        # 1099   (3 perfis positivos)
wc -l plans/negative/*.fsp | tail -1               # 94     (6 falseadores)
grep -h '^\[\[case\]\]' tests/*.toml | wc -l       # 403    (394 semânticos + 9 de realização)
grep -h '^\[\[case.fact\]\]' tests/*.toml | wc -l  # 9052   (fatos injetados nos casos)
```

Por suíte: `55` (harness_decisions) · `25` (bounded_coverage_naf_safety) · `46`
(cognition_and_corpus) · `9` (realization) · `49` (world_model_and_belnap_v021) · `124`
(investigation_re_rd_research_v030) · `95` (coordination_coop_swarm_tools_v030).

### 1.4 Contagens de relações e marcadores de regime

```bash
grep -c 'consequence_only' src/*.fsl    # 47·33·94·80·176·34·90·20·7 (marcadores; o total
                                        # contratuaiselado é 577 relações $consequence_only)
grep -c 'issuer_required' src/*.fsl     # world 203 + governance 1 = 204 / 204
grep -c 'specializes CapabilityTool' src/world.fsl   # 13  (as 13 famílias de efetores)
grep -cE '^\s+theory ' src/world.fsl    # 10  (teorias isoladas por domínio)
```

### 1.5 Buscas de padrões proibidos (as mais importantes)

```bash
grep -rn 'admit: true' src/ plans/
```
**Esperado:** exatamente `2` ocorrências, **ambas dentro de comentários de documento** que
afirmam `zero admit: true ocos` (coordination.fsl:5, investigation.fsl:4). Nenhuma regra real
concede permissão vazia — toda `application` é condicionada a recibos `Attested*Complete`.

```bash
grep -rn '<open>' src/
```
**Esperado:** `0` ocorrências (fechamento de portadores; nenhum símbolo em aberto no sujeito).

```bash
grep -rn 'diagnostic-codes' tests/realization.test.toml
```
**Esperado:** os 6 códigos tipados `REALIZATION_WEAKENED_REQUIREMENT`,
`REALIZATION_GROUP_CREATES_COUPLING`, `REALIZATION_GROUP_MEMBER_UNBOUND`,
`REALIZATION_GROUP_VACUOUS_SINGLETON`, `REALIZATION_REVISION_MISMATCH`,
`UNKNOWN_REALIZATION_TARGET` — um para cada `.fsp` negativo, provando rejeição por **código
exato**, não por "qualquer erro".

### 1.6 Coerência `.fsp` ⇄ `.fsl` (auditável à mão)

- Todo alvo `capability|app|stage` em `plans/{models,local,distributed}.fsp` deve existir em
  `src/*.fsl`: por exemplo `grep -n 'AuxiliaryMembraneSlot' src/world.fsl`,
  `grep -n 'composition ExecuteCognitiveTurn' src/workflow.fsl`.
- `local.fsp` e `distributed.fsp` ligam **os mesmos 62 alvos** (`18 capabilities + 31 apps +
  13 stages`) — o perfil distribuído não remove nem relaxa nenhum `require` do perfil local
  (compare os blocos `require`/`bind`: 94 pares local, 105 pares distribuído).
- Os grupos `LocalSessionCausalBarrierGroup` / `DistributedSessionCausalBarrierGroup` têm
  exatamente `2` members cada (`couple { phase_a_delivery, phase_b_egress }`), espelhando
  `CoupledTwoPhaseEgress` em `workflow.fsl`.

---

## Fase 2 — Verificação mecânica (com o compilador `formasl >= a2361945c`)

Executar na raiz deste repositório. Resultados esperados (a bateria que selou v0.3.0):

```bash
formasl check --package --locked     # 10 módulos elaborados dual (produção + referência): PASS
formasl test --locked                # 403/403 casos (394 semânticos + 9 realização): PASS
formasl package seal --locked        # selagem de src/*.fsl
formasl package verify target/forma/releases/sha256:ecc4b2a9e61d3af850413d1b4fd6af2e2688fa5d5afaa9a27cedef56bcb750a1
                                     # o digest publicado DEVE coincidir byte a byte
formasl realize --locked --for plans/models.fsp      # status: bound (4 alvos)
formasl realize --locked --for plans/local.fsp       # status: bound (62 alvos)
formasl realize --locked --for plans/distributed.fsp # status: bound (62 alvos)
```

**Reexecução pelo mantenedor (22-12-2026, nesta árvore publicada):** com um binário `formasl`
construído do checkout limpo de `FormaSL@a2361945c…` (o commit pinado), toda a bateria acima foi
executada sobre este repositório e **reproduziu integralmente**: `20/20 ACCEPTED`, `403/403 pass`,
selo `sha256:ecc4b2a9…` idêntico ao registrado na campanha, `verified`, e `3/3` perfis `BOUND`
(evidência, incluindo SHA-256 do binário e a ressalva de toolchain, em
[`PROVENANCE.md`](PROVENANCE.md) §“Reexecução registrada”).

**Duas pegadinhas de auditoria descobertas na reexecução:** (i) o selo **incorpora as referências
de fonte do `.forma/source-ledger.json`** — sem esse arquivo a selagem digere
`sha256:ff85f485…` em vez de `ecc4b2a9…`; por isso o ledger faz parte desta publicação. (ii)
binários FormaSL **posteriores** ao pin (p.ex. `027098538`, 08/12/2026) rejeitam a resolução de
publicação deste sujeito (`PUBLICATION_RESOLUTION_FAILURE` no caso
`cognition_and_corpus::c1d`): o piso `>= a2361945c` é uma restrição real e o selo só é reproduzido
com toolchains da janela compatível.

**Acesso à toolchain:** o repositório `FormaSL` ainda é privado; até sua publicação, a Fase 2
requer binário ou acesso fornecido pelo mantenedor. A Fase 1 foi desenhada para ser
**auto-suficiente hoje**: se todas as contagens e buscas acima baterem, este repositório contém
exatamente o pacote que alega conter.

---

## Fase 3 — Checklist de invariantes (leitura dirigida)

| # | Invariante alegada | Onde ler | Onde é provada (casos) |
|---|---|---|---|
| 1 | Vínculo atômico `(turn, agent, principal)` em toda autoridade, sem escalonamento cruzado | `governance.fsl` (`EffectiveAgentToolScope`, regras `Autonomy*`) | `harness_decisions` D1–D5; `coordination` `ui01..ui04` |
| 2 | **Lei 1**: todo despacho mutante exige pré-voo contrafactual | `governance.fsl`/`workflow.fsl` (`CounterfactualPreflight`) | `world_model_and_belnap_v021` `cf01..cf17` |
| 3 | **Lei 2**: fechamento epistêmico Belnap 4-valor | `cognition.fsl` (`AuthorizeBelnapEpistemicClosure`) | `world_model_and_belnap_v021` `bn01..bn31` (escala `64×32` sob `200k` gás) |
| 4 | Negração (`naf`/`not`/`not exists`) só com horizonte negativo completo | `context.fsl` (`AssertionNegativeHorizonComplete`) | `bounded_coverage_naf_safety` (25 casos) |
| 5 | Identidade reversível em 2 saltos (`Turn→Mention→Referent`) | `transduction.fsl` (`TurnVerifiedAliasChain`) | `harness_decisions`, `cognition_and_corpus` |
| 6 | Barreira causal de sessão; Fase B bloqueada por subagente aberto/`CancelledUncertain` | `transduction.fsl`, `coordination.fsl`, `workflow.fsl` | `coordination` `del01..del48`; planos + falseadores 3–4 |
| 7 | Skill publication: SoD duplo + janela atômica `(turn, candidate)` + prova `Before` | `skills.fsl` (`AuthorizeSkillPublication`) | `harness_decisions` `s9`/`s10` (escala linear 20 verificações) |
| 8 | Mandato ≠ responsabilidade; revogação preserva auditoria | `coordination.fsl` (`CO10`/`CO12`, `VerifyResponsibilityPersistsAfterRevocation`) | `coordination` `co01..co04` |
| 9 | Simetria documental completa (FDOC/FSheet/BookWork) sem vazamento entre agentes sob mesmo principal | `cognition.fsl`, `witnesses.fsl` | `cognition_and_corpus` (46 casos, multi-doc simultâneo) |
| 10 | Regimes investigativos: RE `RE01–RE12`, RD `RD01–RD12`, Variantes `IM01–IM11`, Research `RS01–RS11` | `investigation.fsl` | `investigation_re_rd_research_v030` (124 casos) |
| 11 | Workflow de turno com 11 estágios encadeados cumulativamente | `workflow.fsl` (`ExecuteCognitiveTurn`: `preflight, ingress, seed_context, conflict_scan, skill_selection, operation_gate, belnap_gate, criterion_gate, phase_a_delivery, phase_b_egress, learning_triage`) | `harness_decisions` (escada D1) |
| 12 | Realização subordinada: `.fsp` não cria/enfraquece/desvia semântica | `plans/negative/*.fsp` | `realization` `r04..r09` (códigos exatos) |

---

## O que este repositório **não** prova sozinho

- **Correspondência código⇄semântica**: o host Rust que executa este sujeito vive no repositório
  privado (`crates/forma-agent-host`); este pacote é o *sujeito normativo*, não a implementação.
- **Comportamento dos motores Forma** (`forma-kv`, `forma-continuum`, `mrs-terminal`, …) aos quais
  os planos `.fsp` vinculam alvos: esses bindings apontam para contratos de plataforma citados em
  `plans/local.fsp`/`distributed.fsp`, auditáveis apenas no repositório da plataforma.
- **Documentos normativos de origem**: o contrato `FA-HARNESS-0.2`, a arquitetura
  `forma-agent-harness-v0.2.md` e o registro `DEC-01..DEC-18` permanecem no repo privado; este
  repositório publica a **estrutura semântica resultante**, não o processo decisório.
- **Alegações de runtime/desempenho além do corpus**: tudo que não esteja declaradamente coberto
  pelos 403 casos é contexto, não verificação.

Se uma alegada garantia do agente não aparecer (a) num módulo `src/*.fsl`, (b) num caso `tests/`
ou (c) num alvo `plans/*.fsp`, ela **não faz parte deste pacote auditável** — reporte como
gap.
