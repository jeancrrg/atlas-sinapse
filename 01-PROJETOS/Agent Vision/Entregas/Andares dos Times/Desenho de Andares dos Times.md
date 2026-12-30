---
tipo: desenho
projeto: agent-vision
status: substituido
criado: 2026-12-29
atualizado: 2026-12-29
origem: team-floors
commits: []
tags: []
---

# Desenho de Andares dos Times

> Substituído antes da implementação. O desenho da definição aprovada em 2026-12-29 ("uma pasta `.claude` = um time") não vale mais; o conteúdo abaixo é histórico. Ver [[Decisões de Andares dos Times]], que lista o que é aproveitável.

## Resumo

A rota índice `/p/:id`, dentro do `ProjectGate` (`project-entry`), é a única porta de entrada:

- `installed` ou demo: `ao-vivo`.
- `not_installed`, `outdated`, `problem` ou falha: `monitoramento`.

Todos os caminhos apontam para `/p/:id`.

## Módulos afetados

- `src/application/project-catalog.ts`
- `src/ui/`
- `src/adapters/fs-memory/demo-project.ts`
- `e2e/`
- `sandbox/measure-live.mjs`
- Documentação

## Contratos

- `AddResult` ganha `{ status: 'duplicate_name' }`, verificado antes de pedir permissão.
- `GateProject` = `OpenedProject` + `reopen()`.
- `useLiveSnapshot` devolve `{ view, announcements }` e trava no erro.
- Painéis comuns `StatePanel` e `LoadingPanel` em `src/ui/screens/state-panel/`.
- `FilterBar` com `SelectField` "Time" (confirm) e Sessão.

## Dados

Sem mudança de formato nem migração.

## Telas

- Andar: link principal (abre o time) e link "Configurar monitoramento".
- Sem time: `EmptyState` na tela inicial.
- Sem sessão: escritório apagado e botão "Trocar de time".
- Diálogo: mantém aberto com erro de nome repetido (`role="alert"`, `aria-invalid`, foco no campo).
- A tela inicial passa a se chamar "Times".

## Dependências novas

Nenhuma.

## Riscos

- Baixo impacto de segurança.
- Duas abas podem gravar o mesmo nome.
- Segundo link no andar em 1280px: não validado.
- Pranchas exportadas continuam com "Projeto".

## ADRs

Nenhum. O desenho substitui a decisão D3 do plano (Time como botão não clicável).
