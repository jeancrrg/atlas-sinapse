---
tipo: tarefas
projeto: agent-vision
status: substituido
criado: 2026-12-29
atualizado: 2026-12-29
origem: team-floors
commits: []
tags: []
---

# Tarefas de Andares dos Times

> Substituídas antes da implementação. As tarefas da definição aprovada em 2026-12-29 ("uma pasta `.claude` = um time") foram canceladas; a tabela é histórico. Ver [[Decisões de Andares dos Times]], que lista o que é aproveitável.

| Tarefa | Dono | Módulo | Arquivos | Depende de | Critério | Commit previsto | Situação | Commit feito |
|---|---|---|---|---|---|---|---|---|
| T1 (recusar nome repetido) | frontend-agent | . | `src/application/project-catalog.ts` | nenhuma | CA-29, CA-08 | feat: reject duplicate team names | cancelada | |
| T2 (textos de time e selo) | frontend-agent | . | `src/ui/texts.ts`, `demo-project.ts`, testes existentes | nenhuma | CA-07, CA-09 a CA-12, CA-24 | feat: rename projects to teams in the interface | cancelada | |
| T3 (carregando, erro, sem sessão) | frontend-agent | . | `screens/state-panel/*`, `project-gate.*`, `live.*`, `state/use-live-snapshot.ts`, `state/projects-context.ts` | T2 | CA-20 a CA-23, CA-27, CA-28 | feat: add shared loading and error states | cancelada | |
| T4 (destino por estado) | frontend-agent | . | `screens/project-entry/*`, `shell/routes.tsx`, `support.ts`, `project-card.*`, `projects.tsx` | T3 | CA-15 a CA-18, CA-25 | feat: open a team by its monitoring state | cancelada | |
| T5 (sem time e erro no diálogo) | frontend-agent | . | `projects.tsx`, `projects.module.css` | T1, T2, T4 | CA-19, CA-29 | feat: add empty team state and duplicate name error | cancelada | |
| T6 (barra Time e Sessão) | frontend-agent | . | `filter-bar.*`, `select-field.*`, `live.tsx`, `texts.ts` | T3, T4 | CA-01 a CA-06 | feat: switch teams from the live filter bar | cancelada | |

Situação: `planejada`, `implementada` ou `cancelada`.
