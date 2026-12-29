---
tipo: aprendizado
projeto: agent-vision
status: confirmado
criado: 2026-12-29
atualizado: 2026-12-29
origem: remove-unused-tabs
commits: [bed96be]
tags: []
---

# Texto que cabe no Windows aparece cortado no Linux

## Problema

Texto que cabe no Windows aparece cortado no Linux, e o E2E falha só no CI.

## Causa

O Chromium no Linux do CI arredonda a largura de cada letra para pixel inteiro. "gamma" em Pixelify Sans 600 a 10 px mede 34,52 px no Windows e 36 px no Linux, com 35 px reservados.

## Solução

Reservar a largura da letra mais larga medida nos dois sistemas (8 px).

## Como evitar

Medir texto de largura estimada também em Linux e não deixar folga menor que 1 px.

## Quando se aplica

Rótulos com largura calculada por número de letras, como os da cena do escritório.
