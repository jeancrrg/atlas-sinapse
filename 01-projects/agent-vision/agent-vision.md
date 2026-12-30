---
tipo: projeto
projeto: agent-vision
status: confirmado
criado: 2026-12-29
atualizado: 2026-12-30
origem: remove-unused-tabs
commits: [80fe546, f27e434, b755359, 07dc45a, bed96be, efabcbf]
tags: []
---

# agent-vision

## Resumo

App web estático (SPA React + TypeScript), sem backend, que lê a pasta `.claude` de um projeto e mostra ao vivo o trabalho dos agentes do Claude Code. Um coletor Node.js embutido, instalado como hook, grava os eventos em JSONL.

## Estado do MVP

Em desenvolvimento, sem deploy.

- Fases 0 a 3: entregues, com validações manuais pendentes.
- Design system: DS1 e DS2 entregues; DS3 parcial, com as abas e rotas removidas (falta conferir o cabeçalho com a prancha, abrir a Instalação pelo estado do projeto e os estados vazios e de erro da prancha Estados); DS4 pendente.
- Fase 4: parcial (US-01 pronta).
- Fase 5 (ao vivo): funciona com projeto real, mas não concluída. RNF10 não cumprido a partir de 500 chamadas na medição de 2026-12-11; ADR-020 aguardando decisão do usuário.
- Fase 5b: fatia 1 de 5 entregue.
- Fases 6 e 7: não iniciadas.

## Demandas abertas

- team-floors (branch `feature/team-floors`): aprovação 1 da entrega 1 dada em 2026-12-30; nenhum código escrito. Retomar por [[team-floors-resume]]. Ver também [[team-floors-project-requirements]], [[team-floors-project-design]], [[team-floors-project-tasks]] e [[team-floors-usage]].

remove-unused-tabs entregue, com PR para a master aberto pelo usuário. Correção do CI nos commits bed96be e efabcbf.

## Pendências

- O destino ao reabrir o app segue no Monitoramento.
- `e2-team.md` e `e6-history.md` ainda citam Histórico.
- ADR-020 aguarda decisão do usuário.
- Teste de sobreposição de etiquetas com nomes longos.

## Links principais

- Perfil: [[agent-vision-profile]]
- Módulo de navegação: [[navigation]]
- Aprendizados: [[dev-mode-shows-demo-project]], [[format-check-failing-on-master]], [[linux-rounds-glyph-width]], [[e2e-key-sent-before-dialog-opens]], [[run-full-ci-sequence-on-linux-before-push]]
- Entrega remove-unused-tabs: [[remove-unused-tabs-requirements]], [[remove-unused-tabs-design]], [[remove-unused-tabs-tasks]]
- Entrega team-floors (entrega 1 aprovada, planejada): [[team-floors-resume]] (ponto de retomada), [[team-floors-project-requirements]] (requisitos), [[team-floors-project-design]] (desenho), [[team-floors-project-tasks]] (tarefas), [[team-floors-usage]] (uso da plataforma, rascunho)
- Decisões de team-floors (aceitas, ainda não entregues): [[project-folder-and-local-hooks]] (ADR-022), [[wait-hooks-and-events]] (ADR-023), [[event-only-team-and-session]] (ADR-024)
- Histórico substituído de team-floors: [[team-floors-decisions]], [[global-team-subfolder-read-access]] (ADR nunca aceito), [[team-floors-requirements]], [[team-floors-design]], [[team-floors-tasks]]
- Índice de projetos: [[projects-index]]
