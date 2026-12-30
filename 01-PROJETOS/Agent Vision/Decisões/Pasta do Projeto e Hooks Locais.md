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

# ADR-022: Pasta do Projeto e Hooks Locais

Título anterior: ADR-022: Pasta agent-vision/ na raiz e hooks em settings.local.json.

Situação da decisão: aceita na aprovação 1 (2026-12-30), ainda não entregue. Número previsto no repositório. Ver [[Desenho de Andares dos Times por Projeto]].

## Contexto

Acesso permanente à `.claude` expõe mais que o necessário e `settings.json` é versionado.

## Decisão

Raiz só para configurar e remover, acesso guardado só à pasta filha, coletor conferido por conteúdo, cópia temporária, regra `deny`.

## Alternativas descartadas

- Manter a `.claude`.
- Guardar a raiz.
- Pedir a pasta filha num segundo seletor.

## Consequências

- (+) Acesso mínimo.
- (-) Hooks novos pedem a raiz.
- (-) Worktree e subpasta no Windows sem registro.
- (-) O site não vê hooks apagados à mão.
- (-) Coletor fora da proteção de caminho da `.claude`.

## O que substitui

Substitui os ADRs 017 e 021 do repositório; revisa 002, 003 e 013.
