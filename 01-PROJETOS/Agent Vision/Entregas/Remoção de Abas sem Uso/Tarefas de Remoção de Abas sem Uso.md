---
tipo: tarefas
projeto: agent-vision
status: confirmado
criado: 2026-12-29
atualizado: 2026-12-29
origem: remove-unused-tabs
commits: [80fe546, f27e434, b755359, 07dc45a, bed96be, efabcbf]
tags: []
---

# Tarefas de Remoção de Abas sem Uso

Requisitos: [[Requisitos de Remoção de Abas sem Uso]]. Desenho: [[Desenho de Remoção de Abas sem Uso]].

| Tarefa | Dono | Módulo | Arquivos | Depende de | Critério | Commit previsto | Situação | Commit feito |
|---|---|---|---|---|---|---|---|---|
| T1 | frontend-agent | raiz | `layout.tsx`, `routes.tsx`, `live.tsx`, `texts.ts`, `app.test.tsx`, `live.test.tsx`, `project-gate.test.tsx`, `e2e/app-shell.spec.ts`, `e2e/live.spec.ts`, `e2e/live-real-harness.ts` | nenhuma | CA-01 a CA-09 | feat: remove history and monitoring tabs | implementada | 80fe546 |
| T2 | frontend-agent (unitários) e qa-agent (E2E) | raiz | `app.test.tsx`, `e2e/app-shell.spec.ts`, `e2e/live.spec.ts` | T1 e aprovação 2 | CA-01, CA-02, CA-06, CA-07, CA-08 | chore: add project navigation tests | implementada | b755359 |
| T3 | docs-agent | raiz | `docs/user-stories/e3-monitoring.md`, `docs/refinements/implementation-plan.md` | T1 | CA-10, CA-11 | chore: update navigation docs | implementada | 07dc45a |
| T4 | frontend-agent | raiz | `src/domain/call-changes.test.ts`, `src/domain/call-tree.test.ts`, `src/domain/session.test.ts`, `src/ui/kit/agent-popover/agent-popover.test.tsx` | nenhuma | `format:check` passa no projeto inteiro, só com mudança de formatação | chore: format test files | implementada | f27e434 |
| T5 | frontend-agent | raiz | `src/ui/scene/office-labels.ts`, `src/ui/scene/office-labels.test.ts`, `src/ui/scene/scene-labels/scene-labels.test.tsx` | nenhuma | CA-12 | fix: prevent clipped robot names in the office | implementada | bed96be |
| T6 | qa-agent | raiz | `e2e/projects.spec.ts` | nenhuma | CA-13 | chore: wait for the name dialog before cancelling | implementada | efabcbf |

Situação: `planejada`, `implementada` ou `cancelada`.

T4 é uma tarefa extra, autorizada pelo usuário na aprovação 2.
