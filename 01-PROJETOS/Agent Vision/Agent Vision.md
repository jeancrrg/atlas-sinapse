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

# Agent Vision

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

- team-floors (branch `feature/team-floors`): aprovação 1 da entrega 1 dada em 2026-12-30; nenhum código escrito. Retomar por [[Retomada de Andares dos Times]]. Ver também [[Requisitos de Andares dos Times por Projeto]], [[Desenho de Andares dos Times por Projeto]], [[Tarefas de Andares dos Times por Projeto]] e [[Uso de Andares dos Times]].

remove-unused-tabs entregue, com PR para a master aberto pelo usuário. Correção do CI nos commits bed96be e efabcbf.

## Pendências

- O destino ao reabrir o app segue no Monitoramento.
- `e2-team.md` e `e6-history.md` ainda citam Histórico.
- ADR-020 aguarda decisão do usuário.
- Teste de sobreposição de etiquetas com nomes longos.

## Links principais

- Perfil: [[Perfil do Agent Vision]]
- Módulo de navegação: [[Navegação]]
- Aprendizados: [[Modo Dev Mostra Projeto de Demonstração]], [[Verificação de Formato Falhando na Master]], [[Falha de Largura de Texto no Linux]], [[Tecla Enviada Antes de Abrir o Diálogo]], [[Rodar CI Completo no Linux Antes do Push]]
- Entrega remove-unused-tabs: [[Requisitos de Remoção de Abas sem Uso]], [[Desenho de Remoção de Abas sem Uso]], [[Tarefas de Remoção de Abas sem Uso]]
- Entrega team-floors (entrega 1 aprovada, planejada): [[Retomada de Andares dos Times]] (ponto de retomada), [[Requisitos de Andares dos Times por Projeto]] (requisitos), [[Desenho de Andares dos Times por Projeto]] (desenho), [[Tarefas de Andares dos Times por Projeto]] (tarefas), [[Uso de Andares dos Times]] (uso da plataforma, rascunho)
- Decisões de team-floors (aceitas, ainda não entregues): [[Pasta do Projeto e Hooks Locais]] (ADR-022), [[Hooks e Eventos de Espera]] (ADR-023), [[Time e Sessão Só por Eventos]] (ADR-024)
- Histórico substituído de team-floors: [[Decisões de Andares dos Times]], [[Leitura de Subpastas do Time Global]] (ADR nunca aceito), [[Requisitos de Andares dos Times]], [[Desenho de Andares dos Times]], [[Tarefas de Andares dos Times]]
- Índice de projetos: [[Índice de Projetos]]
