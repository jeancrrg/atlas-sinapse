---
tipo: adr
projeto: agent-vision
status: planejado
criado: 2026-12-30
atualizado: 2026-12-30
origem: team-floors
commits: []
tags: []
---

# ADR-023: Hooks e Eventos de Espera

Situação da decisão: aceita na aprovação 1 (2026-12-30), ainda não entregue. Número previsto no repositório. Pode mudar conforme a V-01. Ver [[Desenho de Andares dos Times por Projeto]].

## Contexto

Nenhum hook marca o instante da aprovação.

## Decisão

Abrir a espera em PermissionRequest e PreToolUse de AskUserQuestion, fechar pelo lote (PostToolBatch) e pelos eventos de fim; todos os hooks já na entrega 1.

## Alternativas descartadas

- PostToolUse em todas as ferramentas.
- Hooks só na entrega 2.
- Contrato versão 2.

## Consequências

- (+) Uma só configuração.
- (-) Um processo e uma linha por lote.
- (-) Comando longo aprovado mantém a espera.

## O que substitui

Nada; revisa os ADRs 004 e 010 do repositório.
