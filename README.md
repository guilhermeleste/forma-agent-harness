# Forma Agent Harness — pacote semântico público (`forma.agent.harness` v0.3.0)

> **EN (executive summary).** This repository contains the complete, self-contained *semantic
> structure* of the Forma autonomous agent, written in [FormaSL](https://github.com/guilhermeleste)
> source languages: 9 production `.fsl` modules (the semantic layer — ontology, laws, governance,
> autonomy and safety rules), 1 test-overlay `.fsl` witness package, and 9 declarative `.fsp`
> realization plans (3 positive deployment profiles + 6 adversarial falsifiers). It was extracted
> byte-for-byte from the private development repository (`feat/forma-agent-harness-fsl` @
> `3a5bded53c91`) without modification, together with the package manifest, deterministic lockfile
> and the full 403-case declarative test corpus, so that external readers can audit *exactly* the
> artifact that the compiler seals — and re-run every gate themselves once the toolchain is
> available. See [`docs/PROVENANCE.md`](docs/PROVENANCE.md) for cryptographic evidence of the
> extraction and [`docs/AUDIT-GUIDE.md`](docs/AUDIT-GUIDE.md) for how to audit.

Este repositório é a **auditoria pública da aplicação semântica do Forma Agent**: tudo o que o
agente *significa* — sua ontologia de mundo, suas leis de governança, seus portadores de
evidência, seus regimes de autonomia e os planos declarativos que realizam esse significado nos
motores da plataforma Forma — em linguagem legível, verificável e selável, **sem nenhuma
implementação Rust, UI ou código de runtime**.

## O que há aqui

| Camada | Onde | O que é |
|---|---|---|
| **Plano semântico** (`.fsl`) | [`src/`](src/) | 9 módulos de produção (`20.173` linhas) — ontologia unificada, membrana de transdução, curadoria de contexto, regimes cognitivos, governança (Lei 1 + Lei 2), skills, regimes investigativos (RE/RD/P&D/Variants/Research), coordenação/enxames/automações e workflow de turno de 11 estágios. `784` relações (`577` `$consequence_only`, `204` `issuer_required`, `3` portadores puros); `0` símbolos `<open>` no IR selado. |
| **Plano de realização** (`.fsp`) | [`plans/`](plans/) | `1.099` linhas positivas — `models.fsp` (binding dos 2 slots probabilísticos), `local.fsp` (perfil single-node, `62` alvos `BOUND`), `distributed.fsp` (perfil multi-node, `62` alvos `BOUND`) — **mais** `94` linhas em `plans/negative/`: 6 falseadores adversariais que provam que nenhum plano `.fsp` pode enfraquecer, inventar ou desviar a semântica do `.fsl`. |
| **Identidade do pacote** | `forma.toml`, `forma.lock`, `.forma/source-ledger.json` | Manifesto v1 (`forma.agent.harness` v0.3.0, 9 roots), lockfile determinístico com `semantic-basis = f5caea8468abd391f2a6736d8c639b30d1f908a2` e `stdlib-provider-digest = sha256:7c086881…`, e o ledger de fontes que **compõe o insumo da selagem** (o digest selado incorpora as referências do ledger; sem ele o selo digere outro valor). |
| **Corpus declarativo de verificação** | [`tests/`](tests/) | 7 suítes `.test.toml`, `403` casos (394 semânticos + 9 de realização), `9.052` fatos injetados — casos de decisão (D1–D5), segurança `naf`/`BoundedCoverage`, simetria documental, Lei 1/Lei 2 contrafactual + Belnap (escala `64×32` sob `200k` gás), RE/RD/Research (`124` casos), coordenação/enxames/ferramentas (`95` casos) e realização `.fsp`. |
| **Testemunhas de teste** (`.fsl`) | [`fixtures/witnesses/`](fixtures/witnesses/) | Pacote overlay `forma.agent.harness.witnesses` v0.2.0 (`378` linhas) — multi-documento simultâneo (`3 FDOC`, `3 FSheet`, `3 BookWork`) e propagação Belnap `GNN`, usado apenas pelo corpus de testes. |

## Como ler este repositório

1. [`docs/SEMANTIC-MAP.md`](docs/SEMANTIC-MAP.md) — mapa dos 9 módulos: o que cada um governa,
   suas teorias (`10`), leis (`Lei 1` contrafactual, `Lei 2` de fechamento epistêmico Belnap),
   famílias de ferramentas (`13`) e invariantes de segurança.
2. [`docs/REALIZATION.md`](docs/REALIZATION.md) — o que é um plano de realização `.fsp`, os 3
   perfis positivos e os 6 falseadores adversariais, com os códigos de erro que cada um prova.
3. [`docs/AUDIT-GUIDE.md`](docs/AUDIT-GUIDE.md) — guia do auditor externo: o que verificar,
   comando por comando, checklist de invariante a invariante, e o estado atual de
   reprodutibilidade da toolchain.
4. [`docs/PROVENANCE.md`](docs/PROVENANCE.md) — origem exata (repo, branch, commit, tree), método
   de extração, e manifestos SHA-256 byte a byte de todos os arquivos publicados.

## Verificação reproduzível (toolchain `formasl >= a2361945c`)

Os comandos abaixo executam na raiz deste repositório e são a mesma bateria que selou o pacote na
campana de desenvolvimento (contrato `FA-HARNESS-0.2`, fechamento com `PARECER: FAVORÁVEL PARA
FECHAMENTO DA EMENDA SEMÂNTICA v0.3.0`, Rodada 23, `0` bloqueantes):

```bash
# 1. Verificação estática dual (elaborador de produção + elaborador de referência) — 20 veredictos ACCEPTED (10 módulos × 2)
formasl check --package --locked

# 2. Suíte declarativa e adversarial completa — 403 casos (55 + 25 + 46 + 9 + 49 + 124 + 95)
formasl test --locked

# 3. Selagem criptográfica imutável do pacote de produção (src/*.fsl) + verificação read-only
formasl package seal --locked
formasl package verify target/forma/releases/sha256:ecc4b2a9e61d3af850413d1b4fd6af2e2688fa5d5afaa9a27cedef56bcb750a1

# 4. Realização declarativa .fsp sobre o sujeito .fsl selado (zero regras de domínio no .fsp)
formasl realize --locked --for plans/models.fsp
formasl realize --locked --for plans/local.fsp
formasl realize --locked --for plans/distributed.fsp
```

> **Estado da reprodutibilidade externa.** A bateria completa foi **reexecutada com sucesso sobre
> esta árvore publicada** em 22/12/2026 com um binário `formasl` construído do commit
> `a2361945c…` pinado pela campanha: `20/20 ACCEPTED`, `403/403 pass`, selo reproduzido **byte a
> byte** (`sha256:ecc4b2a9…`) e `verified`, `3/3` perfis `BOUND` (evidência completa em
> [`docs/PROVENANCE.md`](docs/PROVENANCE.md)). O que ainda falta para o auditor independente
> reproduzir sozinho: a toolchain `formasl` (repositório `FormaSL`) não é pública; até que seja, a
> Fase 2 do guia requer binário ou acesso fornecido pelo mantenedor. Toda a *leitura* de auditoria
> descrita em [`docs/AUDIT-GUIDE.md`](docs/AUDIT-GUIDE.md) — estrutura do pacote, digests do
> lockfile, contagens, invariantes, falseadores e os manifestos SHA-256 da extração — é verificável
> **hoje, sem nenhuma ferramenta**, apenas inspecionando este repositório.

## Escopo e limites deste repositório

- **Contém**: somente a estrutura semântica auditável (`.fsl`, `.fsp`), manifesto, lockfile,
  ledger de fontes (insumo do selo), testemunhas e corpus declarativo de testes.
- **Não contém**: o host Rust (`forma-agent-host`), a UI, contratos de arquitetura internos
  (`docs/contracts/forma-agent-harness-v0.2/**`) e o runtime
  da plataforma Forma. Nada aqui deve ser interpretado como implementação executável; é o
  *sujeito semântico* que a implementação deve realizar.
- **Licença**: este material é publicado **para auditoria e verificação de leitura**. Sem arquivo
  `LICENSE`, todos os direitos são reservados ao mantenedor, exceto a permissão de clonar e ler
  para fins de auditoria.

## Autoria e versão

- Pacote: `forma.agent.harness` **v0.3.0** (inclui Emendas Semânticas v0.2.1 — Pré-Voo
  Contrafactual Obrigatório + Gatilho Epistêmico Belnap — e v0.3.0 — Soberania Integral das 13
  Famílias de Efetores e dos Regimes Especializados do Agente 1.0).
- Extraído de `guilhermeleste/forma-agent@feat/forma-agent-harness-fsl`, commit
  `3a5bded53c91b1eb8986cc19a7479001335c105e`, árvore `apps/forma-agent-harness`
  (`c632d77952ef9c7370da4046f852a4fa9f3b7d4f`), byte a byte (ver
  [`docs/PROVENANCE.md`](docs/PROVENANCE.md)).
