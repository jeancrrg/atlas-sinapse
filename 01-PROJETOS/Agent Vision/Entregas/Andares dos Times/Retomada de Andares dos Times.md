---
tipo: requisitos
projeto: agent-vision
status: planejado
criado: 2026-12-30
atualizado: 2026-12-30
origem: team-floors
commits: []
tags: []
---

# Retomada de Andares dos Times

> Ponto de partida da próxima sessão. Aprovação 1 da entrega 1 dada em 2026-12-30.

Notas da demanda: [[Requisitos de Andares dos Times por Projeto]] (requisitos), [[Desenho de Andares dos Times por Projeto]] (desenho da entrega 1), [[Tarefas de Andares dos Times por Projeto]] (tarefas da entrega 1) e [[Uso de Andares dos Times]] (uso da plataforma).

ADRs: [[Pasta do Projeto e Hooks Locais]] (022), [[Hooks e Eventos de Espera]] (023) e [[Time e Sessão Só por Eventos]] (024).

Fonte: conversa com o usuário em 2026-12-30 e levantamento do product-agent na mesma data. Onde indicado, código e documentos do repositório.

## Onde paramos

- Aprovação 1 da entrega 1 dada em 2026-12-30.
- Nenhum código escrito.
- Branch `feature/team-floors`, já criada, igual à master e ao remoto (commit a3366ac), sem alterações locais em 2026-12-30.
- `gh` não está instalado: no fim, push após a aprovação 3 e título e descrição do PR entregues ao usuário. Não foi possível verificar PRs abertos.
- Acionamentos usados até a gravação anterior: 4 de 35.

## Próximos passos

1. T1, T2 e T3 ([[Tarefas de Andares dos Times por Projeto]]).
2. Em paralelo, V-01 com o usuário (teste interativo dos hooks).
3. Depois, T4 a T8.
4. Revisão.
5. Aprovação 2.
6. Testes.
7. Aprovação 3.

## Decisões do usuário

1. A plataforma funciona por projeto. Visualização: Projeto > Time > Sessão. Mesmo processo para time global, do projeto ou misto.
2. O time só aparece quando atua, a partir dos eventos. Sem elenco parado, `team.json`, `config.json`, escolha entre global e projeto, nem leitura dos arquivos de agentes.
3. O usuário seleciona a raiz do projeto no site e clica em Configurar, sem terminal. O site cria `agent-vision/` na raiz do projeto e registra os hooks em `.claude/settings.local.json`, junto com a regra de proteção.
4. O usuário aceitou que o site acesse a raiz somente para configurar e remover. Na `.claude`, o site mexe só em `settings.local.json`. Depois, guarda só o acesso a `agent-vision/`.
5. Todos os arquivos da plataforma ficam em `agent-vision/`, fora do git; os hooks são a exceção, por exigência do Claude Code.
6. Hospedagem: site estático na VPS da Hostinger, com HTTPS, no lugar da Vercel. O deploy é do usuário. Os dados ficam no computador dele.
7. Copiar os agentes globais para cada projeto foi descartado.
8. A definição anterior (monitoramento global instalado por terminal, seleção de subpastas da `.claude`) foi substituída.

### Propostas a confirmar formalmente na aprovação 1

Apresentadas no resumo ao usuário, que mandou seguir para os requisitos.

- Time identificado pelo orquestrador da sessão, com dado novo no evento de início. Sem orquestrador definido, aparece como "Orquestrador". O app não distingue agente global de agente do projeto.
- O agente entra no escritório ao ser chamado e fica como concluído até o fim da sessão. Sem sessão, escritório vazio.
- Não gravar pedidos, respostas, código nem instruções; só a descrição curta de cada chamada.
- MVP: Ao vivo, "Aguardando você" e Resumo de chamadas e tokens.
- Fora do MVP: tela Time, "nunca chamado", edição de instruções, modo apresentação, acesso por outro dispositivo.

## Arquivos e quem cria

| Arquivo | Quem cria | Quando |
|---|---|---|
| `agent-vision/.gitignore` | Site | Na configuração; ignora a pasta toda |
| `agent-vision/collector.mjs` | Site | Na configuração e ao atualizar |
| `agent-vision/settings.local.json.bak` | Site | Temporário: antes de alterar o original, se ele existir; apagado após a conferência |
| `agent-vision/events/<sessão>.jsonl` | Coletor | Durante as sessões |
| `agent-vision/collector-errors.log` | Coletor | Só se houver falha |
| `.claude/settings.local.json` | Site cria ou acrescenta linhas | Na configuração |

## Por que não há team.json

Ele responderia "quem existe no time", para mostrar agentes parados. Como o time só aparece quando atua, os eventos bastam. Perde-se a descrição, as ferramentas e quem nunca foi chamado.

## Dúvidas respondidas

D1 a D4 e a divisão em entregas (D5) foram respondidas. Ver "Dúvidas resolvidas" em [[Requisitos de Andares dos Times por Projeto]].

## Entregas

| Ordem | Critérios |
|---|---|
| 1 | CA-01 a CA-38, CA-47 a CA-49 e CA-59 |
| 2 | CA-39 a CA-43 e CA-50 a CA-58 |
| 3 | CA-44 a CA-46 |

Cada entrega tem PR próprio.

## Riscos e itens NÃO VALIDADOS

- Não se sabe se há hook que marque início e fim de cada espera do usuário; os hooks de ferramenta atuais só cobrem Agent. Sem isso, CA-39 a CA-43 mudam.
- `agent_type` no SessionStart: visto só nas fixtures do spike, em modo não interativo no Windows. Faltam sessão interativa, retomada, limpeza e Linux.
- No Chrome real: gravar em `.claude` a partir da raiz e reabrir o projeto guardando só o acesso a `agent-vision/`.
- Durante a configuração, a permissão do Chrome alcança o projeto inteiro, inclusive o `.env`; o limite é do código do app. Site adulterado na VPS poderia gravar hook malicioso.
- Se `settings.local.json` não estiver ignorado pelo git, pode ser commitado e levar a colegas hooks sem coletor. O site só avisa.
- Depois de descartar a raiz, o app não consegue conferir se os hooks ainda existem.
- Sessão aberta em subpasta ou em outro worktree não é registrada.
- Hooks novos exigem a raiz outra vez: fechar o conjunto de hooks antes da entrega 1.
- Faltam pranchas de design para escolher a raiz, seletor de Time, "Aguardando você", remover e formato antigo. O estado "Aguardando" que já existe precisa de nome distinto.
- 12 cores para 13 especialistas do squad: repetir a partir do 13º.
- RNF10 (desempenho) não é cumprido a partir de 500 chamadas; o ADR-020 aguarda decisão do usuário.
- Os documentos do repositório ainda descrevem o time de desenvolvimento antigo, já removido, e a Vercel.
