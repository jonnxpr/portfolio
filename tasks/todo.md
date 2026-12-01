# Task Plan

Registre aqui as tarefas nao triviais em execucao neste repositorio ou workspace.

- Objetivo:
- Plano de execucao:
- Evidencias esperadas:
- Status/Resultado:

## Speckit safe parity pilot (2026-03-27)

- [x] Map upstream Speckit assets and safe-parity constraints.
- [x] Integrate global and workspace routing for Speckit workflow.
- [x] Update Portfolio instruction stack to recognize `speckit-workflow`.
- [x] Add repo-local `.specify/`, Speckit skills, and OpenCode command surfaces.
- [x] Validate the pilot and summarize rollout follow-ups.

## 2026-04-12 — Hardening governance routing and audit parity

- Objetivo: Fechar o drift residual de governanca do repositorio, adicionando o roteamento repo-local de `sonarqube-local`, normalizando as superficies `governance-audit-loop` para o estado Linux atual e convertendo o toolkit/documentacao restante para `python3`.
- Plano de execucao:
  1. Reexecutar `audit-compliance.py` e `verify-precedence.py` como baseline deste owner batch.
  2. Atualizar `PRE-FLIGHT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.copilot/base-instructions.md` e `.github/copilot-instructions.md` para rotear `sonarqube-local` contra `http://localhost:9001`.
  3. Normalizar `.opencode/commands/governance-audit-loop.md` e os espelhos `.github/.opencode/.agent/skills/governance-audit-loop/SKILL.md` para a condicao de parada atual e o conjunto real de workspaces.
  4. Trocar referencias restantes do toolkit de governanca para `python3` e reexecutar as auditorias.
- Evidencias esperadas: `python3 tools/governance/audit-compliance.py` em 100; `python3 tools/governance/verify-precedence.py` em 0 findings; roteamento explicito de `sonarqube-local`; skill/command `governance-audit-loop` alinhados ao estado Linux atual.
- Status/Resultado:
  - [x] Baseline reexecutado (`audit-compliance.py=100`, `verify-precedence.py=0`)
  - [x] Roteamento repo-local de `sonarqube-local` aplicado nas superficies raiz
  - [x] Espelhos `governance-audit-loop` normalizados
  - [x] Referencias `python3` consolidadas
  - [x] Reauditoria final verde (`python3 tools/governance/audit-compliance.py` = 100; `python3 tools/governance/verify-precedence.py` = 0)

## 2026-04-12 — Paridade pratica Windows/Linux

- Objetivo: Fechar os gaps reais de execucao multiplataforma do repositorio, adicionando `validate.sh` no Linux e removendo a dependencia de Python para `npm start`.
- Plano de execucao:
  1. Tornar o entrypoint PowerShell tolerante a `py -3`, `python3` ou `python` quando invocar o toolkit Python.
  2. Adicionar `scripts/validate.sh` com o mesmo comportamento de `validate.ps1` para `fast` e `full`.
  3. Substituir o servidor local baseado em `python -m http.server` por um servidor estatico pequeno em Node nativo.
  4. Atualizar `package.json` e `README.md` para refletir o novo entrypoint.
  5. Revalidar `verify-precedence`, `verify-metadata-sync`, `npm run build` e o start local.
- Evidencias esperadas: `./scripts/validate.sh fast` verde, `npm run build` verde, `node scripts/start-static.mjs --host 127.0.0.1` respondendo localmente, e ausencia de dependencia obrigatoria de Python para `npm start`.
- Status/Resultado:
  - [x] `scripts/validate.ps1` passou a aceitar `py -3`, `python3` ou `python`
  - [x] `scripts/validate.sh` criado com paridade `fast/full`
  - [x] `scripts/start-static.mjs` criado e `package.json` migrado para Node nativo
  - [x] `README.md` alinhado com os novos entrypoints locais
  - [x] `bash scripts/validate.sh fast` -> PASS
  - [x] `pwsh -NoProfile -File scripts/validate.ps1 -Mode fast` -> PASS
  - [x] `npm run build` -> PASS
  - [x] `node scripts/start-static.mjs --host 127.0.0.1 --port 8123` -> `200 /`, `404 /does-not-exist.js`

## 2026-11-24 — Projeto Nava (Banco Inter), padronização de competências e alinhamento com LinkedIn

- Objetivo: Adicionar projeto Nava | Tech for Business (Banco Inter) como atual, adicionar Preflight Prompt (open source), atualizar PartnerBank para encerrado com AWS ECR, padronizar competências em todos projetos/seções e aplicar melhorias derivadas do LinkedIn.
- Plano de execucao:
  1. Persistir plano em `plans/plan-navaProjectAndLinkedInImprovements.prompt.md` e validar referências com Context7.
  2. Atualizar `data/projects.json`, `data/skills.json`, `data/hero.json`, `data/sections.json`, `data/i18n.json`, `data/chrome.json` e `index.html`.
  3. Atualizar `js/projects.js` e `css/styles.css` para exibir cargo e período nos cards com responsividade e acessibilidade.
  4. Executar `npm run build`, `pwsh -NoProfile -File scripts/validate.ps1 -Mode fast` e smoke test em `http://localhost:8000/` (desktop, mobile, PT/EN/ES).
  5. Executar code review final, cross-validation e atualizar `plans/` e `tasks/todo.md` como concluído.
- Evidencias esperadas: `npm run build` verde (`verify:metadata`, `cleancss`, `terser`), `validate.ps1 -Mode fast` verde, smoke test no browser confirmando renderização sem erros de console.
- Status/Resultado:
  - [x] Plano salvo em `plans/plan-navaProjectAndLinkedInImprovements.prompt.md` e Context7 consultado
  - [x] Dados e metadados atualizados (`data/*.json`, `index.html`)
  - [x] Renderização de cargo/período e estilos atualizados (`js/projects.js`, `css/styles.css`)
  - [x] Build e validações rápidas verdes (`npm.cmd run build`, `verify-precedence.py=0`, `audit-compliance.py=100`)
  - [x] Smoke test desktop (1280×800) + mobile (375×812) + PT/EN/ES aprovado em `http://localhost:8000/` (0 erros console/rede)
  - [x] Code review final + cross-validation concluídos e plano marcado `completed`
  - [x] SVG hero-tech-visual.svg verificado via Playwright DOM (naturalWidth=680, complete=true, sem overflow); toggler mobile corrigido com `filter: brightness(0) invert(1) sepia(1) saturate(5) hue-rotate(155deg)` + `npm run build:css` verde

## 2026-12-01 — Adicionar SonarQube ao projeto Nava e padronizar badge/textos

- Objetivo: Incluir SonarQube na descrição e badges do projeto Nava | Tech for Business (Banco Inter), padronizar referência/badge no PartnerBank, atualizar `skills.json`, `chrome.json` e `index.html`, validar build/UI e publicar via push no GitHub Pages.
- Plano de execucao:
  1. Atualizar `data/projects.json` (Nava e PartnerBank), `data/skills.json`, `data/chrome.json` e `index.html`.
  2. Executar `npm.cmd run build` e smoke test local/Playwright.
  3. Commit (Conventional Commits PT-BR), push para `origin/main` e confirmar conclusão da pipeline GitHub Pages.
- Evidencias esperadas: `npm.cmd run build` verde (`verify:metadata`, `cleancss`, `terser`), renderização verificada e run de deploy concluído com `success`.
- Status/Resultado:
  - [x] Dados e metadados atualizados com SonarQube (`data/projects.json`, `data/skills.json`, `data/chrome.json`, `index.html`)
  - [x] Build e validação de UI verdes (`npm.cmd run build`, Playwright desktop/mobile PT/EN/ES sem erros)
  - [x] Commit, push e deploy GitHub Pages concluídos

## 2026-12-01 — Ajustar Nava atual e encerramento Banco Inter (portfólio + SVG + CV)

- Objetivo: Refletir encerramento da alocação terceirizada no Banco Inter (Mai–Nov 2026) mantendo vínculo atual apenas com a Nava | Tech for Business no currículo PDF, em `data/projects.json` e na ilustração `assets/illustrations/hero-tech-visual.svg`.
- Status/Resultado:
  - [x] Currículo PDF (`curriculo-jonathan-douglas.pdf`) atualizado e validado via OCR
  - [x] Card Nava (`data/projects.json`), `hero-tech-visual.svg` (`CURRENT: NAVA`) e `index.html` (`asset-version`) atualizados
  - [x] `npm.cmd run build`, auditorias de governança e smoke test Playwright verdes

## 2026-12-01 — Separar projeto Banco Inter no portfólio e versionar currículo PDF

- Objetivo: Criar card dedicado para a alocação terceirizada concluída no Banco Inter (`id: 5`, `Mai 2026 – Nov 2026`, `current: false`), manter card Nava (`id: 3`, `Mai 2026 – Atual`, `current: true`) separado e versionar `curriculo-jonathan-douglas.pdf` no repositório.
- Status/Resultado:
  - [x] Card `id: 5` (`Banco Inter — Serviços Financeiros`) adicionado e card `id: 3` (`Nava | Tech for Business`) ajustado em `data/projects.json`
  - [x] Build (`npm.cmd run build`), auditorias e smoke test Playwright (5 cards, desktop/mobile, PT/EN/ES) verdes
  - [x] Commit (incluindo `curriculo-jonathan-douglas.pdf`), push e deploy GitHub Pages concluídos

## 2026-12-01 — Ampliar descrição e badges da Nava no portfólio

- Objetivo: Atualizar descrição e competências do card `Nava | Tech for Business` (`id: 3`) para refletir toda a experiência full stack, competências técnicas, perfil colaborativo e prontidão para novos clientes.
- Status/Resultado:
  - [x] `data/projects.json` (`id: 3`, PT-BR/EN/ES) e `index.html` (`asset-version`: `2026-12-01-4`) atualizados
  - [x] `npm.cmd run build`, auditorias e smoke test Playwright verdes

## 2026-12-01 — Criar e versionar currículo ATS em inglês

- Objetivo: Gerar `resume-jonathan-douglas.pdf` 100% fiel à versão em português (`curriculo-jonathan-douglas.pdf`) em padrão ATS e versionar no repositório.
- Status/Resultado:
  - [x] `resume-jonathan-douglas.pdf` gerado via Chrome headless (2 páginas A4, 100.591 bytes) e validado via leitura/OCR
  - [x] Commit e push para `origin/main` concluídos

## 2026-12-01 — Atualizacao do card Preflight Prompt e blindagem multiplataforma de governanca

- Objetivo: Atualizar a descricao trilingue (`pt-BR`, `en`, `es`) e tecnologias do projeto `Preflight Prompt` em `data/projects.json` e sincronizar o toolkit de governanca multiplataforma no `portfolio`.
- Plano de execucao:
  1. Atualizar `data/projects.json` (id: 4) com a nova arquitetura generica, multiplataforma e multi-agente do `preflight-prompt`.
  2. Remover caminhos pessoais de estacao (`opencode.json`, instrucoes raiz e `governance-audit-loop`) e adicionar `.gitattributes`.
  3. Sincronizar skills 3-vias (`sync-skills.py`), regenerar artefatos (`npm run build`) e validar com `python scripts/validate.py --mode full`.
- Evidencias esperadas: `validate-full PASSED`, `audit-compliance.py` = `100`, `verify-precedence.py` = `0`, `npm run build` e `verify:metadata:artifact` verdes.
- Status/Resultado:
  - [x] `data/projects.json` atualizado em `pt-BR`, `en` e `es`
  - [x] Governanca, skills 3-vias e `.gitattributes` sincronizados sem paths fixos
  - [x] Build estatico, artefato Pages e `validate-full` validados com zero findings
