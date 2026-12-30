---
tipo: requisitos
projeto: agent-vision
status: substituido
criado: 2026-12-29
atualizado: 2026-12-30
origem: team-floors
commits: []
tags: []
---

# Decisões de Andares dos Times

> Substituída em 2026-12-30 por [[Retomada de Andares dos Times]], que é o ponto de retomada atual. O conteúdo abaixo é histórico.

Branch `feature/team-floors`, criada de `master` em a3366ac, sem commits nem arquivos alterados em 2026-12-29.

## Contexto

O app foi pensado para ver o time de cada aplicação. Depois o usuário passou a ter um time global, genérico e independente de stack, em `~/.claude/agents`, que atua em qualquer aplicação.

## Decidido pelo usuário

1. Separar time (quem trabalha; vira o andar) de projeto (onde trabalha; detalhe da sessão). O seletor "Projeto" sai e fica "Time".
2. Opção A de acesso: o navegador seleciona só subpastas, nunca a `.claude` inteira do usuário: `.claude\agents` (lê o time) e `.claude\agent-vision` (lê os eventos). Somente leitura. A opção B (escolher a `.claude` inteira) foi avaliada com os riscos e descartada.
3. Fluxo:
    1. "Abrir escritório", selecionar `.claude\agents` e nomear o time. O andar aparece com os robôs parados.
    2. Abrir o andar leva à Instalação, que mostra um comando. Rodar uma vez no terminal cria `~\.claude\agent-vision` e liga o monitoramento global.
    3. Selecionar `.claude\agent-vision` uma única vez; vale para todos os times.
4. Dentro de `agents` há apenas os arquivos `.md` dos agentes, sem subpastas. Subpasta por time foi recusada.
5. Times de projeto (`.claude\agents` de um projeto) entram agora, junto com o time global.
6. O DS3 segue na mesma demanda, sem o estado "Instruções mudaram no disco".

## Proposta técnica (a detalhar no desenho)

Apresentada junto com a decisão 5.

- O coletor grava o nome da última pasta do diretório da sessão (informado pelo hook), sem o caminho. Hoje não grava.
- Para nomes de agente repetidos entre o time global e o de projeto, o coletor grava a origem, verificando se o agente existe na `.claude\agents` do projeto.
- O nome digitado para um time de projeto precisa ser o nome da pasta do projeto; o do time global é livre.
- Limite conhecido: duas pastas de projeto com o mesmo nome aparecem iguais.

## A confirmar nos requisitos

Apresentado no resumo, sem objeção nem confirmação explícita do usuário.

- Sessões em que o time não atuou ficam escondidas.
- A instalação por projeto pelo app deixa de existir; haverá um comando para instalar e outro para remover.
- Andares já salvos precisam ser adicionados de novo.
- A edição de instruções (US-26) fica inviável, por o acesso ser só de leitura.

## Aproveitável da definição anterior

- Estados do DS3: Sem time, Sem sessão (com "Trocar de time"), Permissão expirada, Erro de leitura e Carregando.
- Cabeçalho (já confere por leitura de código).
- Navegação conforme o monitoramento.
- Textos "time".
- Selo "Permissão expirada".
- Recusa de nome repetido.
- Erro de leitura só sai por "Tentar de novo".

Histórico: [[Requisitos de Andares dos Times]], [[Desenho de Andares dos Times]], [[Tarefas de Andares dos Times]].

## A fazer e não validado

- Teste curto antes do desenho: o navegador aceita selecionar essas pastas; hooks globais capturam os agentes de nível de usuário.
- O usuário precisa mover os agentes de `~\.claude\agents\squad` para `~\.claude\agents` (conferir se alguma ferramenta recria a subpasta). Hoje o app lê só arquivos soltos em `agents`.
- Comando de instalação: não foi definido como o usuário obtém o arquivo do coletor.
- A recusa atual da `.claude` global (ADR-017) e a instalação por projeto precisam de revisão em ADR novo: [[Leitura de Subpastas do Time Global]].
- Revisão de segurança obrigatória: acesso à pasta do usuário, hooks globais e dado novo gravado.

## Próximo passo

1. Refazer os requisitos (etapa 2).
2. Teste curto.
3. Desenho.
4. Nova aprovação 1.
