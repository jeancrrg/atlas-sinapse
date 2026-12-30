---
tipo: tarefas
projeto: agent-vision
status: planejado
criado: 2026-12-30
atualizado: 2026-12-30
origem: team-floors
commits: []
tags: []
---

# Tarefas de Andares dos Times por Projeto

Título anterior: Tarefas de team-floors (entrega 1).

> Requisitos: [[Requisitos de Andares dos Times por Projeto]]. Desenho: [[Desenho de Andares dos Times por Projeto]].

| Tarefa | Dono | Módulo | Arquivos | Depende de | Critério | Commit previsto | Situação | Commit feito |
|---|---|---|---|---|---|---|---|---|
| T1 (acesso seguro a pastas) | backend-agent | agent-vision | `src/ports/{folder-picker,project-folder}.ts`, `src/adapters/fs-access/*`, `src/adapters/fs-memory/memory-project-folder.ts`, `eslint.config.js`, `.prettierignore` | nenhuma | CA-05, 15, 18 | feat: add guarded folder access | planejada | |
| T2 (limites de leitura e cor por ordem) | backend-agent | agent-vision | `src/domain/{event-lines,project-session,session,team-roster,agent-look}.ts` | T1 | CA-30, 31, 38 | feat: bound event parsing and order agent colors | planejada | |
| T3 (escritório pelos eventos) | frontend-agent | agent-vision | `src/ui/scene/*`, `src/ui/viz/{call-tree,call-detail,team-roster}`, `src/ui/kit/agent-avatar`, `src/ui/format.ts`, `texts.ts`, `live.tsx` | T2 | CA-27 a 31, 33, 38 | feat: draw office from session events | planejada | |
| T4 (eventos de time e espera) | backend-agent | agent-vision | `src/contract/*`, `src/collector/{normalize,main}.ts`, `src/domain/{session-waits,project-session,session}.ts` | T2, V-01 | CA-29, 34, 47, 49 | feat: record and project waits and team | planejada | |
| T5 (instalação pela raiz) | backend-agent | agent-vision | `src/application/install/*` (novo `project-setup.ts`), remove em `fs-access-project-folder.ts` e `memory-project-folder.ts` | T1, V-01 | CA-01 a 04, 11 a 16, 20, 21, 23 | feat: install from project root | planejada | |
| T6 (catálogo, migração e leitura do dia) | backend-agent | agent-vision | `project-catalog.ts`, `src/application/live/*`, `src/worker/live.worker.ts`, `src/ports/live-feed.ts`, `live-worker-feed.ts`, `demo-*.ts`, `src/main.tsx`; remove `describe-project.ts`, `team-names.ts`, `monitoring-installer.ts`, `line-diff.ts` | T4, T5 | CA-05 a 12, 17 a 19, 22, 24 a 26, 35, 59 | feat: keep access only to agent-vision | planejada | |
| T7 (telas de configuração) | frontend-agent | agent-vision | `src/ui/screens/{projects,project-card,project-gate,monitoring}`, `src/ui/kit/diff-view`, `src/ui/state/use-project.ts`, `texts.ts` | T3, T6 | CA-01, 07 a 25, 59 | feat: add project setup screens | planejada | |
| T8 (Ao vivo com filtro por time) | frontend-agent | agent-vision | `live.tsx`, `filter-bar`, `routes.tsx`, `layout.tsx`, `texts.ts`, `src/domain/team-roster.ts` | T7 | CA-27, 32, 35 a 37 | feat: filter live view by team | planejada | |

Situação: `planejada`, `implementada` ou `cancelada`.

## Observações

- CA-06 fica com T6; CA-48 não exige código.
- V-01 é o teste interativo dos hooks, feito pelo usuário antes de T4 e T5.
- A verificação de tipos dos testes quebra desde T1 e volta na etapa de testes; o PR só abre depois.
- Testes novos e documentação têm commits próprios.
