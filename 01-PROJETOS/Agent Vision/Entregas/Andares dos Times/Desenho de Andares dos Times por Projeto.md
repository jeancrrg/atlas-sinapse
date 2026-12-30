---
tipo: desenho
projeto: agent-vision
status: planejado
criado: 2026-12-30
atualizado: 2026-12-30
origem: team-floors
commits: []
tags: []
---

# Desenho de Andares dos Times por Projeto

Título anterior: Desenho de team-floors (entrega 1).

> Aprovado na aprovação 1 (2026-12-30). Requisitos: [[Requisitos de Andares dos Times por Projeto]]. Tarefas: [[Tarefas de Andares dos Times por Projeto]]. Fonte: architect-agent, ux-agent e security-agent.

## Resumo

O site recebe a raiz só para configurar ou remover e depois guarda só o acesso à `agent-vision/`. Hooks das três entregas entram já na entrega 1, porque hook novo exige escolher a raiz outra vez. Contrato segue na versão 1, com campos e tipos novos.

## Módulos afetados

- Contrato e coletor.
- Domínio: esperas em `session-waits.ts`, time, cor por ordem de aparição módulo 12.
- Instalação: `project-setup.ts` no lugar de `monitoring-installer.ts`.
- Catálogo e migração.
- Leitura ao vivo.
- Telas de projetos, bloqueios, configuração, cena e Ao vivo.
- Saem: `describe-project.ts`, `team-names.ts`, `line-diff.ts`, contagem de agentes, estado `never_called`, escolha de linhas do `.gitignore`.

## Contratos

- Hooks em `.claude/settings.local.json` com comando `node` e `args` `["${CLAUDE_PROJECT_DIR}/agent-vision/collector.mjs", "<Evento>"]`, `timeout` 5.
- Eventos: SessionStart, UserPromptSubmit, SubagentStart, SubagentStop, Stop, SessionEnd, PreToolUse (Agent|AskUserQuestion), PostToolUse (Agent), PermissionRequest, PostToolBatch, Interrupt, StopFailure.
- Hooks próprios reconhecidos por argumento exatamente igual.
- JSONL: `session_start` ganha `agentType`; `turn_stop` ganha `runningAgents`.
- Tipos novos, todos com enums fechados: `wait_start` (`kind` permission, question ou plan; `agentId`), `tool_batch` (`agentId`), `interrupt` (`origin`, `reason`), `turn_failed` (`error`).
- Nunca se grava entrada ou nome de ferramenta, pergunta, plano, resposta ou caminho.

## Dados

- IndexedDB com `{ id, name, handle, hooksVersion, collector { version, content }, setup }`.
- O texto guardado só classifica desatualizado ou alterado; nunca é gravado em disco.
- Acesso antigo à `.claude` é apagado, mantendo `id` e nome.
- Leitura do dia: corte no mais antigo entre o início do dia e 12 h atrás.
- Limites: linha até 4096 bytes, arquivo 32 MiB, total 64 MiB, 500 arquivos, stdin do coletor 16 MiB.
- Ordem de configurar: validar em leitura e mostrar prévia; pedir escrita; reler; `.gitignore` com `*`; coletor, relido e comparado; `.bak`; gravar settings relendo o original antes de fechar; conferir e apagar o `.bak`; guardar só a pasta filha.
- Remover: settings primeiro, coletor só depois de confirmar a ausência dos hooks; arquivos do histórico um a um.

## Telas

- Projetos; prévia; conclusão; recusas e erros.
- Painéis de estado: acesso expirado, pasta não encontrada, precisa configurar de novo, não configurado, coletor alterado, coletor ausente, aba antiga.
- Configuração (antiga Monitoramento); remover.
- Ao vivo com Projeto > Time > Sessão.
- "Aguardando" passa a "Esperando agentes".
- Faixa quando arquivos não são lidos por limite.
- Não há prancha para as telas novas.

## Dependências novas

Nenhuma.

## Riscos

### Aceitos pelo usuário

- Site adulterado lê o projeto inteiro, inclusive `.env`, ao receber a raiz, e grava nele após Configurar.
- Escrita em `agent-vision/` dura até fechar a última aba.
- A regra de proteção não cobre scripts de terminal.
- Instalação antiga segue coletando sem aviso.
- A descrição da chamada é texto livre de até 200 caracteres.
- Projeto clonado pode trazer eventos falsos.
- No Windows, sessão em subpasta ou worktree não é registrada.
- RNF10 não cumprido a partir de 500 chamadas.

### Condições de segurança

- Hooks só apontam para coletor idêntico ao embutido.
- Atualizar e restaurar gravam sempre o embutido.
- Qualquer remoção apaga o `.bak`, inclusive o que sobrou de falha.
- Aba antiga tem saída e não esconde coletor alterado.
- Escrita na pasta filha só no clique.
- Teste manual de link simbólico e junção no Chrome e Edge antes de liberar.
- Documentar a remoção manual da instalação antiga.
- Para a hospedagem futura: origem dedicada, HSTS, cabeçalhos por rota e hash dos arquivos.

### Não validado

- Hooks em sessão interativa (V-01).
- Gravação em `.claude` e reautorização da pasta filha no Chrome real.
- Efeito da regra `deny`.
- Contraste e encaixe em 1280 px.

## ADRs

- [[Pasta do Projeto e Hooks Locais]] (ADR-022)
- [[Hooks e Eventos de Espera]] (ADR-023)
- [[Time e Sessão Só por Eventos]] (ADR-024)
