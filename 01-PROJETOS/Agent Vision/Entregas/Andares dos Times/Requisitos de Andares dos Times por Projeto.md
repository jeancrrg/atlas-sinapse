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

# Requisitos de Andares dos Times por Projeto

> Aprovados em 2026-12-30 para a entrega 1. As entregas 2 e 3 terão aprovações próprias.

## Problema

O app só vê a `.claude`, grava hooks no `settings.json`, depende dos arquivos de agentes para montar o time e mostra robôs parados de quem nunca atuou. Com time global ou misto, o elenco não aparece como é. O usuário também não vê quando o time parou esperando por ele.

## Objetivo

Configurar um projeto sem terminal, selecionando a raiz, e acompanhar por Projeto > Time > Sessão quem atuou, quando o time espera o usuário e quanto foi consumido.

## Dentro do escopo

Configurar, reconfigurar, atualizar o coletor e remover, por projeto; Ao vivo com seleção Projeto > Time > Sessão e escritório formado pelos eventos; "Aguardando você"; Resumo de chamadas e tokens; projetos salvos e instalações no formato antigo; privacidade.

## Fora do escopo

Tela Time, "nunca chamado", "Ainda não chamados", edição de instruções, cor por agente; modo apresentação; outro dispositivo; leitura de arquivos de agentes, `team.json`, `config.json`, distinção da origem do agente; alterar na `.claude` algo além de `settings.local.json`; alterar o `.gitignore` da raiz; deploy na VPS; importar sessões anteriores; aviso sobre instalação antiga; formulários de MCP e pedido de rede em sandbox como espera; hospedagem na VPS nesta entrega.

## Regras

- **R-01:** funciona por projeto, na ordem Projeto > Time > Sessão.
- **R-02:** um agente só existe na tela quando foi chamado, segundo os eventos.
- **R-03:** o time é o orquestrador da sessão, informado no evento de início; sem ele, "Orquestrador".
- **R-04:** o agente entra ao ser chamado e fica concluído até o fim da sessão; sem sessão, escritório vazio.
- **R-05:** raiz acessada só para configurar e remover; depois, só `agent-vision/`.
- **R-06:** na `.claude`, o site mexe somente em `settings.local.json`, acrescentando e preservando o resto: os hooks próprios e a regra de proteção.
- **R-07:** conteúdo de `agent-vision/` conforme a tabela "Arquivos e quem cria" do ponto de retomada ([[Retomada de Andares dos Times]]).
- **R-08:** não gravar pedidos, respostas, código nem instruções; único texto livre é a descrição curta da chamada (até 200 caracteres).
- **R-09:** chamada só existe com `agent_start` com tipo preenchido (RN-04).
- **R-10:** sessão é um `session_id` e termina com `session_end` (RN-01, RN-02).
- **R-11:** tokens de entrada, saída, leitura e escrita de cache, cada mensagem contada uma vez (RN-08).

## Critérios de aceite

Cada critério está na ordem: situação; ação; resultado.

### Configurar

- **CA-01:** seleciono a raiz de projeto sem configuração; a prévia mostra nome da pasta, arquivos e linhas a acrescentar, incluindo a regra de proteção; nenhum outro conteúdo do arquivo aparece; nada é gravado.
- **CA-02:** permissões e hooks existentes preservados; o site acrescenta só os próprios hooks e a regra `Edit(/agent-vision/**)` em `permissions.deny`. Antes de alterar, grava cópia idêntica em `agent-vision/settings.local.json.bak` e a apaga depois de conferir o resultado. Nenhum outro arquivo muda.
- **CA-03:** raiz sem `.claude/` ou sem `settings.local.json`; Configurar; arquivo (e pasta, se preciso) criado só com os hooks, sem `.bak`; `settings.json` não é criado nem alterado.
- **CA-04:** projeto git configurado com sessão registrada; `git status`; nada de `agent-vision/` aparece.
- **CA-05:** configuração concluída; recarrego e abro o projeto; eventos lidos sem pedir a raiz e sem acesso guardado a ela.
- **CA-06:** projeto configurado; sessão nova e um pedido; surge `events/<sessão>.jsonl` e a sessão aparece em até 3 s com a aba visível. A conclusão informa que sessões já abertas não são registradas.

### Pasta errada

- **CA-07:** seleciono uma `.claude`; recusa com orientação para escolher a raiz; nada gravado nem guardado.
- **CA-08:** `.claude` global, ou pasta cuja `.claude` contém `.credentials.json`, `history.jsonl` ou `projects/`; seleciono; recusa como pasta global, sem abrir esses itens. Também recusa se a própria pasta escolhida tiver `.credentials.json` ou `history.jsonl`. Se a conferência falhar, recusa.
- **CA-09:** seleciono a `agent-vision/` criada pelo site; recusa com orientação para escolher a pasta acima.
- **CA-10:** raiz que se chama agent-vision e não é a pasta de dados; é aceita.
- **CA-11:** a raiz já tem `agent-vision/` com conteúdo alheio ou item conhecido com o tipo errado; seleciono; configuração bloqueada com o motivo, nada criado nem alterado.

### Reconfigurar e erros

- **CA-12:** já configurado; configuro de novo; "Nada a alterar", hooks e regra de proteção uma única vez, `events/` intacta, projeto não duplicado.
- **CA-13:** completa só o que falta. A cópia temporária é a do arquivo imediatamente anterior. Se a conferência final falhar, a cópia é mantida e o caminho informado.
- **CA-14:** `settings.local.json` com JSON inválido, formato inesperado em hooks ou fora de UTF-8; seleciono; mensagem com o motivo (e a linha, se JSON), nada gravado, nem `agent-vision/`.
- **CA-15:** o arquivo muda ou passa a existir com a prévia aberta; Configurar; não é sobrescrito, aparece aviso e nova prévia.
- **CA-16:** falha no meio mostra configuração incompleta; nunca fica hook novo apontando para coletor inexistente ou diferente do que o site distribui.

### Permissão

- **CA-17:** cancelo o seletor ou nego a escrita; nada gravado, projeto fora da lista, sem mensagem de erro.
- **CA-18:** acesso a `agent-vision/` perdido; abro o projeto; "Acesso expirado" e "Reautorizar", que restaura em um clique sem a raiz.
- **CA-19:** `agent-vision/` não existe mais; abro; "Pasta não encontrada", com configurar de novo e tirar da lista.

### Remover e atualizar

- **CA-20:** remover mantendo o histórico (padrão); saem os hooks próprios, a regra de proteção e o `collector.mjs`; a cópia temporária é apagada após a conferência; projeto "Não configurado", com histórico consultável (até a entrega 3, só as sessões do dia).
- **CA-21:** saem os arquivos do site e do coletor; do histórico, só os `<sessão>.jsonl`. Arquivo alheio fica, e a pasta também, se não estiver vazia. O projeto sai da lista.
- **CA-22:** ao remover A, seleciono a raiz de B; recusa, nada muda.
- **CA-23:** remoção com arquivo inválido ou alterado; mesmo comportamento de CA-14 e CA-15; nada apagado.
- **CA-24:** atualizar o coletor não pede a raiz; o navegador pode pedir escrita só na `agent-vision/`. Hooks novos pedem a raiz.
- **CA-59** (entrega 1): ao abrir o projeto, o `collector.mjs` não é o que o site gravou; alerta com opção de restaurar.

### Formato antigo

- **CA-25:** projeto salvo com acesso à `.claude`; abro o app; aparece com seu nome e "Precisa configurar de novo"; a `.claude` antiga não é lida; posso configurar ou tirar da lista. O acesso antigo é apagado; nome e identificação do projeto ficam.
- **CA-26:** a pasta tem hooks antigos em `.claude/settings.json`, arquivos em `.claude/agent-vision/`, ou ambos; configuro; nenhum aviso nem menção; `settings.json` e `.claude/agent-vision/` não são alterados; nada vindo só do histórico antigo aparece.

### Escritório e seleção

- **CA-27:** nenhuma sessão em andamento; escritório apagado, sem orquestrador nem robôs, com texto de que a sessão aparece sozinha.
- **CA-28:** sessão com orquestrador tech-lead-agent, sem chamadas; o Time mostra tech-lead-agent e só ele está no escritório.
- **CA-29:** sem orquestrador definido; Time e personagem principal aparecem como "Orquestrador".
- **CA-30:** o orquestrador chama alpha; em até 3 s aparece um robô alpha ativo com a descrição; nenhum agente não chamado aparece.
- **CA-31:** alpha termina e é chamado de novo; entre as chamadas fica "Concluído", depois volta a "Ativo", sem segundo robô; árvore e sequência mostram as duas chamadas.
- **CA-32:** alpha e beta juntos e beta chama gamma; os três ativos, gamma como filho de beta na árvore.
- **CA-33:** agente global, do projeto e embutido do Claude Code; aparecem do mesmo jeito, sem marca de origem.
- **CA-34:** chamada aberta, sessão sem "Aprovação pendente", 15 min sem evento; ícone e "Sem sinal"; se o término chegar, "Concluído". Depois da espera, os 15 min contam do evento que a encerrou.
- **CA-35:** chega `session_end`; escritório vazio; a sessão segue no seletor do dia como "encerrada", com árvore, sequência e tokens; chamada aberta aparece "Sem sinal". Vale também se era a única sessão e se o app for aberto mais tarde no dia. Se a sessão era a padrão automática e há outra em andamento, a tela passa para essa.
- **CA-36:** duas sessões de tech-lead-agent e uma sem orquestrador; escolho Projeto e Time; o Time oferece os dois e a Sessão lista só as do time; trocar de projeto troca as duas listas.
- **CA-37:** sessão nova entra no seletor e a escolha do usuário não muda. Sem escolha, ao abrir vem a sessão em andamento com evento mais recente, mantida até sair de andamento.
- **CA-38:** 13 agentes na mesma sessão; todos na barra lateral, árvore e sequência; cor se repete a partir do 13º, sem mudar a de quem já está na tela; excedente da cena como "+N".

### Aguardando você

- **CA-39:** sessão em andamento sem aviso; permissão, pergunta estruturada ou plano; em até 3 s "Aprovação pendente", com ícone e texto, anunciado ao leitor de tela.
- **CA-40:** o turno termina sem agente em execução; em até 3 s "Sua vez", com ícone e texto, anunciado. Com agente em segundo plano não aparece até um turno posterior terminar sem agente em execução. Chamada "Sem sinal" não conta como em execução.
- **CA-41:** "Aprovação pendente" por um único pedido; respondo à pergunta ou ao plano, ou recuso a permissão; some em até 3 s. Prazo na recusa: NÃO VALIDADO.
- **CA-42:** esperas em duas sessões ou de dois agentes, uma sessão não selecionada; uma termina; cada sessão que ainda espera segue marcada; o time segue marcado até a última terminar.
- **CA-43:** aviso aberto por mais de 30 min e menos que 12 h; a sessão segue "ao vivo", com aviso e tempo de espera.
- **CA-50:** Esc (Claude Code 2.1.335+) ou erro de API, sem agente em segundo plano; em até 3 s "Sua vez"; "Aprovação pendente" da sessão principal some.
- **CA-51:** permissão aprovada e ação demorada; o aviso fica até a ação terminar e some em até 3 s depois.
- **CA-52:** pedidos paralelos do mesmo agente; resolvo parte; o aviso fica até o lote todo se resolver.
- **CA-53:** "Sua vez"; pedido novo de qualquer origem; some em até 3 s. Pedido novo não remove "Aprovação pendente" de subagente.
- **CA-54:** troca de um aviso para o outro em até 3 s; nunca os dois na mesma sessão; tempo reinicia.
- **CA-55:** na marca do time prevalece "Aprovação pendente"; com duas do mesmo tipo, vale o tempo da mais antiga.
- **CA-56:** subagente de sessão não selecionada pede permissão; sessão e time marcados em até 3 s; a seleção não muda.
- **CA-57:** `session_end` durante espera; aviso e marcas da sessão somem em até 3 s.
- **CA-58:** 12 h de espera sem resposta nem `session_end`, inclusive processo morto; aviso some e a sessão fica "sem atividade", sem outra espera; evento posterior a traz de volta a "ao vivo".

### Resumo

- **CA-44:** projeto e time com sessões conhecidas; escolho o período; sessões, chamadas, tokens e chamadas sem sinal; chamadas e tokens por agente, do maior para o menor; valores iguais à soma dos eventos.
- **CA-45:** tokens do orquestrador entram no total, em linha própria, sem contar como chamada; chamada sem tokens aparece como "tokens indisponíveis", não zero.
- **CA-46:** período vazio; estado vazio com texto, sem barras e sem bloco "Nunca chamados".

### Privacidade

- **CA-47:** marcadores únicos em pedido, resposta, código e instruções; procuro em `events/` e no log; nenhum encontrado. Vale para o nome do orquestrador (só o nome) e para a espera (sem o texto da pergunta ou do comando). Marcadores no texto do plano, no motivo da recusa e na mensagem de erro de API também não aparecem em `events/` nem no log.
- **CA-48:** uso todas as telas com a aba Rede aberta; nenhuma requisição após o carregamento.
- **CA-49:** o coletor não consegue processar um evento; o Claude Code segue sem mensagem no terminal e o erro vai para `collector-errors.log`.

## Entregas

| Entrega | Critérios |
|---|---|
| 1 | CA-01 a CA-38, CA-47 a CA-49 e CA-59 |
| 2 | CA-39 a CA-43 e CA-50 a CA-58 |
| 3 | CA-44 a CA-46 |

## Dúvidas resolvidas

As decisões do usuário listadas no ponto de retomada ([[Retomada de Andares dos Times]]) e as abaixo.

- **D1-a:** sessões encerradas do dia ficam no seletor, com escritório vazio e dados consultáveis.
- **D2-c:** dois avisos, "Aprovação pendente" (permissão, pergunta estruturada, plano) e "Sua vez" (fim de turno sem agente em execução).
- **D3-a:** a espera suspende prazos até resposta ou fim da sessão, com teto de 12 h. "Aprovação pendente" suspende os de 15 e 30 min; "Sua vez" suspende só o de 30 min, e chamada aberta vira "Sem sinal" aos 15 min.
- **D4-c:** instalação antiga na pasta é ignorada, sem aviso.
- **D5-a:** três entregas com PR próprio.
- Esc e erro de API também abrem "Sua vez". Em ação aprovada, "Aprovação pendente" fica até a ação terminar.
- Cópia `.bak` temporária, apagada após a conferência (antes era permanente).
- O site grava também a regra `permissions.deny` `"Edit(/agent-vision/**)"`.
- Após remover com histórico, só as sessões do dia aparecem até a entrega 3.
- Troca automática de sessão só quando a sessão aberta por padrão sai de andamento e há outra em andamento; a escolhida pelo usuário nunca muda sozinha.
- Time = nome do orquestrador; sem ele, "Orquestrador".
- A aba "Time" sai; o ADR-021 é substituído.
- Entrega 2: "Aprovação pendente" prevalece na marca do time; agente "Sem sinal" não impede "Sua vez".
- Largura mínima de 1280 px vale só para o Ao vivo; as demais telas refluem.

## Padrões adotados (propostos, mudam se o usuário discordar)

- **P-01:** nome do projeto sugerido pela raiz e editável.
- **P-02:** raiz sem `.claude` é aceita; a prévia orienta escolher a pasta onde o Claude Code é aberto.
- **P-03:** a prévia mostra só linhas acrescentadas e contexto mínimo, para não expor segredos.
- **P-04:** a prévia avisa que `settings.local.json` deve ficar fora do git e que o `.bak` é cópia dele.
- **P-05:** a prévia de remoção pede para fechar sessões abertas.
- **P-06:** um robô por nome de agente, entrando no `agent_start`.
- **P-07:** cor derivada do nome, com repetição acima de 12; cena com "+N".
- **P-08:** aviso só dentro do app, incluindo o título da aba; sem som nem notificação do sistema.
- **P-09:** Resumo segue Projeto e Time, sem filtro de sessão, com os períodos da prancha (padrão de 7 dias).
- **P-10:** histórico sem limpeza automática.
- **P-11:** a aba Time sai da navegação; o modo demonstração permanece, adaptado.
- **P-12:** cartão do projeto com nome e situação, sem contagem de agentes.
- **P-13:** conferência da pasta global olha só a existência dos três itens.

## Documentos do repositório afetados

- Requisitos que mudam: RF01, RF02, RF10 a RF14, RF16, RF18, RF20, RF22, RF25, RF29; RNF01, 04, 11, 13, 14, 22, 29, 31; RN-02, 05, 06, 07, 09, 10, 14; regra principal, §1.2 a §1.4, §2, §3 e §7.
- Requisitos que saem: RF05 a RF09, RF27, RF32, RF33; RN-12.
- Histórias que mudam: US-01, 02, 09, 10, 11, 12, 14, 15, 17, 19, 23. Saem: US-05 a US-08, US-21, US-25, US-26. Nova: "Aguardando você".
- ADRs que mudam: 002, 003, 004, 005, 010, 013, 016, 019 e, conforme D1 e D3, 014. Substituídos: 015 e 017 (a recusa da pasta global e a leitura do transcript continuam). Sai: 021. O 020 segue proposto.
- Também: `implementation-plan.md` (fases 4, 6 e 7, §6, §7 Q2, §9); `docs/design/telas/` (`time.md` e `apresentacao.md` saem; ao-vivo, resumo, onboarding, estados e, em `docs/design/`, `cena.md` mudam); `src/ui/texts.ts`; `src/contract/event.ts` (faltam o orquestrador em `session_start` e o evento de espera).
