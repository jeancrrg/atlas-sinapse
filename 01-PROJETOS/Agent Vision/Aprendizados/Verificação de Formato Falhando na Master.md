---
tipo: aprendizado
projeto: agent-vision
status: confirmado
criado: 2026-12-29
atualizado: 2026-12-29
origem: remove-unused-tabs
commits: [f27e434]
tags: []
---

# Verificação de Formato Falhando na Master

## Problema

O `format:check` falhava na master em 4 arquivos de teste, o que deixaria o PR vermelho.

## Causa

Arquivos commitados sem passar pelo Prettier (a origem exata não foi investigada).

## Solução

Arquivos formatados no commit f27e434.

## Como evitar

Rodar `npm run format:check` antes de cada commit.

## Quando se aplica

Todo commit no agent-vision.
