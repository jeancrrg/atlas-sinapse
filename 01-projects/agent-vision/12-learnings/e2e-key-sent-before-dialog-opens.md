---
tipo: aprendizado
projeto: agent-vision
status: confirmado
criado: 2026-12-29
atualizado: 2026-12-29
origem: remove-unused-tabs
commits: [efabcbf]
tags: []
---

# Teste E2E instável ao fechar diálogo com Esc

## Problema

Teste E2E instável ao fechar diálogo com Esc.

## Causa

A tecla era enviada antes de o diálogo abrir, se perdia, e o diálogo abria depois.

## Solução

Esperar o diálogo visível e o campo focado antes da tecla.

## Como evitar

Em E2E, sempre esperar o estado aberto antes de enviar tecla.

## Quando se aplica

Diálogos que abrem depois de operação assíncrona.
