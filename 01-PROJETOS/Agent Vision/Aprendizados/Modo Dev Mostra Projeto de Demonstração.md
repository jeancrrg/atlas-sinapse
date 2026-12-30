---
tipo: aprendizado
projeto: agent-vision
status: confirmado
criado: 2026-12-29
atualizado: 2026-12-29
origem: remove-unused-tabs
commits: []
tags: []
---

# Modo Dev Mostra Projeto de Demonstração

## Problema

`npm run dev` não mostra projeto real.

## Causa

Em desenvolvimento o app usa a pasta fictícia da demonstração.

## Solução

Para projeto real, usar `npm run build` e `npm run preview`.

## Como evitar

Escolher o comando conforme o que se quer testar.

## Quando se aplica

Teste manual do agent-vision.
