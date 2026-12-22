# Proveniência da Extração

## English

**Provenance of the Extraction**

## Origin

| Field | Value |
|---|---|
| Source repository | `guilhermeleste/forma-agent` (private) |
| Branch | `feat/forma-agent-harness-fsl` |
| Commit (branch HEAD) | `3a5bded53c91b1eb8986cc19a7479001335c105e` |
| Origin tree | `apps/forma-agent-harness` → `git tree c632d77952ef9c7370da4046f852a4fa9f3b7d4f` |
| Package | `forma.agent.harness` v0.3.0 (+ `forma.agent.harness.witnesses` v0.2.0) |
| Sealed subject | `sha256:ecc4b2a9e61d3af850413d1b4fd6af2e2688fa5d5afaa9a27cedef56bcb750a1` |
| Semantic basis (`forma.lock`) | `f5caea8468abd391f2a6736d8c639b30d1f908a2` (FormaSL) |
| Manifest digest (`forma.lock`) | `sha256:d404a05cadfb7b83af97ce6ca799613f6f18ad229d7686f0ad6a1afe873ffbe8` |
| Resolution digest (`forma.lock`) | `sha256:61f69068e5e37c66e52cb571a20b22ad4120062df8fd8e2b06a630db441a299d` |
| Stdlib provider digest (`forma.lock`) | `sha256:7c086881d332d57a94136af6c326b1383189d6531c38d700740e78f2ca24e4cc` |
| Minimum toolchain | `formasl >= a2361945c` |
| Extraction date/time (UTC) | 2026-12-22 (see the initial commit of this repo) |

## Extraction method

1. `git archive feat/forma-agent-harness-fsl apps/forma-agent-harness` — export of the blobs of
   the commit above, without working-tree checkout.
2. **Scope filter** (publication of the semantic structure + sealing inputs only): excluded only
   the development `README.md` (replaced by this repository's documentation, whose claims were
   recomputed file by file). **Included**, deliberately, `.forma/source-ledger.json`:
   experimentation in this extraction proved that the release seal incorporates the per-path
   source references of the ledger (canonical URNs + revisions), therefore the ledger is
   *contractual input* of the sealing — without it, `formasl package seal` produces a different
   digest (`sha256:ff85f485a047fa30006ab1a2d7b81e5ed5d993906cc1131dd615daee89eafb99`). The file
   contains only relative paths, URNs, revision numbers and SHA-256 digests (secret scan: clean).
3. **Byte-by-byte identity check**: each of the 30 published files was compared, in memory, to
   the corresponding `git show <branch>:<path>` blob — **30/30 identical, zero divergences**.

## SHA-256 manifest of the published files (package contents)

| Arquivo | Linhas | Bytes | SHA-256 |
|---|---:|---:|---|
| `.forma/source-ledger.json` | 1 | 14834 | `63a24642407a5de04e6d73bc728e006216cda4ca3b784d72d528e759b0ded55c` |
| `fixtures/witnesses/forma.toml` | 11 | 203 | `bc8491697ded826f3d2f27452380fb5a39f0cfc93d47c80c671194ce3c63488b` |
| `fixtures/witnesses/src/witnesses.fsl` | 378 | 15808 | `8c33491b898581ec6195599388fa2501af56b982a29582edf92c176006630fc7` |
| `forma.lock` | 21 | 683 | `d011bd7b413bbe6671951a382a72ba4dca750ed88e1ab1be93074d73925084ff` |
| `forma.toml` | 28 | 609 | `3e035b3e51f3d4be1045be97d7696d78158eecfca31238368003a977e79763fb` |
| `plans/distributed.fsp` | 527 | 24321 | `5fe1fd3820b20a57520604bba6b705057c8d5e154e517ae106015b2acdd046a0` |
| `plans/local.fsp` | 511 | 23521 | `9dd88c91994cfe3190f5692209e9d352ac78203b0aeff33e7f515bc6f6e61a0a` |
| `plans/models.fsp` | 61 | 3215 | `133224917ca1708a817951cb128f71a0229b49090ac92b3feb730e0b50d72560` |
| `plans/negative/revision_mismatch_bypass.fsp` | 10 | 460 | `4e9e432eeaaa6a85cf3fa5ac3382fd1175ca8c148f3d483a5472cae067e58210` |
| `plans/negative/unauthored_group_coupling.fsp` | 23 | 1087 | `64b6dedae8c50014ebfb09c009eda3ff22e9f564cdf965fdf1259d6ba26130c9` |
| `plans/negative/unbound_group_member.fsp` | 17 | 921 | `987e7bddb993d0cda4f93a14f7c5c51cf7b4c544fdd76beabcc72f57b10d73fe` |
| `plans/negative/unknown_target.fsp` | 10 | 411 | `245547053c262becb85ec20d48265933abe53022722c568ebcb9e1a5a07116e1` |
| `plans/negative/vacuous_singleton_group.fsp` | 15 | 740 | `38c56c5936055489d6a1c11b747f7381590b30c9ded24873d1250c6eab4d294d` |
| `plans/negative/weakened_requirement.fsp` | 19 | 923 | `02e80bc300a0ae09c0ee0eb83b12c4a6c65ae51306280cf7bec00e4e27c0a192` |
| `src/cognition.fsl` | 1647 | 69304 | `8639e8603a1170460a2f9defb725e6f537a00d2486bf50ba0219959693464c2b` |
| `src/context.fsl` | 2883 | 156567 | `f49377987482b3f145ac583b8654b21919e5b731b73301a8fbd5b31f9d343eae` |
| `src/coordination.fsl` | 2768 | 124820 | `ccf3f1ec1f20f0a24ef26a671eb82b04e3bddb83636f72b2ef6f4a35ec59153f` |
| `src/governance.fsl` | 2163 | 103364 | `f7749f548c7ce62f4a2963f930e9987f33b084964c9cd890b52a20645eca44d7` |
| `src/investigation.fsl` | 4666 | 227205 | `94358ded10af33f0ef3f40086ea26041237f128fddc12bb9461f6d9c469c0671` |
| `src/skills.fsl` | 960 | 39347 | `b1b4c90004e52e0e6be713a3072f8330da6493d56e0d2cb6ccb37deec2afbe88` |
| `src/transduction.fsl` | 1837 | 83306 | `cc9e5a47dc5268effab647ee9137ba4c611898c60232bd018bd971d16fb29bb2` |
| `src/workflow.fsl` | 681 | 27249 | `c66be9f3253d1d742f98a5d970815972842b68f3bd4033a7099b2a078b0036f0` |
| `src/world.fsl` | 2568 | 95979 | `e6bc7a3dc2b7bd749d665afa0c6bdbfaf41db62a580ea3a2ea8481fce09bba39` |
| `tests/bounded_coverage_naf_safety.test.toml` | 1720 | 61622 | `b0e3e99b8a15a1b6dd73ae343e692c24918dee296f90283b7f8fd811ccbc2a93` |
| `tests/cognition_and_corpus.test.toml` | 2790 | 105333 | `a97f185db8acf964be77c5b261a015827e531824404e777e3c86ba7d20513a49` |
| `tests/coordination_coop_swarm_tools_v030.test.toml` | 14253 | 630035 | `16a60e085ef39c6b2d8a2350a2f5eb4fdfe898d676a91a98d73ed31d24aaed30` |
| `tests/harness_decisions.test.toml` | 4272 | 148441 | `12e011e236bb20d17a9b300f066e0fa26e7bdac1663c1e4a49879b9b3baa87d6` |
| `tests/investigation_re_rd_research_v030.test.toml` | 32019 | 1530826 | `ef31189ff2bcf9e0f6734deb1e364d745af57bd04b6d30bd482d3b77ec516fbb` |
| `tests/realization.test.toml` | 115 | 4018 | `05782eddc68572fe00f6d51577bdd87f5e5db587a278474d4ff6b00390605a1d` |
| `tests/world_model_and_belnap_v021.test.toml` | 9904 | 375876 | `9d3a026a4ab2d598b1a19a491cdc730b098b753cca99c2eb64a7f25aaa1c42cc` |

**Totals**: `src/` 9 files / 20.173 lines; `plans/` 9 files / 1.193 lines (1.099 positive + 94
negative); `fixtures/witnesses/` 2 files / 389 lines; `tests/` 7 files / 65.073 lines (403
cases, 9.052 facts); `forma.toml` + `forma.lock` + `.forma/source-ledger.json` (sealing input).

Reproduce locally:

```bash
find src plans fixtures tests .forma forma.toml forma.lock -type f | sort | xargs sha256sum
```

## Origin normative documents (not included, cited by name)

These documents govern the package and remain in the private repository; their absence here does
not alter the published semantic subject:

- `docs/contracts/forma-agent-harness-v0.2/CONTRACT.md` — realization contract `FA-HARNESS-0.2`
  (§1.4: *zero domain rules in `.fsp`* invariant).
- `docs/architecture/forma-agent-harness-v0.2.md` — harness architecture.
- `docs/architecture/forma-agent-harness-v0.2-v0.3-decisions.md` — canonical record `DEC-01` to
  `DEC-18`; closure with `PARECER: FAVORÁVEL PARA FECHAMENTO DA EMENDA SEMÂNTICA v0.3.0`
  (Round 23 read-only, 0 blockers, 0 non-blockers).

## What was verified in this extraction vs. in the original campaign

| Claim | This extraction (measured here) | Sealed campaign (private repo) |
|---|---|---|
| Byte-identity to the origin commit | ✅ 30/30 | — |
| 20.173 lines `src/*.fsl`, 378 `witnesses`, 1.099 + 94 `.fsp` | ✅ recomputed | sealed |
| 403 cases / 9.052 facts in `tests/` | ✅ recomputed | sealed |
| 13 families, 10 theories, 204 `issuer_required`, `0` `<open>`, `0` real `admit: true` | ✅ recomputed | sealed |
| `formasl check/test/seal/verify/realize` | ✅ reproduced in this tree (section below) | ✅ complete battery of v0.3.0 |

## Registered re-execution (in this extraction)

Executed on 2026-12-22 (UTC-3) on **this published tree**, with a `formasl` binary built locally
from the clean checkout of the commit declared as pinned by the campaign,
`FormaSL@a2361945cf085b8e7e4c49654ed031645048821c` (binary
`sha256:ffa7a932d382cff62e203e5715e0fef03a571c79aad29a65a4557f21fcbd1137`, `rustc 1.99.1`,
toolchain ≠ the original campaign's — the seal reproduces anyway, evidencing content
determinism):

| Command | Result |
|---|---|
| `formasl check --package --locked` | **20/20 `ACCEPTED`** (10 modules × 2 elaborators, production + reference) |
| `formasl test --locked` | **403/403 `pass`, 0 failures, exit 0** |
| `formasl package seal --locked` | **`sealed sha256:ecc4b2a9e61d3af850413d1b4fd6af2e2688fa5d5afaa9a27cedef56bcb750a1`** — digest identical to the one recorded in the v0.3.0 campaign |
| `formasl package verify target/forma/releases/sha256:ecc4b2a9…` | **`verified`** |
| `formasl realize --locked --for plans/models.fsp` | `BOUND` (4 targets) |
| `formasl realize --locked --for plans/local.fsp` | `BOUND` (62 targets + group `LocalSessionCausalBarrierGroup`) |
| `formasl realize --locked --for plans/distributed.fsp` | `BOUND` (62 targets + group `DistributedSessionCausalBarrierGroup`) |

Operational discovery documented for auditors: **the seal incorporates the references of the
ledger `.forma/source-ledger.json`**. Without the ledger, sealing still completes, but digests
a different value (`sha256:ff85f485a047fa30006ab1a2d7b81e5ed5d993906cc1131dd615daee89eafb99`) —
hence the ledger being part of this publication. FormaSL CLIs later than the pin (e.g.
`027098538`, 08/12/2026) reject the publication resolution of this subject
(`PUBLICATION_RESOLUTION_FAILURE` in the case `cognition_and_corpus::c1d`), which makes the
floor `>= a2361945c` a real constraint, not a nominal one.

---

## Português

## Origem

| Campo | Valor |
|---|---|
| Repositório de origem | `guilhermeleste/forma-agent` (privado) |
| Branch | `feat/forma-agent-harness-fsl` |
| Commit (HEAD do branch) | `3a5bded53c91b1eb8986cc19a7479001335c105e` |
| Tree de origem | `apps/forma-agent-harness` → `git tree c632d77952ef9c7370da4046f852a4fa9f3b7d4f` |
| Pacote | `forma.agent.harness` v0.3.0 (+ `forma.agent.harness.witnesses` v0.2.0) |
| Sujeito selado | `sha256:ecc4b2a9e61d3af850413d1b4fd6af2e2688fa5d5afaa9a27cedef56bcb750a1` |
| Base semântica (`forma.lock`) | `f5caea8468abd391f2a6736d8c639b30d1f908a2` (FormaSL) |
| Digest do manifesto (`forma.lock`) | `sha256:d404a05cadfb7b83af97ce6ca799613f6f18ad229d7686f0ad6a1afe873ffbe8` |
| Digest de resolução (`forma.lock`) | `sha256:61f69068e5e37c66e52cb571a20b22ad4120062df8fd8e2b06a630db441a299d` |
| Digest do provedor stdlib (`forma.lock`) | `sha256:7c086881d332d57a94136af6c326b1383189d6531c38d700740e78f2ca24e4cc` |
| Toolchain mínima | `formasl >= a2361945c` |
| Data/hora da extração (UTC) | 2026-12-22 (ver commit inicial deste repo) |

## Método de extração

1. `git archive feat/forma-agent-harness-fsl apps/forma-agent-harness` — exportação dos blobs do
   commit acima, sem checkout de working tree.
2. **Filtro de escopo** (publicação somente da estrutura semântica + insumos de selagem):
   excluído apenas o `README.md` de desenvolvimento (substituído pela documentação deste
   repositório, cujas alegações foram recomputadas arquivo a arquivo). **Incluído**,
   deliberadamente, `.forma/source-ledger.json`: experimentação nesta extração provou que o
   selo de release incorpora as referências de fonte por caminho do ledger (URNs canônicas +
   revisões), portanto o ledger é *input* contratual da selagem — sem ele,
   `formasl package seal` produz outro digest (`sha256:ff85f485a047fa30006ab1a2d7b81e5ed5d993906cc1131dd615daee89eafb99`). O arquivo contém somente caminhos relativos, URNs, números de
   revisão e digests SHA-256 (scan de segredos: limpo).
3. **Verificação de identidade byte a byte**: cada um dos 30 arquivos publicados foi comparado, em
   memória, ao blob `git show <branch>:<path>` correspondente — **30/30 idênticos, zero
   divergências**.

## Manifesto SHA-256 dos arquivos publicados (conteúdo do pacote)

| Arquivo | Linhas | Bytes | SHA-256 |
|---|---:|---:|---|
| `.forma/source-ledger.json` | 1 | 14834 | `63a24642407a5de04e6d73bc728e006216cda4ca3b784d72d528e759b0ded55c` |
| `fixtures/witnesses/forma.toml` | 11 | 203 | `bc8491697ded826f3d2f27452380fb5a39f0cfc93d47c80c671194ce3c63488b` |
| `fixtures/witnesses/src/witnesses.fsl` | 378 | 15808 | `8c33491b898581ec6195599388fa2501af56b982a29582edf92c176006630fc7` |
| `forma.lock` | 21 | 683 | `d011bd7b413bbe6671951a382a72ba4dca750ed88e1ab1be93074d73925084ff` |
| `forma.toml` | 28 | 609 | `3e035b3e51f3d4be1045be97d7696d78158eecfca31238368003a977e79763fb` |
| `plans/distributed.fsp` | 527 | 24321 | `5fe1fd3820b20a57520604bba6b705057c8d5e154e517ae106015b2acdd046a0` |
| `plans/local.fsp` | 511 | 23521 | `9dd88c91994cfe3190f5692209e9d352ac78203b0aeff33e7f515bc6f6e61a0a` |
| `plans/models.fsp` | 61 | 3215 | `133224917ca1708a817951cb128f71a0229b49090ac92b3feb730e0b50d72560` |
| `plans/negative/revision_mismatch_bypass.fsp` | 10 | 460 | `4e9e432eeaaa6a85cf3fa5ac3382fd1175ca8c148f3d483a5472cae067e58210` |
| `plans/negative/unauthored_group_coupling.fsp` | 23 | 1087 | `64b6dedae8c50014ebfb09c009eda3ff22e9f564cdf965fdf1259d6ba26130c9` |
| `plans/negative/unbound_group_member.fsp` | 17 | 921 | `987e7bddb993d0cda4f93a14f7c5c51cf7b4c544fdd76beabcc72f57b10d73fe` |
| `plans/negative/unknown_target.fsp` | 10 | 411 | `245547053c262becb85ec20d48265933abe53022722c568ebcb9e1a5a07116e1` |
| `plans/negative/vacuous_singleton_group.fsp` | 15 | 740 | `38c56c5936055489d6a1c11b747f7381590b30c9ded24873d1250c6eab4d294d` |
| `plans/negative/weakened_requirement.fsp` | 19 | 923 | `02e80bc300a0ae09c0ee0eb83b12c4a6c65ae51306280cf7bec00e4e27c0a192` |
| `src/cognition.fsl` | 1647 | 69304 | `8639e8603a1170460a2f9defb725e6f537a00d2486bf50ba0219959693464c2b` |
| `src/context.fsl` | 2883 | 156567 | `f49377987482b3f145ac583b8654b21919e5b731b73301a8fbd5b31f9d343eae` |
| `src/coordination.fsl` | 2768 | 124820 | `ccf3f1ec1f20f0a24ef26a671eb82b04e3bddb83636f72b2ef6f4a35ec59153f` |
| `src/governance.fsl` | 2163 | 103364 | `f7749f548c7ce62f4a2963f930e9987f33b084964c9cd890b52a20645eca44d7` |
| `src/investigation.fsl` | 4666 | 227205 | `94358ded10af33f0ef3f40086ea26041237f128fddc12bb9461f6d9c469c0671` |
| `src/skills.fsl` | 960 | 39347 | `b1b4c90004e52e0e6be713a3072f8330da6493d56e0d2cb6ccb37deec2afbe88` |
| `src/transduction.fsl` | 1837 | 83306 | `cc9e5a47dc5268effab647ee9137ba4c611898c60232bd018bd971d16fb29bb2` |
| `src/workflow.fsl` | 681 | 27249 | `c66be9f3253d1d742f98a5d970815972842b68f3bd4033a7099b2a078b0036f0` |
| `src/world.fsl` | 2568 | 95979 | `e6bc7a3dc2b7bd749d665afa0c6bdbfaf41db62a580ea3a2ea8481fce09bba39` |
| `tests/bounded_coverage_naf_safety.test.toml` | 1720 | 61622 | `b0e3e99b8a15a1b6dd73ae343e692c24918dee296f90283b7f8fd811ccbc2a93` |
| `tests/cognition_and_corpus.test.toml` | 2790 | 105333 | `a97f185db8acf964be77c5b261a015827e531824404e777e3c86ba7d20513a49` |
| `tests/coordination_coop_swarm_tools_v030.test.toml` | 14253 | 630035 | `16a60e085ef39c6b2d8a2350a2f5eb4fdfe898d676a91a98d73ed31d24aaed30` |
| `tests/harness_decisions.test.toml` | 4272 | 148441 | `12e011e236bb20d17a9b300f066e0fa26e7bdac1663c1e4a49879b9b3baa87d6` |
| `tests/investigation_re_rd_research_v030.test.toml` | 32019 | 1530826 | `ef31189ff2bcf9e0f6734deb1e364d745af57bd04b6d30bd482d3b77ec516fbb` |
| `tests/realization.test.toml` | 115 | 4018 | `05782eddc68572fe00f6d51577bdd87f5e5db587a278474d4ff6b00390605a1d` |
| `tests/world_model_and_belnap_v021.test.toml` | 9904 | 375876 | `9d3a026a4ab2d598b1a19a491cdc730b098b753cca99c2eb64a7f25aaa1c42cc` |

**Totais**: `src/` 9 arquivos / 20.173 linhas; `plans/` 9 arquivos / 1.193 linhas (1.099
positivas + 94 negativas); `fixtures/witnesses/` 2 arquivos / 389 linhas; `tests/` 7 arquivos /
65.073 linhas (403 casos, 9.052 fatos); `forma.toml` + `forma.lock` + `.forma/source-ledger.json`
(insumo de selagem).

Reproduzir localmente:

```bash
find src plans fixtures tests .forma forma.toml forma.lock -type f | sort | xargs sha256sum
```

## Documentos normativos de origem (não incluídos, citados por nome)

Estes documentos governam o pacote e permanecem no repositório privado; sua ausência aqui não
altera o sujeito semântico publicado:

- `docs/contracts/forma-agent-harness-v0.2/CONTRACT.md` — contrato de realização `FA-HARNESS-0.2`
  (§1.4: invariante *zero regras de domínio em `.fsp`*).
- `docs/architecture/forma-agent-harness-v0.2.md` — arquitetura do harness.
- `docs/architecture/forma-agent-harness-v0.2-v0.3-decisions.md` — registro canônico `DEC-01` a
  `DEC-18`; fechamento com `PARECER: FAVORÁVEL PARA FECHAMENTO DA EMENDA SEMÂNTICA v0.3.0`
  (Rodada 23 read-only, 0 bloqueantes, 0 não-bloqueantes).

## O que foi verificado nesta extração vs. na campanha original

| Alegação | Esta extração (medido aqui) | Campanha selada (repo privado) |
|---|---|---|
| Byte-identidade ao commit de origem | ✅ 30/30 | — |
| 20.173 linhas `src/*.fsl`, 378 `witnesses`, 1.099 + 94 `.fsp` | ✅ recomputado | selado |
| 403 casos / 9.052 fatos em `tests/` | ✅ recomputado | selado |
| 13 famílias, 10 teorias, 204 `issuer_required`, `0` `<open>`, `0` `admit: true` reais | ✅ recomputado | selado |
| `formasl check/test/seal/verify/realize` | ✅ reproduzidos nesta árvore (seção abaixo) | ✅ bateria completa da v0.3.0 |

## Reexecução registrada (nesta extração)

Executada em 2026-12-22 (UTC-3) sobre **esta árvore publicada**, com binário `formasl` construído
localmente a partir do checkout limpo do commit declaradamente pinado pela campanha,
`FormaSL@a2361945cf085b8e7e4c49654ed031645048821c` (binário
`sha256:ffa7a932d382cff62e203e5715e0fef03a571c79aad29a65a4557f21fcbd1137`, `rustc 1.99.1`,
toolchain ≠ o da campanha original — o selo reproduz mesmo assim, evidenciando
determinismo de conteúdo):

| Comando | Resultado |
|---|---|
| `formasl check --package --locked` | **20/20 `ACCEPTED`** (10 módulos × 2 elaboradores, produção + referência) |
| `formasl test --locked` | **403/403 `pass`, 0 falhas, exit 0** |
| `formasl package seal --locked` | **`sealed sha256:ecc4b2a9e61d3af850413d1b4fd6af2e2688fa5d5afaa9a27cedef56bcb750a1`** — digest idêntico ao registrado na campanha v0.3.0 |
| `formasl package verify target/forma/releases/sha256:ecc4b2a9…` | **`verified`** |
| `formasl realize --locked --for plans/models.fsp` | `BOUND` (4 alvos) |
| `formasl realize --locked --for plans/local.fsp` | `BOUND` (62 alvos + grupo `LocalSessionCausalBarrierGroup`) |
| `formasl realize --locked --for plans/distributed.fsp` | `BOUND` (62 alvos + grupo `DistributedSessionCausalBarrierGroup`) |

Descoberta operacional documentada para auditores: **o selo incorpora as referências do ledger
`.forma/source-ledger.json`**. Sem o ledger, a selagem ainda conclui, mas digere outro valor
(`sha256:ff85f485a047fa30006ab1a2d7b81e5ed5d993906cc1131dd615daee89eafb99`) — daí o ledger fazer
parte desta publicação. CLIs FormaSL posteriores ao pin (p.ex. `027098538`, 08/12/2026)
rejeitam a resolução de publicação deste sujeito
(`PUBLICATION_RESOLUTION_FAILURE` no caso `cognition_and_corpus::c1d`), o que torna o piso
`>= a2361945c` uma restrição real, não nominal.
