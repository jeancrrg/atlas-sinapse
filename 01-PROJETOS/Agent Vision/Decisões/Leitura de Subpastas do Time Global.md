---
tipo: adr
projeto: agent-vision
status: substituido
criado: 2026-12-29
atualizado: 2026-12-30
origem: team-floors
commits: []
tags: []
---

# ADR (número a definir): Leitura de Subpastas do Time Global

Título anterior: ADR (número a definir): Time global com monitoramento global e leitura restrita a subpastas.

Situação da decisão: substituído (nunca foi aceito). Motivo: o usuário optou pelo modelo por projeto em 2026-12-30. Ver [[Retomada de Andares dos Times]].

## Contexto

O app foi pensado para ver o time de cada aplicação. Depois o usuário passou a ter um time global, genérico e independente de stack, em `~/.claude/agents`, que atua em qualquer aplicação. Ver [[Decisões de Andares dos Times]].

## Decisão

- Separar time (quem trabalha; vira o andar) de projeto (onde trabalha; detalhe da sessão).
- O navegador seleciona só as subpastas `.claude\agents` (lê o time) e `.claude\agent-vision` (lê os eventos), nunca a `.claude` inteira do usuário. Somente leitura.
- O monitoramento é global, ligado por um comando rodado uma vez no terminal. A `.claude\agent-vision` é selecionada uma única vez e vale para todos os times.
- Dentro de `agents` há apenas os arquivos `.md` dos agentes, sem subpastas.
- Times de projeto (`.claude\agents` de um projeto) entram junto com o time global.

## Alternativas descartadas

- Uma pasta `.claude` por projeto = um time.
- Selecionar a `.claude` inteira: risco de deixar token de login, conversas e settings ao alcance.
- Manter a instalação por projeto.
- Subpasta de `agents` por time.

## Consequências

- A instalação passa a ser por comando.
- O coletor roda em todas as sessões.
- O hook usa um caminho fixo, em vez de um arquivo do repositório aberto.
- O acesso é somente leitura.

## O que substitui

Substitui em parte o ADR-017 do repositório, quando este ADR for aceito.
