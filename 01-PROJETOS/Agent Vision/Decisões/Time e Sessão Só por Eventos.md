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

# ADR-024: Time e Sessão Só por Eventos

Título anterior: ADR-024: Projeto, time e sessão só por eventos.

Situação da decisão: aceita na aprovação 1 (2026-12-30), ainda não entregue. Número previsto no repositório. Ver [[Desenho de Andares dos Times por Projeto]].

## Contexto

Não há mais acesso aos arquivos de agentes.

## Decisão

Time pelo orquestrador, agentes pelas chamadas, cor por ordem, corte do dia ou 12 h, limites de leitura.

## Alternativas descartadas

- `team.json`.
- Manter o corte de 30 min.

## Consequências

- (+) Nenhum arquivo do usuário lido.
- (-) Agente nunca chamado não aparece.
- (-) Mais arquivos na abertura.

## O que substitui

Nada; revisa os ADRs 014, 016 e 019 do repositório.
