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

# Rodar CI Completo no Linux Antes do Push

## Problema

A falha de E2E só apareceu no PR da demanda remove-unused-tabs.

## Causa

Causa provável, não confirmada no histórico do GitHub: o CI roda `format:check` antes do E2E e parava ali.

## Solução

Rodar o E2E completo em Linux antes do push, em contêiner Playwright da mesma versão, com Node do `.nvmrc` e `CI=1`.

## Como evitar

Repetir a sequência inteira do CI localmente.

## Quando se aplica

Mudanças que dependem do CI do agent-vision.
